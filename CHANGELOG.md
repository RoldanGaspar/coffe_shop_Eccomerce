# Changelog

All notable changes to CommerceCore are documented here.

Format based on [Keep a Changelog](https://keepachangelog.com/); versioning
follows [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Phase 1A — Repository Baseline + Next.js Project Scaffold (2026-08-16)

- Created the Phase 0 documentation baseline commit
  (`docs: freeze Phase 0 ecommerce architecture`).
- Scaffolded the Next.js App Router foundation at the repository root using
  the official create-next-app workflow: TypeScript, ESLint, Tailwind CSS v4,
  `src/` directory, `@/*` import alias, npm, Turbopack.
- Versions resolved by the scaffold: Next.js 16.3.1, React 19.2.8,
  TypeScript 5.x, Tailwind CSS 4.x, ESLint 9.x.
- Added a `typecheck` script (`tsc --noEmit`); replaced the generated demo
  homepage with a minimal foundation page; simplified root metadata.
- Documented the `next dev` regeneration of the `nextjs-agent-rules` block
  in `AGENTS.md` (framework behavior, committed to keep the tree clean).
- No Supabase, shadcn/ui, or ecommerce business features introduced.

### Phase 0F — Final Architecture Correction & Freeze (2026-08-16)

Documentation/architecture changes only — no implementation occurred.

- **Archive-only rule frozen:** transactional products/variants are never
  hard-deleted by normal workflows (products: `status = 'archived'`;
  variants: `is_active = false`); FK RESTRICT on
  `inventory.variant_id`, `order_items.variant_id`, and
  `product_variants.product_id` makes unsafe deletion impossible;
  `cancel_order` never silently skips inventory restoration.
- **`internal.is_owner()`:** owner-authorization helper moved from `public`
  to the `internal` schema (public = application surface; internal =
  implementation helpers); all references updated; hardening unchanged
  (`search_path = ''`, qualified names, minimum EXECUTE grants).
- **`cancel_order` contract frozen:** transactional, concurrency-safe
  (order-row lock), idempotent replay (already-cancelled returns the
  existing result with zero side effects), exactly-once restore; partial
  unique index `(order_id, variant_id) WHERE reason = 'CANCELLATION'` as
  schema-level defense-in-depth.
- **Guest cart lifecycle added:** `carts.expires_at` (30 days, guest carts
  only; authenticated carts never expire), statuses
  `active/merged/expired/abandoned`, expiry enforced in the guest-cart RPCs;
  no cleanup infrastructure built in Phase 0.
- **Merge contract frozen:** `desired = guest + authenticated`,
  DB revalidation, `accepted = LEAST(desired, stock)`, structured per-line
  results (`guest_quantity`, `authenticated_quantity`, `desired_quantity`,
  `accepted_quantity`, `adjusted`, `adjustment_reason`) rendered by the
  Phase 6 `CartMergeNotice` UI.
- **Order number business date frozen:** `YYYYMMDD` part derives from
  `Asia/Manila` business date (never accidental UTC date); sequence gaps
  after rollback accepted and values never reused; no per-day counters.

### Phase 0 — Discovery & Architecture (2026-08-15)

- Established project baseline: market (PHP/Philippines), stack
  (Next.js App Router + TypeScript + Tailwind + shadcn/ui + Zod + Supabase),
  package manager (npm), and phase roadmap.
- Created the architecture documentation set:
  - `docs/PROJECT_CONTEXT.md` — vision, personas, journeys, product decisions.
  - `docs/ARCHITECTURE.md` — structure, server/client boundaries, guest cart,
    checkout engine, payment boundary.
  - `docs/DATABASE.md` — full schema (16 tables + `internal` schema),
    constraints, indexes, `place_order` contract, state machines, order
    number generation.
  - `docs/SECURITY.md` — roles, grants/RLS exposure inventory, SECURITY
    DEFINER checklist, guest-cart token design, threat catalog.
  - `docs/ROADMAP.md` — phases 0–13 with gates.
  - `docs/UI_DESIGN_SYSTEM.md` — tokens, information architecture, states,
    accessibility baseline.
  - `docs/TEST_PLAN.md` — unit/integration/E2E strategy and business-rule
    matrix.
- Key security decisions: deny-by-default grants + RLS, opaque HttpOnly
  guest-cart token (hash-only storage), column-privilege role protection,
  hardened `internal.place_order`, purchase-time snapshots, sequence-based
  order numbers.
- No application code, dependencies, or migrations were created in this phase.
