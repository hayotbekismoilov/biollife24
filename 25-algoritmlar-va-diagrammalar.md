# 25. Algoritmlar va diagrammalar

Ushbu fayl mijoz prezentatsiyasi va ishlab chiqish uchun markaziy diagrammalar va pseudokodlarni jamlaydi.

## 25.1. Tizim konteksti

```mermaid
flowchart LR
  subgraph client [Mijoz]
    TG[Telegram]
    MA[Mini App React]
  end
  subgraph company [Biolife24]
    BOT[Bot]
    API[FastAPI]
    ADM[Admin React]
    DB[(PostgreSQL)]
  end
  subgraph pay [To'lov]
    CLK[Click]
    PAY[Payme]
  end
  TG --> BOT
  TG --> MA
  MA --> API
  BOT --> API
  ADM --> API
  API --> DB
  API --> CLK
  API --> PAY
  CLK --> API
  PAY --> API
```

## 25.2. 6 xonali public_code generatsiyasi

```
CHARS = A-Z
loop:
  code = random(2 letters) + random(4 digits)
  if not exists(users.public_code, code):
    return code
```

## 25.3. Telegram initData tekshiruvi

```
data = parse_query_string(init_data)
hash = data.pop('hash')
secret = HMAC_SHA256("WebAppData", bot_token)
check = HMAC_SHA256(secret, sorted_data_string)
if hash != check: reject
if now - auth_date > MAX_AGE: reject
extract user json -> get_or_create user
issue JWT
```

## 25.4. Delivery zona tekshiruvi

```
point = (address.lat, address.lng)
for zone in branch.delivery_zones:
  if point_in_polygon(point, zone.polygon):
    return zone.delivery_fee, zone.eta_slots
return ERROR OUT_OF_ZONE
```

## 25.5. Vozle doma (geofence)

```
on courier_location_update(order):
  if order.status != on_the_way: return
  d = haversine(courier, order.address)
  if d <= RADIUS_M and not order.proximity_notified:
    notify_customer(order)
    order.proximity_notified = true
  if order.leave_at_door and d <= RADIUS_M:
    complete_delivery(order, source='vozle_doma')
```

## 25.6. Cooler eslatma

```
daily_liters = settings.daily_consumption_liters
stock_liters = settings.bottles * settings.bottle_volume
days_left = stock_liters / daily_liters
indicator = green if days_left > 5 else yellow if days_left > 2 else red
if days_left <= settings.safety_days:
  schedule_reminder(user, channels=[telegram, sms])
```

## 25.7. Baraban ehtimollik tanlovi

```
prizes = active_prizes with weight > 0
total = sum(weight)
r = random(0, total)
acc = 0
for p in prizes:
  acc += p.weight
  if r <= acc:
    return p
```

## 25.8. Referal mukofot

```
on user_registered(referrer_code):
  referrer = find_by_public_code(referrer_code)
  if not referrer or referrer.id == new_user.id: return
  if exists(referrals, referrer, new_user): return
  credit_points(referrer, REFERRER_BONUS)
  credit_points(new_user, REFEREE_BONUS)
  insert referrals row
```

## 25.9. To‘lov webhook (idempotent)

```
on webhook(payload):
  if exists(payments, provider_tx_id): return 200 OK
  verify_signature(payload)
  order = find_order(payload.order_id)
  if payload.amount != order.total: alert and reject
  in transaction:
    insert payment
    update order.payment_status = paid
    append order_status_log if needed
  notify_user(order)
```

## 25.10. Obuna cron

```
daily job:
  for sub in subscriptions where next_run_at <= today and active:
    create_order_from_subscription(sub)
    sub.next_run_at = add_interval(sub.frequency)
```

## 25.11. Buyurtma status state machine

```mermaid
stateDiagram-v2
  [*] --> accepted
  accepted --> preparing
  accepted --> cancelled
  preparing --> on_the_way
  preparing --> cancelled
  on_the_way --> delivered
  on_the_way --> cancelled
  delivered --> [*]
  cancelled --> [*]
```

## 25.12. Ma’lumotlar oqimi (blok sxema)

```mermaid
flowchart TB
  MA[Mini App React]
  API[FastAPI]
  DB[(PostgreSQL)]
  Q[Celery]
  EXT[Tashqi API]

  MA -->|REST JSON| API
  API --> DB
  API --> Q
  Q --> EXT
  Q --> DB
  EXT -->|webhook| API
  API -->|WS / Telegram| MA
```

## 25.13. ER (matnli, tz.txt dan kengaytirilgan)

Asosiy bog‘lanishlar:

- User 1—N Address, Cart, Order, Subscription, Notification  
- Product N—1 Cart/OrderItem  
- Order 1—N OrderItem, 1—1 Payment  
- Order N—1 Address, User, Courier  

To‘liq jadval: [10-ma-lumotlar-bazasi.md](./10-ma-lumotlar-bazasi.md).

## 25.14. Mijozga bir varaqda

1. Mijoz Telegramda buyurtma beradi.  
2. To‘lov onlayn yoki naqd.  
3. Admin/kuryer status yangilaydi; mijoz kuzatadi.  
4. Tizim eslatma, bonus va aksiya orqali qayta buyurtmaga undaydi.  
5. Kompaniya bitta paneldan sotuv, yetkazish va marketingni boshqaradi.

---

**Indeks:** [README.md](./README.md)
