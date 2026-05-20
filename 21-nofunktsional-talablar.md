# 21. Nofunktsional talablar

## 21.1. Performance

| Talab | Maqsad |
|-------|--------|
| Mini App birinchi yuklanish | < 2 s (manba TZ) |
| API o‘rtacha javob (P95) | < 500 ms (oddiy o‘qish) |
| Buyurtma yaratish (P95) | < 1.5 s |

Usullar: CDN, WebP, lazy load, DB indeks, Redis cache (katalog), connection pool.

## 21.2. Mavjudlik (uptime)

- Maqsad: **99.5%** oylik (MVP); **99.9%** prod keyingi bosqich  
- Health: `/health`, `/ready` (DB + Redis)  
- Reja: backup kunlik, RPO/RTO kelishuvi

## 21.3. Masshtab (scalability)

- Multi-city, filial, delivery zona — [03-rollar-va-ruxsatlar.md](./03-rollar-va-ruxsatlar.md)  
- Horizontal API scaling  
- Queue orqali og‘ir ishlar (SMS, import, webhook retry)

## 21.4. Mobile-first

- Telegram WebView — kichik ekran, touch 44px+, past tarmoq.

## 21.5. Kuzatuv

- Structured logging, request_id  
- Metrics: Prometheus / Grafana (ixtiyoriy)  
- Error tracking: Sentry

## 21.6. Maxfiylik

- Shaxsiy ma’lumot faqat zarur maqsadda; retention policy.

**Keyingi hujjat:** [22-test-va-qabul-kriteriyalari.md](./22-test-va-qabul-kriteriyalari.md)
