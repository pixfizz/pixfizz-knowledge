# 52 — Shopper Snippet Inventory

**Authority Scope:** Complete inventory of every snippet on the Shopper parent template (`shopper24.pixfizz.com`). Use this to identify snippet names, understand what renders what, and determine which snippet a child site needs to override.

_Source: CMS backup 2026-05-27. Total: 926 snippets across 23 namespaces._

_Last updated: 2026-12-21_

---

## How to Use This File

- To find a snippet by what it does: scan the namespace that matches (e.g. collection page issue → `collection/`, cart issue → `checkout/`).
- To identify which snippet renders a specific piece of UI: check the rendering chain notes at the top of each namespace section.
- To override a snippet on a child site: the snippet must exist on the parent (this list). Child sites can only override existing parent snippets — they cannot create new ones.
- **A new snippet cannot be created on a child site.** See *Creating a New Snippet* below.
- **Before sending any install steps**, run the Install-Step Gate in `01_CODE_GOVERNANCE_UPDATED.md`. For a customer, a step that needs a new snippet becomes "contact Pixfizz support".
- Snippet paths use `/` notation. In the CMS filesystem, `/` is stored as `__` (e.g. `collection/banner` → `collection__banner`).
- **Large snippets: the Pixfizz connector refuses writes over 64 KB.** Edit those (for example `product-landing/config`) in the admin snippet editor, then read the snippet back through the connector and compare the text. *Verified, 2026-12-17.*

---

## Creating a New Snippet — Parent First, Always

Added 2026-09-09. This restates and expands the line above, because the rule is written in
three other files and still gets broken — the place it gets broken is when writing
**deployment instructions**, not when writing Liquid.

**A net-new snippet pasted into a child site appears to save, then resolves blank forever,
with no error anywhere.** Nothing in admin says it will not work.

| Step | Site | Body |
|---|---|---|
| 1 | **shopper24 (parent)** | Create the snippet. Body = the **off** value, normally `FALSE`. Tick **Allow Override**. |
| 2 | child | **Override** the same path. Body = `TRUE`. |

**Without Allow Override ticked on the parent, step 2 is impossible and the flag is dead.**
`FALSE` on the parent is what keeps every other child unchanged.
`admin/checklist/kiosk-terminal-enabled` is the live precedent.

Any instruction that names a checklist or value snippet must **name the parent site first and
the child second, and state the parent's off value.** See `01_CODE_GOVERNANCE_UPDATED.md`
(Checklist Snippet Creation Rule) and `13_TEMPLATE_BOUNDARIES.md`.

**Bodies are byte-exact.** A checklist body carries **no trailing newline** — see
`50_SHOPPER_TEMPLATE_REFERENCE.md` §17 and `50_LIQUID_REFERENCE.md`.

**Every new snippet ships with its Description.** Description is a real column, never blank and
never left for someone else to invent — one line, sentence case, full stop, and for a
value-bearing key it lists every accepted value and marks the default, matching token case
exactly. The concrete instance this window: **one key in a set of six shipped with a blank
Description while its five neighbours carried full ones**, which is a defect in its own right,
not a tidiness point.

---

## Critical Rendering Chains

These are the most commonly needed "what renders what" chains. Start here before scanning individual snippets.

### Collection page → product cards

```
Page: shop/:collection-level-1
  → Routes to one of:
    - collection/collection-filters        (standard — most common)
    - collection/collection-load-more      (if collection.custom.load_more)
    - product/details-filter-dual-mode     (if collection.custom.pdp_layout)
    - product/product-details-prints       (if collection.custom.print_ux)
```

**Product cards on collection grids are rendered INLINE within `collection/collection-filters` and `collection/collection-load-more` — NOT as separate snippets.** The `product/cards/*` snippets exist but are not called from the main collection grid. They are standalone card components available for use in custom sections or dynamic blocks.

### "As low as" pricing on collection cards

Already built into the parent collection snippets, but the two differ (Corrected 2026-10-06; verified by query, 2026-10-03): `collection/collection-load-more` prints "As low as" + `product.custom.from_pricing` **whenever** `from_pricing` is set, while `collection/collection-filters` uses `from_pricing` **only when `product.price == 0`**. Collection `load_more` switches the page to the load-more snippet. No override needed; populate the `from_pricing` custom field on the product. `from_pricing` is static text: re-check it whenever the lab changes prices.

**Static product cards ignore `hide_pricing`** (template-level, parent `collection/collection-filters`). The design product card wraps its price in `{% unless collection.custom.hide_pricing %}`; the static product card (the `{% else %}` branch that loops `filtered_static_products`, page size 40) has no such check and prints "As low as" + `product.custom.from_pricing` whenever it is set, otherwise `product.price`. So ticking `hide_pricing` does nothing on a collection of static products, and clearing `from_pricing` only swaps in `product.price` (often $0.00). Today: hide it with site CSS on `.collection-filters .card-body .font-weight-bold.text-muted`, or render the cards in a page of your own. Candidate parent fix: wrap the static card price in the same `unless`. The static branch also prints `product.category` above the name, so a category set to the literal word "category" shows on every card. *Verified by reading source (shopper24 parent, through the connector), 2026-11-18; seen live on a client site.*

Pricing display priority on design product cards:
1. `product.custom.from_pricing` → "As low as {price}"
2. `product.custom.regular_pricing` → strikethrough + SALE badge + current price
3. `product.custom.custom_pricing` → free-text pricing string
4. Fallback → `product.price | currency`

### Navigation

```
Layout: index
  → admin/checklist/header-logo-position value determines nav style:
    - "LEFT"   → navigation/style1
    - "CENTER" → navigation/style3  (default)
```

### Product detail page

```
Page: product/:collection/:url-path
  → product/product-details              (standard)
  → product/product-details-filter       (with sidebar filters)
  → product/product-details-prints       (photo prints UX)
  → product/details-filter-dual-mode     (dual design+static)
```

---

## Root-Level Snippets (5)

These sit outside any namespace.

| Snippet | Description |
|---|---|
| `back-to-top` | Back-to-top scroll button |
| `calendar-date-form` | Calendar product date selection form |
| `footer` | Full site footer — newsletter signup, logo, social links, 4 columns |
| `gdpr-banner` | GDPR/cookie consent banner overlay |
| `html.head` | Global `<head>` content — analytics scripts, meta defaults, favicon, fonts, CSS includes |

---

## `account/` — Customer Account Pages (32 snippets)

Components for the customer account area (`/site/account-*` pages).

| Snippet | Description |
|---|---|
| `account/address-form` | Address form with US & Canadian state dropdowns |
| `account/custom-order-details` | Custom order details display |
| `account/custom-registration` | Custom registration form fields |
| `account/extra-group-project-code` | Extra code injection for group projects |
| `account/extra-order-code` | Extra code injection in order context |
| `account/extra-orderline-code` | Extra code injection per orderline |
| `account/galleries-index-v1` | Gallery listing page (v1) |
| `account/galleries-index-v2` | Gallery listing page (v2) |
| `account/gallery-item-modal` | Gallery item detail modal |
| `account/gallery-preview` | Gallery preview card (v1) |
| `account/gallery-preview-v2` | Gallery preview card (v2) |
| `account/gallery-shop-preview` | Gallery shop preview card |
| `account/gallery-show-v1` | Gallery detail page (v1) |
| `account/gallery-show-v2` | Gallery detail page (v2) |
| `account/home-login-form` | Home page login gate form |
| `account/login` | Login page content |
| `account/login-form` | Reusable login form component |
| `account/mailer_label` | Film mailer label for print |
| `account/navigation` | Account sidebar navigation |
| `account/password-reset-sent` | Password reset confirmation message |
| `account/personal-info` | Personal info edit form |
| `account/v2/addresses` | Account v2 — saved addresses |
| `account/v2/carts` | Account v2 — saved carts |
| `account/v2/dashboard` | Account v2 — dashboard overview |
| `account/v2/dates` | Account v2 — personal dates |
| `account/v2/empty-state` | Account v2 — empty state placeholder |
| `account/v2/galleries` | Account v2 — galleries listing |
| `account/v2/info` | Account v2 — personal info |
| `account/v2/order-details` | Account v2 — order detail view |
| `account/v2/orders` | Account v2 — order history |
| `account/v2/projects` | Account v2 — saved projects |
| `account/v2/sidebar` | Account v2 — sidebar navigation |

**Version note:** Account v2 snippets are gated by the `admin/checklist/account-v2` flag. Both v1 and v2 coexist on the parent. The parent flag is blank, and a site switching to v2 also needs every `account-v2-*` page flag set to `TRUE` and `account-v2-dashboard-layout`; v1 child overrides stop applying. See `50_SHOPPER_TEMPLATE_REFERENCE.md` § 19, *Switching a site to account v2*. *Verified by query, 2026-11-06.*

