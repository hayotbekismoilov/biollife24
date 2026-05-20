# 12. Autentifikatsiya va xavfsizlik

## 12.1. Telegram Mini App auth

1. Frontend `window.Telegram.WebApp.initData` ni oladi.  
2. Backend HMAC-SHA256 (`bot_token` dan olingan secret) bilan tekshiradi.  
3. `auth_date` eskirgan (masalan > 24 soat) — rad etish.  
4. Muvaffaqiyatda JWT: `sub=user_id`, `role`, `branch_id`, `exp`.

## 12.2. JWT

- Access: 15–60 daqiqa  
- Refresh: httpOnly cookie (admin web) yoki secure storage (Mini App cheklovlari hisobga olinadi)  
- Rotation: refresh ishlatilganda yangi juftlik

## 12.3. RBAC

- FastAPI dependency: `require_role("admin")`  
- Resurs darajasi: mijoz faqat `order.user_id == current_user.id`

## 12.4. Webhook xavfsligi

- Click/Payme: imzo / IP whitelist  
- Body raw saqlash (`payments.raw_payload`) audit uchun  
- Idempotent handler

## 12.5. Ma’lumot himoyasi

- HTTPS majburiy  
- PII: telefon logda maskalanadi  
- Audio (Sipuni): shifrlangan storage, faqat admin/operator

## 12.6. OWASP bo‘yicha

- SQL injection: ORM + parametrized  
- XSS: React default escape; admin rich text cheklangan  
- CSRF: cookie auth uchun CSRF token  
- Rate limit: Redis (login, webhook, spin)

## 12.7. Xavfsizlik qabul mezonlari

- [ ] `initData` noto‘g‘ri imzo — 401  
- [ ] Admin endpoint customer token — 403  
- [ ] Boshqa foydalanuvchi buyurtmasi — 404/403  
- [ ] Secretlar faqat env  
- [ ] Dependency scan (CI)

**Keyingi hujjat:** [13-buyurtma-savatcha-checkout.md](./13-buyurtma-savatcha-checkout.md)
