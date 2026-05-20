# 18. Tashqi integratsiyalar

## 18.1. Sipuni (telefoniya) — Faza 3

| Funksiya | Tavsif |
|----------|--------|
| Qo‘ng‘iroq loglari | Kim, qachon, davomiylik, operator |
| Audio yozuv | Storage + admin player |
| Real-time webhook | Kiruvchi/chiquvchi hodisalar |
| Operator KPI | Kunlik/haftalik statistika |

Texnik: alohida webhook endpoint, `call_logs` jadvali, async audio yuklash.

## 18.2. Yandex Maps

Batafsil: [14-yetkazib-berish-va-statuslar.md](./14-yetkazib-berish-va-statuslar.md).  
API kalit serverda; frontend proxy yoki cheklangan key.

## 18.3. Ritm — Faza 3

| Yo‘nalish | Maqsad |
|-----------|--------|
| Outbound | Yangi/yangilangan buyurtma Ritm ga |
| Inbound | Kuryer status tashqi tizimdan |
| Sync | Online/offline, kunlik/haftalik hisobot |

`integration_events` jadvali: payload, status, retry.

## 18.4. Uzum Market / Nasiya

Batafsil: [15-tolov-integratsiyalari.md](./15-tolov-integratsiyalari.md).

## 18.5. Telegram Bot API

- Xabarlar, inline tugmalar, Mini App `web_app` button  
- Deep link referal va aksiyalar

## 18.6. Integratsiya monitoring

- Admin: oxirgi 100 webhook, xato, qayta yuborish  
- Alert: ketma-ket muvaffaqiyatsizlik

**Keyingi hujjat:** [19-analytics-va-smart-filter.md](./19-analytics-va-smart-filter.md)