---

## `admin/` — Admin Components (246 snippets)

### `admin/checklist/` — Feature Flags & Config (198 snippets)

Fully documented in `50_SHOPPER_TEMPLATE_REFERENCE.md` Section 5. Not repeated here. Key groups: account settings, cart/checkout, delivery, galleries, icons, kiosk mode, payment gateways, photo print sizes, product display, SEO, content pages.

### Other `admin/` Snippets (48 snippets)

| Snippet | Description |
|---|---|
| `admin/checklist-confirm-start-date` | Confirm start date form component |
| `admin/contribution-label` | Contribution/donation label text |
| `admin/forms/asset` | Admin form — asset upload field |
| `admin/forms/checkbox` | Admin form — checkbox field |
| `admin/forms/radio-button` | Admin form — single radio button |
| `admin/forms/radio-buttons` | Admin form — radio button group |
| `admin/forms/snippet` | Admin form — snippet editor field |
| `admin/guest-or-create-account-label` | Guest vs create account label text |
| `admin/header` | Admin page header bar |
| `admin/modals/favicon` | Favicon upload modal |
| `admin/modals/logo` | Logo upload modal |
| `admin/modals/ogimage` | OG image upload modal |
| `admin/order-filters` | Order management filter controls |
| `admin/orders/custom-filters` | Custom order filter definitions |
| `admin/orders/date-format` | Order date display format |
| `admin/orders/table-column4` | Custom 4th column in order table |
| `admin/orders/table-header` | Order table header row |
| `admin/pagination` | Admin list pagination |
| `admin/sidenav` | Admin sidebar navigation (full) |
| `admin/sidenav-clean` | Admin sidebar navigation (minimal) |
| `admin/starting-at-label` | "Starting at" label text |
| `admin/urlroot` | Admin URL root path |
| `admin/vat-rate` | VAT rate value |

---

## `checkout/` — Checkout Components (47 snippets)

| Snippet | Description |
|---|---|
| `checkout/authorizedotnet-checkout` | Authorize.net on-page credit card form |
| `checkout/available-payment-methods` | Payment method selector |
| `checkout/braintree-checkout` | Braintree on-page credit card form |
| `checkout/bridgepay-checkout` | BridgePay on-page credit card form |
| `checkout/cart-extra-product-details` | Additional content below product name in cart |
| `checkout/cart-note` | Cart notes text area |
| `checkout/cashondelivery` | Cash on delivery / pay-in-store option |
| `checkout/checkout-list-addresses` | List of user's saved addresses |
| `checkout/checkout-standard-addressform` | Single address form for checkout |
| `checkout/confirm_order_invoice` | Order confirmation with invoice |
| `checkout/cross-sell-collection` | Cross-sell product suggestions at checkout |
| `checkout/custom-cart-option` | Custom cart option field |
| `checkout/disclaimer` | Checkout disclaimer (forced acknowledgment) |
| `checkout/extra-cart-code` | Extra code injection in cart |
| `checkout/extra-cart-orderline-code` | Extra code injection per cart orderline |
| `checkout/extra-checkout-code` | Extra code injection at checkout |
| `checkout/extra-orderline-code` | Extra code injection per orderline |
| `checkout/film-processing-note` | Film processing drop-off/mail-in note |
| `checkout/guest-phone` | Guest checkout phone number field |
| `checkout/login-form` | Checkout login form |
| `checkout/min-charge-note` | Minimum charge notice |
| `checkout/no-rush-button` | Standard processing button (non-rush) |
| `checkout/only-group-redirect-message` | Group order redirect message |
| `checkout/payment-failed` | Payment failed page content |
| `checkout/payment-success` | Payment success page content |
| `checkout/pickup-contact-details` | Pickup contact details form |
| `checkout/prepay-only-message` | Prepay required message |
| `checkout/proceed-to-checkout` | Proceed to checkout button/section |
| `checkout/public-list-addresses` | Public address list (guest checkout) |
| `checkout/remove-line-confirm` | Confirm box before a cart line is removed; acts only on `orderline_delete` forms with class `px-rm-line`. CSS in `style/remove-line-confirm`. See `20_SHOPPER_CART_RULES.md`. *Added 2026-10-22; not in the 2026-05-27 backup scan.* |
| `checkout/rush-button` | Rush processing button (primary) |
| `checkout/rush-button2` | Rush processing button (secondary/special) |
| `checkout/rush-disclaimer` | Rush processing disclaimer text |
| `checkout/rush-label` | Rush processing label |
| `checkout/rush-title` | Rush processing section title |
| `checkout/shipping-details` | Shipping address review section |
| `checkout/shipping-film-order-note` | Film order shipping note |
| `checkout/shipping-options` | Shipping method options |
| `checkout/shipping-service-extra-note` | Additional shipping service note |
| `checkout/shipping-unavailable-text` | Shipping unavailable message |
| `checkout/square-checkout` | Square on-page credit card form |
| `checkout/states-canada` | Canadian province dropdown options |
| `checkout/states-india` | Indian state dropdown options |
| `checkout/states-usa` | US state dropdown options |
| `checkout/states-usa-custom` | Custom US state dropdown |
| `checkout/stripe-checkout` | Stripe on-page credit card form |
| `checkout/trust-badge` | Checkout trust badge |
| `checkout/utm-cart-code` | UTM parameter capture for cart |

---

## `collection/` — Collection Page Components (10 snippets)

| Snippet | Description |
|---|---|
| `collection/banner` | Collection banner image display |
| `collection/collection-filters` | **Main collection grid with sidebar filters — contains inline product card rendering** |
| `collection/collection-filters-collapse` | Collection filters with collapsible panels |
| `collection/collection-filters-static` | Static (non-interactive) filter display |
| `collection/collection-filters-top` | Horizontal filter bar above grid |
| `collection/collection-load-more` | Collection grid with "load more" pagination (contains inline card rendering) |
| `collection/description` | Collection description display |
| `collection/shop-all` | "Shop all" collection page variant |
| `collection/sub-collection` | Subcollection card display |
| `collection/top-banner` | Full-width banner above collection grid |

**Key pattern:** `collection/collection-filters` is the default collection page renderer. It's called from `shop/:collection-level-1` (and level 2/3 variants). Product cards are rendered inline — not as separate snippet calls.

---

## `cookie-consent/` — Cookie Consent (2 snippets)

| Snippet | Description |
|---|---|
| `cookie-consent/banner` | Cookie consent banner content |
| `cookie-consent/show-hide` | Set to TRUE to enable cookie banner |

---

## `editor/` — Design Tool (1 snippet)

| Snippet | Description |
|---|---|
| `editor/scripts.js` | Custom JS for the design tool. Renders inside the parent page `/site/editor-scripts.js`, which the editor loads only when a staff-only Design Tool Configuration field names it; not loaded by default on a Shopper child (Corrected 2026-10-06; verified by query on a shopper24 child, 2026-10-03). See `17_DESIGN_TOOL.md` § Driving the Editor From a Script. |

---

## `email-notifications/` — Legacy Email System (13 snippets)

| Snippet | Description |
|---|---|
| `email-notifications/button` | Email CTA button component |
| `email-notifications/content/abandoned-cart` | Abandoned cart email content |
| `email-notifications/content/order-confirmed` | Order confirmation email content |
| `email-notifications/content/order-pending` | Order pending email content |
| `email-notifications/content/order-shipped` | Order shipped email content |
| `email-notifications/content/orderline-fulfilled` | Orderline fulfilled (gift card) email content |
| `email-notifications/content/password-reset` | Password reset email content |
| `email-notifications/content/user-signup` | New user signup email content |
| `email-notifications/header` | Email header component |
| `email-notifications/layout` | Email layout wrapper (legacy) |
| `email-notifications/layout-new` | Email layout wrapper (updated) |
| `email-notifications/logo` | Email logo component |
| `email-notifications/social-links` | Email social links footer |

---

## `email-shopper/` — Current Email System (16 snippets)

| Snippet | Description |
|---|---|
| `email-shopper/banner` | Email banner image |
| `email-shopper/header` | Email header component |
| `email-shopper/layout` | Email layout wrapper |
| `email-shopper/logo` | Email logo component |
| `email-shopper/style/background-light` | Email background color token |
| `email-shopper/style/brand-color` | Email brand color token |
| `email-shopper/style/muted-color` | Email muted text color token |
| `email-shopper/style/text-color` | Email body text color token |
| `email-shopper/templates/abandoned-cart` | Abandoned cart email template |
| `email-shopper/templates/gift-voucher` | Gift voucher email template |
| `email-shopper/templates/order-confirmed` | Order confirmation email template |
| `email-shopper/templates/order-draft` | Draft order email template |
| `email-shopper/templates/order-shipped` | Order shipped email template |
| `email-shopper/templates/password-reset` | Password reset email template |
| `email-shopper/templates/user-signup` | User signup email template |
| `email-shopper/trust-block` | Email trust/credibility block |

