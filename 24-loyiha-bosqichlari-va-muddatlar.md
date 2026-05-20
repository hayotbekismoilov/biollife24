# 24. Loyiha bosqichlari va muddatlar

## 24.1. Manba TZ muddatlari (MVP)

| Bosqich | Muddat | Natija |
|---------|--------|--------|
| Dizayn | 5 ish kuni | UI kit, Mini App + admin wireframe |
| Development | 15 ish kuni | Mini App + backend + asosiy integratsiyalar |
| Test & Launch | 2–3 kun | QA, prod deploy |
| **Jami** | **22–23 ish kuni** | MVP ishga tushirish |

## 24.2. MVP tarkibi (development 15 kun — tavsiya taqsimot)

| Kun | Ish |
|-----|-----|
| 1–2 | Repo, CI, DB sxema, auth Telegram |
| 3–4 | Katalog, savatcha API + Mini App |
| 5–6 | Checkout, buyurtma, statuslar |
| 7–8 | Admin mahsulot/buyurtma |
| 9–10 | Click + Payme + naqd |
| 11–12 | Bot, bildirishnomalar, bonus asoslari |
| 13–14 | Admin dashboard, test, bugfix |
| 15 | Staging, hujjat, deploy tayyorgarlik |

## 24.3. Faza 2 (taxminiy +10–15 ish kuni)

- Yandex Maps, kuryer GPS, vozle doma  
- Cooler eslatma, SMS marketing  
- Kuryer panel va reyting  
- WebSocket status

## 24.4. Faza 3 (taxminiy +15–20 ish kuni)

- Sipuni, Ritm, Uzum  
- Baraban, referal darajalari, leaderboard  
- Multi-filial kengaytma  
- Migratsiya import vositasi

## 24.5. Mijozga timeline diagrammasi

```mermaid
gantt
  title Biolife24 yo'l xaritasi
  dateFormat  YYYY-MM-DD
  section MVP
  Dizayn           :a1, 2026-06-01, 5d
  Ishlab chiqish   :a2, after a1, 15d
  Test va launch   :a3, after a2, 3d
  section Faza 2
  Xarita va retention :b1, after a3, 12d
  section Faza 3
  Enterprise integratsiya :c1, after b1, 18d
```

(Sanalar misol — loyiha boshlanish sanasiga qarab yangilanadi.)

## 24.6. Yetkazib berish artefaktlari

- Manba kod, Docker, `.env.example`  
- OpenAPI, ushbu TZ papkasi  
- Admin qo‘llanma (qisqa)  
- Qabul protokoli [22-test-va-qabul-kriteriyalari.md](./22-test-va-qabul-kriteriyalari.md) bo‘yicha

**Keyingi hujjat:** [25-algoritmlar-va-diagrammalar.md](./25-algoritmlar-va-diagrammalar.md)
