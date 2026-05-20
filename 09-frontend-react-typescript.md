# 09. Frontend (React + TypeScript)

## 9.1. Ilovalar

| Ilova | Paket | Build |
|-------|-------|-------|
| Mini App | `apps/mini-app` | Vite, `base` Telegram uchun |
| Admin | `apps/admin` | Vite |
| Kuryer | `apps/courier` yoki admin route | Vite |

## 9.2. Umumiy texnologiyalar

- TypeScript `strict: true`  
- React 18  
- React Router 6  
- TanStack Query v5  
- Zustand (savatcha, auth snapshot)  
- Tailwind CSS  
- React Hook Form + Zod  
- OpenAPI → `openapi-typescript` (shared-types)

## 9.3. Mini App — papka tuzilmasi

```
src/
  app/           # providers, router
  pages/         # route komponentlar
  features/      # cart, checkout, orders, profile
  entities/      # product, user, order types
  shared/
    api/         # fetch client, interceptors
    ui/          # Button, Card, ...
    lib/         # telegram, formatPrice
```

## 9.4. API client

- Base URL: `VITE_API_URL`  
- Har so‘rov: `Authorization: Bearer <jwt>`  
- Mini App birinchi kirish: `POST /api/v1/auth/telegram` body `{ init_data }`  
- 401 → qayta auth yoki botga yo‘naltirish

## 9.5. State strategiyasi

| Ma’lumot | Vosita |
|----------|--------|
| Server (mahsulot, buyurtma) | TanStack Query |
| Savatcha (optimistic) | Zustand + server sync checkoutda |
| Form | RHF + Zod |
| Real-time buyurtma | WebSocket + query invalidate |

## 9.6. Admin — asosiy sahifalar

`Dashboard`, `Orders`, `Products`, `Customers`, `DeliveryZones`, `Marketing`, `Settings`, `Integrations`.

## 9.7. Test

- Unit: Vitest + Testing Library  
- E2E: Playwright (Mini App Telegram mock, admin login)

## 9.8. Build va deploy

- Static `dist/` → Nginx yoki S3+CDN  
- Env inject build vaqtida  
- Source map productionda cheklangan

**Keyingi hujjat:** [10-ma-lumotlar-bazasi.md](./10-ma-lumotlar-bazasi.md)