---

## `email-kit/`: Shopper Email Kit (added 2026-10-03, not in the 2026-05-27 scan)

The supported way to set up the 14 CMS notification emails from 2026-10-03. Kit 1.0.0 installed 76 `email-kit/*` snippets on shopper24 (verified by hash); kit 1.1.0 (2026-10-05) added cart reminder sends 1 to 3 with copy in `email-kit/cart/subject-N`, `heading-N`, `preheader-N` and `email-kit/messages/cart-abandoned`, `-2`, `-3`, settings under `email-kit/settings/*` (`cart-discount-reminder`, `cart-discount`, `cart-help`) and the help block `email-kit/parts/help`. Each site's template bodies are one line calling `email-kit/templates/<email>`. The full list lives in the kit's own reference; behavior is in `32_ORDER_LIFECYCLE.md`. It supersedes the `email-shopper/` and `email-notifications/` namespaces below for new set-ups.

---

## `footer/` — Footer (1 snippet beyond root `footer`)

| Snippet | Description |
|---|---|
| `footer/logo` | Footer logo (usually inverted/white for dark background) |

---

## `header/` — Header Components (7 snippets)

| Snippet | Description |
|---|---|
| `header/bottom-promotion` | Bottom promotion content (below nav) |
| `header/bottom-promotion-bar` | Bottom promotion bar HTML |
| `header/logo` | Site logo image and alt tag |
| `header/logo-height-desktop` | Logo height for desktop |
| `header/logo-height-mobile` | Logo height for mobile |
| `header/promotion` | Top promotion bar message text |
| `header/promotion-bar` | Top promotion bar HTML wrapper |

---

## `helpers/` — Utility Snippets (1 snippet)

| Snippet | Description |
|---|---|
| `helpers/is-kiosk-mode` | Renders `TRUE` if the current session is in kiosk mode |

---

## `icons/` — SVG Icon Library (182 snippets)

Full icon library. Each snippet contains a single SVG icon. Called via `{% snippet 'icons/name.svg' %}` with optional `class` parameter.

Icons include: account, arrow, bag, basket, calendar, camera, cart, check, chevron, close, edit, eye, social media (facebook, instagram, linkedin, pinterest, tiktok, twitter, youtube), file types, navigation, e-commerce (credit-card, gift, ship, store, tag, truck), and miscellaneous (award, badge-check, brush, building-shield, crop, download, flag-usa, frame, graduation, golf, etc.).

Not listed individually — 182 SVG icons. Browse the namespace or search by icon name.

---

## `integrations/` — Third-Party Integrations (27 snippets)

| Snippet | Description |
|---|---|
| `integrations/ahrefs/script` | Ahrefs analytics script |
| `integrations/chatbot/script` | AI chatbot script injection |
| `integrations/constant-contact/universal-code` | Constant Contact embed code |
| `integrations/custom-body-scripts` | Custom scripts injected at end of `<body>` |
| `integrations/custom-links` | Custom `<link>` tags in `<head>` |
| `integrations/google/ai-widget` | Google AI widget |
| `integrations/google/event/add-to-cart` | GA4 add-to-cart event |
| `integrations/google/event/begin-checkout` | GA4 begin-checkout event |
| `integrations/google/event/purchase` | GA4 purchase event |
| `integrations/google/event/view-item` | GA4 view-item event |
| `integrations/google/gtag` | Google Analytics tag (measurement ID) |
| `integrations/google/product-page-rating-widget` | Google rating widget rendered on the product page. *Added 2026-09-09; not in the 2026-05-27 backup scan.* |
| `integrations/google/rating-widget` | Google rating widget (small) |
| `integrations/google/reviews-widget` | Google reviews widget (full) |
| `integrations/google/tag-manager` | GTM container ID |
| `integrations/google/utm-capture` | UTM parameter capture script |
| `integrations/klaviyo/added-to-cart` | Klaviyo add-to-cart event |
| `integrations/klaviyo/api-key` | Klaviyo public API key |
| `integrations/klaviyo/viewed-product` | Klaviyo viewed-product event |
| `integrations/la_cameras_dealercode` | LA Cameras dealer code |
| `integrations/sharemechat/script` | ShareMe.Chat widget script |
| `integrations/stamped.io/api-key` | Stamped.io public API key |
| `integrations/stamped.io/collection-review-stars` | Stamped review stars on collection cards |
| `integrations/stamped.io/collection-review-widget` | Stamped review widget on collection pages |
| `integrations/stamped.io/product-review-stars` | Stamped review stars on product pages |
| `integrations/stamped.io/product-review-widget` | Stamped review widget on product pages |
| `integrations/stamped.io/script` | Stamped.io base script |
| `integrations/stripe/apple-pay-verification` | Apple Pay domain verification file content |

---

## `kiosk/` — Kiosk Mode Components (3 snippets)

| Snippet | Description |
|---|---|
| `kiosk/associate-tip` | Kiosk checkout panel: the customer picks the staff member who helped and a tip tile; writes `associate_name`, `tip_percent`, `tip_amount`, `tip_other` to the cart for an Extra Fee. Gated by `kiosk-tip-enabled`. See `21_SHOPPER_CHECKOUT_POLICY.md`. *Added 2026-10-06; not in the 2026-05-27 backup scan.* |
| `kiosk/home` | Kiosk home screen (product tiles) |
| `kiosk/idle-screen` | Kiosk idle/attractor screen |
| `kiosk/login` | Tabbed Sign In / Create Account page for touchscreen kiosks. **Open defect:** registration errors render inside the hidden Create Account panel and typed fields are not refilled (`50_SHOPPER_TEMPLATE_REFERENCE.md` § 16). *Not in the 2026-05-27 scan; verified by reading source, 2026-11-20.* |
| `kiosk/style` | Kiosk CSS, including the `--k-*` design tokens. Tokens are **declared on `.kiosk-touchscreen`**, so kiosk-mode-only features resolve none of them. *Added 2026-09-09; not in the 2026-05-27 backup scan.* |
| `kiosk/terminal-capture` | Captures `?terminal=N` for per-order terminal attribution. Needs `kiosk-terminal-enabled` / `kiosk-terminal-ids`. *Added 2026-09-09; not in the 2026-05-27 backup scan.* |
| `kiosk/top-rail` | Kiosk top navigation rail |

---

## `modals/` — Modal Dialogs (18 snippets)

| Snippet | Description |
|---|---|
| `modals/cart-notification` | Cart add notification toast |
| `modals/editor-help-guide` | Design tool help guide modal |
| `modals/login` | Login modal |
| `modals/modal-add-gallery` | Add gallery modal (v1) |
| `modals/modal-add-gallery-v2` | Add gallery modal (v2) |
| `modals/modal-edit-gallery` | Edit gallery modal (v1) |
| `modals/modal-edit-gallery-v2` | Edit gallery modal (v2) |
| `modals/orderline` | Orderline detail modal |
| `modals/password-reset` | Password reset modal |
| `modals/product` | Product quickview modal (TBC) |
| `modals/promotions` | Promotions fly-out sidebar |
| `modals/proof` | Proof approval modal |
| `modals/search` | Site search modal. Starts the parent `search/worker.js`, which indexes `/feed/products.json`; a child can override this snippet to run its own worker from a blob (`50_SHOPPER_TEMPLATE_REFERENCE.md` § 17, *Site search reads the product feed*). |
| `modals/ship-order` | Ship order admin modal |
| `modals/shopping-cart` | Shopping cart fly-out sidebar |
| `modals/skip-proof` | Skip proof confirmation modal |
| `modals/upload` | File upload modal |
| `modals/warning` | Generic warning modal |

**Note:** Modals listed in the `index` layout (password-reset, shopping-cart, cart-notification, search, upload, login, warning, promotions, proof, skip-proof) are rendered globally on every page. Do not remove them.

---

## `navigation/` — Navigation Components (43 snippets)

### Core Navigation

