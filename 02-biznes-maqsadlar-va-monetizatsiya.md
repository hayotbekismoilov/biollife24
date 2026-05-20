# 02. Biznes maqsadlar va monetizatsiya

## 2.1. Strategik maqsad

Platforma faqat «suv sotish» emas — **foydalanuvchini qayta-qayta buyurtmaga olib kelish** (retention) va **operatsion xarajatlarni kamaytirish** (avtomatlashtirish) uchun quriladi.

## 2.2. Asosiy KPI

| KPI | Ta’rif | Manba / hisoblash |
|-----|--------|-------------------|
| Conversion rate | Tashrif → buyurtma | Mini App sessiya / `order_created` |
| Retention rate | Muddati ichida qayta buyurtma | 7/30 kun cohort |
| Active users | Faol mijozlar | Oxirgi N kun ichida kamida 1 buyurtma yoki sessiya |
| O‘rtacha chek (AOV) | Buyurtma summasi o‘rtachasi | `sum(total)/count(orders)` |
| Delivery SLA | Vaqtida yetkazish % | Reja vaqt vs `delivered_at` |
| Kuryer reytingi | 1–5 o‘rtacha | Faza 2 moduli |
| Referal o‘sishi | Referal orqali yangi user | Referal kod / link |

## 2.3. Monetizatsiya kanallari

| Kanal | Tavsif |
|-------|--------|
| Asosiy daromad | Suv va qo‘shimcha mahsulot sotuvi |
| Yetkazish to‘lovi | Zona / masofa / minimal buyurtmadan qat’i nazar qo‘shimcha |
| Obuna (subscription) | Haftalik / oylik avtomatik buyurtma (recurring revenue) |
| Upsell | Filtr, cooler, stakan, pompa katalogda va checkoutda |
| (Kelajak) SaaS | White-label yoki filial uchun obuna |

## 2.4. Retention arxitekturasi (biznes jihatdan)

Quyidagi modullar birgalikda «ekotizim» hosil qiladi:

- Cooler eslatma — suv tugashidan oldin push/SMS  
- 1-click reorder — oxirgi buyurtmani takrorlash  
- Ball — keyingi xaridda chegirma  
- Referal — organik o‘sish  
- Baraban — har N-buyurtma yoki `/start` trigger  
- Top-10 — raqobat hissi  

Texnik batafsil: [16-retention-loyalty-gamification.md](./16-retention-loyalty-gamification.md).

## 2.5. Raqobatbardoshlik (mijozga argument)

| Jihat | Biolife24 yondashuvi |
|-------|----------------------|
| O‘rnatish | Alohida App Store ilovasi shart emas |
| Auth | Telegram — telefon tasdiqlash friction kam |
| Operatsiya | Admin + kuryer + (ixtiyoriy) call-center bir tizimda |
| Masshtab | Multi-city, filial, delivery zona |

## 2.6. Xavf va cheklovlar (biznes)

- To‘lov provayderlari (Click, Payme, Uzum) shartnoma va test muhiti talab qiladi.  
- Xarita (Yandex) va SMS — tashqi API xarajat va limitlar.  
- Sipuni va Ritm — mijoz tomonda mavjud akkaunt/API bo‘lishi kerak.

**Keyingi hujjat:** [03-rollar-va-ruxsatlar.md](./03-rollar-va-ruxsatlar.md)
