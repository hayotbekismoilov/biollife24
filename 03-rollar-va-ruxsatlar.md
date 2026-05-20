# 03. Rollar va ruxsatlar

## 3.1. Rollar ro‘yxati

| Rol | Kod | Interfeys | Asosiy vazifa |
|-----|-----|-----------|---------------|
| Mijoz (customer) | `customer` | Telegram Mini App | Mahsulot, buyurtma, to‘lov, profil |
| Administrator | `admin` | Admin web (React) | CRM, mahsulot, buyurtma, marketing, hisobot |
| Kuryer | `courier` | Kuryer web / Mini App (ixtiyoriy) | Buyurtma qabul, status, GPS |
| Operator (call-center) | `operator` | Admin (cheklangan) | Qo‘ng‘iroq log, mijoz kartochka (Faza 3 + Sipuni) |
| Super admin | `super_admin` | Admin | Filiallar, rollar, tizim sozlamalari |

Bitta Telegram foydalanuvchisi tizimda **bitta asosiy rol** bilan bog‘lanadi; `super_admin` qo‘shimcha ruxsatlar to‘plami sifatida modellashtiriladi.

## 3.2. RBAC matritsasi (qisqa)

| Resurs / amal | customer | courier | operator | admin | super_admin |
|---------------|----------|---------|----------|-------|-------------|
| Katalog ko‘rish | ✅ | ❌ | 👁 | ✅ | ✅ |
| Buyurtma yaratish | ✅ | ❌ | ❌ | ✅* | ✅ |
| O‘z buyurtmasini ko‘rish | ✅ | ❌ | 👁 | ✅ | ✅ |
| Barcha buyurtmalar | ❌ | 📦 tayinlangan | 👁 | ✅ | ✅ |
| Status yangilash (kuryer bosqichi) | ❌ | ✅ | ❌ | ✅ | ✅ |
| Mahsulot CRUD | ❌ | ❌ | ❌ | ✅ | ✅ |
| Narx / aksiya | ❌ | ❌ | ❌ | ✅ | ✅ |
| SMS kampaniya | ❌ | ❌ | ❌ | ✅ | ✅ |
| Analytics to‘liq | ❌ | ❌ | 📊 cheklangan | ✅ | ✅ |
| Filiallar / zona | ❌ | ❌ | ❌ | 🔶 | ✅ |
| Sipuni yozuvlar | ❌ | ❌ | ✅ | ✅ | ✅ |

\* Admin mijoz nomidan buyurtma (telefon buyurtmasi) — audit log bilan.

## 3.3. 6 xonali User ID

- Format: **2 harf (A–Z) + 4 raqam**, masalan `AB4821`.  
- Generatsiya: kolliziyasiz (unique indeks).  
- Qo‘llanish: referal, qidiruv, support, order tracking, analytics.

## 3.4. Autentifikatsiya manbalari

| Interfeys | Mexanizm |
|-----------|----------|
| Mini App | `Telegram.WebApp.initData` → backend HMAC tekshiruvi → JWT (qisqa muddat) |
| Admin / Kuryer web | Login (email+parol yoki Telegram) + JWT refresh; MFA ixtiyoriy Faza 2 |
| Webhook (Click, Payme, Sipuni) | Imzo / shared secret, IP allowlist |

Batafsil: [12-autentifikatsiya-va-xavfsizlik.md](./12-autentifikatsiya-va-xavfsizlik.md).

## 3.5. Multi-filial (kelajak)

Har `branch_id` uchun: mahsulot narxlari, delivery zonalar, kuryer ro‘yxati. Foydalanuvchi filial konteksti manzil yoki shahar bo‘yicha aniqlanadi.

**Keyingi hujjat:** [04-foydalanuvchi-flovlari.md](./04-foydalanuvchi-flovlari.md)
