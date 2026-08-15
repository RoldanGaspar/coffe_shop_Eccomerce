# CommerceCore — Security

Status: Phase 0 baseline. Single source of truth for the security model:
roles, grants, RLS, function hardening, secrets, and the threat catalog.
Phases 3 and 11 verify this design; discrepancies found there must update
this document.

## 1. Principles

1. **Deny by default.** `REVOKE ALL` on every exposed object from `anon`,
   `authenticated`, and `PUBLIC`; grant only what the matrix below lists.
2. **RLS on every table/view exposed through the Data API.** `ALTER TABLE ...
   ENABLE ROW LEVEL SECURITY` for all tables in `public`. Privileged helpers
   live in `internal` (not exposed).
3. **Server-enforced authorization.** Frontend hiding is UX, not security.
4. **The client never receives privileged secrets.** No service/secret keys
   in browser bundles.
5. **DB constraints + grants + functions are the last line of defense.**
   Even a compromised server action cannot violate invariants the DB rejects.
6. **Append-only where history matters.** Orders, order items, movements,
   status history, payment events.

## 2. Roles

| Role | Scope | Assignment |
|---|---|---|
| `anon` | Unauthenticated browser via Supabase Data API | implicit (no session) |
| `authenticated` | Any logged-in user (role `customer` by default) | JWT from Supabase Auth |
| `owner` | The store owner | `profiles.role = 'owner'`, set by privileged SQL only |
| `service_role` | Server-only privileged operations (webhooks) | `SUPABASE_SECRET_KEY`, never in browser code |

Notes:

- Public signup **always** creates a customer. `internal.create_profile_for_new_user`
  hard-codes `role = 'customer'`; there is no code path — client or server —
  that can set `role` at signup.
- Owner assignment: `UPDATE profiles SET role = 'owner' WHERE id = ...`
  executed via Supabase SQL editor / migration by the human operator. Not
  reachable through the Data API by any app role.

## 3. Database security model — exposure inventory

### 3.1 Schema-level posture

```sql
-- public: application data, exposed objects only
REVOKE ALL ON ALL TABLES IN SCHEMA public FROM anon, authenticated, PUBLIC;
REVOKE ALL ON ALL SEQUENCES IN SCHEMA public FROM anon, authenticated, PUBLIC;
REVOKE ALL ON ALL FUNCTIONS IN SCHEMA public FROM PUBLIC;
ALTER DEFAULT PRIVILEGES IN SCHEMA public REVOKE ALL ON TABLES FROM anon, authenticated, PUBLIC;
ALTER DEFAULT PRIVILEGES IN SCHEMA public REVOKE ALL ON FUNCTIONS FROM PUBLIC;
-- internal: helpers, never exposed
REVOKE ALL ON ALL TABLES IN SCHEMA internal FROM anon, authenticated, PUBLIC;
REVOKE ALL ON ALL SEQUENCES IN SCHEMA internal FROM anon, authenticated, PUBLIC;
REVOKE ALL ON ALL FUNCTIONS IN SCHEMA internal FROM PUBLIC;
```

### 3.2 Table grants + RLS matrix (single source of truth)

Legend: `R` = SELECT, `W` = INSERT/UPDATE/DELETE (as noted), `—` = nothing.

| Table | `anon` | `authenticated` (customer) | RLS policies |
|---|---|---|---|
| profiles | `—` | `R` own row; `W` UPDATE **only** `(first_name, last_name, phone)` on own row | `using (id = auth.uid() OR internal.is_owner())`; owner sees all profiles |
| addresses | `—` | `R/W` own rows | `profile_id = auth.uid()` |
| categories | `R` where `is_active` | same as anon | anon/authenticated: `is_active`; owner: SELECT/W all |
| products | `R` where `status = 'active'` | same as anon | as above |
| product_images | `R` joined to active products | same | via EXISTS on products |
| product_variants | `R` where `is_active` | same as anon | as above |
| inventory | `R` (quantity for stock display) | `R` | everyone; **no UPDATE grants to any app role** — mutations only via `internal.*` |
| inventory_movements | `—` | `—` (owner reads via owner RLS policy; no app-role writes) | owner SELECT all; append-only (no W grants) |
| carts | `—` | `—` (no direct grants) | **not exposed to Data API at all** — only via `internal.*` RPCs |
| cart_items | `—` | `—` | as above |
| orders | `—` | `R` own rows | `profile_id = auth.uid()`; owner SELECT all; **no INSERT/UPDATE/DELETE grants** — only via `internal.place_order` / status functions |
| order_items | `—` | `R` where parent order is own | via EXISTS on orders |
| order_status_history | `—` | `R` where parent order is own | via EXISTS on orders |
| payments | `—` | `R` where parent order is own (status only, no provider internals) | via EXISTS on orders; owner SELECT all |
| payment_events | `—` | `—` | owner SELECT only; append-only |
| store_settings | `—` | `—` | owner SELECT/UPDATE only (via `internal.is_owner()`) |

