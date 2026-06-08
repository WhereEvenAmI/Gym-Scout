# Gym-Scout
Here's a complete archive of the entire codebase:




The archive includes every custom file in the project:

Core app files:
- `src/routes/index.tsx` — Home screen with featured/nearby gyms
- `src/routes/explore.tsx` — Search, filters, list/map toggle
- `src/routes/gym.$id.tsx` — Gym profile with carousel, peak hours chart, pricing, negotiation sheet
- `src/routes/book.$id.tsx` — 4-step booking flow (plan → date → payment → confirmation)
- `src/routes/bookings.tsx` — My bookings list (localStorage persisted)
- `src/routes/profile.tsx` — User profile + Pro upsell
- `src/routes/owner.tsx` — Owner dashboard (leads, analytics, toggles)

Data & state:
- `src/lib/mockGyms.ts` — 35+ real Delhi NCR gyms (Gold's Gym, Cult.fit, Anytime Fitness, F45, etc.)
- `src/lib/bookings.ts` — Booking localStorage CRUD

Components:
- `src/components/PageShell.tsx` — Mobile layout wrapper
- `src/components/BottomNav.tsx` — Sticky tab bar
- `src/components/GymCard.tsx` — Gym list card

Config:
- `src/styles.css` — Dark charcoal + lime theme, custom chips/glass tokens
- `src/router.tsx`, `src/start.ts`, `src/server.ts`, `src/routes/__root.tsx`
- `vite.config.ts`, `tsconfig.json`, `package.json`, `wrangler.jsonc`

It also includes all `src/components/ui/*.tsx` (shadcn/ui standard components — Accordion, Dialog, Sheet, Tabs, etc.) which are used throughout.
