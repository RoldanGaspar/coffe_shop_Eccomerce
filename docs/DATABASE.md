# CommerceCore — Database Design

Status: Phase 0 baseline. Schema will be implemented as Supabase migrations in
Phase 3. This document defines the target model, constraints, indexes, and
function contracts.

## 1. Schemas

| Schema | Purpose | Exposure |
|---|---|---|
| `public` | Application tables reachable through the Supabase Data API | Explicit grants + RLS per object (see §12 and `SECURITY.md`). Deny-by-default: `REVOKE ALL` from `anon`/`authenticated`/`PUBLIC` before granting. |
| `internal` | Helper functions, order-number sequence, trigger functions | **Not exposed.** All privileges revoked from `anon`/`authenticated`. Reachable only by `EXECUTE` grants on individual SECURITY DEFINER functions, or by `postgres`/migration role. |

Extension schemas (e.g., `extensions`) are used only for `uuid` generation
(`gen_random_uuid()`).

## 2. Conventions

- Primary keys: `uuid` (`gen_random_uuid()` default) except `inventory`
  (variant PK) and `order_number_seq`.
- Money: **integer centavos** (`*_cents`), currency `PHP` fixed (column
  `currency char(3) NOT NULL DEFAULT 'PHP' CHECK (currency = 'PHP')`).
  No floats, no decimals.
- Timestamps: `timestamptz NOT NULL DEFAULT now()`; `updated_at` maintained by
  the application (MVP, no trigger).
- Every table gets RLS **enabled** and deny-by-default grants.
- Delete policy: prefer archive/deactivate (`is_active`, `status =
  'archived'`) over destructive deletion wherever the row may be referenced by
  history. Hard deletes are restricted to owner-only paths for unreferenced
  rows (e.g., images, cart cleanup).

## 3. Entities

### 3.1 `profiles`

| Column | Type | Notes |
|---|---|---|
| id | uuid PK | FK → `auth.users(id)` ON DELETE CASCADE |
| role | text NOT NULL DEFAULT 'customer' | `CHECK (role IN ('customer','owner'))` |
| first_name | text NULL | |
| last_name | text NULL | |
| phone | text NULL | |
| created_at / updated_at | timestamptz | |

- Created **only** by `internal.create_profile_for_new_user()` — a SECURITY
  DEFINER trigger on `auth.users` INSERT — always with `role = 'customer'`.
- **Role immutability for customers is enforced by column privileges, not a
  trigger:** `authenticated` receives `UPDATE` only on
  `(first_name, last_name, phone)`. The `role` column is not updatable by
  `anon`/`authenticated` at all. Owner assignment = privileged SQL only
  (direct UPDATE by migration/`postgres` role). A trigger adds no further
  protection here because the grant layer already removes the update path;
  keeping it out avoids an extra moving part. The CHECK constraint is the
  backstop against invalid values from any privileged path.
- RLS: `id = auth.uid()` for select/update (owner selects all via separate
  policy). Details in `SECURITY.md`.

### 3.2 `addresses`

| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| profile_id | uuid NOT NULL | FK → `profiles(id)` ON DELETE CASCADE |
| label | text NULL | e.g., "Home", "Office" |
| recipient_name | text NOT NULL | |
| phone | text NOT NULL | |
| line1 | text NOT NULL | |
| line2 | text NULL | |
| city | text NOT NULL | |
| province | text NOT NULL | |
| postal_code | text NOT NULL | |
| country | text NOT NULL DEFAULT 'PH' | |
| is_default | boolean NOT NULL DEFAULT false | |
| created_at / updated_at | timestamptz | |

- Partial unique index: at most one default per profile:
  `CREATE UNIQUE INDEX uq_addresses_default ON addresses(profile_id) WHERE is_default;`
- RLS: owner of the row only (authenticated, `profile_id = auth.uid()`).
- **Orders never reference `addresses` rows** — checkout copies the chosen
  address into the order's shipping snapshot (§3.11), so editing/deleting a
  saved address can never mutate historical orders.

### 3.3 `categories`

| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| name | text NOT NULL | |
| slug | text NOT NULL UNIQUE | |
| description | text NULL | |
| is_active | boolean NOT NULL DEFAULT true | |
| created_at / updated_at | timestamptz | |