| Snippet | Description |
|---|---|
| `navigation/back-to-top` | Back-to-top button |
| `navigation/beta` | Beta navigation variant |
| `navigation/blog-breadcrumbs` | Blog-specific breadcrumbs |
| `navigation/breadcrumbs` | Non-product page breadcrumbs |
| `navigation/cart-icon` | Cart icon with item count badge |
| `navigation/dropdown` | Standard single-column dropdown menu |
| `navigation/logo-left` | Logo-left navigation variant |
| `navigation/megamenu` | Megamenu wrapper/shell |
| `navigation/pagination` | Page pagination controls |
| `navigation/style1` | Nav style 1: logo left, center menu, icons right |
| `navigation/style2` | Nav style 2: menu left, center logo, icons right |
| `navigation/style3` | Nav style 3 (default): 2 rows, center logo, main nav bottom row |
| `navigation/style4` | Nav style 4: 2 rows, left logo, main nav bottom row |
| `navigation/style5` | Nav style 5 |
| `navigation/user-icon` | User account icon |

### Megamenu Panels (28 snippets)

Each panel is a full-width dropdown for a specific product category. Registered in the `navigation_links` capture block of the active nav style snippet.

`navigation/megamenu/all-products`, `archiving`, `art-services`, `bound-products`, `business`, `calendars`, `cards`, `cards-calendars`, `create`, `custom`, `digitize-media`, `digitizing`, `education`, `film`, `film-cameras`, `gifts`, `leaflets`, `photo-books`, `press-printing`, `print-services`, `prints`, `services`, `sports-events`, `stationery`, `studio`, `wall-art`, `wall-decor`, `wide-format-simple`

---

## `product/` — Product Page Components (65 snippets)

### Product Cards (8 snippets)

Standalone card components. **Not used by the main collection grid** (which renders cards inline). Available for custom sections, dynamic blocks, or future use.

| Snippet | Description |
|---|---|
| `product/cards/double-image` | Two-image card with hover swap |
| `product/cards/double-image-hover-actions` | Two-image card with hover action icons |
| `product/cards/double-image-hover-button` | Two-image card with hover button |
| `product/cards/dynamic-collection` | Dynamic collection card (for carousel/block sections) |
| `product/cards/dynamic-design-product` | Dynamic design product card (for carousel/block sections) |
| `product/cards/single-image` | Single-image card |
| `product/cards/single-image-hover-actions` | Single-image card with quickview icon on hover |
| `product/cards/single-image-hover-button` | Single-image card with hover button |

### Product Detail Pages (5 snippets)

| Snippet | Description |
|---|---|
| `product/product-details` | Master product detail page (standard PDP) |
| `product/product-details-filter` | Product page with sidebar filter controls |
| `product/product-details-prints` | Product page for photo prints UX |
| `product/details-filter-dual-mode` | Dual-mode PDP supporting both design & static products |
| `product/product-quickview` | Product quickview modal content |

### Product Sub-Components

| Snippet | Description |
|---|---|
| `product/additional-each-pricing` | Quantity tier price table on the product page, from the product custom fields `quantity_price_table` and `quantity_unit_label`; gated on `admin/checklist/tier-price-table` and silent unless both are set. Called from `product/design-now` immediately after `{% endform %}`. *Added 2026-09-09; the row was absent from the 2026-05-27 backup scan.* |
| `product/approve-selection-checkbox` | Photo selection approval checkbox |
| `product/badges` | Product badge rendering |
| `product/breadcrumb-schema` | Breadcrumb structured data |
| `product/breadcrumbs` | Product page breadcrumbs |
| `product/canonical/collection-name` | Canonical collection name |
| `product/canonical/collection-path` | Canonical collection path |
| `product/canonical/image-url` | Canonical image URL |
| `product/canonical/review-id` | Canonical review ID |
| `product/canonical/review-image-url` | Canonical review image URL |
| `product/canonical/review-url` | Canonical review URL |
| `product/canonical/sku` | Canonical SKU |
| `product/canonical/url` | Canonical product URL |
| `product/custom-breadcrumb` | Custom breadcrumb override |
| `product/custom-prints-code` | Custom photo prints code injection |
| `product/custom-scripts` | Custom scripts on product page |
| `product/description` | Product description display |
| `product/design-now` | Design Now form (launches Design Tool) |
| `product/extra-prints-code` | Extra photo prints code injection |
| `product/features` | Product features tab content |
| `product/filter-controls` | Product filter dropdown/radio rendering |
| `product/gallery/standard` | Standard product gallery (preview images + live previews) |
| `product/gallery/testing` | Gallery testing variant |
| `product/header_instructions_photo_selection` | Photo selection page instructions |
| `product/inventory` | Product inventory display |
| `product/name` | Product name rendering |
| `product/photo-prints` | Photo prints UI |
| `product/photo-prints-design-product` | Photo prints for design products |
| `product/photo-prints-option` | Photo prints option selector |
| `product/photo-prints-path` | Photo prints URL path logic |
| `product/pricing` | Product pricing display |
| `product/pricing-prefix` | Pricing prefix text ("Starting at", "From") |
| `product/production-time` | Production time display |
| `product/production_time` | Production time display (alternate) |
| `product/px-notify-boot` | Boots the shared px-notify notification layer. Called **separately**, never from inside a custom tool's boot block — one parse error there takes down the shared layer and points the symptom at the wrong file. *Added 2026-09-09; not in the 2026-05-27 backup scan.* |
| `product/px-option` | Option/variant renderer (dropdowns & radio buttons) |
| `product/px-option-cart` | Option/variant renderer for cart context |
| `product/px-option-selector` | Cart option selector (editable variants) |
| `product/px-option-selector-alt` | Cart option selector (specific options) |
| `product/px-options` | Master options renderer (loops all product options) |
| `product/px-options-shop` | Color swatch display on collection cards |
| `product/px-pdf-detection` | PDF upload detection logic |
| `product/schema` | Product structured data (JSON-LD) |
| `product/select-date` | Date selection for calendar products |
| `product/select-website-calendars` | Website calendar selection |
| `product/service-schema` | Service structured data |
| `product/shipping-available` | Shipping availability display |
| `product/subheader` | Product page subheader |

---

## `sections/` — Page Sections (73 snippets)

### Dynamic Sections (7 snippets)

Re-inject into DOM on AJAX updates. Use `style onload` pattern for JS.

| Snippet | Description |
|---|---|
| `sections/dynamic/blog` | Blog post listing (from Custom Types) |
| `sections/dynamic/carousel-products` | Product carousel (AJAX-safe) |
| `sections/dynamic/collection-block` | Collection product block (first 8 designs by default) |
| `sections/dynamic/free_shipping_progress_bar` | Free shipping progress bar |
| `sections/dynamic/product-carousel` | Product carousel variant |
| `sections/dynamic/product-description-tabs` | Tabbed product description section |
| `sections/dynamic/services` | Services listing (from Custom Types) |

### Static Sections (52 snippets)

Reusable homepage/content sections. Include in `pages/__home` or relevant pages.

`sections/static/2-column-cards`, `2-column-collection-spotlight` (+ `-2`), `2-photo-feature` (+ `-2`), `3-column-cards` (+ `-1`, `-2`, `-2nd-row`), `3-features`, `3-steps`, `4-block-best-sellers`, `4-company-values`, `6-across`, `6-categories`, `7-across`, `8-feature-spotlights`, `8-photo-feature`, `about`, `banner-alt`, `carousel`, `carousel-features`, `carousel-products`, `checklist-feature`, `coming-soon`, `countdown-promo-fullwidth`, `custom`, `discover-more-ways`, `features`, `hero-3-columns-fullwidth` (+ `-2`), `hero-4-features`, `hero-carousel`, `home-page/3-columns-fullwidth`, `home-page/digitize-services-cards`, `home-page/hero-banner-fullwidth`, `home-page/trusted-brands`, `image-slider-comparison`, `newsletter`, `our-blog`, `parallax-banner`, `parallax-text-block`, `project-gallery`, `projects`, `promo-banner-color`, `promo-countdown`, `reviews`, `reviews-1-across`, `services-contact-footer`, `services/cards/audio-transfers`, `services/cards/movie-film`, `services/cards/photo-scanning`, `services/cards/vhs-tapes`, `shop-by-brand`, `top-item-feature`, `top-picks`

### Product-Specific Sections (5 snippets)

| Snippet | Description |
|---|---|
| `sections/product/canvas/details` | Canvas prints detail section |
| `sections/product/canvas/wrap-description` | Canvas wrap description |
| `sections/product/canvas/wrap-options` | Canvas wrap options |
| `sections/product/photo-gifts/landing-page` | Photo gifts landing page section |
| `sections/product/prints/details` | Photo prints detail section |
| `sections/product/prints/image-slider-comparison` | Before/after image comparison for prints |

### Other Sections (2 snippets)

