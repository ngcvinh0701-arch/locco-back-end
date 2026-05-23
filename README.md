# Locco Orders

> Multi-tenant restaurant ordering and reliable kitchen printing SaaS  
> Built for Locco Creative — powering Ngon Banh Cuon and beyond.

---

## Architecture Overview

```
locco.com.au            → Existing Locco marketing website (not this project)
app.locco.com.au        → Restaurant dashboard (frontend, separate repo)
admin.locco.com.au      → Locco internal admin (frontend, separate repo)
ngonbanhcuon.locco.com.au → Customer ordering page (frontend, separate repo)

THIS REPO: Backend API at api.locco.com.au (or app.locco.com.au/api)
```

## Critical Design Decisions

### 1. Order Reliability
Orders are **always saved to PostgreSQL before printing is attempted**.  
A failed print job never means a lost order — orders exist independently.

### 2. Print Reliability (Claim-and-Lock)
```
Customer submits order
  → Order saved in DB (transaction)
  → PrintJob created in DB (same transaction)
  → Staff dashboard notified via Socket.IO
  → Local print agent polls GET /api/print-jobs/next
  → Agent claims job (locked FOR UPDATE SKIP LOCKED)
  → Agent prints to physical printer
  → Agent calls POST /api/print-jobs/:id/printed
  → If not confirmed within 30s → job auto re-queued
  → Failed jobs retry up to 5 times
  → Staff can manually reprint any order
```

### 3. No Permanent Deletion of Transactional Records
Orders are never permanently deleted. Use:
- `cancel_order` (with reason)
- `void_order` (with reason)  
- `refund_order` (with amount and reason)
- Soft delete for menu items (`deleted_at`)
- Customer data anonymisation (name/phone masked, financials kept)

### 4. Tenant Isolation
Every query includes `restaurant_id` filtering. Restaurant users never see other restaurants' data.

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Runtime | Node.js 20+ |
| Language | TypeScript |
| Framework | Fastify 4 |
| ORM | Prisma 5 |
| Database | PostgreSQL 16 |
| Cache | Redis 7 |
| Real-time | Socket.IO |
| Auth | JWT (argon2 password hashing) |
| Validation | Zod |
| Queue jobs | Native intervals (BullMQ-ready) |
| Testing | Vitest |

---

## Quick Start

### Prerequisites
- Node.js 20+
- Docker + Docker Compose

### 1. Clone and install
```bash
git clone https://github.com/loccocreative/locco-orders-api
cd locco-orders
npm install
```

### 2. Environment config
```bash
cp .env.example .env
# Edit .env with your secrets
```

### 3. Start infrastructure
```bash
docker compose up -d
# Starts PostgreSQL on :5432 and Redis on :6379
```

### 4. Run database migrations
```bash
npm run prisma:migrate
```

### 5. Seed the database
```bash
npm run seed
```

This creates:
- Locco super admin account
- Ngon Banh Cuon restaurant
- Owner, manager, staff, kitchen accounts
- Full Ngon Banh Cuon menu (Bánh Cuốn, Phở, Bún Chả, etc.)
- Sample printer configuration

### 6. Start the API server
```bash
npm run dev
# API running at http://localhost:3000
```

### 7. Check health
```bash
curl http://localhost:3000/health
# { "status": "ok", "db": true, "redis": true }
```

---

## API Reference

### Authentication

```
POST /api/auth/login
GET  /api/auth/me
POST /api/auth/logout
```

**Login example:**
```bash
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"owner@ngonbanhcuon.com.au","password":"owner123!"}'
```

### Customer Ordering (public – no auth required)

```
GET  /api/public/restaurants/:slug/menu          # View menu
POST /api/public/restaurants/:slug/orders        # Submit order
```

**Submit order example:**
```bash
curl -X POST http://localhost:3000/api/public/restaurants/ngonbanhcuon/orders \
  -H "Content-Type: application/json" \
  -d '{
    "idempotency_key": "unique-client-generated-uuid",
    "order_type": "pickup",
    "customer_name": "Tran Thi Mai",
    "customer_phone": "0412345678",
    "payment_method": "cash",
    "items": [
      {
        "menu_item_id": "ITEM_ID_FROM_MENU",
        "quantity": 2,
        "item_note": "Extra spicy please",
        "modifier_option_ids": ["MODIFIER_OPTION_ID"]
      }
    ]
  }'
```

### Locco Admin

```
POST   /api/locco/restaurants           # Create restaurant + owner
GET    /api/locco/restaurants           # List all restaurants
GET    /api/locco/restaurants/:id       # Get restaurant details
PATCH  /api/locco/restaurants/:id       # Update restaurant
POST   /api/locco/restaurants/:id/suspend
POST   /api/locco/restaurants/:id/activate
```

### Restaurant Management (requires JWT)

```
GET    /api/restaurants/current/settings
PATCH  /api/restaurants/current/settings

GET    /api/menu/categories
POST   /api/menu/categories
PATCH  /api/menu/categories/:id
DELETE /api/menu/categories/:id

GET    /api/menu/items
POST   /api/menu/items
PATCH  /api/menu/items/:id
DELETE /api/menu/items/:id                    # Soft delete
POST   /api/menu/items/:id/sold-out
POST   /api/menu/items/:id/available

GET    /api/menu/modifier-groups
POST   /api/menu/modifier-groups
POST   /api/menu/modifier-groups/:id/options

GET    /api/orders
GET    /api/orders/:id
PATCH  /api/orders/:id/status              # accepted|preparing|ready|completed
POST   /api/orders/:id/cancel              # { reason }
POST   /api/orders/:id/void               # { reason }
POST   /api/orders/:id/refund              # { reason, refund_amount }
POST   /api/orders/:id/reprint
```

