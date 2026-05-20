# 08. Backend (Python FastAPI)

## 8.1. Stack

- Python 3.12+  
- FastAPI, Uvicorn (Gunicorn + Uvicorn workers prod)  
- SQLAlchemy 2.0 async, Alembic migratsiyalar  
- Pydantic v2 schemas  
- Celery + Redis  
- aiogram 3.x (alohida `services/bot` jarayoni)

## 8.2. Qatlamlar (clean architecture)

| Qatlam | Mas’uliyat |
|--------|------------|
| `api/routers` | HTTP, validatsiya, status kodlar |
| `services` | Biznes mantiq |
| `repositories` | DB so‘rovlar |
| `models` | SQLAlchemy ORM |
| `schemas` | Pydantic DTO |
| `integrations` | Click, Payme, Yandex, SMS, Sipuni, Ritm |
| `tasks` | Celery background |

## 8.3. Asosiy domen modullari

1. `auth` — Telegram initData, JWT, RBAC  
2. `users` — profil, 6 xonali ID, manzillar  
3. `catalog` — mahsulot, kategoriya, narx, filial  
4. `cart` — savatcha  
5. `orders` — buyurtma, status log, tayinlash  
6. `payments` — invoice, webhook, refund holati  
7. `delivery` — zona, slot, kuryer, GPS nuqtalari  
8. `loyalty` — ball, referal, baraban  
9. `subscriptions` — haftalik/oylik cron buyurtma  
10. `notifications` — Telegram, SMS, push jadval  
11. `marketing` — segment, kampaniya  
12. `analytics` — agregatlar, eksport  
13. `integrations` — webhook qabul/chiqish  
14. `admin` — bulk amallar, migratsiya import

## 8.4. API envelope (standart javob)

```json
{
  "success": true,
  "data": { },
  "error": null,
  "meta": { "request_id": "uuid", "timestamp": "ISO8601" }
}
```

Xato:

```json
{
  "success": false,
  "data": null,
  "error": { "code": "ORDER_OUT_OF_ZONE", "message": "..." },
  "meta": { "request_id": "uuid" }
}
```

## 8.5. Idempotency

- `POST /orders`: `Idempotency-Key` header — takroriy so‘rov bir xil buyurtmani qaytarmaydi.  
- To‘lov webhook: provayder `transaction_id` unique.

## 8.6. Logging va audit

- Structured JSON log (request_id, user_id, branch_id).  
- `audit_log`: admin status override, narx o‘zgarishi, refund.

## 8.7. Konfiguratsiya

- `.env` / vault: DB URL, JWT secret, Telegram bot token, to‘lov kalitlari.  
- Hech qanday secret repoda emas.

## 8.8. Bot (aiogram)

- `/start` — salom, Mini App tugmasi, (Faza 3) baraban trigger.  
- Buyurtma status o‘zgarishi — `sendMessage` yoki WebApp event.  
- Deep link: `t.me/bot?start=ref_AB4821`.

**Keyingi hujjat:** [09-frontend-react-typescript.md](./09-frontend-react-typescript.md)
