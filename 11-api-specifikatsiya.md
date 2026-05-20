# 11. API spetsifikatsiyasi

## 11.1. Umumiy qoidalar

- Base path: `/api/v1`  
- Content-Type: `application/json`  
- Versiya: URL prefiks (v1)  
- Paginatsiya: `?page=1&page_size=20`, javobda `meta.total`  
- Filtr: query params (`status`, `from`, `to`, `branch_id`)

## 11.2. Autentifikatsiya

| Endpoint | Metod | Tavsif |
|----------|-------|--------|
| `/auth/telegram` | POST | `init_data` → JWT access + refresh |
| `/auth/refresh` | POST | Refresh token |
| `/auth/admin/login` | POST | Email/parol (admin/kuryer) |

## 11.3. Katalog va savatcha

| Endpoint | Metod | Rol |
|----------|-------|-----|
| `/products` | GET | customer+ |
| `/products/{id}` | GET | customer+ |
| `/banners` | GET | customer+ |
| `/cart` | GET | customer |
| `/cart/items` | POST | customer — `{ product_id, quantity }` |
| `/cart/items/{id}` | PATCH/DELETE | customer |

## 11.4. Buyurtma

| Endpoint | Metod | Tavsif |
|----------|-------|--------|
| `/orders` | POST | Yaratish (checkout) |
| `/orders` | GET | Mijoz: o‘z buyurtmalari |
| `/orders/{id}` | GET | Detal |
| `/orders/{id}/status` | GET | Status timeline |
| `/orders/reorder/{id}` | POST | 1-click reorder |
| `/admin/orders` | GET | Admin ro‘yxat |
| `/admin/orders/{id}/status` | PATCH | Status + reason |
| `/admin/orders/{id}/assign-courier` | POST | Kuryer tayinlash |

## 11.5. To‘lov

| Endpoint | Metod | Tavsif |
|----------|-------|--------|
| `/payments/click/create` | POST | Invoice URL |
| `/payments/payme/create` | POST | Invoice |
| `/webhooks/click` | POST | Provayder → inbound |
| `/webhooks/payme` | POST | Provayder → inbound |
| `/webhooks/uzum` | POST | Faza 3 |

## 11.6. Profil va manzil

| Endpoint | Metod |
|----------|-------|
| `/users/me` | GET/PATCH |
| `/users/me/addresses` | GET/POST |
| `/users/me/addresses/{id}` | PATCH/DELETE |
| `/users/me/water-reminder` | GET/PATCH |

## 11.7. Loyalty

| Endpoint | Metod |
|----------|-------|
| `/loyalty/balance` | GET |
| `/loyalty/apply` | POST — checkoutda ball |
| `/referrals/link` | GET |
| `/referrals/stats` | GET |
| `/wheel/spin` | POST — Faza 3 |
| `/leaderboard` | GET — top 10 |

## 11.8. Kuryer

| Endpoint | Metod |
|----------|-------|
| `/courier/shift` | POST online/offline |
| `/courier/orders` | GET |
| `/courier/orders/{id}/pickup` | POST |
| `/courier/orders/{id}/deliver` | POST |
| `/courier/location` | POST `{ lat, lng }` |

## 11.9. Real-time

- `WSS /ws/orders?token=` — buyurtma status yangilanishi (mijoz/admin).  
- `WSS /ws/courier-locations` — admin xarita (Faza 2).

## 11.10. Webhook (tashqi)

| Manba | Yo‘l |
|-------|------|
| Sipuni | `/webhooks/sipuni` |
| Ritm | `/webhooks/ritm` |

## 11.11. Eski tz.txt endpointlari bilan xarita

| Eski (Django) | Yangi (FastAPI) |
|---------------|-----------------|
| `/products/` | `GET /api/v1/products` |
| `/cart/add/` | `POST /api/v1/cart/items` |
| `/order/create/` | `POST /api/v1/orders` |
| `/order/status/<id>/` | `GET /api/v1/orders/{id}/status` |
| `/bonus/apply/` | `POST /api/v1/loyalty/apply` |
| `/subscribe/` | `POST /api/v1/subscriptions` |

OpenAPI hujjati: `https://<api>/docs` (staging/prod).

**Keyingi hujjat:** [12-autentifikatsiya-va-xavfsizlik.md](./12-autentifikatsiya-va-xavfsizlik.md)
