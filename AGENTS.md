# AGENTS.md

Guidance for AI/automation agents working in this repository.

## Project

CommerceCore — single-store ecommerce platform (Philippines, PHP currency,
integer centavos). Next.js App Router + TypeScript + Tailwind + shadcn/ui +
Zod + Supabase (PostgreSQL/Auth/Storage). Deployed on Vercel. Package
manager: **npm**.

## Read these first

- `docs/PROJECT_CONTEXT.md` — product decisions and scope
- `docs/ARCHITECTURE.md` — source of truth for structure and boundaries
- `docs/DATABASE.md` — schema, constraints, functions, invariants
- `docs/SECURITY.md` — grants/RLS matrix, threat catalog, secret rules
- `docs/ROADMAP.md` — current phase and gates
- `docs/UI_DESIGN_SYSTEM.md` — tokens and component states
- `docs/TEST_PLAN.md` — what must be verified and how

## Phase protocol

Work happens in explicit phases (see `docs/ROADMAP.md`). Never jump ahead to
the next phase. Every phase: discover → plan → implement → verify → report →
**STOP** for review.

## Commands (Phase 1 onward)

```bash
npm install
npm run dev
npm run lint
npm run typecheck   # tsc --noEmit
npm run build
```

`npm run test` (Vitest) is not yet configured as of Phase 1A; it will be
added when the testing toolchain is introduced.

Before finishing any change: run lint and typecheck. Never claim a test
passed without running it.

## Hard rules

1. **Inspect before modifying.** Read the relevant docs and code first.
2. **No client-trusted prices.** Money is integer centavos; all totals are
   recomputed server-side/DB-side (`internal.place_order`).
3. **No secret keys in client code.** `SUPABASE_SECRET_KEY` and payment
   secrets are server-only; use the `server-only` package. Browser-safe keys:
   `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`.
4. **DB is the last line of defense.** New invariants → DB constraints +
   `internal.*` function guards, not just UI checks.
5. **Orders are immutable history.** Never mutate order items/totals after
   creation; transitions only via `internal.update_order_status` /
   `internal.cancel_order`.
6. **No unapproved dependencies.** Justify any new package in the PR/report.
7. **Small reviewable changes.** No uncontrolled refactors; follow existing
   patterns; update docs in the same change when architecture shifts.
8. **No comments unless they explain non-obvious intent.** No emojis.

## Conventions

- Feature code in `src/features/<domain>/`; UI in `src/components/` with
  `ui/`, `storefront/`, `admin/` subfolders.
- Server Components by default; Client Components only for interactive
  leaves; mutations via Server Actions.
- Validation: Zod schemas in `src/lib/validation/`, shared client/server.
- Typed server-action results: `{ ok: true, data } | { ok: false, code, message }`.
- Money: `*_cents` integers everywhere; format only in `PriceDisplay` /
  money helpers.
- Database changes: migrations in order, never edit applied migrations.
- Git: conventional commit messages; never commit secrets or `.env*`.

## Environment variables

```text
NEXT_PUBLIC_SUPABASE_URL
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY
SUPABASE_SECRET_KEY            # server-only
# Phase 10:
PAYMENT_PROVIDER_SECRET_KEY    # server-only
PAYMENT_WEBHOOK_SECRET         # server-only
```

<!-- BEGIN:nextjs-agent-rules -->

# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->