- RLS: everyone reads active (`is_active`); owner reads all, owner writes.
- Deletion: owner may delete only when no products reference it
  (FK `ON DELETE SET NULL` on `products.category_id` as fallback).

### 3.4 `products`

| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| category_id | uuid NULL | FK → `categories(id)` ON DELETE SET NULL |
| name | text NOT NULL | |
| slug | text NOT NULL UNIQUE | |
| description | text NULL | |
| status | text NOT NULL DEFAULT 'draft' | `CHECK (status IN ('draft','active','archived'))` |
| created_at / updated_at | timestamptz | |

- Price does not live here. **Price lives on variants.** Storefront listing
  prices are computed as `MIN(active variant price)`.
- "Delete" = `status → 'archived'`. Archived products are invisible to
  storefront and rejected by cart/order functions.
- RLS: everyone reads `active`; owner reads/writes all.

### 3.5 `product_images`

| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| product_id | uuid NOT NULL | FK → `products(id)` ON DELETE CASCADE |
| storage_path | text NOT NULL | Supabase Storage path |
| alt_text | text NULL | |
| sort_order | int NOT NULL DEFAULT 0 | |
| is_primary | boolean NOT NULL DEFAULT false | |

- Partial unique index: one primary per product
  (`WHERE is_primary`).
- RLS: everyone reads images of active products; owner writes.

### 3.6 `product_variants` — **the purchasable unit**

Invariant: **every purchasable item is a product variant.** A product without
customer-visible variants gets exactly one internal default variant created
with it (owner can rename it later; it is never optional). Cart lines,
inventory, and order lines all reference `product_variant_id`. There is no
nullable dual ownership (`product_id OR variant_id`) anywhere.

| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| product_id | uuid NOT NULL | FK → `products(id)` ON DELETE RESTRICT (products are archived, not deleted) |
| name | text NOT NULL | e.g., "Default", "Red / Medium" |
| sku | text NOT NULL UNIQUE | |
| price_cents | integer NOT NULL | `CHECK (price_cents >= 0)` |
| compare_at_price_cents | integer NULL | `CHECK (compare_at_price_cents IS NULL OR compare_at_price_cents >= 0)` |
| is_active | boolean NOT NULL DEFAULT true | `false` = **archived**. Archive/deactivate semantics only for transactional variants — see the historical-safety note below |
| is_default | boolean NOT NULL DEFAULT false | internal default variant flag |
| attributes | jsonb NOT NULL DEFAULT '{}' | e.g., `{"color":"Red","size":"M"}` (display only) |
| created_at / updated_at | timestamptz | |

- Partial unique index: one default per product:
  `CREATE UNIQUE INDEX uq_variant_default ON product_variants(product_id) WHERE is_default;`
- Index on `(product_id)` for listing joins.
- RLS: everyone reads active (non-archived) variants of active products;
  owner reads/writes all.
- **Historical safety (frozen rule):** products and variants that
  participate in ecommerce transactions are never hard-deleted by normal
  application workflows. Products use `status = 'archived'`; variants use
  `is_active = false`. Archived rows are invisible to the storefront and
  rejected by cart/order functions. Foreign keys make unsafe deletion
  practically impossible: `inventory.variant_id` and
  `order_items.variant_id` are both `ON DELETE RESTRICT`, and
  `product_variants.product_id` is `ON DELETE RESTRICT` (products are
  archived, not deleted). Only privileged manual database destruction
  performed outside supported application workflows lies outside
  application guarantees.

### 3.7 `inventory`

| Column | Type | Notes |
|---|---|---|
| variant_id | uuid PK | FK → `product_variants(id)` ON DELETE RESTRICT |
| quantity | integer NOT NULL DEFAULT 0 | `CHECK (quantity >= 0)` — the non-negativity backstop |
| updated_at | timestamptz | |

- One row per variant (1:1), created with the variant (default 0).
- **Writes only via `internal.*` functions** (restock/adjust/place_order/
  cancel_order). `anon`/`authenticated` have SELECT only (storefront stock
  badge; owner UI). No direct UPDATE path through the Data API.
- Concurrency: mutating functions lock rows `FOR UPDATE` in deterministic
  (variant_id) order.

### 3.8 `inventory_movements` — append-only ledger

| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| variant_id | uuid NOT NULL | FK → `product_variants(id)` ON DELETE RESTRICT |
| quantity_delta | integer NOT NULL | `CHECK (quantity_delta <> 0)` — negative for ORDER |
| reason | text NOT NULL | `CHECK (reason IN ('RESTOCK','ORDER','CANCELLATION','MANUAL_ADJUSTMENT','RETURN'))` |
| order_id | uuid NULL | FK → `orders(id)` ON DELETE SET NULL (order rows are never deleted in MVP) |
| note | text NULL | |
| created_at | timestamptz | |

- Append-only: no UPDATE/DELETE grants to any app role.
- Index on `(variant_id, created_at DESC)` for ledger views.
- Defense-in-depth against duplicate cancellation restores: partial unique
  index `UNIQUE (order_id, variant_id) WHERE reason = 'CANCELLATION'` — an
  order line can receive at most one cancellation movement, even if a
  racing or buggy writer bypassed the row-lock idempotency check.
- Every quantity change to `inventory` must have a matching movement in the
  same transaction (enforced by function design, verified by tests).

### 3.9 `carts`

| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| profile_id | uuid NULL | FK → `profiles(id)` ON DELETE CASCADE. NULL for guest carts. |
| guest_token_hash | text NULL | SHA-256 hex of the guest token |
| status | text NOT NULL DEFAULT 'active' | `CHECK (status IN ('active','merged','expired','abandoned'))` |
| expires_at | timestamptz NULL | guest carts only: `created_at + 30 days`; always NULL for authenticated carts |
| created_at / updated_at | timestamptz | |

- **Exactly one owner type:** `CHECK ((profile_id IS NULL) <> (guest_token_hash IS NULL))`.
- **Expiry matches owner type:** `CHECK ((guest_token_hash IS NULL) = (expires_at IS NULL))`
  — every guest cart carries an expiry; authenticated carts never expire
  under anonymous-cart rules.
- Partial unique indexes:
  - one active user cart: `UNIQUE (profile_id) WHERE status = 'active'`
  - one active guest cart per token hash: `UNIQUE (guest_token_hash) WHERE status = 'active'`
- Guest token: 256-bit CSPRNG, delivered as HttpOnly cookie (`cart_token`);
  only the SHA-256 hash is stored. No anon table access — all guest cart
  reads/mutations go through `internal.*` functions that verify the hash.

**Guest cart lifecycle (conceptual — no cleanup infrastructure in Phase 0):**

```text
active ──(merge on login)──> merged      token rejected, lines moved to the user cart
active ──(now() > expires_at)──> expired  token rejected by every guest-cart RPC
expired ──(future cleanup sweep)──> abandoned (then purged)
```

- `merged`: consumed by `internal.merge_cart_on_login`; no longer usable and
  the guest cookie is cleared.
- `expired`: past its 30-day `expires_at`; RPCs reject the token with a
  typed error and never resurrect the cart. Expiry is enforced in the
  functions (status updated lazily where convenient).
- `abandoned`: expired guest carts that a future maintenance task may
  delete; defining `expires_at` now is what makes that cleanup possible so
  anonymous carts do not accumulate indefinitely.

### 3.10 `cart_items`

| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| cart_id | uuid NOT NULL | FK → `carts(id)` ON DELETE CASCADE |
| variant_id | uuid NOT NULL | FK → `product_variants(id)` ON DELETE RESTRICT |
| quantity | integer NOT NULL | `CHECK (quantity > 0)` |
| added_at | timestamptz | |

- **One line per cart + variant:** `UNIQUE (cart_id, variant_id)`.
  Quantity updates merge into the single line.
- No price columns: cart display prices are read live from
  `product_variants` (server-side join). **Cart prices are never trusted from
  the browser**, and the authoritative price is re-read inside `place_order`.

### 3.11 `orders`

