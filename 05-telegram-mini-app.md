# 05. Telegram Mini App

## 5.1. Texnologiyalar

- React 18 + TypeScript + Vite  
- Tailwind CSS (mobile-first)  
- `@twa-dev/sdk` yoki rasmiy Telegram WebApp API  
- TanStack Query (server state), Zustand (savatcha / UI)  
- React Router (ichki marshrutlar)

## 5.2. Asosiy ekranlar

| Marshrut | Nomi | Mazmun |
|----------|------|--------|
| `/` | Bosh sahifa | Banner, tezkor buyurtma kartalari (19L/10L/5L), mashhur mahsulotlar |
| `/catalog` | Katalog | Kategoriya: suv, filtr, cooler, aksessuar; filter/sort |
| `/product/:id` | Mahsulot | Rasm, narx, tavsif, miqdor |
| `/cart` | Savatcha | Ro‘yxat, +/-, subtotal, bonus ishlatish |
| `/checkout` | Checkout | Manzil, telefon, vaqt, izoh, to‘lov usuli |
| `/orders` | Buyurtmalarim | Aktiv + tarix |
| `/orders/:id` | Kuzatuv | Status timeline, (Faza 2) xarita |
| `/profile` | Profil | Ma’lumotlar, manzillar, 6 xonali ID |
| `/profile/water` | Suv qoldig‘i | Cooler eslatma sozlamalari |
| `/loyalty` | Ball / referal | Balans, referal link, (Faza 3) baraban |
| `/leaderboard` | Top-10 | (Faza 3) |

## 5.3. Bosh sahifa UX

- **Banner:** admin paneldan boshqariladi (rasm, link, muddat).  
- **Quick order:** 1 bosishda standart miqdor (masalan 1×19L) savatchaga.  
- **Popular products:** analytics bo‘yicha `order_count` yoki admin pin.

## 5.4. Mahsulot kartochkasi

Majburiy maydonlar: `title`, `price`, `image`, `unit` (dona/L), `in_stock`.  
Ixtiyoriy: `old_price`, `badge` (yangi, aksiya).

## 5.5. Savatcha qoidalari

- Miqdor ≥ 1, max limit (admin sozlamasi).  
- Narx: server tomonidan qayta hisoblanadi (client faqat ko‘rsatish).  
- Bonus: [16-retention-loyalty-gamification.md](./16-retention-loyalty-gamification.md).

## 5.6. Checkout

- Manzil: ro‘yxatdan tanlash yoki xaritadan (Yandex) yangi.  
- Yetkazish vaqti: slotlar (masalan 9–12, 12–15) yoki «eng tez».  
- To‘lov: Click, Payme, Uzum (Faza 2/3), naqd.  
- Delivery fee: zona qoidalariga qarab API javobida.

## 5.7. Telegram SDK integratsiya

- `Telegram.WebApp.ready()`, `expand()`, theme params.  
- `MainButton` / `BackButton` checkout va tasdiq bosqichlarida.  
- `initData` har API so‘rovida `Authorization` yoki alohida header.

## 5.8. Performance (NFR)

- First contentful load **< 2 s** (3G yaxshilangan sharoitda maqsad).  
- Kod bo‘lishish (lazy routes), rasmlar WebP + CDN.  
- Batafsil: [21-nofunktsional-talablar.md](./21-nofunktsional-talablar.md).

## 5.9. Lokalizatsiya

- Asosiy til: **o‘zbek** (lotin).  
- Kelajak: `ru` i18n struktura (JSON locale fayllar).

**Keyingi hujjat:** [06-admin-va-kuryer-interfeyslari.md](./06-admin-va-kuryer-interfeyslari.md)
