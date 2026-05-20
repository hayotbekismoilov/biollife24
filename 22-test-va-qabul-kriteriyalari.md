# 22. Test va qabul kriteriyalari

## 22.1. Test piramidasi

| Daraja | Vosita | Qamrov |
|--------|--------|--------|
| Unit | pytest, Vitest | servislar, util |
| Integration | pytest + test DB | API, to‘lov mock |
| E2E | Playwright | checkout, admin order |
| Manual QA | 2–3 kun (manba TZ) | regressiya, Telegram real qurilma |

## 22.2. MVP qabul mezonlari (checklist)

### Mini App

- [ ] Telegram orqali kirish, profil yaratiladi, 6 xonali ID  
- [ ] Katalog, savatcha, checkout, manzil  
- [ ] Buyurtma statuslari: accepted → preparing → on_the_way → delivered  
- [ ] Click yoki Payme test to‘lovi muvaffaqiyatli  
- [ ] Naqd buyurtma yaratiladi  
- [ ] Buyurtmalarim ro‘yxati va detal

### Admin

- [ ] Mahsulot CRUD, narx  
- [ ] Buyurtmalar jadvali, status o‘zgartirish  
- [ ] Asosiy dashboard ko‘rsatkichlari

### Xavfsizlik

- [ ] Noto‘g‘ri token — rad  
- [ ] Boshqa user buyurtmasi — ko‘rinmaydi

### NFR

- [ ] Asosiy sahifa yuklanish < 2 s (staging, Wi‑Fi)

## 22.3. Faza 2 qabul (qisqa)

- Yandex geocoder + zona  
- Cooler eslatma + push  
- Vozle doma  
- Kuryer reyting  
- SMS kampaniya (kamida 1 segment)

## 22.4. Faza 3 qabul (qisqa)

- Sipuni log + audio  
- Ritm sync  
- Uzum to‘lov  
- Baraban + referal level + leaderboard

## 22.5. Regressiya

Har release oldidan: smoke (login, 1 buyurtma, 1 admin status).

**Keyingi hujjat:** [23-deploy-va-ekspluatatsiya.md](./23-deploy-va-ekspluatatsiya.md)