| Column | Type | Notes |
|---|---|---|
| id | uuid PK | internal identity |
| order_number | text NOT NULL UNIQUE | display/lookup identifier `ORD-YYYYMMDD-NNNNNN` (not a secret) |
| profile_id | uuid NOT NULL | FK → `profiles(id)` ON DELETE RESTRICT |
| status | text NOT NULL DEFAULT 'pending' | `CHECK (status IN ('pending','confirmed','processing','ready_to_ship','shipped','delivered','cancelled'))` |
| payment_status | text NOT NULL DEFAULT 'unpaid' | `CHECK (payment_status IN ('unpaid','pending','paid','failed','refunded'))` |
| currency | char(3) NOT NULL DEFAULT 'PHP' | `CHECK (currency = 'PHP')` |
| subtotal_cents | integer NOT NULL | `CHECK (subtotal_cents >= 0)` |
| shipping_cents | integer NOT NULL | `CHECK (shipping_cents >= 0)` |
| discount_cents | integer NOT NULL DEFAULT 0 | `CHECK (discount_cents >= 0)` |
| total_cents | integer NOT NULL | `CHECK (total_cents >= 0 AND total_cents = subtotal_cents + shipping_cents - discount_cents)` |
| shipping_method | text NOT NULL | snapshot, e.g., `flat_rate` |
| ship_recipient_name | text NOT NULL | snapshot |
| ship_phone | text NOT NULL | snapshot |
| ship_line1 | text NOT NULL | snapshot |
| ship_line2 | text NULL | snapshot |
| ship_city | text NOT NULL | snapshot |
| ship_province | text NOT NULL | snapshot |
| ship_postal_code | text NOT NULL | snapshot |
| ship_country | text NOT NULL DEFAULT 'PH' | snapshot |
| idempotency_key | uuid NOT NULL | client-generated `crypto.randomUUID()` |
| created_at / updated_at | timestamptz | |

- `UNIQUE (profile_id, idempotency_key)` — duplicate-submit protection scoped
  per customer.
- **Shipping snapshot is self-contained.** Orders never join `addresses`.
- Indexes: `(profile_id, created_at DESC)`, `(status)`, `(payment_status)`,
  `(created_at DESC)`.
- RLS: customer reads own rows (`profile_id = auth.uid()`); owner reads all.
  **No INSERT/UPDATE/DELETE grants to app roles** — orders are created and
  transitioned exclusively through `internal.place_order` /
  `internal.update_order_status` / `internal.cancel_order`.

### 3.12 `order_items` — immutable snapshots

| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| order_id | uuid NOT NULL | FK → `orders(id)` ON DELETE RESTRICT |
| variant_id | uuid NULL | FK → `product_variants(id)` ON DELETE RESTRICT — reference link only; transactional variants are never hard-deleted by normal workflows (archive instead) |
| product_name_snapshot | text NOT NULL | at purchase time |
| variant_name_snapshot | text NOT NULL | at purchase time |
| sku_snapshot | text NOT NULL | at purchase time |
| unit_price_cents | integer NOT NULL | `CHECK (unit_price_cents > 0)` |
| quantity | integer NOT NULL | `CHECK (quantity > 0)` |
| line_total_cents | integer NOT NULL | `CHECK (line_total_cents >= 0 AND line_total_cents = unit_price_cents * quantity)` |
| created_at | timestamptz | |

- Snapshots make historical orders immune to catalog changes.
- Append-only in practice: no UPDATE/DELETE grants to app roles.

### 3.13 `order_status_history`

| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| order_id | uuid NOT NULL | FK → `orders(id)` ON DELETE CASCADE |
| from_status | text NULL | NULL for the creation event |
| to_status | text NOT NULL | |
| changed_by | uuid NULL | profile id of the actor (customer, owner); NULL = system |
| note | text NULL | |
| created_at | timestamptz | |

- Append-only; index `(order_id, created_at)`.
- Every status change (including creation → `pending`) writes a row in the
  same transaction as the change itself.

### 3.14 `payments`

| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| order_id | uuid NOT NULL | FK → `orders(id)` ON DELETE RESTRICT |
| provider | text NOT NULL DEFAULT 'manual' | `manual` for MVP; `paymongo` etc. in Phase 10 |
| provider_reference | text NULL | provider-side id; partial UNIQUE when set |
| amount_cents | integer NOT NULL | `CHECK (amount_cents >= 0)` |
| currency | char(3) NOT NULL DEFAULT 'PHP' | |
| status | text NOT NULL DEFAULT 'unpaid' | `CHECK (status IN ('unpaid','pending','paid','failed','refunded'))` |
| method | text NULL | e.g., `bank_transfer`, `cod`, `gcash` |
| created_at / updated_at | timestamptz | |

- Partial unique index on `(provider_reference) WHERE provider_reference IS NOT NULL`.
- `orders.payment_status` mirrors the latest authoritative payment row state;
  both are only changed by owner actions (MVP) or provider webhooks (Phase 10).

### 3.15 `payment_events`

| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| payment_id | uuid NOT NULL | FK → `payments(id)` ON DELETE CASCADE |
| type | text NOT NULL | `CHECK (type IN ('initiated','succeeded','failed','refunded','webhook_received'))` |
| provider_event_id | text NULL | provider idempotency key |
| payload | jsonb NULL | sanitized provider payload |
| created_at | timestamptz | |

- Partial unique index on `(provider_event_id) WHERE provider_event_id IS NOT NULL`
  → duplicate webhook protection at the DB level.
- Append-only.

### 3.16 `store_settings`

| Column | Type | Notes |
|---|---|---|
| key | text PK | e.g., `shipping_flat_rate_cents`, `store_name` |
| value | text NOT NULL | |
| description | text NULL | |
| updated_at | timestamptz | |

- Single-row-per-key config. `place_order` (SECURITY DEFINER) reads
  `shipping_flat_rate_cents` directly from here — the browser can never
  supply the shipping fee.
- RLS: owner only (via `internal.is_owner()`); not exposed to
  `anon`/customer reads or writes. Non-numeric values for numeric keys are
  rejected by the reader (function validates before use).

## 4. `internal` schema objects

All functions: `SECURITY DEFINER`, `SET search_path = ''` with **fully
qualified relation references**, default PUBLIC EXECUTE revoked, EXECUTE
granted only to the roles listed, and **authorization performed inside the
function** (identity derived from `auth.uid()`, never from caller-supplied
arguments).

`internal.is_owner()` lives here by design: the `public` schema is the
deliberately application/Data-API-facing surface; security helpers,
transactional functions, and other database implementation details belong in
`internal`. It is a no-argument SECURITY DEFINER helper used by RLS policies
(see `SECURITY.md` §3.2 for the recursion rationale and the minimum
EXECUTE-grant justification).

### 4.1 `internal.create_profile_for_new_user()` (trigger)

- Fires `AFTER INSERT ON auth.users`; inserts `public.profiles` with
  `role = 'customer'`.
- Guarantees: every auth user has a profile; signup can never create an owner.
- Justification for this trigger (only trigger in the design): profiles must
  exist atomically with the auth user so every downstream RLS policy can rely
  on `profiles`; doing this in app code would create a window where a logged-in
  user has no profile.

### 4.2 Guest cart RPCs — `EXECUTE` for `anon` (and `authenticated` for merge)

| Function | Authz | Behavior |
|---|---|---|
| `internal.guest_cart_get(p_token)` | token hash matches cart | returns cart id + lines joined with live variant/product data (active only) |
| `internal.guest_cart_add_item(p_token, p_variant_id, p_quantity)` | same | validates variant active, product active, `1 <= quantity`, quantity + existing line <= inventory; upserts line |
| `internal.guest_cart_set_quantity(p_token, p_line_id, p_quantity)` | same | same validation; quantity > 0 |
| `internal.guest_cart_remove_item(p_token, p_line_id)` | same | removes line |
| `internal.merge_cart_on_login(p_token)` | `auth.uid()` present | §5 merge rules |

- These are the **only** objects `anon` may execute, and they are the only
  guest-cart path. No table grants for `anon` on carts/cart_items.
- Expired guest carts (`now() > expires_at`) are rejected with a typed
  error; replaying an old token never resurrects an expired cart.
- Note (MVP-accepted risk): anon can spam cart lines. Bounded by cookie
  rate, 30-day expiry, and inert data; revisit rate limiting with Phase 11.

### 4.3 `internal.place_order(...)` — `EXECUTE` for `authenticated` only

**The authoritative transactional order boundary.** Signature (conceptual):

```sql
internal.place_order(
  p_idempotency_key uuid,
  p_ship_recipient_name text, p_ship_phone text,
  p_ship_line1 text, p_ship_line2 text,
  p_ship_city text, p_ship_province text,
  p_ship_postal_code text,
  p_shipping_method text,           -- 'flat_rate' for MVP
  p_payment_method text             -- 'bank_transfer' | 'cod' for MVP
) RETURNS order_number text
```

Contract — in one transaction:

1. `auth.uid()` must be non-null (rejects unauthenticated checkout), and a
   customer profile must exist.
2. Idempotency: if an order exists for `(auth.uid(), p_idempotency_key)`,
   return its `order_number` (replay-safe, no new order).
