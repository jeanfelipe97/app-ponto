# JFPonto

Time tracking web app for a small Brazilian team with session-based auth, selfie clock-in/out, automatic time bank calculations, admin panel, and CSV export.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — API server (port from `PORT` env)
- `pnpm --filter @workspace/jfponto run dev` — Frontend (port from `PORT` env)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks/Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)

**Required env vars:** `DATABASE_URL`, `SESSION_SECRET`

## Stack

- **Monorepo**: pnpm workspaces, TypeScript 5.9, Node 24
- **Frontend**: React + Vite, Wouter (routing), TanStack Query, shadcn/ui, Tailwind
- **Backend**: Express 5, express-session + connect-pg-simple (PostgreSQL sessions)
- **Database**: PostgreSQL + Drizzle ORM
- **Auth**: Email/password with bcrypt, session cookies (7-day expiry)
- **API codegen**: Orval (from OpenAPI spec in `lib/api-spec`)

## Where things live

```
artifacts/jfponto/       — React frontend (served at /)
artifacts/api-server/    — Express API (served at /api)
lib/api-spec/            — OpenAPI spec + Orval config (source of truth for API contract)
lib/api-client-react/    — Generated React Query hooks + custom-fetch
lib/api-zod/             — Generated Zod schemas
lib/db/                  — Drizzle schema + DB client
```

- DB schema: `lib/db/src/schema.ts`
- OpenAPI spec: `lib/api-spec/openapi.yaml`
- Auth context: `artifacts/jfponto/src/hooks/use-auth.tsx`

## Architecture decisions

- **Single auth context** (`useAuth`): `useGetMe` is called once in `AuthProvider` wrapping the whole app; all pages/components use `useAuth()` — eliminates duplicate polling and keeps auth state consistent.
- **Sessions in PostgreSQL**: `user_sessions` table (created manually via `connect-pg-simple` schema). Must exist before the API server starts handling logins — table was created manually since `createTableIfMissing` ran before the table existed.
- **No-selfie punches**: single-click clock-in/out sends only `{ type }` — no camera, no file I/O. `selfieFilename` column kept in DB but always null.
- **QueryClient defaults**: `retry: false, staleTime: 60000, refetchOnWindowFocus: false` — prevents infinite polling on 401 during auth check.
- **Contract-first API**: OpenAPI spec drives both server Zod validation and client React Query hooks via Orval codegen.

## Product

- Login with email/password → session cookie (7 days)
- **Employee dashboard**: one-click clock-in/out (no camera), shows today's entry/exit times, schedule, and status (on time / late / early exit)
- **Admin panel** (Jean only): see all employees' punch status for any day, presence/absence counts
- **Reports**: filter by date range and employee, export CSV, time bank balance
- **4 pre-seeded employees**: Kilyn (10–16h), Beatriz (16–22h), Tatiane (10–16h), Jean/admin (14–22h)

## User preferences

- Portuguese UI throughout
- Mobile-first design (PWA manifest included)
- Pastel/green theme with Poppins + Inter fonts

## Gotchas

- `user_sessions` table must exist in PostgreSQL before sessions work — created manually, NOT by `connect-pg-simple` auto-create (the `createTableIfMissing` option requires the DB to be ready on first store init, which may fail silently in some environments).
- Run `pnpm --filter @workspace/api-spec run codegen` after any OpenAPI spec change before modifying frontend/backend.
- Do not run `pnpm dev` at workspace root — use `restart_workflow` or per-package scripts.
- Selfie directory `data/selfies/` must be writable on the server filesystem.

## Pointers

- `.local/skills/pnpm-workspace/` — monorepo conventions, server/DB/OpenAPI references
- `.local/skills/react-vite/` — Vite + React setup guidelines
