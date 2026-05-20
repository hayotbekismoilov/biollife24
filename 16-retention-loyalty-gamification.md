# 16. Retention, loyalty va gamification

## 16.1. Ball tizimi

- Har buyurtma: `points = floor(total * rate)` (admin `loyalty_rate`).  
- `loyalty_ledger`: credit/debit, `order_id`, sabab.  
- Checkout: `bonus_points` — 1 ball = N so‘m (sozlama), maksimal foiz cheklovi.

## 16.2. Referal

- Har user: `public_code` (6 xonali) va referal link.  
- Yangi user `start=ref_CODE` bilan ro‘yxatdan o‘tsa: ikkala tomonga ball (bir martalik).  
- Faza 3: referal darajalari (level 1, 2) — alohida jadval va foizlar.

## 16.3. Cooler suv eslatmasi

**Kirish:** oilada kunlik iste’mol (L/kun), hozirgi idishlar soni, idish hajmi.

**Hisob:**

```
total_liters = bottles_on_hand * bottle_volume_liters
days_left = total_liters / daily_consumption_liters
remind_at = now + (days_left - safety_days) * 1 day
```

`safety_days` (masalan 2): suv tugashidan oldin eslatma.  
Rang indikatori: yashil (>5 kun), sariq (2–5), qizil (<2).  
Celery: `remind_at` da Telegram + (ixtiyoriy) SMS; 1-click reorder tugmasi.

## 16.4. Baraban (wheel) — Faza 3

**Triggerlar:** `/start` (birinchi marta), har 5-buyurtma, admin kampaniya.

**Spin algoritmi:**

```
1. Foydalanuvchi huquqini tekshirish (trigger, kunlik limit)
2. Faol sovg'alar ro'yxati + weight (probability)
3. r = random(); kumulyativ weight bo'yicha sovg'a
4. wheel_spins jadvaliga yozish; sovg'ani ball/promo/kod sifatida qo'llash
```

Admin: sovg‘a CRUD, ehtimol, limit, muddat.

## 16.5. Top-10 leaderboard

- Metrika: davr ichida buyurtma soni yoki summa (admin tanlaydi).  
- Cache: Redis, yangilanish 1 soat.  
- Mini App: `/leaderboard` — faqat ism/anonim nickname va ball.

## 16.6. 1-click reorder

Oxirgi `delivered` buyurtma itemlarini savatchaga qo‘shish — [13-buyurtma-savatcha-checkout.md](./13-buyurtma-savatcha-checkout.md).

**Keyingi hujjat:** [17-marketing-va-sms.md](./17-marketing-va-sms.md)