3. Lock the user's active cart lines joined to variants + inventory
   (`FOR UPDATE`, ordered by `variant_id` to prevent deadlocks).
4. Reject empty cart.
5. For every line, re-read from the DB (never client input): product
   `status = 'active'`, variant `is_active`, `price_cents` from the variant,
   `quantity > 0`, and `inventory.quantity >= line.quantity` → otherwise
   abort with a typed error identifying the offending line (stale cart prices
   are irrelevant because the DB price always wins).
6. Compute `subtotal_cents = Σ(price × qty)`, `shipping_cents` from
   `store_settings.shipping_flat_rate_cents`, `discount_cents = 0`,
   `total_cents` per the CHECK formula. Currency fixed `PHP`.
7. Insert `orders` with `order_number` from §6 and the shipping snapshot.
8. Insert `order_items` with full snapshots (name, variant name, SKU, unit
   price, quantity, line total).
9. Decrement inventory for each line
   (`quantity = quantity - qty`; CHECK backstop guarantees non-negativity).
10. Insert `inventory_movements` rows (`reason = 'ORDER'`, negative delta,
    `order_id`).
11. Insert `order_status_history` (from NULL → `pending`).
12. Insert `payments` row (`provider = 'manual'`, status `unpaid`,
    `amount_cents = total_cents`, `method = p_payment_method`).
13. Clear the user's cart lines (the cart row itself stays `active` for
    future sessions; `merged` is reserved for guest-cart lifecycle).
14. Return `order_number`. Any failure rolls back everything.

### 4.4 `internal.update_order_status(p_order_id, p_new_status, p_note)` — `EXECUTE` for `authenticated`

- Authorization inside the function: caller must be the **owner**
  (`profiles.role = 'owner'`) — customers cannot call this.
- Validates the transition against the state machine in §7; rejects illegal
  edges (`delivered → pending`, etc.) with a typed error.
- Writes `order_status_history` in the same transaction.

### 4.5 `internal.cancel_order(p_order_id, p_note)` — `EXECUTE` for `authenticated`

**Frozen transactional contract — all-or-nothing:**

1. `BEGIN` (one function call = one transaction).
2. Derive and verify the authorized actor from `auth.uid()`: the order's
   customer (eligibility: status ∈ {pending, confirmed, processing}) or the
   owner (eligibility: status ∈ {pending, confirmed, processing,
   ready_to_ship}). The `p_order_id` is never trusted as authorization.
3. Lock the target order row (`SELECT ... FOR UPDATE`) — this serializes
   concurrent cancellation requests against the same order.
4. Read the authoritative current status.
5. **If already `cancelled`: return the existing cancelled result.**
   No inventory restore, no movements, no status-history rows.
6. Otherwise transition `status = 'cancelled'` and append the
   `order_status_history` row — exactly once.
7. Restore inventory for every `order_item` line — exactly once:
   `inventory.quantity += qty` plus one `CANCELLATION` movement per line,
   locking the inventory rows `FOR UPDATE` in ascending `variant_id` order
   (the same lock ordering as `place_order`, preventing deadlocks with a
   concurrent checkout).
   (Variant identity is stable — normal workflows can never hard-delete a
   transactional variant, FK RESTRICT — so restoration is never skipped for
   a SKU deleted through application behavior. Only privileged out-of-band
   database destruction lies outside application guarantees.)
8. `COMMIT`. Any failure rolls back the entire transaction.

**Concurrency (frozen semantics):** when two cancellation requests target
the same order simultaneously, the row lock serializes them. Exactly one
performs the transition and restoration; the other observes `cancelled`
after the lock is released and returns the existing cancelled result with
zero side effects. Defense-in-depth: the partial unique index on
`inventory_movements (order_id, variant_id) WHERE reason = 'CANCELLATION'`
(§3.8) makes duplicate restoration rows impossible at the schema level even
if a writer ever bypassed the lock check.

### 4.6 `internal.adjust_inventory(p_variant_id, p_delta, p_reason, p_note)` — `EXECUTE` for `authenticated`

- Owner-only; supports `RESTOCK`, `MANUAL_ADJUSTMENT`, `RETURN`.
- Applies delta under `FOR UPDATE`, CHECK backstop prevents negative stock,
  writes movement. Positive restock and negative adjustments in one function;
  `ORDER`/`CANCELLATION` reasons are reserved for the order functions.

