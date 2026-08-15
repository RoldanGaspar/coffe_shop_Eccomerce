# CommerceCore — Architecture

Status: Phase 0 baseline. This document is the architectural source of truth.
If implementation diverges, this document must be updated in the same change.

## 1. Stack

- **Framework:** Next.js (App Router) on Vercel
- **Language:** TypeScript (strict)
- **UI:** React, Tailwind CSS, shadcn/ui, Lucide icons
- **Validation:** Zod (shared schemas: client hints + server enforcement)
- **Backend:** Supabase — PostgreSQL, Auth, Storage
- **Package manager:** npm

## 2. Repository structure

```text
src/
├── app/                        # Next.js App Router
│   ├── (storefront)/           # public storefront route group
│   ├── (auth)/                 # login / register / password flows
│   ├── (account)/              # protected customer pages
│   ├── (admin)/                # protected owner pages
│   └── api/                    # route handlers (webhooks, privileged ops)
├── components/
│   ├── ui/                     # shadcn/ui primitives (generated)
│   ├── storefront/             # storefront feature components
│   └── admin/                  # admin feature components
├── features/
│   ├── auth/                   # auth helpers, session handling
│   ├── catalog/                # product/variant/category queries + actions
│   ├── cart/                   # cart actions (guest + user)
│   ├── checkout/               # checkout actions, place_order call
│   ├── orders/                 # order queries, status machine (types)
│   ├── inventory/              # inventory actions (owner)
│   └── payments/               # PaymentGateway abstraction (Phase 10)
├── lib/
│   ├── supabase/               # client factories (browser / server / admin)
│   ├── validation/             # Zod schemas shared across boundaries
│   ├── money/                  # centavo <-> display helpers (pure)
│   └── utils/
├── types/                      # generated + hand-written DB types
└── config/                     # store settings (flat shipping fee, etc.)
```

Established at Phase 1. Do not duplicate this structure with new parallel
structures; extend it in place.

## 3. Route structure

| Route group | Path | Access |
|---|---|---|
| `(storefront)` | `/`, `/products`, `/products/[slug]`, `/categories/[slug]`, `/search`, `/cart`, `/checkout` | Public; `/checkout` redirects to login if no session |
| `(auth)` | `/login`, `/register`, `/forgot-password`, `/auth/callback` | Public |
| `(account)` | `/account`, `/account/orders`, `/account/orders/[orderNumber]`, `/account/profile`, `/account/addresses` | Authenticated customer (also fine for owner) |
| `(admin)` | `/admin`, `/admin/products`, `/admin/products/[id]`, `/admin/inventory`, `/admin/orders`, `/admin/orders/[orderNumber]`, `/admin/settings` | Owner only |
| `api` | `/api/webhooks/payments` | Provider webhook (public URL, verified by signature) |

