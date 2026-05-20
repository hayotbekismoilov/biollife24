# 01. Loyiha tanlovi

## 1.1. Loyiha nomi va qisqacha ta’rif

**Biolife24** — Telegram ichida ishlaydigan **Mini App** asosidagi suv va qo‘shimcha mahsulotlar (filtr, idish, cooler, aksessuar) uchun **buyurtma, to‘lov, yetkazib berish va mijozni ushlab qolish (retention)** platformasi.

Oddiy Telegram bot emas: CRM + delivery + marketing + loyalty + analytics + gamification bir ekotizimda.

## 1.2. Asosiy maqsadlar

| Maqsad | O‘lchanadigan natija |
|--------|----------------------|
| Buyurtmalarni avtomatlashtirish | Buyurtmaning 80%+ Mini App orqali, operator qo‘lda kiritmasdan |
| Mijozni platformada ushlab qolish | Retention (30 kun ichida qayta buyurtma) oshishi |
| Yetkazib berishni nazorat qilish | Status va (Faza 2+) GPS orqali kuzatuv |
| Operator va kuryerlarni monitoring | Admin panelda KPI va loglar |
| Marketing va sotuvni oshirish | Segmentli SMS, aksiya, bonus, baraban |
| Alohida mobil ilova o‘rniga Telegram | O‘rnatish friction yo‘q, Telegram auth |

## 1.3. Maqsadli auditoriya (biznes)

- Suv yetkazib berish kompaniyalari  
- Cooler / kapsulali suv bizneslari  
- Distribyutorlar  
- Filialli delivery bizneslari (multi-city, multi-branch)

## 1.4. Platforma modullari (manba TZ bo‘yicha)

1. SIP telefoniya (Sipuni) — call-center  
2. Yandex Maps — geocoder, zona, kuryer tracking  
3. SMS marketing — tranzaksion va mass  
4. 6 xonali User ID (masalan `AB4821`)  
5. Smart delivery — statuslar, marshrut  
6. Cooler suv eslatmasi — iste’mol prognozi  
7. «Vozle doma» — geofence + eshik oldiga qoldirish  
8. Kuryer baholash (1–5 yulduz)  
9. Ritm integratsiyasi — tashqi ERP/delivery sync  
10. Uzum Market / Nasiya to‘lov  
11. Baraban (wheel) — gamification  
12. Ball va referal tizimi  
13. Top-10 leaderboard  
14. Smart filter va analytics (admin)

## 1.5. Texnik stack (ushbu TZ bo‘yicha)

| Qatlam | Texnologiya |
|--------|-------------|
| Mini App + Admin + Kuryer UI | React 18+, TypeScript, Vite, Tailwind CSS |
| Backend API | Python 3.12+, FastAPI, Pydantic v2, SQLAlchemy 2.0 (async) |
| Ma’lumotlar bazasi | PostgreSQL 16+ |
| Kesh / navbat | Redis, Celery (yoki ARQ) |
| Real-time | WebSocket (FastAPI) yoki SSE; Telegram push |
| Bot | aiogram 3.x (buyruqlar, deep link, Mini App ochish) |
| Hujjatlashtirish API | OpenAPI 3.1 (`/docs`) |

> Manba `tz.txt` da Django + vanilla JS ham ko‘rsatilgan; **mijoz talabi** bo‘yicha ushbu to‘plamda **FastAPI + React + TypeScript** qabul qilingan (API-first, alohida admin va Mini App frontend).

## 1.6. Loyiha darajasi

- Startup / SaaS darajasidagi platforma  
- Kelajakda: franchayz, multi-city, white-label, subscription SaaS

## 1.7. Mijozga bir jumlada

«Telegram orqali suv buyurtma qiladi, to‘laydi, yetkazilishini kuzatadi; kompaniya esa barcha buyurtma, mijoz, kuryer va marketingni bitta paneldan boshqaradi.»

**Keyingi hujjat:** [02-biznes-maqsadlar-va-monetizatsiya.md](./02-biznes-maqsadlar-va-monetizatsiya.md)