## 5. Cart merge contract (frozen, deterministic)

`internal.merge_cart_on_login(guest_token)`:

1. Load guest lines and the user's active cart (create if absent).
2. **Same-SKU conflict rule:** for a guest line whose
   `product_variant_id` already exists in the user's cart:
   `desired_quantity = guest_quantity + authenticated_quantity`.
3. **Revalidate from the DB before persisting:** product still `active`,
   variant still active (not archived), current inventory, and any future
   purchasing limits.
4. Persist `accepted_quantity = LEAST(desired_quantity, inventory.quantity)`;
   if `accepted_quantity = 0` the line is dropped. The system **never
   silently claims more than available stock**.
5. Lines without a conflict move over unchanged, after the same
   revalidation. One line per variant is preserved (UNIQUE backstop).
6. Guest cart marked `merged`; guest cookie cleared by the server action.
7. The merge returns **structured per-line results** the Phase 6 UI must
   display so the customer knows quantities were adjusted:

   ```text
   variant_id, product_id, guest_quantity, authenticated_quantity,
   desired_quantity, accepted_quantity, adjusted (bool),
   adjustment_reason ('insufficient_stock' | 'inactive' | ...)
   ```

   Worked example: guest 8 + authenticated 5 = desired 13; current stock
   10 → accepted 10, `adjusted = true`, `insufficient_stock`.

Shared-device semantics: the merge operates on the guest cart presented by
the current browser's cookie. If a second person logs in on the same device,
that device's guest cart merges into *their* account — an inherent and
accepted property of cookie-based guest carts; the merge summary makes the
result visible immediately after login.

## 6. Order number generation (frozen)

- Sequence: `CREATE SEQUENCE internal.order_number_seq START 1;` — global,
  monotonic, concurrency-safe (atomic `nextval`).
- Display format: `'ORD-' || to_char(now() AT TIME ZONE 'Asia/Manila', 'YYYYMMDD') || '-' || lpad(nextval('internal.order_number_seq')::text, 6, '0')`
  → e.g., `ORD-20260815-000001`.
- **Business-date source is frozen: the `YYYYMMDD` part is the store's
  configured business date in `Asia/Manila`, never the database UTC date.**
  An order placed at 23:59 UTC is dated with the Manila calendar day, which
  may already be the next day.
- Sequence semantics (frozen):
  - globally unique and independent from the database primary key;
  - not a security secret (authorization always goes through
    `id`/`profile_id` + RLS);
  - **gaps are expected and accepted** after failed/rolled-back
    transactions (`nextval` is not transactional);
  - old values are **never reused merely to remove gaps**; no gapless
    accounting-style numbering;
  - no per-day counters — a single sequence satisfies all requirements
    with the least machinery (a per-day counter would add a counter table +
    upsert locking for cosmetic resets only; revisit only on a confirmed
    business requirement).

## 7. State machines

### Order status transitions

```
pending        → confirmed | cancelled
confirmed      → processing | cancelled
processing     → ready_to_ship | cancelled
ready_to_ship  → shipped | cancelled
shipped        → delivered
delivered      → (terminal)
cancelled      → (terminal)
```

Enforced in `internal.update_order_status` / `internal.cancel_order`. No
arbitrary transitions (e.g., `delivered → pending`) exist in MVP; a recovery
workflow would be a deliberate future design, not a backdoor.

### Payment status transitions (MVP)

```
unpaid → paid        (owner marks payment received)
unpaid → failed      (manual review outcome)
paid   → refunded    (owner marks refund; Phase 10: via gateway)
```

Phase 10 adds provider-driven transitions (`unpaid → pending → paid/failed`)
via webhooks; order status is never touched by payment processing except
where a documented business rule says so (e.g., payment required before
`confirmed` — decided in Phase 10).

## 8. Inventory rules (MVP)

- Committed (decremented) atomically when `place_order` succeeds.
- Cancellation restores via explicit `CANCELLATION` movements.
- `inventory.quantity` never negative (CHECK + row locks).
- Every change has a ledger movement.
- **Future extension (documented, not built):** online payments may need
  reservation semantics (reserve at checkout, release on expiry, commit on
  payment). The design accommodates this by adding a `reserved` column and
  movement reasons without touching the order domain: `place_order` would
  switch from `quantity -= qty` to `reserved -= qty`; the `orders`/`order_items`
  schema and status machines are unaffected. This is why inventory is a
  separate 1:1 table instead of a column on variants.

