# 10. Ma’lumotlar bazasi

## 10.1. PostgreSQL

- Asosiy DB: PostgreSQL 16+  
- Migratsiya: Alembic  
- Development: Docker Compose  
- Soft delete: `deleted_at` (user, product) ixtiyoriy

## 10.2. ER diagramma (asosiy)

```mermaid
erDiagram
  users ||--o{ addresses : has
  users ||--o{ carts : has
  users ||--o{ orders : places
  users ||--o{ subscriptions : has
  users ||--o{ notifications : receives
  users ||--o{ loyalty_ledger : earns
  users ||--o{ referrals : invites
  products ||--o{ cart_items : in
  products ||--o{ order_items : in
  orders ||--|{ order_items : contains
  orders ||--o| payments : paid_by
  orders }o--|| addresses : ships_to
  orders ||--o{ order_status_logs : history
  orders }o--o| couriers : assigned
  branches ||--o{ products : stocks
  branches ||--o{ delivery_zones : defines
```

## 10.3. Jadval: `users`

| Ustun | Turi | Izoh |
|-------|------|------|
| id | UUID PK | |
| telegram_id | BIGINT UNIQUE | |
| public_code | CHAR(6) UNIQUE | AB4821 |
| full_name | VARCHAR | |
| phone | VARCHAR | |
| role | ENUM | customer, courier, admin, ... |
| bonus_balance | INTEGER | ball |
| branch_id | FK nullable | |
| created_at | TIMESTAMPTZ | |
| updated_at | TIMESTAMPTZ | |

## 10.4. Jadval: `products`

| Ustun | Turi | Izoh |
|-------|------|------|
| id | UUID PK | |
| branch_id | FK | |
| sku | VARCHAR | |
| name | VARCHAR | |
| description | TEXT | |
| category | ENUM | water, filter, cooler, accessory |
| volume_liters | NUMERIC nullable | |
| price | NUMERIC(12,2) | |
| stock | INTEGER | |
| image_url | VARCHAR | |
| is_active | BOOLEAN | |

## 10.5. Jadval: `orders`

| Ustun | Turi | Izoh |
|-------|------|------|
| id | UUID PK | |
| user_id | FK | |
| address_id | FK | |
| branch_id | FK | |
| status | ENUM | accepted, preparing, on_the_way, delivered, cancelled |
| subtotal | NUMERIC | |
| delivery_fee | NUMERIC | |
| discount | NUMERIC | |
| total | NUMERIC | |
| payment_method | ENUM | click, payme, uzum, cash |
| payment_status | ENUM | pending, paid, failed, refunded, pending_cash |
| delivery_slot_start | TIMESTAMPTZ | |
| courier_id | FK nullable | |
| delivered_at | TIMESTAMPTZ nullable | |
| created_at | TIMESTAMPTZ | |

## 10.6. Qo‘shimcha jadvallar (qisqa)

- `order_items`, `order_status_logs`  
- `payments` (transaction_id, provider, raw_payload JSONB)  
- `carts`, `cart_items`  
- `addresses` (lat, lng, geohash, is_default)  
- `delivery_zones` (polygon GeoJSON yoki PostGIS)  
- `courier_locations` (courier_id, lat, lng, recorded_at)  
- `subscriptions` (frequency, next_run_at)  
- `water_reminder_settings` (household_liters_per_day, bottles_on_hand, last_order_at)  
- `loyalty_ledger`, `referrals`, `wheel_spins`, `wheel_prizes`  
- `sms_campaigns`, `sms_messages`  
- `call_logs` (Sipuni), `integration_events`  
- `audit_logs`, `banners`

## 10.7. Indekslar (muhim)

- `users(telegram_id)`, `users(public_code)`  
- `orders(user_id, created_at DESC)`  
- `orders(status, branch_id)`  
- `products(branch_id, category, is_active)`  
- `payments(transaction_id)` UNIQUE

## 10.8. Manba tz.txt bilan moslik

Asl `TelegramUser`, `Cart`, `Order`, `Subscription`, `Notification` modellari saqlanadi; kengaytirilgan modullar uchun alohida jadvallar qo‘shilgan.

**Keyingi hujjat:** [11-api-specifikatsiya.md](./11-api-specifikatsiya.md)