| Snippet | Description |
|---|---|
| `sections/holiday` | Holiday/seasonal promotional section |
| `sections/homepage` | Homepage section wrapper |
| `sections/custom/cattle-catalogs-fall-2024` | Client-specific section (cattle catalogs fall 2024) |
| `sections/custom/cattle-catalogs-fall-2025` | Client-specific section (cattle catalogs fall 2025) |

---

## `services/` — Services Page Components (23 snippets)

### Service Cards (16 snippets)

Individual service cards for the services listing page.

`services/cards/audio`, `commercial-archiving`, `design`, `image-recovery`, `movie-film`, `negative-scanning`, `passport-photos`, `photo-classes`, `photo-restorations`, `photo-scanning`, `pre-owned`, `rentals`, `repairs`, `slide-scanning`, `specialty-scanning`, `vhs-tapes`

### Service Page Components (7 snippets)

| Snippet | Description |
|---|---|
| `services/copyright` | Copyright/licensing notice |
| `services/film-services` | Film processing services section |
| `services/gather-box` | Gather box CTA section |
| `services/hero-banner` | Services hero banner (4 images with text overlay) |
| `services/list` | Full services listing |
| `services/portrait-studio` | Portrait studio section |
| `services/safe-local` | Local/safe messaging section |

---

## `social-media/` — Social Media Links (9 snippets)

Each contains the URL to the site's social profile. Used in footer and OG tags.

`social-media/etsy`, `facebook`, `instagram`, `linkedin`, `open-graph`, `pinterest`, `tiktok`, `twitter`, `youtube`

---

## `staging/` — Staging (1 snippet)

| Snippet | Description |
|---|---|
| `staging/homepage` | Staging homepage content |

---

## `style/` — Theme Tokens (53 snippets)

Fully documented in `50_SHOPPER_TEMPLATE_REFERENCE.md` Section 4. Each snippet contains a single CSS value. Referenced inline by `pages/custom.css`.

**Colors (28):** `badge-bkg-color`, `badge-text-color`, `color-announcement-bar`, `color-background`, `color-bg-v-light`, `color-bullet-point`, `color-button-bkg`, `color-button-bkg-hover`, `color-button-label`, `color-button-label-hover`, `color-button-outline`, `color-button-outline-hover`, `color-font`, `color-font-hover`, `color-font-secondary`, `color-footer`, `color-highlight`, `color-highlight-light`, `color-pill-btn-outline`, `color-primary`, `color-promotion-bar`, `color-promotion-text`, `color-secondary`, `color-secondary-50`, `link-color`, `link-hover-color`, `nav-hover-bkg-color`, `nav-hover-text-color`, `navbar-hover-text-color`

**Fonts (5):** `body-font-size`, `body-font-weight`, `custom-body-font`, `fonts`, `nav-font-size`, `nav-font-weight`

**Borders/Radius (8):** `btn-border-radius`, `btn-pill-bkg-color`, `btn-pill-bkg-color-hover`, `btn-pill-border-radius`, `btn-pill-text-color`, `btn-pill-text-color-hover`, `color-swatch-border-radius`, `color-swatch-width`, `content-border-radius`, `pill-img-outline-width`, `text-input-border-radius`, `var-img-border-radius`

**Layout (3):** `footer-color-background`, `footer-color-font`, `header-class`, `scroll-to-top-color-background`