## 9. Safe deletion behavior

| Table | Delete policy |
|---|---|
| categories | Owner may delete if unreferenced (products FK `SET NULL` fallback) |
| products | **Never hard-deleted by normal workflows** once it can be referenced: archive (`status = 'archived'`) instead |
| product_variants | **Never hard-deleted by normal workflows** (FK RESTRICT from `inventory` and `order_items` makes referenced deletion impossible): archive via `is_active = false` |
| product_images | Owner hard delete allowed (cascade to storage cleanup task) |
| carts / cart_items | Consumed (`status = 'merged'`), expired/abandoned-cleanup task (future), or FK CASCADE; guest carts expire after 30 days |
| orders / order_items / history / movements / payments / payment_events | **Append-only.** No delete path in MVP. Order rows are never removed. |

## 10. Integrity constraint catalog (explicit checklist)

- [x] `quantity > 0` — cart_items, order_items CHECKs; inventory quantity ≥ 0 CHECK
- [x] Monetary amounts ≥ 0 — variant prices, order totals, payments CHECKs; order totals formula CHECK
- [x] Unique SKU — `product_variants.sku UNIQUE`
- [x] Unique order number — `orders.order_number UNIQUE`
- [x] One cart line per cart + variant — `cart_items UNIQUE (cart_id, variant_id)`
- [x] Active-cart rules — partial UNIQUE on `profile_id`/`guest_token_hash` where `status='active'`; single-owner CHECK on carts
- [x] Valid order statuses / payment statuses — CHECK enums + transition functions
- [x] Ownership FKs — profile-scoped FKs on addresses, carts, orders; FK RESTRICT on order items → orders, payments → orders
- [x] Inventory non-negativity — CHECK + row-locked mutation functions
- [x] Idempotency key uniqueness/scoping — `UNIQUE (profile_id, idempotency_key)`
- [x] One default variant per product — partial unique index
- [x] One default address per profile — partial unique index
- [x] Duplicate webhook events — partial unique index on `payment_events.provider_event_id`
- [x] Cart single-ownership — CHECK `(profile_id IS NULL) <> (guest_token_hash IS NULL)`
- [x] Guest-cart expiry vs ownership — CHECK `(guest_token_hash IS NULL) = (expires_at IS NULL)`
- [x] Duplicate cancellation restores — partial unique index on `inventory_movements (order_id, variant_id) WHERE reason = 'CANCELLATION'`
- [x] Transactional entities not hard-deleted — FK RESTRICT from `inventory`/`order_items` to `product_variants`; archive semantics in workflows

## 11. Exposure inventory (Data API)

Complete table of grants + RLS policies lives in `SECURITY.md` §3 (single
source of truth). Summary: `anon` may SELECT active catalog data
(categories, products, product_images, product_variants, inventory.quantity)
and EXECUTE the four guest-cart RPCs. `authenticated` additionally sees own
profile/addresses/cart/orders and may EXECUTE the order/inventory/cart
functions. Owner capability is expressed through RLS policies calling
`internal.is_owner()` and through function-level role checks.
`store_settings` is owner-only.

## 12. Indexes summary

| Table | Index |
|---|---|
| profiles | PK; FK to auth.users implicit via PK |
| addresses | PK; FK profile_id; partial unique default |
| categories | PK; UNIQUE slug |
| products | PK; UNIQUE slug; FK category_id; status |
| product_images | PK; FK product_id; partial unique primary |
| product_variants | PK; FK product_id; UNIQUE sku; partial unique default |
| inventory | PK (variant_id) |
| inventory_movements | PK; (variant_id, created_at DESC); FK order_id; partial unique (order_id, variant_id) WHERE reason='CANCELLATION' |
| carts | PK; partial uniques (profile/guest) |
| cart_items | PK; UNIQUE (cart_id, variant_id); FK variant_id |
| orders | PK; UNIQUE order_number; UNIQUE (profile_id, idempotency_key); (profile_id, created_at DESC); (status); (payment_status); (created_at DESC) |
| order_items | PK; FK order_id; FK variant_id |
| order_status_history | PK; (order_id, created_at) |
| payments | PK; FK order_id; partial unique provider_reference |
| payment_events | PK; partial unique provider_event_id |
| store_settings | PK (key) |
