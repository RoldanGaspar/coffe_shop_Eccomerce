# CommerceCore — Project Context

Status: Phase 0 (Discovery & Architecture) — approved baseline.
Market: Philippines · Currency: PHP (integer centavos) · Package manager: npm.

## 1. Vision

A modern, single-store ecommerce platform with two experiences:

1. **Storefront** — a clean, conversion-oriented shopping experience for customers.
2. **Admin portal** — a protected operational workspace for the store owner.

The system must be production-minded from the start: server-enforced security,
transactional order integrity, immutable historical order data, and honest
operational tooling. It is not a prototype CRUD demo.

## 2. Goals

- Sell physical products through a trustworthy storefront (browse → cart → checkout → tracking).
- Give the owner complete but safe control of catalog, inventory, and order fulfillment.
- Enforce security at the database layer (RLS + grants), never only in the UI.
- Preserve historical order data permanently, independent of catalog changes.
- Build on a stable foundation so payments (Phase 10) and post-MVP features can be added without redesigning the core order domain.

## 3. Non-Goals (MVP)

- Multi-store / marketplace support.
- Multiple staff accounts with granular roles (owner only; post-MVP).
- Real shipping-provider integration (flat-rate placeholder until post-MVP).
- Discount codes, coupons, wishlists, reviews (post-MVP).
- Live payment integration before the core order system is stable (Phase 10).
- Analytics beyond what the database can honestly compute.

## 4. Personas

### Customer
A guest or registered shopper who browses, adds to cart (as guest or logged in),
checks out (requires login), and tracks orders.

### Owner
The store operator who manages the catalog, inventory, and order fulfillment
through an admin portal. There is exactly one owner account for MVP.

## 5. Journeys

### Customer journey
```
Landing → Product Discovery (category/browse/search/filter)
→ Product Detail (images, variants, stock, price)
→ Cart (guest or account; merged on login)
→ Checkout (requires login; shipping info; payment method selection)
→ Order Confirmation (order number, summary)
→ Order Tracking (status timeline, payment status, cancellation when eligible)
```

### Owner journey
```
Admin Login (same Supabase Auth, privileged role)
→ Dashboard (today's orders, pending orders, revenue, low stock)
→ Products (list/search/filter, create, edit, archive, images, variants, SKU, price, stock)
→ Inventory (movement ledger, adjustments)
→ Orders (workstation: search, filter, detail, status transitions, payment status)
→ Fulfillment (confirm → process → ready to ship → ship → deliver)
```

## 6. Key Product Decisions (Phase 0 baseline)

| Topic | Decision |
|---|---|
| Currency | PHP; all money stored as **integer centavos**; formatting only at display layer |
| Guest cart | Supported. DB-backed, opaque high-entropy token in HttpOnly cookie; hash stored server-side; 30-day expiry; merges into account cart on login (deterministic cap-at-stock contract) |
| Checkout | Login required (guest cart can reach checkout, but account needed to place order) |
| Shipping | Single flat-rate shipping fee (configurable store setting); snapshot on the order |
| Payment | MVP: manual method (e.g., bank transfer / COD) tracked by owner. Provider integration (candidate: PayMongo) behind a `PaymentGateway` boundary in Phase 10 |
| Variants | **Every purchasable item is a product variant (SKU).** Products without visible variants get one internal default variant |
| Inventory | Committed (decremented) atomically at `place_order` success; cancellations restore stock via explicit inventory movements |
| Roles | `customer`, `owner`. Signup always creates a customer. Owner assigned only via privileged SQL |
| Orders | Server-authoritative recalculation; purchase-time snapshots; separate order status vs payment status; human-readable order number separate from PK |
| Identifiers | Order number `ORD-YYYYMMDD-NNNNNN` generated from a PostgreSQL sequence (concurrency-safe, simple). It is a lookup identifier, **not** an authorization secret |

## 7. Constraints

- Supabase (PostgreSQL + Auth + Storage) is the persistence and identity layer.
- Next.js App Router + TypeScript + Tailwind CSS + shadcn/ui + Lucide + Zod.
- Deployed on Vercel.
- No dependency added without documented justification.
- Authorization enforced server-side and in the database; the client never receives privileged secrets.

## 8. Assumptions

- Single store, single owner account for MVP.
- The Supabase project is new and dedicated to this application.
- Physical goods; no digital delivery.
- Browser compatibility: current versions of Chrome, Edge, Firefox, Safari (mobile + desktop).
- Standard Philippine address structure (line1, line2, city, province, postal code, country = PH).

## 9. Phase Plan (summary)

| Phase | Scope | Gate |
|---|---|---|
| 0 | Discovery & architecture docs | This document set reviewed and accepted |
| 1 | Project foundation (Next.js, TS, Tailwind, shadcn/ui, lint, build) | install/dev/lint/typecheck/build pass |
| 2 | Design system + storefront/admin shells (mock data) | Representative layouts verified across breakpoints |
| 3 | Database schema, auth, roles, RLS | Security verification scenarios pass |
| 4 | Admin product catalog + inventory management | Owner can manage catalog safely |
| 5 | Customer storefront (home, listing, detail, search) | Real catalog data end-to-end |
| 6 | Cart system (guest + authenticated + merge) | Stock validation, server revalidation |
| 7 | Checkout & order engine (`place_order`) | Atomic, idempotent, snapshot integrity |
| 8 | Customer account & order tracking | Timeline, cancellation eligibility |
| 9 | Owner order operations | Valid status transitions, history |
| 10 | Payment integration behind `PaymentGateway` | Idempotent webhooks, test mode first |
| 11 | Security audit, business-rule tests, E2E, performance | All critical checks pass |
| 12 | Production deployment + smoke tests | Live verification documented |
| 13 | Post-MVP (wishlist, discounts, notifications, …) | Per-feature plan required |

Each phase must complete, be validated, and be reported before the next begins. See `ROADMAP.md`.
