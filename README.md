# Biolife24 — Texnik topshiriq (TZ) to‘plami

**Loyiha:** Biolife24 Telegram Mini App — suv va qo‘shimcha mahsulotlar buyurtmasi, yetkazib berish, to‘lov, CRM, marketing va retention platformasi.

**Stack (qabul qilingan):** Python (FastAPI) + React + TypeScript + PostgreSQL + Redis.

**Hujjat versiyasi:** 1.0  
**Sana:** 2026-05-14  
**Manba:** `tz.txt`, `biolife24 Tz.pdf`, `Biolife24_Taklif.pptx` tahlili.

---

## Maqsad

Ushbu papkadagi hujjatlar mijozga tushuntirish, jamoa uchun ishlab chiqish va qabul (acceptance) uchun **yagona manba** sifatida ishlatiladi. Har bir bo‘lim alohida `.md` fayl; umumiy indeks shu faylda.

---

## Hujjatlar ro‘yxati

| № | Fayl | Mijozga qisqa mazmun |
|---|------|----------------------|
| 01 | [01-loyiha-tanlovi.md](./01-loyiha-tanlovi.md) | Nima qurilmoqda, qanday qiymat beradi |
| 02 | [02-biznes-maqsadlar-va-monetizatsiya.md](./02-biznes-maqsadlar-va-monetizatsiya.md) | Daromad, KPI, biznes model |
| 03 | [03-rollar-va-ruxsatlar.md](./03-rollar-va-ruxsatlar.md) | Mijoz, admin, kuryer, operator |
| 04 | [04-foydalanuvchi-flovlari.md](./04-foydalanuvchi-flovlari.md) | Telegramdan qayta buyurtmagacha |
| 05 | [05-telegram-mini-app.md](./05-telegram-mini-app.md) | Mini App ekranlari va UX |
| 06 | [06-admin-va-kuryer-interfeyslari.md](./06-admin-va-kuryer-interfeyslari.md) | CRM va kuryer kabineti |
| 07 | [07-texnik-arxitektura.md](./07-texnik-arxitektura.md) | Tizim qatlamlari, servislar |
| 08 | [08-backend-python-fastapi.md](./08-backend-python-fastapi.md) | Backend modullar va qoidalar |
| 09 | [09-frontend-react-typescript.md](./09-frontend-react-typescript.md) | React/TS ilova tuzilmasi |
| 10 | [10-ma-lumotlar-bazasi.md](./10-ma-lumotlar-bazasi.md) | ER, jadvallar, indekslar |
| 11 | [11-api-specifikatsiya.md](./11-api-specifikatsiya.md) | REST API, webhook, real-time |
| 12 | [12-autentifikatsiya-va-xavfsizlik.md](./12-autentifikatsiya-va-xavfsizlik.md) | Telegram auth, RBAC, audit |
| 13 | [13-buyurtma-savatcha-checkout.md](./13-buyurtma-savatcha-checkout.md) | E-commerce mantiq |
| 14 | [14-yetkazib-berish-va-statuslar.md](./14-yetkazib-berish-va-statuslar.md) | Delivery, xarita, geofence |
| 15 | [15-tolov-integratsiyalari.md](./15-tolov-integratsiyalari.md) | Click, Payme, Uzum, naqd |
| 16 | [16-retention-loyalty-gamification.md](./16-retention-loyalty-gamification.md) | Ball, referal, baraban, top-10 |
| 17 | [17-marketing-va-sms.md](./17-marketing-va-sms.md) | SMS segmentatsiya va kampaniyalar |
| 18 | [18-tashqi-integratsiyalar.md](./18-tashqi-integratsiyalar.md) | Sipuni, Yandex Maps, Ritm, Uzum Market |
| 19 | [19-analytics-va-smart-filter.md](./19-analytics-va-smart-filter.md) | KPI, filtrlash, hisobotlar |
| 20 | [20-ma-lumotlar-migratsiyasi.md](./20-ma-lumotlar-migratsiyasi.md) | Eski CRM/Excel import |
| 21 | [21-nofunktsional-talablar.md](./21-nofunktsional-talablar.md) | Tezlik, uptime, masshtab |
| 22 | [22-test-va-qabul-kriteriyalari.md](./22-test-va-qabul-kriteriyalari.md) | Test rejasi va qabul mezonlari |
| 23 | [23-deploy-va-ekspluatatsiya.md](./23-deploy-va-ekspluatatsiya.md) | Docker, CI/CD, monitoring |
| 24 | [24-loyiha-bosqichlari-va-muddatlar.md](./24-loyiha-bosqichlari-va-muddatlar.md) | MVP → to‘liq platforma |
| 25 | [25-algoritmlar-va-diagrammalar.md](./25-algoritmlar-va-diagrammalar.md) | Algoritmlar va Mermaid diagrammalar |

---

## MVP va to‘liq platforma chegarasi

| Bosqich | Qamrov |
|---------|--------|
| **MVP (22–23 ish kuni, manba TZ)** | Mini App (katalog, savatcha, checkout), asosiy statuslar, admin mahsulot/buyurtma, Click/Payme/naqd, Telegram auth, bonus asoslari |
| **Faza 2** | Yandex real-time tracking, SMS marketing, cooler eslatma, vozle doma, kuryer reyting |
| **Faza 3** | Sipuni, Ritm, Uzum Market/Nasiya, baraban, referal darajalari, leaderboard, multi-filial |

Batafsil modul bo‘yicha qabul mezonlari: [22-test-va-qabul-kriteriyalari.md](./22-test-va-qabul-kriteriyalari.md).

---

## O‘qish tartibi (jamoa)

1. 01 → 04 (kontekst va flow)  
2. 07 → 12 (arxitektura va API)  
3. 13 → 18 (domendagi modullar)  
4. 21 → 25 (sifat, deploy, reja, algoritmlar)

Mijoz prezentatsiyasi uchun: 01, 02, 04, 24 va [25-algoritmlar-va-diagrammalar.md](./25-algoritmlar-va-diagrammalar.md) dagi diagrammalar yetarli.
