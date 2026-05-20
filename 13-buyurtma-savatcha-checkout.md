# 13. Buyurtma, savatcha va checkout

## 13.1. Savatcha biznes qoidalari

- Bir foydalanuvchi — bitta aktiv savatcha (branch kontekstida).  
- Mahsulot `is_active` va `stock >= quantity`.  
- Narx serverda `products.price` dan olinadi (client yuborgan narx e’tiborga olinmaydi).

## 13.2. Checkout kirish ma’lumotlari

| Maydon | Majburiy | Validatsiya |
|--------|----------|-------------|
| address_id yoki yangi manzil | Ha | zona ichida |
| phone | Ha | +998 format |
| delivery_slot | Ha | mavjud slot |
| payment_method | Ha | enum |
| comment | Yo‘q | max 500 belgi |
| bonus_points | Yo‘q | balansdan oshmasin |

## 13.3. Buyurtma yaratish algoritmi

```
1. Savatchani yuklash va bo‘sh emasligini tekshirish
2. Har item uchun stock va narxni qayta hisoblash
3. Manzil → delivery_zone aniqlash (polygon yoki radius)
4. delivery_fee qo‘shish
5. bonus/chegirma qo‘llash (loyalty service)
6. Tranzaksiya: order + order_items yaratish, stock kamaytirish
7. payment_method bo‘yicha:
   - onlayn → payment pending, invoice URL
   - cash → payment pending_cash
8. order_status_log: accepted
9. Celery: admin bildirishnoma, (ixtiyoriy) Ritm sync
10. Savatchani tozalash
```

## 13.4. Bekor qilish

- `accepted` / `preparing`: admin yoki avtomatik qoida (to‘lov muddati tugasa).  
- Stock qaytariladi.  
- To‘langan buyurtma: refund jarayoni provayder orqali.

## 13.5. Obuna (subscription)

- `frequency`: weekly | monthly  
- Celery beat: `next_run_at` da avtomatik `POST orders` ekvivalenti.  
- Muvaffaqiyatsiz to‘lov — mijozga xabar, keyingi urinish siyosati.

## 13.6. Sequence: checkout

```mermaid
sequenceDiagram
  participant MA as Mini App
  participant API as OrdersService
  participant DB as PostgreSQL
  participant PAY as PaymentService

  MA->>API: validate checkout payload
  API->>DB: BEGIN transaction
  API->>API: zone + fee + bonus
  API->>DB: INSERT order, items, decrement stock
  API->>DB: COMMIT
  alt online
    API->>PAY: create invoice
    PAY-->>MA: payment_url
  end
  API-->>MA: order summary
```

**Keyingi hujjat:** [14-yetkazib-berish-va-statuslar.md](./14-yetkazib-berish-va-statuslar.md)