Route groups share one root layout (header/footer for storefront; sidebar shell
for admin is provided by the admin group's own layout).

**Authorization at the page level is a UX convenience only.** Every data read
and every mutation is enforced by RLS/grants and server-side role checks.

## 4. Server / client boundaries

- **Server Components by default.** Data fetching happens in server components
  using the Supabase server client (cookie-based session, preserves user RLS context).
- **Client Components only for interactive leaves** (buttons, inputs, dialogs,
  toasts, quantity selectors, variant pickers). They receive props, not raw DB
  handles, and never contain business rules.
- **Mutations go through Server Actions or Route Handlers.**
  - Customer/owner mutations: Server Actions calling scoped DB functions
    (`internal.*` RPCs) or RLS-permitted statements.
  - Webhooks (payment provider): Route Handler using the admin client
    (`SUPABASE_SECRET_KEY`), signature-verified, idempotent.
- **No business rules in UI components.** Validation schemas live in
  `lib/validation`; domain invariants live in the database; components render
  server-returned state.

### Data access strategy

| Client | Where | Key | Purpose |
|---|---|---|---|
| Browser client | Client components (auth state, optimistic UI if ever needed) | `NEXT_PUBLIC_SUPABASE_URL` + `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | Session-aware calls as the logged-in user; constrained by RLS |
| Server client | Server components / server actions | same public keys + session cookie | Reads/writes as the user, RLS preserved |
| Admin client | Route handlers only (webhooks, jobs) | `SUPABASE_SECRET_KEY` | Privileged operations that must not carry user context; never shipped to browser |

Rule: **the normal request path always preserves the user's auth/RLS context.**
The secret-key client is used only where a specific privileged server operation
genuinely requires it (payment webhooks), and only in server code.

## 5. Authentication flow

1. Supabase Auth (email + password) via `@supabase/ssr` cookie strategy.
2. A DB trigger on `auth.users` insert creates the `profiles` row with
   `role = 'customer'` (see `DATABASE.md` §profiles). Signup can never produce
   an owner.
3. Session is verified server-side per request from cookies; middleware
   refreshes tokens and redirects group guards.
4. Owner assignment: privileged SQL only (Supabase SQL editor or admin
   migration). Not reachable from any app code path.

## 6. Guest cart design

- On first cart interaction, the server generates a **256-bit random token**
  (crypto-grade), sets it in an **HttpOnly, Secure, SameSite=Lax** cookie
  (`cart_token`, 30-day expiry), and stores only its **SHA-256 hash** in
  `carts.guest_token_hash`.
- The raw token never touches the database or client-side JS storage.
- **Guest cart reads/mutations are only possible through `internal.*` RPC
  functions** that hash the presented cookie token and compare against the
  stored verifier. There is no direct `anon` table access to carts/cart_items
  (no anon SELECT/INSERT/UPDATE/DELETE grants). A leaked hash alone is useless
  without the cookie token; a leaked token only works while the cookie matches
  the stored hash for that cart.
- Cart RPCs revalidate on every mutation: product/variant active, price read
  from DB, quantity > 0 and <= current inventory.
- **Lifecycle:** guest carts expire 30 days after creation
  (`carts.expires_at`); expired carts are rejected by every RPC and are
  never resurrected by token replay. A merged cart is consumed
  (`status = 'merged'`) and its token becomes permanently unusable.
  Authenticated carts never expire under guest-cart rules. A future cleanup
  sweep may purge expired/abandoned guest carts (not built in MVP).

### Merge on login

When a guest with a cart logs in (or registers):

1. `internal.merge_cart_on_login(guest_token)` runs as the authenticated user.
2. Frozen deterministic contract (see `DATABASE.md` §5): same-variant lines
   are merged with `desired = guest + authenticated`, revalidated against
   current DB state (product/variant active, inventory), and persisted as
   `accepted = LEAST(desired, stock)` — the system never silently exceeds
   stock. The function returns structured per-line results
   (guest/authenticated/desired/accepted quantities, `adjusted` flag,
   `adjustment_reason`) that the Phase 6 UI renders so the customer sees
   every adjustment.
3. Guest cart rows are consumed (status `merged`), the guest cookie is cleared.
4. The merge is transactional and revalidates price/stock for the merged lines.

## 7. Checkout & order engine

`internal.place_order` is **the** authoritative transactional order boundary.
The client can only ever supply: cart contents identification, shipping
snapshot inputs, payment method choice, and an idempotency key. See
`DATABASE.md` §place_order for the full contract.

Flow:

```text
Checkout page (client)
  → validates form with Zod (UX only)
  → Server Action: re-reads user's cart (server, RLS context)
  → calls internal.place_order(idempotency_key, shipping snapshot, payment method)
  → returns order_number; cart lines cleared (cart remains active)
  → redirect to /account/orders/[orderNumber]
```

- Prices/totals are recomputed inside `place_order` from DB values. Nothing
  client-supplied is trusted for money.
- Idempotency: `UNIQUE (profile_id, idempotency_key)`; replay returns the
  existing order instead of creating a duplicate. The UI disables repeated
  submission, but the DB guarantees it.
- Inventory is decremented and inventory movements + status history are
  written in the same transaction — all-or-nothing.

## 8. Order domain rules

- **Order status machine** (enforced in `internal.update_order_status`, not in the UI):
  ```
  pending → confirmed → processing → ready_to_ship → shipped → delivered
  pending/confirmed/processing/ready_to_ship → cancelled (with eligibility rules)
  cancelled, delivered: terminal
  ```
- **Customer cancellation:** allowed while status ∈ {pending, confirmed, processing};
  restores inventory via an explicit `CANCELLATION` inventory movement —
  exactly once, concurrency-safe (order-row lock + partial unique index),
  and never skipped for SKUs archived through normal application behavior
  (transactional products/variants are archive-only).
- **Owner transitions:** any legal edge; illegal edges rejected by the function.
- **Payment status is independent:** `unpaid, pending, paid, failed, refunded`.
  Only owner actions (or Phase 10 provider webhooks) change it; it never
  changes silently from order transitions.
- **Historical integrity:** `order_items` store purchase-time snapshots
  (name, variant name, SKU, unit price, quantity, line total). `orders` stores
  a shipping snapshot (recipient, phone, address lines, method, fee) and
  financial totals in centavos. Later catalog/address changes cannot mutate
  historical orders.

## 9. Payment boundary (Phase 10)

Core order logic never imports a payment provider directly. Boundary contract
(in `features/payments`):

```ts
interface PaymentGateway {
  createCheckout(order, amountCents, method): Promise<CheckoutSession>;
  verifyPayment(sessionId): Promise<PaymentVerification>;
  handleWebhook(payload, signature): Promise<void>;   // idempotent
  refundPayment(paymentId, amountCents?): Promise<void>;
}
```

- MVP: `ManualGateway` (bank transfer/COD) — creates a `payments` row with
  status `unpaid`; owner marks payment received in the admin UI (privileged
  transition).
- Phase 10 candidate provider: PayMongo (PH rails: card, GCash). Provider
  secrets live in server env only. Webhook route verifies signatures,
  deduplicates by `provider_event_id`, and logs every event in
  `payment_events`. Orders are marked paid only by webhook/owner action —
  never by a browser return to the success page.

## 10. Validation strategy

- One Zod schema per input boundary; client uses it for instant feedback;
  server re-validates the same schema in Server Actions/RPCs (client
  validation is never the security control).
- Domain invariants (statuses, quantities ≥ 0, money ≥ 0, ownership) live in
  the database as constraints + RLS + function guards — the last line of
  defense.
- Server errors are mapped to typed, user-safe results
  (`{ ok: true, data } | { ok: false, code, message }`). Raw DB errors never
  reach the UI.

## 11. Error handling

- **Route level:** `error.tsx` / `global-error.tsx` boundaries per route group;
  `not-found.tsx` for missing resources.
- **Actions:** typed result objects; toasts for recoverable failures; retry
  only for idempotent operations.
- **Webhooks:** 2xx only after successful idempotent processing; retries are
  expected and safe.
- **Logging:** structured, server-side only; no secrets or full tokens in logs.

## 12. Environment variables (greenfield naming)

```text
NEXT_PUBLIC_SUPABASE_URL
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY
SUPABASE_SECRET_KEY          # server-only; required for webhook/admin-client paths
NEXT_PUBLIC_STORE_NAME       # display (browser-safe)
# Store operating values (shipping flat rate, etc.) live in the
# store_settings DB table (owner-only), not in env vars — see DATABASE.md.
# Phase 10 (never public):
PAYMENT_PROVIDER_SECRET_KEY
PAYMENT_WEBHOOK_SECRET
```

Never reference `SUPABASE_SECRET_KEY` (or payment secrets) from a component
that can execute in the browser. See `SECURITY.md` §secrets.

## 13. Storage strategy

- Supabase Storage bucket `product-images` (public read; writes via owner-only
  server action with validated uploads — MIME whitelist, size cap, image
  re-encode optional; see `SECURITY.md` §uploads).
- `product_images.storage_path` references bucket paths; no client-side
  direct upload path for MVP.

## 14. Testing strategy

See `TEST_PLAN.md`. Summary: unit tests for pure logic (money, status machine
types), integration tests for `internal.*` functions and RLS via SQL, E2E
(Playwright) for the critical journey, and an adversarial security pass
(Phase 11).

## 15. Explicit non-goals for the architecture

- No generic repository/factory/service-wrapper layers without demonstrated
  reuse. Feature folders own their queries/actions directly.
- No client-side price math that later gets trusted.
- No realtime subscriptions for MVP (SSR + actions suffice).
- No multi-tenancy abstractions (single store).