**Custom CSS (2):** `custom.css` (per-site custom CSS — blank on parent), `editor.css` (custom CSS for design tool; loaded by the editor only when `editor.css` is named in the Design Tool Configuration's Custom CSS field, which takes a list of files, not CSS text. On a child: Override Snippet of `style/editor.css` plus `editor.css` in that field. See `17_DESIGN_TOOL.md` § Editor CSS Customization. Verified by query, 2026-10-02)

---

## `website/` — Site-Level Data (48 snippets)

### Contact Information (16 snippets)

`website/contact/address`, `city`, `city-state`, `faq_path`, `form`, `geo-location`, `geo-map`, `location`, `meta_description`, `meta_title`, `services-telephone`, `services-telephone-label`, `sla-note`, `state`, `support-email-address`, `support-hours`, `support-telephone`, `support-telephone-label`, `support-text`, `title`, `zip-code`

### Content Pages (7 snippets)

| Snippet | Description |
|---|---|
| `website/404` | 404 page content |
| `website/blog_page` | Blog listing page content |
| `website/blog_post` | Individual blog post template |
| `website/contact_page` | Contact page content |
| `website/contact_thank_you` | Contact form thank you page |
| `website/faq` | FAQ page supplementary content |
| `website/faq_page` | FAQ page template |

### Site Settings (15 snippets)

| Snippet | Description |
|---|---|
| `website/brand` | Brand name/identity |
| `website/current-promotions` | Currently active promotions |
| `website/custom-css` | Legacy custom CSS (use `style/custom.css` instead) |
| `website/description` | Site meta description |
| `website/film-delivery-address` | Film mail-in delivery address |
| `website/gallery-preview` | Gallery preview configuration |
| `website/google-review-link` | Google review page link |
| `website/gtag` | Google Analytics measurement ID |
| `website/homepage` | Custom homepage snippet content |
| `website/llms.txt` | LLMs.txt content for AI crawlers |
| `website/meta-pixel` | Meta (Facebook) Pixel ID |
| `website/px-subdomain` | Pixfizz subdomain (required for AI chatbot) |
| `website/robots.txt` | Custom robots.txt content |
| `website/schema` | Homepage structured data (JSON-LD) |
| `website/shipping-returns-policy` | Shipping & returns policy content |
| `website/sitemap` | HTML sitemap content |
| `website/sitewide-promotion` | Sitewide promotion message |
| `website/terms_page` | Terms & conditions page content |
| `website/title` | Website title (suffix on all page titles) |
| `website/trust-badges` | Trust badges below Add to Cart |

---

## Annotations — Snippets Whose Row Does Not Tell the Whole Story

Added 2026-08-29 from live diagnosis. These correct or qualify rows above.

| Snippet | Annotation |
|---|---|
| `integrations/google/gtag` | **Orphaned — nothing includes it.** Its Description invites you to enter an Analytics account id, and editing it does nothing. The snippet that works is `website/gtag`. The same applies to `integrations/google/event/add-to-cart`, `.../begin-checkout` and `.../purchase`; keep only `.../view-item` as a no-GTM fallback. |
| `modals/shopping-cart` | This is the **cart fly-out**. Specs that name the fly-out as `shopper/cart-flyout` are wrong for this parent. It carries the custom-tool preview-code list, and as of 2026-08-27 that list was assigned as `flat_preview_codes` (underscore) and read as `flat-preview-codes` (hyphen), so it was never consulted — see 20_SHOPPER_CART_RULES.md. |
| `product/custom-prints-code` | Mount hook on the prints **collection landing page** (`/site/photo-prints` and collection-level prints pages, rendering `product/product-details-prints`). Not the flow itself. |
| `product/extra-prints-code` | Mount hook on `pages/prints` (`/site/prints?collection=...`), which renders `product/photo-prints` — the only page carrying `.px-photo-prints` and the `.px-btn-cart` button. Anything observing the prints component or its cart button belongs here. |
| `product/product-details-prints` | Does **not** render `product/design-now`, so photo-prints pages emit no `dataLayer` ecommerce event — see 50_SHOPPER_TEMPLATE_REFERENCE.md §20. (Update 2026-10-17: since 2026-10-12 its `integrations/google/event/view-item` include is a `dataLayer.push`, so it now pushes `view_item`; not separately verified on a photo-prints page.) |
| `kiosk/idle-screen` | Tests `has_logo != blank`, but the parent ships `update-website-logo` = `FALSE` and `'FALSE' != blank` is true, so the idle screen renders `header/logo` on sites that said they have none. Correct test is `has_logo == 'TRUE'`. |
| `admin/checklist/admin/checklist/kiosk-picker-idle-seconds` | A double-prefixed snippet path, created in error. Not a real setting. |

Added 2026-09-09. These expand rows whose one-line description understates what the snippet does.

| Snippet | Annotation |
|---|---|
| `product/inventory` | The **stock badge** under the price. Tiers: `<= 0` Out of stock · `1–5` **"Only X left"** · `6–20` Limited stock available · `> 20` In stock. Included from `product/product-details` and `product/product-details-filter`. Styled in `pages/custom.css` as `.px-stock-badge` with a pulse animation on the low tier. *Verified by reading source, shopper24 backup 2026-09-03.* |
| `product/design-now` | Also **the stock gate.** Disables Add to Cart, Design Now, Customize More and Buy Now when `tracks_inventory` is set and `current_inventory <= 0`, folding into the existing `product.custom.sold_out` path rather than replacing it. Sets `window.pxInventoryOutOfStock`, which both quick-quantity blocks read, so JS cannot re-enable the buttons. Also calls `product/additional-each-pricing` immediately after `{% endform %}`. *Verified by reading source, shopper24 backup 2026-09-03.* |
| `product/details-filter-dual-mode` | Consumes the **five-field** `collection_filters` syntax (`label \| url_name \| filter_attribute \| default_value \| snippet_args`), where the standard shop page's `collection/collection-filters` takes three. See `50_SHOPPER_TEMPLATE_REFERENCE.md` §21.1. Also carried a duplicate `view_item` — see §20 of the same file (removed 2026-10-12: `view-item` now skips when the page already pushed `view_item`). |
| `product/filter-controls` | Consumes `snippet_args` from `collection_filters` as `key: value` pairs joined by pipes, parsed at the top of the snippet into named values. Because the string is **admin data**, adding a new argument name is an opt-in that needs no code change and no deploy — see `50_SHOPPER_TEMPLATE_REFERENCE.md` §21.2 for the three properties that make such a change parent-safe. With `asset_images: true` the field value must be an **asset filename**, not a label. |
| `helpers/is-kiosk-mode` | Compares `request.host` against the **single** value in `admin/checklist/kiosk-mode-domain`, and **fails silently on any mismatch** — every feature gated on it goes dark and presents as "the feature never appears". Check the domain against the host before anything else. One kiosk domain; terminals are distinguished by `?terminal=N`. |
| `integrations/google/tag-manager` | Rendered by the checklist key `setup-google-tag-manager`. **This is the standard tagging path** — set the container ID here and leave `website/gtag` blank. Both set is roughly 2x double counting. See `50_SHOPPER_TEMPLATE_REFERENCE.md` §20. |
| `integrations/google/reviews-widget`, `integrations/google/rating-widget`, `integrations/google/product-page-rating-widget` | The widgets render and connect correctly but ship **without structured-data markup**, so they are never picked up as a rich snippet. Switched on by the checklist keys `activate-google-reviews-ai-widget-domain` and `google-reviews-ai-widget-domain`, plus `google-review-link`. |
| `product/additional-each-pricing` | Its Description column shipped **blank** and was filled in on 2026-09-01. The table it renders is a **hand-maintained mirror** of the product's Ruby pricing formula and nothing enforces that they agree — one wrong-numbers-on-screen incident already came from a table generated against a different product's formula. Any change to a tiered product's formula must be mirrored into `quantity_price_table` in the same sitting. |

Added 2026-10-06.

| Snippet | Annotation |
|---|---|
| `product/filter-controls`, `product/details-filter-dual-mode` | Since 2026-10-04 both support `show_prices: true` on a `collection_filters` line (radio tiles and dropdowns), rendering `.px-filter-price`; the standard is to set it on every `pdp_layout` size line. A site with its own override of either snippet does not get it. Size tiles render in the collection's Design Products order. See `50_SHOPPER_TEMPLATE_REFERENCE.md` § 21.1. |
| `sections/dynamic/blog` | Lists **every** `blog_post` instance sorted by `custom.blog_title`, with no unpublished or date filter. See `50_SHOPPER_TEMPLATE_REFERENCE.md` § 12. |
| `sections/dynamic/free_shipping_progress_bar` | Threshold hard-coded to `99`; display only and not linked to shipping rules. Also reads `config/free-shipping-note`, which is missing on the parent. See `20_SHOPPER_CART_RULES.md`. |
| `modals/promotions` | Reads the Custom Type `promotions` (`promo_name`, `promo_message`, `promo_code`, `promo_cta`, `promo_link`, `promo_img`, `promo_start_date`, `promo_end_date`) and shows only entries dated for today. |
| `integrations/klaviyo/added-to-cart`, `integrations/klaviyo/viewed-product` | The Added to Cart code actually runs **inline in `pages/cart`** and fires on every cart page view; Viewed Product is included only from `product/design-now`. Field defects in `50_SHOPPER_TEMPLATE_REFERENCE.md` § 20.1. |
| `kiosk/style` | Since 2026-10-02 also carries the kiosk checkout store location cards, the opening hours button and modal, and the associate tip CSS (with the corrected tile selector). See `50_SHOPPER_TEMPLATE_REFERENCE.md` § 16 and `21_SHOPPER_CHECKOUT_POLICY.md`. |
| `email-shopper/*`, `email-notifications/*` | Superseded for new set-ups by the `email-kit/` namespace (2026-10-03). Notification templates are per site, so a site only uses these if its own template bodies call them. |
| `website/google-review-link` | **Not read by the reviews widget**, which reads `admin/checklist/google-review-link`. |

Added 2026-10-17.

| Snippet | Annotation |
|---|---|
| `integrations/google/ga4-bridge` | **New, live on the parent since 2026-10-12.** Rendered by `html.head` only when `website/gtag` is set and `integrations/google/tag-manager` is blank; forwards the dataLayer ecommerce events to `gtag('event')`, and skips the browser `purchase` when `admin/checklist/ga4-server-side-purchase` is `TRUE`. A child with its own `html.head` override does not get it. See `50_SHOPPER_TEMPLATE_REFERENCE.md` § 20. *Verified live on baseline, 2026-10-12.* |
| `integrations/google/event/view-item` | Since 2026-10-12 a `dataLayer.push` (it called `gtag()` before and threw on GTM sites), skipped when the page already pushed `view_item`; `item_category` is `product.category`. |
| `collection/collection-filters`, `collection/collection-filters-static`, `collection/collection-filters-collapse`, `collection/collection-filters-top`, `collection/collection-load-more`, `product/details-filter-dual-mode`, `product/product-details-filter` | Since 2026-10-14 all seven split `collection_filters` with `newline_to_br \| split: '<br />'`, so LF and CRLF values both parse. A child override of any of them keeps the old CRLF-only split. See `50_SHOPPER_TEMPLATE_REFERENCE.md` § 21.1. |
| `checkout/available-payment-methods` | Stored with CRLF; the checkout page now strips each item after the split (fixed 2026-10-13). See `50_SHOPPER_TEMPLATE_REFERENCE.md` § 17. |
| `integrations/custom-links` | Empty on the parent and rendered in the head of every page: the place for a child's sitewide Google Fonts `<link>` or other head tags. See `50_SHOPPER_TEMPLATE_REFERENCE.md` § 9. |
| `product/shipping-available` | Reads only `product.custom.shipping_unavailable`, `pickup_unavailable` and `extra_charge`, never the site's pickup or delivery settings; parent callers pass only `product`. See `50_SHOPPER_TEMPLATE_REFERENCE.md` § 24. |
| `admin/checklist/services-hub-v2`, `services/hub-v2`, `services/page-v2`, `services/hub-hero`, `services/visit-band`, `style/services-v2`, `style/services-v2-theme` | **New (2026-10-13), not in the 2026-05-27 scan.** Services v2, gated by the flag and off by default. See `50_SHOPPER_TEMPLATE_REFERENCE.md` § 14. |


Added 2026-10-22.

| Snippet | Annotation |
|---|---|
| `checkout/remove-line-confirm`, `style/remove-line-confirm` | **New (2026-10-22), not in the 2026-05-27 scan.** Included from `pages/cart` and `modals/shopping-cart`, whose remove forms carry `px-rm-line`. A child override of either page keeps the instant remove until it adds the class and the include. Fails open (plain form post). See `20_SHOPPER_CART_RULES.md`. |
| `checkout/extra-checkout-code` | Empty on the parent and rendered at the top of `pages/checkout`, before `section.checkout-page`, so a plain `<script>` there registers its `DOMContentLoaded` listener before the parent's. The child's place for checkout gates (approved users only), the Stripe dark appearance and multi-store pickup scripts. See `21_SHOPPER_CHECKOUT_POLICY.md`. |
| `checkout/stripe-checkout` | Mounts the Stripe Payment Element with no `appearance`, so it is light on dark sites; fix per site through `checkout/extra-checkout-code`. See `21_SHOPPER_CHECKOUT_POLICY.md` § Payment Gateway Notes. |
| `integrations/google/event/view-item` | Its guard skips only when a `view_item` is already in the dataLayer. A child that removes the `design-now` push must override this snippet empty too. See `50_SHOPPER_TEMPLATE_REFERENCE.md` § 20. |
| `admin/checklist/disable-user-registration` | Hides only the New Customer column on `/site/login`; registration forms elsewhere still render. Not a gate. See `21_SHOPPER_CHECKOUT_POLICY.md`. |
| `product/px-option` | Carries the canonical upload dialog class set (`button-class`, `source-button-class`, `local-source-button-class`, `confirm-button-class`, ...) that every custom tool should copy. See `26_CUSTOM_DESIGN_TOOLS.md` § Open the platform upload dialog standalone. |


Added 2026-11-09.

| Snippet | Annotation |
|---|---|
| `product/breadcrumbs` | Builds Home / top collection / sub-collections / design name. Since 2026-11-05 **every** collection crumb links to `collection.custom.url_path` as its full href when set, else `/site/shop/<path>` (before, only the top crumb did). `product/breadcrumb-schema` mirrors it as JSON-LD. See `50_SHOPPER_TEMPLATE_REFERENCE.md` § 24. *Verified by reading source and by query, 2026-11-03 and 2026-11-05.* |
| `product/custom-breadcrumb` | An empty hook, but **only `collection/collection-filters` calls it** (after Home). Product pages do not, so a landing crumb on product pages currently needs an override of `product/breadcrumbs`. Candidate parent change: call it from `product/breadcrumbs` too. *Verified by reading source, 2026-11-03.* |
| `product/filter-controls` | Since 2026-10-31 the radio branch carries `px-filter-radios` on the row (not on `asset_images` filters) with a `--pxf-min` custom property, and `px-filter-opt` on each text option column. Phone-only CSS (max-width 767.98px, not kiosk touchscreen) is inlined in the snippet: a grid, 44 px buttons, 14 px text, 11 px price under the size; column minimum width from the longest option (up to 7 characters 76px, 8 to 12 104px, longer 160px). It deliberately outranks site CSS on `.variant-selector .label-text` for phones. **Child overrides of this snippet do not get it**: six overrides were edited by hand on 2026-11-01, and any new override needs the same edit. Template-level. *Verified by query, 2026-10-31 and 2026-11-01.* |
| `admin/checklist/prints-autoselect` | Read by `product/photo-prints` with capture, `strip | downcase`: only the exact value `false` turns autoselect off. `collection` is not in scope inside it; gate per collection on `request.params.collection`. See `41_IMPLEMENTATION_PATTERNS_UPDATED.md` § Checklist snippets on the photo prints page. *Verified by query, 2026-11-28.* |
| `product/photo-prints` | Passes `design_product_categories` to the photo prints component (one group per sub-collection, then an unlabeled group for the parent's own products) and sets `session_key` to `collection.id`; the component keeps its state in `sessionStorage` under `photo-prints-session-<session_key>`. See `50_SHOPPER_TEMPLATE_REFERENCE.md` § 25. *Verified by reading source and the live CMS bundle, 2026-11-02 and 2026-11-04.* |
| `product/photo-prints-option` | Renders print options on the Cropping & Options screen: `multiple_choice` only, control from `option.custom.selector`, else image buttons, radios under 5 values, dropdown otherwise; `custom.hidden` is ignored there. See `50_SHOPPER_TEMPLATE_REFERENCE.md` § 25. *Verified by reading source, 2026-11-02.* |
| `checkout/ncu-assets` | **Not in the 2026-05-27 scan.** The new checkout UI (version 1.0.1 seen 2026-11-03). Hard-codes several light colors outside its `--pxn-*` variables, so dark sites need a scoped override. See `21_SHOPPER_CHECKOUT_POLICY.md` § New checkout UI on dark sites. |
| `checkout/extra-checkout-code` | Renders once, above `section.checkout-page`, and the live reload never re-injects it, so it can host a checkout engine script (per-line data goes in hidden elements inside `checkout/custom-cart-option`). See `21_SHOPPER_CHECKOUT_POLICY.md` § Switching between pickup and delivery. *Verified live, 2026-11-02.* |
| `social-media/open-graph` | Takes `og:image` from the asset `og-preview-image.jpg` on the home page and non-product pages; a child without its own copy shows the parent's stock camera photo in every shared link. `og:title` on Pages instances is the site title. See `50_SHOPPER_TEMPLATE_REFERENCE.md` § 9. *Verified by reading source, 2026-11-06.* |

Added 2026-11-21.

| Snippet | Annotation |
|---|---|
| `integrations/custom-body-scripts` | **Empty on the shopper24 parent**, so a child without its own copy can create one (Override Snippet, or through the connector) and loses nothing, though it then stops receiving parent updates of it. It is where the Sale Prices extension (`px-sale`) sits, as a block at the end of the child's copy: a Liquid head mirroring the site's Automatic Discount (product code list and the same `'now' \| date` windows) renders `window.PxSale` only while a window is open, and a script strikes through every price of a product on sale without touching the charge. Needed because an Automatic Discount changes only the cart total (`30_PRICING_ENGINE.md`). Template-level (Shopper 24). *Verified by query, 2026-11-18 and 2026-11-19.* |
| Large child snippets (any) | Saving through the admin Ace editor turns CRLF line endings into LF: harmless for HTML and Liquid, but a byte diff against an older read shows every line changed. For a one-line change to a large snippet (one child's `integrations/custom-body-scripts` was about 228 KB, another homepage 22 KB), an exact, unique find and replace or append in the Ace editor, then a read-back diffed against the pre-edit copy, is safer than retyping the whole content into a full write. Platform-level. *Verified by query, 2026-11-18 and 2026-11-19.* |

---

## Known Parent Defects

Added 2026-09-09. Defects in the shopper24 parent itself, so they reach every child site that
does not override the snippet. Listed here rather than in the tables above because each one is
a live fault, not a description.

| Snippet | Defect |
|---|---|
| `product/details-filter-dual-mode` | **Never calls `product/inventory`.** Any collection using `pdp_layout` therefore silently loses the stock badge and the "Only N left" urgency. A child can work around it by calling the snippet from `product/custom-scripts`; the proper fix is a parent edit. *Verified live on a client PDP, 2026-09-08.* **Fix (paste block on the parent):** add `{% snippet 'product/inventory', product: product %}` directly above `{% snippet 'integrations/google/product-page-rating-widget' %}` in `product/details-filter-dual-mode` (that line is unique in the snippet). The out-of-stock **gate** is unaffected: it lives in `product/design-now`, which dual-mode includes. Every `/site/shop/<collection>` page of a PDP-layout collection renders this snippet. *Re-verified by reading source (2026-09-24 backup) and on a live page, 2026-09-29.* |
| `kiosk/style` | Carries a **stray `}`** immediately after the design-token block's closing brace. Browsers discard it during error recovery; some minifiers do not. Still present in the 2026-09-09 backup. *Verified by reading source.* |
| Shopper parent contact snippet | Ships a **placeholder phone number that is a real person's number.** Re-applying or redesigning a site **reverts a client's corrected number back to it**, so this recurs on every rebuild rather than being fixed once. |
| Parent-level custom tools | A parent tool serving multiple storefronts had **three customer-visible partner names burned into its strings**. A parent tool must read **every customer-visible name from a snippet**, the way its numeric settings already do — burning one in makes the tool undeployable to a second storefront without an edit. *Verified by reading source, 2026-09-09.* |
| `footer/logo` | Points at a white logo asset belonging to one particular storefront. A child that has not overridden `footer/logo` and does not hold that asset shows a **broken image** in the footer. Override `footer/logo` on every rebrand and site build. *Verified by query on a live child site, 2026-09-29.* |
| `style/custom-body-font` | Its Description says to end the font stack with a semicolon. The parent `custom.css` page appends ` !important;` after the snippet, so the semicolon ends the declaration early and the `!important` is lost. Enter the stack **without** a semicolon; the Description needs correcting on the parent. *Verified by reading source, 2026-09-29.* |
| `navigation/style3` | Wraps the **search** icon in `<span id="cart-link-icon">` ahead of the cart icon, so the cart tooltip bound by `modals/cart-notification` targets the search icon on every site with search on. Fix: remove the id from non-cart icons in every `navigation/*` style. See `50_SHOPPER_TEMPLATE_REFERENCE.md` § 2. *Verified by query, 2026-09-30.* |
| `icons/ship.svg` | Paths carry no `fill`, so the truck renders black on a dark child (`icons/store.svg` uses `fill="currentColor"`). See `50_SHOPPER_TEMPLATE_REFERENCE.md` § 18.2. *Verified live, 2026-10-01.* |
| `modals/product`, `product/product-quickview` | Include `px-option`, which does not exist; the snippet is `product/px-option`. Quickview option rendering needs a check. *Verified by reading source, 2026-09-30.* |
| `product/film-builder` | Reads `admin/checklist/film-lab-name`, `film-hero-image` and `film-hero-align`, none of which exist on the parent, so no child can override them to set them. *Verified by reading source, 2026-09-30.* |
| `header/bottom-promotion-bar` | Exists, but no layout includes it, so the Sub-Nav Promotion Bar setting does nothing. *Verified by reading source, 2026-09-30.* |
| `style/color-announcement-bar` | The only rule that reads it is commented out in the parent `custom.css`, so the setting changes nothing. *Verified live, 2026-09-30.* |
| `checkout/rush-button2` | The checkout always renders the second rush choice, even when this snippet is empty, so a site cannot offer only one rush choice. *Verified by reading source, 2026-09-30.* |
| `campaign/landing` | Where installed, writes `data-deadlines="{{ b.deadlines \| json \| escape }}"`, but Pixfizz Liquid has no `json` filter, so the countdown is likely broken (`50_LIQUID_REFERENCE.md`). Grep `b2b/landing` and `bundles/landing` for `\| json` before their next edit. *Inferred from a verified live failure of the same pattern, 2026-09-30; the countdown itself is not verified.* |
| `blog` post page (BlogPosting JSON-LD) | Prints `blog_title` and `blog_description` without `escape_json`. *Verified by reading source, 2026-09-30.* |
| `checkout/signed-out-summary` | Shows "Shipping and tax are calculated after you sign in." on kiosk checkouts too, where it is wrong. See `21_SHOPPER_CHECKOUT_POLICY.md` § Kiosk mode. *Verified on a client kiosk, 2026-11-04.* |
| Kiosk UI skin (inline `#checkoutBtn` rule) | Injects `#checkoutBtn {display:block!important}` after the site CSS with higher specificity, so the checkout button text sits at the top of a tall button and a child `display:flex` rule loses. Child workaround in `50_SHOPPER_TEMPLATE_REFERENCE.md` § 16, *Kiosk UI skin*. *Verified live, 2026-11-04.* |
| `account/v2/dashboard` | The order status pill handled only C, S, M, D and P (others printed the raw letter), and its edit link rule (only `product.custom.add_to_cart`) differs from Saved Projects. *Verified by reading source, 2026-11-06; fix status not checked.* |
| `film/roll-builder` | **Fix pending on the parent (Corrected 2026-10-06).** Built its product lookup from the undocumented `website.products`, so logged-out visitors get a Liquid error (admin-only object) instead of the film page while admins see it working. The 2026-09-25 fix was applied on one child only. On 2026-10-03 every child without its own override showed `Liquid error: Object CMS::Objects::Admin::Product is only available to admin users` to logged-out visitors (three child sites, including experience.pixfizz.com); still seen on another child 2026-10-05. *Verified by query, 2026-10-03 and 2026-10-05.* Child workaround and launch check below the table. See `50_LIQUID_REFERENCE.md`, Website object. |

**`film/roll-builder` child workaround** (verified on one child since 2026-09-25, and on another 2026-10-05): override `film/roll-builder` and replace the `frb_all` line with

```
{%- assign frb_col = website.all_collections | page_size: 1000 | where: 'path', 'film-processing' | first -%}
{%- if frb_col -%}{%- assign frb_all = frb_col.static_products | page_size: 200 -%}{%- else -%}{%- assign frb_all = website.static_products | page_size: 2000 -%}{%- endif -%}
```

The film products must sit in the `film-processing` collection. The override forks the child from later parent changes. **Launch check for any film site:** load the film page logged out and count `data-frb-product` nodes; admin sessions hide the error.

## Changelog

- 2026-05-27: Created from full CMS backup of `shopper24.pixfizz.com`. 926 snippets inventoried across 23 namespaces.
- 2026-08-29: Added an Annotations section correcting or qualifying seven rows — `integrations/google/gtag` and three sibling event snippets are orphaned (use `website/gtag`); `modals/shopping-cart` is the cart fly-out, not `shopper/cart-flyout`, and carried a never-consulted preview-code list; the two photo-prints mount hooks sit on different routes; `product/product-details-prints` emits no dataLayer event; the kiosk idle-screen logo test is inverted; and a double-prefixed checklist path exists in error.
- 2026-09-09: Added a *Creating a New Snippet* section — a net-new snippet cannot be created on a child site, it is created on the parent with the off value and Allow Override ticked and then overridden `TRUE` on the child, and a snippet Description is a real column that is never blank. Added rows for `product/additional-each-pricing`, `product/px-notify-boot`, `integrations/google/product-page-rating-widget`, `kiosk/style` and `kiosk/terminal-capture`. Added a second Annotations block expanding `product/inventory` (stock badge tiers and its two include sites), `product/design-now` (the stock gate and `window.pxInventoryOutOfStock`), `product/details-filter-dual-mode` and `product/filter-controls` (the five-field `collection_filters` syntax and `snippet_args`), `helpers/is-kiosk-mode` (silent host-mismatch failure), `integrations/google/tag-manager` (the GTM-only standard) and the three Google reviews widgets (no structured-data markup). Added a Known Parent Defects section — `product/details-filter-dual-mode` never calls `product/inventory`, `kiosk/style` carries a stray `}`, the parent ships a placeholder phone number that is a real person's number and reverts a client's correction on every rebuild, and a parent-level tool had customer-visible partner names burned into its strings.
- 2026-09-24: Pointed the How-to-Use list at the Install-Step Gate in 01_CODE_GOVERNANCE_UPDATED.md.
- 2026-09-29: Known Parent Defects: dual-mode stock badge row gains the exact fix placement. Known Parent Defects: footer/logo broken image, custom-body-font Description, film/roll-builder website.products (fixed).
- 2026-10-06: Added `kiosk/associate-tip` row and an `email-kit/` namespace section (kit 1.0.0 and 1.1.0). Added a third Annotations block (`show_prices` in filter-controls and dual-mode, unfiltered `sections/dynamic/blog`, hard-coded free shipping bar, `modals/promotions` Custom Type, Klaviyo snippets, `kiosk/style` additions, email-shopper superseded, `website/google-review-link` unread). Known Parent Defects: `navigation/style3` `#cart-link-icon`, `icons/ship.svg` no fill, quickview includes a missing `px-option`, film-builder reads missing keys, bottom promotion bar never included, `style/color-announcement-bar` dead, `checkout/rush-button2` always renders, `campaign/landing` uses the nonexistent `json` filter, blog JSON-LD unescaped. CORRECTED `film/roll-builder` to fix pending on the parent, with the child workaround and logged-out launch check. CORRECTED "As low as" (load-more prints `from_pricing` whenever set; collection-filters only when price is 0). CORRECTED `editor/scripts.js` (loaded only when named in the Design Tool Configuration) and noted how `style/editor.css` is loaded.
- 2026-10-17: Added a fourth Annotations block: `integrations/google/ga4-bridge` (live since 2026-10-12), `view-item` now a dataLayer push, the seven filter snippets' LF/CRLF split fix (2026-10-14), `checkout/available-payment-methods` strip fix, `integrations/custom-links` for head tags, `product/shipping-available` reads product fields only, Services v2 snippets. Updated the `product-details-prints` and `details-filter-dual-mode` annotations for the `view_item` change.
- 2026-10-22: `checkout/` table: added `checkout/remove-line-confirm`. Fifth Annotations block: remove-line confirm pair, `checkout/extra-checkout-code` render position and uses, `checkout/stripe-checkout` no appearance, `view-item` override-empty rule, `disable-user-registration` is not a gate, `product/px-option` canonical upload classes.
- 2026-11-09: Account v2 version note: parent flag blank, every page flag needed. Sixth Annotations block: `product/breadcrumbs` (url_path on every crumb), `product/custom-breadcrumb` (not called on product pages), `product/filter-controls` compact phone radios (overrides need the edit), `product/photo-prints` (groups, `sessionStorage`), `product/photo-prints-option`, `checkout/ncu-assets`, `checkout/extra-checkout-code` renders once, `social-media/open-graph`. Known Parent Defects: `checkout/signed-out-summary` kiosk copy, Kiosk UI skin `#checkoutBtn` rule, `account/v2/dashboard` status pill and edit link.
- 2026-11-21: "As low as" section: static product cards ignore collection `hide_pricing` (workarounds, candidate parent fix, stray category word). `modals/search` row: worker reads `/feed/products.json`, child blob-worker override. `kiosk/` table: added `kiosk/login` with its open defect. Seventh Annotations block: `integrations/custom-body-scripts` (empty on the parent, home of the Sale Prices `px-sale` block), Ace editor CRLF to LF and the safe method for large child snippets.
- 2026-11-30: Annotations: `admin/checklist/prints-autoselect` (exact `false`, no `collection` in scope).
- 2026-12-21: How to Use: the Pixfizz connector refuses snippet writes over 64 KB (edit in admin, read back through the connector).