### Print Agent APIs (device token auth)

```
POST /api/print-agents/register           # Get device token (JWT required)
POST /api/print-agents/heartbeat          # { device_token } – every 10s

GET  /api/print-jobs/next?device_token=TOKEN
POST /api/print-jobs/:id/printed          # { device_token }
POST /api/print-jobs/:id/failed           # { device_token, error }
GET  /api/print-jobs                      # Staff dashboard view
```

### Reports

```
GET /api/reports/daily-sales?date=YYYY-MM-DD
GET /api/reports/sales-range?from=&to=
GET /api/reports/sales-by-payment-method?from=&to=
GET /api/reports/sales-by-order-type?from=&to=
GET /api/reports/orders-by-hour?date=
GET /api/reports/top-items?from=&to=&limit=
GET /api/reports/failed-print-jobs
GET /api/reports/cancelled-voided?from=&to=
GET /api/reports/cash-reconciliation?date=
GET /api/reports/reprints?from=&to=

GET /api/audit-logs
```

---

## Print Agent Integration

The local print agent runs inside the restaurant (Android POS, Windows PC, Raspberry Pi).

### Print agent flow:
```javascript
// 1. Register once (via staff dashboard)
// POST /api/print-agents/register → { rawToken }
// Save rawToken securely – shown only once

// 2. Send heartbeat every 10 seconds
setInterval(async () => {
  await fetch('/api/print-agents/heartbeat', {
    method: 'POST',
    body: JSON.stringify({ device_token: SAVED_TOKEN })
  })
}, 10_000)

// 3. Poll for jobs every 2 seconds
setInterval(async () => {
  const res = await fetch(`/api/print-jobs/next?device_token=${SAVED_TOKEN}`)
  if (res.status === 204) return // nothing to print
  
  const job = await res.json()
  try {
    await sendToPhysicalPrinter(job.payload_json)
    await fetch(`/api/print-jobs/${job.id}/printed`, {
      method: 'POST',
      body: JSON.stringify({ device_token: SAVED_TOKEN })
    })
  } catch (err) {
    await fetch(`/api/print-jobs/${job.id}/failed`, {
      method: 'POST',
      body: JSON.stringify({ device_token: SAVED_TOKEN, error: err.message })
    })
  }
}, 2_000)
```

---

## WebSocket Events

Connect with Socket.IO and join your restaurant room:
```javascript
const socket = io('http://localhost:3000', {
  query: { restaurantId: 'YOUR_RESTAURANT_ID' }
})

socket.on('order_created', (data) => { /* new order */ })
socket.on('order_status_changed', (data) => { /* status update */ })
socket.on('print_job_failed', (data) => { /* show alert */ })
socket.on('printer_offline', (data) => { /* show warning */ })
socket.on('printer_online', (data) => { /* clear warning */ })
```

**Events emitted:**
- `order_created` – new order submitted
- `order_status_changed` – status updated
- `order_reprinted` – manual reprint requested
- `print_job_created` – new print job queued
- `print_job_claimed` – agent claimed a job
- `print_job_printed` – job confirmed printed
- `print_job_failed` – print job failed
- `printer_online` / `printer_offline` – agent heartbeat status

---

## User Roles

| Role | Access |
|------|--------|
| `locco_super_admin` | Full platform access |
| `locco_support_admin` | Read + support access |
| `restaurant_owner` | Full restaurant access |
| `restaurant_manager` | Manage menu, orders, staff |
| `staff` | View orders, update status, reprint |
| `kitchen` | View orders (read-only dashboard) |
| `print_agent_device` | Device token auth for printing |

---

## Testing

```bash
# Unit tests
npm test

# Concurrent order stress test (start server first)
npm run dev &
npm run test:concurrent-orders

# With custom settings
CONCURRENT=100 npm run test:concurrent-orders
```

---

## Domain Structure

| Domain | Purpose |
|--------|---------|
| `locco.com.au` | Existing Locco marketing site |
| `app.locco.com.au` | Restaurant dashboard |
| `admin.locco.com.au` | Locco internal admin |
| `ngonbanhcuon.locco.com.au` | Ngon customer ordering |
| `api.locco.com.au` | **This API** |

---

## Production Deployment Checklist

- [ ] Change all default passwords in `.env`
- [ ] Set strong `JWT_SECRET` (32+ random chars)
- [ ] Set strong `DEVICE_TOKEN_SECRET`
- [ ] Run `npm run prisma:migrate:deploy`
- [ ] Configure CORS `FRONTEND_URL` to production domain
- [ ] Set up SSL/TLS termination (nginx/Caddy)
- [ ] Configure PostgreSQL backups
- [ ] Set up Redis persistence (`appendonly yes`)
- [ ] Configure log aggregation (Datadog, Papertrail, etc.)
- [ ] Set `NODE_ENV=production`
- [ ] Seed with real restaurant data (not the dev seed)

---

## Compliance Notes

- **No order records are permanently deleted** — cancelled/voided orders remain with reasons
- **Revenue records are immutable** — refunds are tracked as adjustments
- **All sensitive actions are audit logged** — cancel, void, refund, price change, staff login
- **Customer PII can be anonymised** after retention period — transactional data remains
- **Test orders** (`is_test_order=true`) are excluded from revenue reports
- GST-inclusive pricing supported by default (Australian standard)
