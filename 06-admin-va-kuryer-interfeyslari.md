# 06. Admin va kuryer interfeyslari

## 6.1. Umumiy

- **Admin panel:** React + TypeScript (Mini App bilan umumiy dizayn tizimi).  
- **Kuryer:** mobil-first web (alohida `apps/courier` yoki role-based route).  
- Autentifikatsiya: JWT; admin uchun email+parol, kuryer uchun Telegram yoki login.

## 6.2. Admin modullari

| Modul | Funksiyalar |
|-------|-------------|
| Dashboard | Kunlik savdo, buyurtma soni, conversion, retention ko‘rsatkichlari |
| Buyurtmalar | Jadval, filter, status o‘zgartirish, kuryer tayinlash, eksport |
| Mahsulotlar | CRUD, kategoriya, narx, ombor, rasm yuklash |
| Mijozlar | Qidiruv (6 xonali ID, telefon), tarix, bonus, segment |
| Yetkazish | Zonalar, tariflar, kuryer ro‘yxati, (Faza 2) xarita monitoring |
| Marketing | SMS kampaniya, banner, aksiya kodlari |
| To‘lovlar | Tranzaksiya log, refund holati |
| Integratsiyalar | Sipuni, Ritm, to‘lov webhook loglari |
| Gamification | Baraban sovg‘alari, ehtimollar, referal qoidalari |
| Hisobotlar | Top mijozlar, inactive, «suvi tugayotganlar» |
| Sozlamalar | Filial, rollar, tizim parametrlari |

## 6.3. Buyurtmalar jadvali (talablar)

- Ustunlar: ID, vaqt, mijoz, summa, status, to‘lov, kuryer, manzil (qisqa).  
- Real-time: WebSocket yoki polling (30 s) — [11-api-specifikatsiya.md](./11-api-specifikatsiya.md).  
- **Manual override:** status o‘zgartirishda `reason` majburiy, audit.

## 6.4. Kuryer interfeysi

| Ekran | Vazifa |
|-------|--------|
| Shift | Online / offline |
| Navbat | Tayinlangan buyurtmalar |
| Buyurtma detali | Manzil, telefon (maskalangan qoidalar), mahsulotlar |
| Navigatsiya | Yandex deep link (Faza 2) |
| Status | «Olib ketdim», «Yetkazdim» |
| Naqd | To‘plangan summa (kunlik) |

## 6.5. Operator (Sipuni, Faza 3)

- Kiruvchi qo‘ng‘iroqda mijoz kartochkasi (telefon bo‘yicha).  
- Qo‘ng‘iroq tarixi va audio player.  
- Kunlik statistika: qo‘ng‘iroqlar soni, o‘rtacha davomiylik.

## 6.6. UI/UX tamoyillari

- 8pt grid, kontrast WCAG 2.2 AA maqsad.  
- Jadval + mobil kartochka (responsive).  
- Kritik amallar uchun tasdiq modali.

**Keyingi hujjat:** [07-texnik-arxitektura.md](./07-texnik-arxitektura.md)
