# 15. To‘lov integratsiyalari

## 15.1. Qo‘llab-quvvatlanadigan usullar

| Usul | MVP | Faza | Izoh |
|------|-----|------|------|
| Click | ✅ | — | Merchant API, callback |
| Payme | ✅ | — | Subscribe API / Checkout |
| Naqd | ✅ | — | Kuryer yig‘adi, admin tasdiq |
| Uzum | | Faza 3 | Market / Nasiya installment |
| Uzum Nasiya | | Faza 3 | Muddatli to‘lov |

## 15.2. Umumiy oqim

```mermaid
sequenceDiagram
  participant U as Mijoz
  participant API as Backend
  participant P as Provayder
  participant WH as Webhook

  U->>API: order + payment_method
  API->>P: create payment
  P-->>U: to'lov sahifasi
  U->>P: to'laydi
  P->>WH: callback
  WH->>API: verify signature
  API->>API: idempotent update paid
  API-->>U: status (WS / redirect)
```

## 15.3. Holatlar

`pending` → `paid` | `failed` | `cancelled`  
Naqd: `pending_cash` → kuryer/admin `paid`  
Refund: `refunded` (provayder qoidasi)

## 15.4. Xavfsizlik

- Imzo tekshiruvi har provayder dokumentatsiyasiga muvofiq  
- Summa va `order_id` mosligi  
- Takroriy webhook bir xil natija

## 15.5. Hisob-kitob (naqd)

- Kuryer kunlik yig‘ilgan naqd  
- Admin panel: mos kelish, farq hisoboti

## 15.6. Uzum (Faza 3)

- Webhook: success, refund  
- Nasiya: alohida statuslar va limit tekshiruvi

**Keyingi hujjat:** [16-retention-loyalty-gamification.md](./16-retention-loyalty-gamification.md)