- **Owner checks use `internal.is_owner()` — a SECURITY DEFINER helper
  (no arguments, derives the uid from `auth.uid()`), not an inline
  `EXISTS (SELECT 1 FROM profiles …)` subquery.** Rationale: a `profiles`
  policy that subqueries `profiles` recurses infinitely under RLS. The
  helper bypasses RLS as its definer, so policies on *any* table (including
  `profiles` itself) can call it safely. It takes no uid argument, so it
  cannot be used to probe whether an arbitrary uid is the owner.
  **Placement in `internal` follows the schema boundary principle:** the
  `public` schema is deliberately the application/Data-API-facing surface;
  `internal` holds database implementation helpers, transactional
  functions, and security helpers. EXECUTE is granted to `PUBLIC` (the
  minimum that works) because RLS policies are evaluated for both
  `anon` and `authenticated` queries and the expression is invoked under
  the calling role — revoking it would break every query on policy-bearing
  tables.
- `orders`/`order_items`/`payments` writes: **impossible through the Data
  API for any app role.** Browser-crafted inserts/updates are rejected at the
  grant layer before RLS even applies.

### 3.3 Function grants

| Function | EXECUTE granted to | Internal authz |
|---|---|---|
| `internal.guest_cart_get/add_item/set_quantity/remove_item` | `anon`, `authenticated` | token hash verification against `carts.guest_token_hash` |
| `internal.merge_cart_on_login` | `authenticated` | `auth.uid()` non-null |
| `internal.place_order` | `authenticated` | `auth.uid()` non-null + customer profile |
| `internal.update_order_status` | `authenticated` | caller must be owner (`profiles.role = 'owner'`) |
| `internal.cancel_order` | `authenticated` | caller = order owner (customer, status-limited) or owner (status-limited) |
| `internal.adjust_inventory` | `authenticated` | caller must be owner |
| `internal.create_profile_for_new_user` | trigger only | runs as trigger on `auth.users` |
| `internal.is_owner()` | `PUBLIC` (policies evaluate it for `anon`/`authenticated` queries) | SECURITY DEFINER; no args; returns whether `auth.uid()` maps to `role = 'owner'` |

## 4. SECURITY DEFINER hardening checklist (applies to every `internal.*` function)

1. `SET search_path = ''` with fully-qualified relation references
   exclusively — prevents search-path hijacking.
2. All relation references fully qualified (`public.orders`, `internal.seq`).
3. `REVOKE ALL ON FUNCTION ... FROM PUBLIC` before targeted `GRANT EXECUTE`.
4. EXECUTE granted only to the roles listed in §3.3.
5. Authorization performed inside the function via `auth.uid()` and DB state
   (`profiles.role`, order ownership) — never trusting a `profile_id` argument
   from the caller.
6. Inputs validated inside the function (quantity ranges, enum-like values,
   status transitions) — Zod in the app layer is UX, the function is law.

## 5. Guest cart token design

- Token: 256 bits from a CSPRNG, base64url, generated server-side only.
- Cookie `cart_token`: `HttpOnly; Secure; SameSite=Lax; Path=/; Max-Age=30d`.
- Storage: only `SHA-256(token)` hex in `carts.guest_token_hash`.
- Access: only `internal.guest_cart_*` functions; each call re-hashes the
  presented token and matches the hash. `anon` has no table path to carts.
- Threat posture:
  - DB leak → attacker has hashes, not tokens (unusable without cookie value
    + a matching cart; tokens are 256-bit, unguessable).
  - Token stolen via XSS → mitigated by HttpOnly (token unreadable by JS);
    SameSite=Lax mitigates CSRF-driven cart writes; cart mutations are
    idempotent-ish and cart is not money, so residual risk is low.
  - CSRF: SameSite=Lax + no cross-site form posts to cart RPCs + (Phase 11
    review) origin checks on mutations.
- Logout/login: token rotates on merge; cookie cleared after merge.
- Expiry: guest carts carry `expires_at` (`created_at + 30 days`, matching
  the cookie `Max-Age`); the guest-cart RPCs reject expired carts with a
  typed error and never resurrect them. Authenticated carts never expire
  under guest rules (see `DATABASE.md` §3.9).

## 6. Secrets & keys (naming: current Supabase conventions)

```text
NEXT_PUBLIC_SUPABASE_URL                  # browser-safe
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY      # browser-safe; RLS-constrained
SUPABASE_SECRET_KEY                       # server-only; webhooks/admin-client paths
PAYMENT_PROVIDER_SECRET_KEY               # Phase 10, server-only
PAYMENT_WEBHOOK_SECRET                    # Phase 10, server-only
```

Rules:

- `NEXT_PUBLIC_*` contains only data safe for an attacker to see.
- Any file importing `SUPABASE_SECRET_KEY` must be provably server-only
  (route handler, server action with `import 'server-only'`, no client
  component import chain). Enforce with the `server-only` package.
- **Default request paths preserve user auth/RLS context** (server client
  with cookies). The secret-key client is used only for webhook/job paths.
- Vercel env: production values set in dashboard; local via `.env.local`
  (gitignored). No secrets in git.
- Logs: never log tokens, cookies, keys, or full webhook payloads.

