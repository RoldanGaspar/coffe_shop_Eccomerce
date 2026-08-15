# CommerceCore — Roadmap

Status: Phase 0 baseline. Every phase completes → is validated → is reported
→ is reviewed before the next begins. No automatic phase-to-phase rollover.

## Phase 0 — Discovery & Architecture ✅ (this document set)

- **Entry:** approved protocol + architectural amendments.
- **Deliverables:** `docs/*`, `AGENTS.md`, `CHANGELOG.md`.
- **Exit:** adversarial self-review performed; completion report accepted.

## Phase 1 — Project Foundation

- Next.js App Router (App Router, TypeScript strict, Tailwind, shadcn/ui,
  Lucide), npm, ESLint, Prettier (format on save), env handling, absolute
  imports (`@/`), route groups `(storefront)`/`(auth)`/`(account)`/`(admin)`,
  root layouts, error/loading conventions, metadata, Supabase client
  factories per `ARCHITECTURE.md` §4.
- **Exit:** `npm install` ✓, `npm run dev` ✓, `npm run lint` ✓,
  `npm run typecheck` ✓, `npm run build` ✓.

## Phase 2 — Design System & UI Foundation

- Tokens per `UI_DESIGN_SYSTEM.md`; storefront shell (header, nav, search
  entry, account entry, cart badge, footer, page container); admin shell
  (sidebar, page header, metric cards, table, filters, badges, dialogs,
  forms); representative components (ProductCard, CategoryCard,
  PriceDisplay, StockBadge, QuantitySelector, EmptyState, ErrorState,
  skeletons).
- Mock data only.
- **Exit:** layouts verified at mobile/tablet/laptop/desktop; component
  states (hover/focus/active/disabled/loading/empty/error) demonstrated.

## Phase 3 — Database, Authentication & Authorization

- Migrations for the full `DATABASE.md` schema: tables, constraints, indexes,
  grants, RLS, `internal` schema, functions (`create_profile_for_new_user`,
  guest-cart RPCs, `place_order`, `update_order_status`, `cancel_order`,
  `adjust_inventory`), sequence, trigger.
- Auth: registration, login, logout, session handling, protected customer
  pages, middleware group guards.
- **Exit:** security scenarios verified (guest isolation, cross-customer
  isolation, customer-vs-owner, owner access) per `TEST_PLAN.md` §7.

## Phase 4 — Product Catalog & Admin Product Management

- Admin: product list/search/category filter/status filter; create/edit/
  archive product; image upload/manage; category management; variant
  management (SKU, price, compare-at, attributes, default variant); stock
  management via `adjust_inventory` with movement ledger.
- **Exit:** owner can manage catalog end-to-end; no negative stock; ledger
  rows for every change.

## Phase 5 — Customer Storefront

- Home (hero, featured categories/products, merchandising sections);
  product listing (grid, category/stock/price filters, sorting, pagination);
  product detail (gallery, title, description, price, variant selection,
  stock, quantity, add-to-cart, related); search (term, no-results, loading,
  reset). URL state where useful.
- **Exit:** real catalog data end-to-end; filters/sort verified.

## Phase 6 — Cart System

- Guest cart (token cookie + `internal.guest_cart_*`), authenticated cart,
  add/remove/update, variant-specific lines, subtotal (server-derived),
  stock validation, badge, empty state, merge-on-login with conflict rules.
- **Exit:** cart survives across pages for guests and users; merge rules
  verified; stale-price and over-stock attempts rejected server-side.

## Phase 7 — Checkout & Order Engine

- Checkout UI (customer info, address select/new, summary, shipping method,
  payment method); server action pipeline calling `internal.place_order`;
  server-side recalculation; order number; confirmation page; idempotency.
- **Exit:** atomic creation verified; duplicate submission produces one
  order; inventory decremented; snapshots + history + movements present;
  totals match DB math.

## Phase 8 — Customer Account & Order Tracking

- Profile, saved addresses, order history, order detail (timeline, payment
  status, items, delivery info), eligible cancellation.
- **Exit:** timeline states verified; cancellation eligibility + stock
  restoration verified.

## Phase 9 — Owner Order Operations

- Dashboard metrics (today's orders, pending orders, revenue, low-stock
  count); orders workstation (table, search, date/status/payment filters,
  customer info, amount, detail); status transitions via
  `update_order_status`; confirmations for destructive actions; history
  views.
- **Exit:** every legal transition works; illegal transitions rejected;
  history complete.

## Phase 10 — Payment Integration

- `PaymentGateway` boundary; `ManualGateway` complete; provider gateway
  (candidate: PayMongo) in test mode; createCheckout/verify/webhook/refund;
  webhook idempotency via `payment_events.provider_event_id`; payment-event
  logging; order/payment synchronization.
- **Exit:** test-mode payment end-to-end; duplicate webhooks idempotent;
  browser-return never marks paid; no provider secrets client-side.

## Phase 11 — Security, Testing & Performance

- Full adversarial audit per `SECURITY.md` §10 and `TEST_PLAN.md` §7;
  business-rule test matrix; E2E critical journey; performance review
  (bundles, client components, images, N+1, indexes, rerenders).
- **Exit:** lint/typecheck/tests/build pass; all matrix checks documented
  PASS.

## Phase 12 — Production Deployment

- Supabase production project (migrations, auth callback URLs, storage
  policies), Vercel production env, webhook URLs, error handling, logging,
  smoke tests (store, auth, products, images, cart, checkout, orders,
  authz, admin ops, payment behavior).
- **Exit:** smoke test checklist complete; deployment + recovery procedures
  documented.

## Phase 13 — Post-MVP (each feature gets its own plan first)

Wishlist, reviews, discount codes, promotions, email/SMS notifications,
analytics/reports, abandoned carts, returns/refunds, shipping-provider
integration, invoices, inventory forecasting, multi-staff + granular
permissions, audit logs, recommendations, SEO, PWA.

## Governance rules

- Phases are sequential; do not start a phase before the previous one is
  accepted.
- Architecture/doc drift: update `docs/*` in the same change as any
  significant implementation decision.
- Significant post-MVP features require their own ADR before code
  (`docs/decisions/ADR-XXX-*.md`).
