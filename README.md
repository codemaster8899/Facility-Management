# Facility Management — Selected Modules

Selected **Next.js / React** modules from a facility operations admin app: create/edit/delete facilities, working hours, data tables, and real-time WebSocket state.

> This repository highlights focused pieces of a larger TypeScript monorepo. Imports such as `@/api`, `@/app/elements`, and `@/types` refer to that full app context.

## What’s included

### Components (`components/facilities/`)

| File | Role |
|------|------|
| `table.tsx` | Facilities data table (TanStack Table) with actions and tags |
| `create.tsx` | Create/update facility form (React Hook Form + Yup) |
| `content.tsx` | General facility fields: name, logo upload, phone, address |
| `delete.tsx` | Delete facility drawer with React Query invalidation |

### Hooks (`hooks/`)

| File | Role |
|------|------|
| `useTable.ts` | Shared TanStack Table helper with column pin-on-scroll |
| `useWorkingHours.ts` | Working-hours editor state wired to React Hook Form |

### Store (`store/`)

| File | Role |
|------|------|
| `facility.ts` | Zustand store for facility lists and permission-aware actions |
| `template.ts` | Persisted template editor state (IndexedDB-backed storage) |
| `websocket.ts` | WebSocket connection store (auth login over `/ws`) |

## Tech stack (module context)

- **React** + **TypeScript** + **Next.js** (App Router client components)
- **Zustand** for client state
- **React Hook Form** + **Yup**
- **TanStack Table** + **TanStack Query**
- **WebSocket** live updates
- UI patterns: drawers, toasts, file upload, phone-by-country

## How it fits together

1. Facility list loads into the table; actions open create/edit/delete flows.
2. Create/update uses a multi-section form (general info, website, social, working hours).
3. Zustand holds facility and template context used across screens.
4. WebSocket store authenticates with a token and keeps a live channel for updates.

## Author

**codemaster8899**
