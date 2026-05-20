# 04. Foydalanuvchi flovlari

## 4.1. Asosiy e-commerce funnel

```mermaid
flowchart LR
  TG[Telegram bot / link] --> MA[Mini App ochiladi]
  MA --> CAT[Katalog / tezkor buyurtma]
  CAT --> CART[Savatcha]
  CART --> CHK[Checkout]
  CHK --> PAY[To'lov]
  PAY --> DEL[Yetkazib berish]
  DEL --> RET[Retention: reorder / bonus / eslatma]
```

## 4.2. Mijoz — birinchi kirish

1. Foydalanuvchi botda `/start` yoki menyudan Mini App ni ochadi.  
2. Backend `initData` orqali foydalanuvchini yaratadi yoki yangilaydi; 6 xonali ID beriladi.  
3. Profil: ism (Telegram), telefon (so‘ralishi mumkin), manzillar bo‘sh.  
4. Bosh sahifa: banner, tezkor 19L/10L/5L, mashhur mahsulotlar.

## 4.3. Buyurtma yaratish (happy path)

```mermaid
sequenceDiagram
  participant U as Mijoz
  participant MA as Mini App
  participant API as FastAPI
  participant DB as PostgreSQL
  participant PG as To'lov (Click/Payme)

  U->>MA: Savatchani to'ldiradi
  MA->>API: POST /api/v1/orders (draft)
  API->>DB: Order + OrderItems (status=accepted)
  alt Onlayn to'lov
    MA->>PG: Redirect / invoice
    PG->>API: Webhook paid
    API->>DB: payment_status=paid
  else Naqd
    API->>DB: payment_status=pending_cash
  end
  API-->>MA: order_id, tracking
  MA-->>U: Tasdiq + status ekrani
```

## 4.4. Buyurtma statuslari (mijoz ko‘rinishi)

| Tartib | Status (UZ) | Kod | Kim yangilaydi |
|--------|-------------|-----|----------------|
| 1 | Qabul qilindi | `accepted` | Tizim / admin |
| 2 | Tayyorlanmoqda | `preparing` | Admin / ombor |
| 3 | Yo‘lda | `on_the_way` | Kuryer / admin |
| 4 | Yetkazildi | ✅ `delivered` | Kuryer / «vozle doma» / admin |
| — | Bekor qilindi | `cancelled` | Admin / qoidalar bo‘yicha mijoz |

Har o‘zgarish `order_status_log` ga yoziladi; mijozga Telegram xabar + (ixtiyoriy) WebSocket.

## 4.5. Qayta buyurtma (1-click reorder)

- Manba: oxirgi muvaffaqiyatli buyurtma yoki sevimli mahsulotlar.  
- Amal: `POST /api/v1/orders/reorder/{order_id}` — savatcha to‘ldiriladi yoki to‘g‘ridan-to‘g‘ri checkout.  
- Retention KPI bilan bog‘lanadi.

## 4.6. Kuryer flow (qisqa)

```mermaid
stateDiagram-v2
  [*] --> Offline
  Offline --> Online: shift_start
  Online --> Assigned: order_assigned
  Assigned --> OnTheWay: picked_up
  OnTheWay --> Delivered: confirm_delivery
  Delivered --> Online: next_order
  Online --> Offline: shift_end
```

## 4.7. Admin flow (qisqa)

- Buyurtmalar jadvali (real-time yangilanish).  
- Status qo‘lda override (sabab maydoni majburiy).  
- Mahsulot/narx, zona, kuryer tayinlash.  
- Marketing segment → SMS.  
- Dashboard: kunlik savdo, retention, top mijozlar.

## 4.8. Xatolik va bekor qilish

| Holat | Mijoz tajribasi | Backend |
|-------|-----------------|---------|
| To‘lov muvaffaqiyatsiz | Qayta urinish / boshqa usul | `payment_status=failed` |
| Zona tashqarida | Xabar + boshqa manzil | Geozone tekshiruvi |
| Omborda yo‘q | Mahsulotni olib tashlash taklifi | Stock validation |
| Bekor | Sabab ko‘rsatish | Refund qoidasi provayderga bog‘liq |

**Keyingi hujjat:** [05-telegram-mini-app.md](./05-telegram-mini-app.md)
