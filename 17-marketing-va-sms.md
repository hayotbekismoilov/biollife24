# 17. Marketing va SMS

## 17.1. SMS turlari

| Tur | Trigger | Misol |
|-----|---------|-------|
| Tranzaksion | Buyurtma hodisasi | Tasdiq, yo‘lda, yetkazildi, to‘lov qabul |
| Marketing | Admin kampaniya | Aksiya, chegirma |
| Segment | Avtomatik qoida | 30 kun buyurtma yo‘q, VIP, suv tugayotganlar |

## 17.2. Segmentlar (misollar)

- `inactive_30d` — oxirgi buyurtma > 30 kun oldin  
- `vip` — jami summa yoki buyurtma soni chegaradan yuqori  
- `water_low` — cooler eslatma `days_left < N`  
- `custom` — admin SQL/filter saqlangan

## 17.3. Kampaniya oqimi

```mermaid
flowchart TD
  A[Segment tanlash] --> B[Matn shablon + o'zgaruvchilar]
  B --> C[Rejalashtirish / darhol yuborish]
  C --> D[Celery batch yuborish]
  D --> E[SMS gateway]
  E --> F[Delivery report]
  F --> G[Analytics: yuborildi / yetkazildi / xato]
```

## 17.4. Shablon o‘zgaruvchilari

`{name}`, `{public_code}`, `{order_id}`, `{bonus}`, `{promo_link}`

## 17.5. Cheklovlar

- Opt-out: profil sozlamasi yoki STOP kalit so‘zi (qonuniy talablar)  
- Rate limit: bir mijozga kuniga max marketing SMS  
- Tranzaksion SMS marketingdan mustaqil yuboriladi

## 17.6. Banner (Mini App)

- Admin: rasm, sarlavha, link (ichki route yoki tashqi), `active_from` / `active_to`.

**Keyingi hujjat:** [18-tashqi-integratsiyalar.md](./18-tashqi-integratsiyalar.md)
