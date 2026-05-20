# 14. Yetkazib berish va statuslar

## 14.1. Status avtomati

| Holat | Trigger |
|-------|---------|
| accepted | Buyurtma yaratildi |
| preparing | Admin/ombor «tayyorlash» |
| on_the_way | Kuryer pickup |
| delivered | Kuryer tasdiq / vozle doma / admin |
| cancelled | Qoidalar bo‘yicha bekor |

Har o‘zgarish: `order_status_logs(old, new, actor_id, reason)`.

## 14.2. Smart delivery

- Kuryer tayinlash: manual (admin) yoki navbat (kelajak).  
- Bir kuryer — parallel faol buyurtmalar limiti (sozlama).  
- Kunlik/haftalik kuryer statistikasi admin panelda.

## 14.3. Yandex Maps (Faza 2)

| Funksiya | Tavsif |
|----------|--------|
| Geocoder | Manzil → koordinata |
| Reverse geocoder | Xarita bosish → manzil |
| Delivery zones | Polygon chizish admin panelda |
| Real-time tracking | Kuryer `courier_locations` → mijoz xaritada |
| Route monitoring | Admin barcha aktiv kuryerlar |

## 14.4. «Vozle doma» (geofence)

**Maqsad:** Kuryer uydan R metr ichida bo‘lganda mijozga xabar; mijoz «Eshikka qo‘yib keting» bosganda `delivered`.

Algoritm:

```
1. Kuryer GPS har T sekundda yangilanadi
2. Agar distance(courier, order.address) <= R va status == on_the_way:
   - bir marta mijozga Telegram push
3. Mijoz «leave_at_door» bosadi:
   - order.leave_at_door = true
4. Kuryer yana radius ichida va leave_at_door:
   - avtomatik status = delivered (yoki kuryer tasdiqlashi)
```

Parametrlar: `R` (masalan 150 m), `T` (30 s), admin sozlamasi.

## 14.5. Kuryer baholash (Faza 2)

- `delivered` dan keyin mijozga 1–5 yulduz + izoh formasi.  
- `courier_ratings` jadvali; admin reyting va shikoyatlar hisoboti.

## 14.6. Mijoz kuzatuv ekrani

- Status timeline + taxminiy vaqt (ixtiyoriy).  
- Faza 2: xarita + kuryer nuqtasi (WebSocket).

**Keyingi hujjat:** [15-tolov-integratsiyalari.md](./15-tolov-integratsiyalari.md)
