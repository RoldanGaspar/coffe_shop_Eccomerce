# CommerceCore — Test Plan

Status: Phase 0 baseline. Phases 3–11 execute this plan. Every security
matrix cell (SECURITY.md §3.2/§7) must have at least one automated
verification before production.

## 1. Strategy

| Layer | Tool | Scope |
|---|---|---|
| Unit | Vitest | Pure logic: money helpers (centavos), status-transition maps, Zod schemas, order-number formatting |
| Integration (DB) | SQL test scripts against a Supabase test project (via migrations + `psql`/SQL runner) | Constraints, grants, RLS policies, `internal.*` function contracts, race/idempotency behavior |
| E2E | Playwright | Critical customer + owner journeys against a seeded test environment |
| Accessibility | axe-core (automated) + manual keyboard pass | Key storefront/admin flows |
| Security audit | Manual adversarial + scripted checks | `SECURITY.md` threat catalog |

Tests run in CI against a dedicated Supabase test project (never the
production project). Seed data includes: catalog with variants (default +
multi-variant), stock levels, two customers, one owner.

## 2. Unit test list

- `formatPrice(cents) → "₱1,234.56"`; zero/negative-guard behavior.
- Centavo arithmetic (subtotal = Σ unit×qty) with large numbers (no float).
- Order status machine: every legal edge accepted, every illegal edge
  rejected (delivered → pending, cancelled → *, etc.).
- Cancellation eligibility mapping (customer vs owner status sets).
- Zod schemas: valid/invalid samples for address, quantity, checkout inputs.
- Order-number format `ORD-YYYYMMDD-NNNNNN` from sequence value + date.

## 3. Database integration tests (run on test project)

### 3.1 Constraints
- Negative `inventory.quantity` rejected (CHECK).
- `quantity <= 0` rejected in cart_items/order_items.
- Negative/`<0` price, totals rejected; totals-formula CHECK enforced.
- Duplicate SKU rejected; duplicate order_number rejected; duplicate
  (profile_id, idempotency_key) rejected.
- Two default variants per product rejected; two default addresses per
  profile rejected; two lines same (cart_id, variant_id) rejected.
- Invalid order/payment status strings rejected; invalid inventory movement
  reason rejected.
- Cart with both `profile_id` and `guest_token_hash` (or neither) rejected.

### 3.2 Grants & RLS
- `anon`: cannot SELECT profiles/addresses/carts/orders; cannot
  INSERT/UPDATE/DELETE on any table except permitted guest-cart RPC
  EXECUTE; sees only active catalog rows.
- `authenticated` customer A: cannot read customer B's profile/addresses/
  orders; cannot UPDATE `profiles.role` (even own row — grant-level
  rejection); cannot INSERT/UPDATE orders; cannot EXECUTE
  `update_order_status`/`adjust_inventory`; cannot read movements.
- Owner: can read all orders/products; can EXECUTE owner functions;
  can manage catalog.
- `internal` schema: anon/authenticated cannot read its tables/sequence.

### 3.3 Function contracts
- `place_order`:
  - rejects unauthenticated call;
  - rejects empty cart, inactive product, inactive variant, qty > stock;
  - recomputes prices from DB even when client sent stale values;
  - creates order + snapshots + movements + history + payment row
    atomically (assert no partial rows on induced failure);
  - decrements inventory exactly once;
  - same idempotency key twice → one order, same order_number returned;
  - concurrent checkout of the last stock unit: exactly one succeeds
    (row locks + CHECK), no negative inventory;
  - order_number date part uses the Asia/Manila business date, not the
    database UTC date (order placed near midnight UTC is dated with the
    Manila calendar day);
  - sequence gaps after a rolled-back order are acceptable (numbers never
    reused, never gapless).
- `cancel_order`:
  - customer cancels own eligible order → stock restored + CANCELLATION
    movements; history written — exactly once;
  - customer cannot cancel others' orders or ineligible statuses;
  - owner can cancel eligible orders;
  - replay after cancellation returns the existing cancelled result with
    zero side effects (no duplicate restore/movements/history);
  - two concurrent cancellation requests against the same order: exactly
    one transition + one restoration (row lock + partial unique index);
  - cancellation of a historical order whose product/variant was archived
    through normal workflows still restores stock (variant identity is
    stable — archive-only rule).
- `update_order_status`: owner-only; every illegal transition rejected.
- Guest cart RPCs: wrong token rejected; qty > stock rejected; token has no
  access to other carts; **expired cart (`now() > expires_at`) rejected and
  not resurrected by token replay**.
- `merge_cart_on_login`: frozen contract — guest 8 + authenticated 5 with
  stock 10 → accepted 10 (`adjusted`, `insufficient_stock`); structured
  per-line results returned; zero-stock lines dropped; inactive/archived
  products rejected; guest cart consumed; cookie-cleared behavior verified
  at the server-action layer.

## 4. Business-rule matrix (Phase 11 evidence)

| Rule | Verification |
|---|---|
| Customer A cannot access Customer B's order | SQL + E2E |
| Customer cannot become owner | grant-level UPDATE attempt; signup always customer |
| Customer cannot set their own price | no update path; place_order uses DB price |
| Cart cannot order unavailable quantity | guest/user RPCs + place_order reject |
| Inventory cannot become negative | CHECK + concurrency test |
| Cancelled orders restore inventory correctly | integration test |
| Historical order prices do not mutate | snapshot assertion after catalog edit/archive |
| Duplicate checkout does not duplicate order | idempotency-key test (double submit) |
| Duplicate payment webhook does not duplicate event | unique provider_event_id test |
| Invalid status transitions rejected | unit + integration |
| Order number is not an authorization secret | B's order number returns 404/empty for A |

## 5. E2E critical journey (Playwright)

```text
Register/Login → Browse catalog → Product detail (variant selection)
→ Add to cart → Checkout (address, method) → Order created (order number shown)
→ Customer views order (status pending, payment unpaid)
→ Owner login → dashboard shows order → confirm → process → ready → ship
→ Customer sees updated status timeline
```

Additional E2E: guest cart persists across pages; login merges guest cart;
stock badge/out-of-stock behavior; empty states; validation errors on
checkout form.

## 6. Security audit checks (Phase 11)

Scripted + manual pass over SECURITY.md §8 threat catalog:
- authz: every matrix cell probed with direct Data API calls (no UI);
- secret exposure: grep for `SUPABASE_SECRET_KEY`/payment keys in client
  bundles;
- upload validation: non-image, oversized, path-traversal attempts rejected;
- IDOR: order numbers of other customers probed;
- price/quantity tampering: forged Server Action payloads;
- webhook: forged signature, duplicate event, event for missing payment;
- XSS: stored fields (product name/description, addresses) rendered safely.

## 7. Performance checks (Phase 11)

- Bundle analysis: no admin-only deps in storefront; client components
  minimal.
- Catalog queries use indexes (EXPLAIN on listing/filter/search).
- No N+1 in product listing/detail/order history (query counts logged in dev).
- Image optimization (next/image) on all product imagery.
- Rerender audit on key interactive pages.

## 8. Gates

| Gate | Command/evidence |
|---|---|
| Lint | `npm run lint` → 0 errors |
| Typecheck | `npm run typecheck` → 0 errors |
| Unit tests | `npm run test` → all pass |
| Integration | SQL suite → all pass on test project |
| E2E | Playwright suite → all pass |
| Build | `npm run build` → success |

A phase is not complete until its tests exist and pass. Never claim a test
passed without running it.