## 7. Permissions matrix (operations × actors)

| Operation | Guest (`anon`) | Customer | Owner |
|---|---|---|---|
| Browse active products/categories/variants | ✓ | ✓ | ✓ |
| View inventory availability (stock badge) | ✓ | ✓ | ✓ |
| Read/write guest cart (via RPCs) | ✓ (own token) | ✓ (own token) | ✓ (own token) |
| Register / login | ✓ | ✓ | ✓ |
| Read/update own profile (non-role fields) | ✗ | ✓ | ✓ |
| Set `profiles.role` | ✗ | ✗ | ✗ (privileged SQL only) |
| Manage own addresses | ✗ | ✓ | ✓ |
| Merge guest cart into account cart | ✗ | ✓ | ✓ |
| Place order (own cart) | ✗ | ✓ | ✓ |
| Read own orders | ✗ | ✓ | ✓ |
| Read another customer's orders | ✗ | ✗ | ✓ |
| Cancel own order (eligible statuses) | ✗ | ✓ | ✓ |
| Cancel any order (eligible statuses) | ✗ | ✗ | ✓ |
| Transition order status (confirm/process/ship/…) | ✗ | ✗ | ✓ |
| Mark payment received / refunded | ✗ | ✗ | ✓ |
| Create/edit/archive products, variants, SKUs, prices | ✗ | ✗ | ✓ |
| Upload/manage product images | ✗ | ✗ | ✓ |
| Adjust inventory / view movements | ✗ | ✗ | ✓ |
| Read payment events | ✗ | ✗ | ✓ |

## 8. Threat catalog & mitigations

| Threat | Mitigation |
|---|---|
| **Privilege escalation (customer → owner)** | No update path on `profiles.role` for app roles (column grants); CHECK constraint; signup trigger hard-codes `customer`; owner set by human SQL only |
| **Guest-cart hijacking** | 256-bit CSPRNG token; HttpOnly/Secure/SameSite cookie; hash-only storage; no anon table access |
| **Cross-customer data access (IDOR)** | RLS `profile_id = auth.uid()` on addresses/carts/orders; no app-role writes to orders; order_number is not an authz secret (RLS still applies) |
| **Accidental secret-key exposure** | `server-only` imports; code review check in Phase 11; no `SUPABASE_SECRET_KEY` in `NEXT_PUBLIC_*` |
| **RLS/grant gaps** | §3 matrix is the audit checklist; Phase 3 + Phase 11 test each cell with adversarial SQL |
| **Duplicate checkout / duplicate orders** | `UNIQUE (profile_id, idempotency_key)` + replay returns existing order; UI disables button (UX only) |
| **Stale cart pricing** | Cart stores no price; `place_order` re-reads variant price; DB price always wins |
| **Overselling / negative inventory** | Row locks `FOR UPDATE` in variant order; CHECK `quantity >= 0`; single transaction |
| **Checkout race conditions** | Transactional `place_order`; deadlock-avoidance via ordered locking; replay-safe |
| **Cancellation double-restore** | Frozen `cancel_order` contract: row lock serializes concurrent requests; already-cancelled returns the existing result; partial unique index `(order_id, variant_id) WHERE reason='CANCELLATION'` blocks duplicate restoration rows at the schema level |
| **Mutable historical data** | Snapshots in `order_items` + shipping snapshot on `orders`; FK RESTRICT on order→items and on order_items/inventory→variants (archive-only workflows); append-only history; no delete grants |
| **Expired guest-cart token replay** | RPCs reject `expires_at`-expired carts; merge consumes carts (`merged`) so the token can never be used again after login |
| **Unsafe SECURITY DEFINER** | §4 checklist mandatory for every function |
| **Invalid order-state transitions** | Transition machine enforced in DB functions |
| **Payment/order coupling** | Payment status separate from order status; only webhooks/owner change it; duplicate webhooks blocked by unique `provider_event_id` |
| **Upload abuse** | Owner-only upload path; MIME whitelist (image/*), size cap, extension/magic-byte check; no arbitrary `storage_path` accepted from client |
| **SQL injection / input abuse** | Parameterized RPCs; typed validation in functions; Zod at app layer |
| **Cart spam by anonymous bots** | Inert data, bounded blast radius; revisit rate limiting in Phase 11 |
| **CSRF on mutations** | SameSite=Lax; server actions POST-only; origin checks revisited in Phase 11 |
| **Auth session issues** | `@supabase/ssr` cookie rotation via middleware; short-lived JWTs; callback route validated |

## 9. Webhook security (Phase 10)

- Endpoint `/api/webhooks/payments` verifies provider signature with the
  webhook secret before any processing.
- Idempotency: `payment_events.provider_event_id` partial UNIQUE; duplicate
  events are acknowledged (200) without re-processing.
- Order/payment state changes only via the documented transitions.
- A webhook can never mark an order paid that does not exist in a matching
  pending payment state.

## 10. Phase 11 verification commitments

`TEST_PLAN.md` §7 lists the adversarial checks that must pass before
production. Every cell of §3.2 and §7 matrices above must have at least one
automated verification.
