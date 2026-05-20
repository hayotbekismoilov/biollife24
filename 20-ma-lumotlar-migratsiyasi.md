# 20. Ma’lumotlar migratsiyasi

## 20.1. Maqsad

Mavjud mijoz bazasi, buyurtma tarixi, manzillar va bonuslarni yangi Biolife24 tizimiga ko‘chirish.

## 20.2. Ko‘chiriladigan obyektlar

| Obyekt | Maydonlar (minimal) |
|--------|---------------------|
| users | telefon, ism, eski id, bonus |
| addresses | matn, koordinata (bo‘lsa) |
| order history | sana, summa, mahsulotlar (ixtiyoriy) |
| bonuses | balans, tarix |

## 20.3. Usullar

### API import

- Eski CRM REST dan batch (`cursor`, `limit`)  
- Celery worker orqali fon rejimida  
- Xato qatorlar `import_errors` jadvaliga

### Excel / CSV

- Admin: shablon yuklab olish  
- `POST /admin/import/users` multipart  
- Validatsiya hisoboti: qator raqami, sabab

## 20.4. Duplicate cleaning

- Telefon normalizatsiya: +998XXXXXXXXX  
- Telegram `telegram_id` mavjud bo‘lsa — merge qoidasi (admin tasdiq)  
- Takroriy manzil: fuzzy match (ixtiyoriy)

## 20.5. Migratsiya bosqichlari

1. Dry-run (faqat validatsiya)  
2. Staging to‘liq import  
3. Prod: maintenance oyna, delta sync (agar mumkin)  
4. Post-migratsiya hisoboti

## 20.6. Rollback

- Import batch `batch_id` bo‘yicha soft-delete yoki alohida schema  
- Prod rollback rejasi oldindan hujjatlashtiriladi

**Keyingi hujjat:** [21-nofunktsional-talablar.md](./21-nofunktsional-talablar.md)
