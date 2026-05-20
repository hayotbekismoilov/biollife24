# 19. Analytics va smart filter

## 19.1. Admin KPI dashboard

| Ko‘rsatkich | Hisoblash |
|-------------|-----------|
| Kunlik savdo | `sum(total)` where `delivered` |
| Buyurtmalar soni | count |
| Conversion | sessions → orders (Mini App analytics event) |
| Retention 7/30 | cohort qayta buyurtma % |
| Active users | unique buyers per period |
| O‘rtacha chek | AOV |
| Top mijozlar | sum(total) group by user |

## 19.2. Smart filter (mijozlar ro‘yxati)

| Filter | SQL mantiq (qisqa) |
|--------|-------------------|
| Suvi tugayotganlar | `water_reminder.days_left < N` |
| Inactive | `last_order_at < now() - interval` |
| Status | role, blocked, VIP flag |
| Oxirgi buyurtma sanasi | range |
| Filial | `branch_id` |

Eksport: CSV (async job, link email/admin).

## 19.3. Mahsulot analitikasi

- «Popular products» — davr bo‘yicha `order_items` agregat  
- Kategoriya ulushi

## 19.4. Kuryer / operator

- Kuryer: yetkazish soni, o‘rtacha vaqt, reyting  
- Operator: qo‘ng‘iroqlar (Sipuni integratsiya)

## 19.5. Event yig‘ish (frontend)

- `page_view`, `add_to_cart`, `checkout_start`, `purchase`  
- Backend yoki PostHog/GA4 (ixtiyoriy) — shaxsiy ma’lumot minimallashtirish

## 19.6. Hisobotlar jadvali

- Kunlik/haftalik/oylik avtomatik email (admin sozlamasi) — Faza 2

**Keyingi hujjat:** [20-ma-lumotlar-migratsiyasi.md](./20-ma-lumotlar-migratsiyasi.md)
