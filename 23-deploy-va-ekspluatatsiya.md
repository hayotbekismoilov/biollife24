# 23. Deploy va ekspluatatsiya

## 23.1. Infratuzilma (tavsiya)

| Komponent | Texnologiya |
|-----------|-------------|
| OS | Ubuntu 22.04 LTS |
| Reverse proxy | Nginx (TLS, static, WS) |
| API | Gunicorn + Uvicorn workers |
| Bot | systemd yoki Docker, webhook/polling |
| Worker | Celery worker + beat |
| DB | PostgreSQL managed yoki VM |
| Cache/queue | Redis |
| Fayllar | S3-compatible (audio, mahsulot rasmlari) |

## 23.2. Docker Compose (dev/staging)

- `api`, `worker`, `beat`, `bot`, `postgres`, `redis`, `nginx`  
- `.env.example` repoda; haqiqiy `.env` serverda

## 23.3. CI/CD

- GitHub Actions: lint, test, build image, deploy staging  
- Prod deploy: tag + manual approval  
- Migratsiya: `alembic upgrade head` deploy oldin

## 23.4. Domen va Telegram

- `api.biolife24.uz`, `app.biolife24.uz`, `admin.biolife24.uz`  
- BotFather: Mini App URL, webhook URL  
- SSL: Let’s Encrypt

## 23.5. Backup

- PostgreSQL: kunlik snapshot, 30 kun saqlash  
- Redis: RDB (queue yo‘qolmasligi uchun persistence sozlama)  
- Restore test: chorakda bir marta

## 23.6. Incident

- Runbook: API down, DB to‘lgan, webhook navbat  
- On-call (kelishuv bo‘yicha)

**Keyingi hujjat:** [24-loyiha-bosqichlari-va-muddatlar.md](./24-loyiha-bosqichlari-va-muddatlar.md)
