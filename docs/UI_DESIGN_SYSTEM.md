# CommerceCore — UI Design System

Status: Phase 0 baseline. Phase 2 implements this direction. Tokens come from
shadcn/ui's Tailwind variables; do not invent random values when a token
exists.

## 1. Visual direction

Modern, premium, clean, product-focused, mobile-first, conversion-oriented.

Avoid: excessive gradients, random shadows, glassmorphism everywhere,
unnecessary animation, excessive rounded containers, overcrowded dashboards,
giant typography without purpose.

## 2. Design tokens

Implemented as Tailwind config + CSS variables (shadcn/ui convention:
`--background`, `--foreground`, `--primary`, …).

### Color

- Base: neutral (zinc) scale for surfaces and text.
- Primary: one brand accent (chosen in Phase 2, e.g., deep green or slate
  blue) for CTAs and active states.
- Semantic: success (green), warning (amber), destructive (red), info (blue)
  — used for badges, validation, toasts only.
- All text/surface pairs must meet WCAG 2.1 AA contrast (≥ 4.5:1 normal,
  ≥ 3:1 large).

### Typography

- Font: system UI stack or one hosted font (Inter) — decided Phase 2.
- Scale (Tailwind defaults as tokens): text-xs (labels/badges), text-sm
  (body/table), text-base (body/forms), text-lg/xl (section headings),
  text-2xl/3xl (page titles), text-4xl max for hero. No bigger-than-purpose
  sizes.
- Weights: regular 400, medium 500, semibold 600, bold 700 only.

### Spacing

Tailwind 4px scale tokens (space-1 … space-12). Page section rhythm:
py-8 on mobile, py-12/16 on desktop. Grid gutters: gap-4 mobile, gap-6+
desktop.

### Radii

rounded-sm (inputs/badges), rounded-md (buttons/cards default),
rounded-lg (modals/large cards), rounded-full (pills/avatars only).
Do not mix radii arbitrarily on the same surface family.

### Borders

border (default 1px neutral), border-input for form controls, dividers
border-t. No decorative 2px+ borders except focus rings (ring-2).

### Shadows

shadow-sm (cards resting), shadow-md (modals/dropdowns), none elsewhere by
default. One elevation system; hover raises only interactive cards.

### Breakpoints (Tailwind defaults)

sm 640 / md 768 / lg 1024 / xl 1280 / 2xl 1536. Mobile-first; desktop
enhancements additive.

### Interactive states (mandatory coverage)

Every interactive element implements: default, hover, focus-visible
(ring-2 + ring-offset), active, disabled (muted + cursor-not-allowed),
loading (spinner inside, aria-busy), plus data states: empty, error, success.
Focus never removed without a visible replacement.

### Motion

Prefer `duration-150/200` transitions on color/opacity/transform only;
respect `prefers-reduced-motion`. No entrance animations on critical paths.

## 3. Storefront information architecture

```
Header: logo · nav (Categories, Products, About) · search · account · cart badge
Home: hero → featured categories → featured products → merchandising sections
Products: listing with filter rail (desktop) / sheet (mobile) + sort + grid
Product detail: gallery · title · price · variants · stock · quantity · CTA · description · related
Cart: line items · qty editor · summary → checkout
Checkout: contact → shipping address → method → summary → place order
Account: profile · addresses · orders list · order detail (timeline)
Footer: contact · info links · payment/shipping notes
```

Layout container: `max-w-7xl` with consistent horizontal padding
(px-4 mobile → px-6/8 desktop).

## 4. Admin information architecture

```
Sidebar (desktop) / drawer (mobile): Dashboard · Products · Inventory · Orders · Settings
Page header: title + primary action (right)
Products: table (image, name, SKU, price, stock, status) + search + filters → product editor
Product editor: general / images / variants+inventory sections
Orders: workstation table + filters (status, payment, date) → order detail
Order detail: customer block · items · payment block · status actions · history
Settings: store info, flat shipping fee
```

Admin visual language: denser than storefront (tables, text-sm), but same
token system. Actions that mutate orders are explicit and destructive ones
use the confirmation dialog.

## 5. Component inventory (Phase 2 scope)

Storefront: `ProductCard`, `CategoryCard`, `PriceDisplay` (₱ integer-centavo
formatting only — no money math in components), `StockBadge`, `QuantitySelector`,
`EmptyState`, `ErrorState`, `Skeleton` (product grid, listing, cart), `VariantPicker`,
`CartMergeNotice` (renders the structured merge results from
`merge_cart_on_login`: adjusted quantities + adjustment reasons).

Admin: `MetricCard`, `DataTable` pattern, `FilterBar`, `StatusBadge`
(order + payment status palettes), `ConfirmDialog`, `FormField` layout
(label/help/error states), `PageHeader`, `Sidebar`.

Shared: `toast` (success/error/info), `button` variants
(default/secondary/outline/ghost/destructive/link), `input`, `select`,
`textarea`, `badge`, `dialog`, `sheet`, `tabs`, `dropdown-menu`, `pagination`.

## 6. Status semantics

Order status palette: pending (neutral), confirmed (blue), processing
(indigo), ready_to_ship (amber), shipped (violet), delivered (green),
cancelled (red).

Payment status palette: unpaid (neutral/red), pending (amber), paid (green),
failed (red), refunded (slate).

Badges always show text + color; never color alone.

## 7. Accessibility baseline

- WCAG 2.1 AA: contrast, keyboard operability, visible focus, form labels +
  described-by errors, semantic landmarks (header/main/nav/footer).
- Images: meaningful alt text; decorative images alt="".
- Modals: focus trap, Esc to close, aria-modal.
- Toasts: aria-live polite; validation errors: aria-live assertive.
- Touch targets ≥ 44px on mobile.
- Reduced motion respected.

## 8. Currency & number display

- `PriceDisplay` renders PHP centavos as `₱1,234.56` (Intl.NumberFormat
  `en-PH`, currency PHP). Never floats; input from integers.
- Stock display: "In stock", "Low stock (n)", "Out of stock" — copy decided
  by server-provided inventory state, thresholds in `config/`.

## 9. Verification (Phase 2 exit)

Representative layouts (home, listing, product detail, cart, admin orders)
rendered at 375 / 768 / 1280 / 1536 px; every interactive component state
demonstrated (hover/focus/active/disabled/loading/empty/error); contrast
checked with an automated audit (axe).
