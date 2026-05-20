# 07. Texnik arxitektura

## 7.1. Konteyner diagramma (C4 — 1-qavat)

```mermaid
flowchart TB
  subgraph users [Foydalanuvchilar]
    C[Mijoz Telegram]
    A[Admin brauzer]
    K[Kuryer mobil]
  end

  subgraph platform [Biolife24 platforma]
    BOT[Telegram Bot aiogram]
    MA[Mini App React]
    ADM[Admin React]
    API[FastAPI Backend]
    WORK[Celery Workers]
    WS[WebSocket]
  end

  subgraph data [Ma'lumotlar]
    PG[(PostgreSQL)]
    RD[(Redis)]
    S3[Object Storage audio/rasm]
  end

  subgraph external [Tashqi servislar]
    TGAPI[Telegram API]
    CLK[Click / Payme / Uzum]
    YM[Yandex Maps]
    SMS[SMS Gateway]
    SIP[Sipuni]
    RITM[Ritm API]
  end

  C --> BOT
  C --> MA
  A --> ADM
  K --> ADM
  BOT --> API
  MA --> API
  ADM --> API
  MA --> WS
  API --> PG
  API --> RD
  WORK --> PG
  WORK --> RD
  API --> S3
  API --> TGAPI
  API --> CLK
  API --> YM
  WORK --> SMS
  API --> SIP
  WORK --> RITM
```

## 7.2. Monorepo tuzilma (tavsiya)

```
biolife24/
  apps/
    mini-app/          # React + Vite (Telegram WebApp)
    admin/             # React + Vite
    courier/           # React + Vite (yoki admin ichida)
  services/
    api/               # FastAPI
    bot/               # aiogram polling/webhook
    worker/            # Celery tasks
  packages/
    shared-types/      # TypeScript API turlari (OpenAPI generate)
  infra/
    docker/
    nginx/
```

## 7.3. Aloqa protokollari

| Kanal | Protokol | Maqsad |
|-------|----------|--------|
| Mini App ↔ API | HTTPS REST JSON `/api/v1` | CRUD, buyurtma |
| Admin ↔ API | HTTPS REST + JWT | CRM |
| Real-time status | WSS `/ws/orders` | Status yangilanish |
| To‘lov | HTTPS webhook inbound | Click/Payme/Uzum |
| Sipuni | HTTPS webhook | Qo‘ng‘iroq log |
| Ritm | HTTPS REST outbound/inbound | Sync |
| Navbat | Redis broker | SMS, eslatma, subscription |

## 7.4. Muhitlar

| Muhit | Maqsad |
|-------|--------|
| `development` | Lokal Docker Compose |
| `staging` | Integratsiya test, sandbox to‘lov |
| `production` | Haqiqiy mijozlar |

## 7.5. Masshtablash

- API: gorizontal replika (stateless), sticky session shart emas (JWT).  
- PostgreSQL: read replica (analytics), keyingi bosqich.  
- Redis: session/cache/queue.  
- Static frontend: CDN.

## 7.6. Xatolikka chidamlilik

- Webhook idempotent (`event_id` unique).  
- Celery retry exponential backoff.  
- Circuit breaker tashqi API (Ritm, SMS) uchun.

**Keyingi hujjat:** [08-backend-python-fastapi.md](./08-backend-python-fastapi.md)
