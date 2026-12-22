# 50 — Shopper Template Reference

**Authority Scope:** Structural anatomy of the Shopper parent template — layouts, navigation, snippets, theming, CSS delivery, and admin checklist system. Derived from a full CMS backup scan (2026-03-12).

_Last updated: 2026-12-21_

---

## What this file covers

This reference documents the **actual Shopper template structure** as found in the parent site backup. It covers:
- Layout files and when each is used
- Navigation system (styles, megamenu, checklist control)
- Snippet namespace conventions
- Theming system (style snippets + CSS delivery)
- Admin checklist system (how it works + full key inventory)
- JavaScript library stack
- Key page inventory

This is **structural knowledge** — not behavioral rules. For behavior and logic, consult files 20–22.

---

## 1. Layouts

Five layouts exist. The `index` layout is the default for all storefront pages.

| Layout | Used for |
|---|---|
| `index` | Default storefront layout (all public-facing pages) |
| `admin` | Custom admin pages (`/site/admin/*`) — admin-only, has side nav |
| `shopper-admin` | Shopper v2 custom admin (`/site/manage/*`) — admin-only, sidebar nav, requires `cms.js` + `cms.css` for form submission |
| `order-management` | Custom admin without side nav (standalone admin views) |
| `quickstart` | Pixfizz setup/onboarding wizard — admin-only, has full side nav |
| `iframe` | Modal/iframe content only |
| `feed_xml` | XML feed pages (product feeds) |

### `index` layout structure

The `index` layout assembles the storefront page in this order:

1. GTM noscript (if GTM enabled)
2. Global modals (always present — do not remove):
   - `modals/password-reset`
   - `modals/shopping-cart`
   - `modals/cart-notification`
   - `modals/search`
   - `modals/upload`
   - `modals/login`
   - `modals/warning`
   - `modals/promotions`
   - `modals/proof`
   - `modals/skip-proof`
3. Optional home-page login gate (`admin/checklist/home-page-login-form`)
4. Optional top promotion bar (`admin/checklist/top-promotion-bar`)
5. Navigation (determined by `admin/checklist/header-logo-position`)
6. `{{ page.content }}`
7. Optional back-to-top (`admin/checklist/back-to-top`)
8. Optional GDPR banner
9. Footer (`snippets/footer`)
10. Third-party scripts (ShareMe, chatbot, cookie consent, Klaviyo, Constant Contact)
11. JavaScript library stack

### Shopper 24 has no `layouts/main` and no px-tag layout

The parent's default layout is **`layouts/index`** (`default: true`, `renderer_type: 1`), built from `{% snippet %}` calls and opening with `{% snippet 'html.head', collection: collection, product: product, design: design, page: page %}`. There is **no `layouts/main`** on the Shopper 24 parent, and the count of `px:` macro tags across every parent layout is zero. *Verified by reading source, shopper24 backup 2026-09-18.*

| Site type | Layout | Shape |
|---|---|---|
| Shopper 24 child (Full Pixfizz storefront) | inherits the parent `index` | snippet-based, starts with `html.head` |
| Shopify integration host | its own `main`, `default: true` | the px-tag shell (`<px:setup>`, `<px:javascripts />`, `<px:stylesheets />`, `<px:content />`) |

A Shopper child that renders blank is diagnosed as "not inheriting `index`", which is a provisioning fix. **Never paste the px-tag shell into a Shopper child**: it strips the storefront and turns the symptom into a real breakage.

### The sign-in modal on every page

The `index` layout renders `#modalLoginCheckout` (Bootstrap `.modal fixed-right`) on every page. Its form posts to the current URL with `?login_user=t`, so the shopper returns to the same page after a full reload; a custom tool that opens it must save its own state first. **Never send a shopper who is mid-flow to `/site/login`**: it lands them in Saved Projects. Template-level (Shopper 24). *Observed on a live child site, 2026-10-04.* For sign-in inside the photo upload window without a reload, see `17_DESIGN_TOOL.md`.

**There is no `#modalLogin`.** A custom header link `href="#modalLogin" data-toggle="modal"` finds no target, and the click does nothing with no console error. Any custom control that opens a Shopper modal must target an id the layout actually renders: `modalLoginCheckout`, `modalPasswordReset`, `modalShoppingCart`, `modalSearch`, `modalUpload`, `modalPromotions`. Launch check: every `data-toggle="modal"` trigger on the homepage resolves to an element on the page. Not verified: whether a parent `navigation/menubar` carries the same broken href. *Verified live on a child site, 2026-10-11.*

### JavaScript library stack (index layout)

All loaded via `asset_url` at the bottom of `<body>`:
- `jquery.min.js`
- `jquery.fancybox.min.js`
- `bootstrap.bundle.min.js`
- `flickity.pkgd.min.js`
- `highlight.pack.min.js`
- `jarallax.min.js`
- `list.min.js`
- `simplebar.js`
- `smooth-scroll.min.js`
- `flickity-fade.js`
- `theme.min.js`
- Then: `integrations/custom-body-scripts`

---

## 2. Navigation System

### Navigation styles

The layout selects a navigation snippet based on `admin/checklist/header-logo-position`:

| Checklist value | Snippet used | Layout |
|---|---|---|
| `LEFT` | `navigation/style1` | Logo left, center menu, icons right — single row |
| `CENTER` (default) | `navigation/style3` | Two rows: row 1 = logo center + social icons + account/cart; row 2 = main nav menu |
| `CUSTOM` | `navigation/style1` or `navigation/logo-left` | Conditional on `user.category == 'beta'` |

Additional styles exist (`style2`, `style4`, `style5`) but are not currently wired to the checklist — developmental/alternative variants.

### style1 — Logo Left (single row)

- Logo on the left
- Nav links centered (`mx-auto`)
- Account icon + cart icon on the right
- Suppresses nav when `admin/checklist/clean-checkout == 'TRUE'`
- Account dropdown shows: Custom Admin (admins only), Saved Projects, Orders, Galleries, Personal Info, Logout
- **Check 992 px after adding or renaming a top menu item.** The single row expands at Bootstrap lg (992 px). A ninth item that fitted at 1200 px pushed the account and cart icons 28 px past the viewport at 992 px, so the page scrolled sideways between 992 and about 1020 px. Measure `document.documentElement.scrollWidth` and the menu row count at 992 and 1200 px, not only at 1200 and up. Fix used: tighten link padding between lg and xl only, for example `@media (min-width:992px) and (max-width:1199.98px){ .<site-nav> .nav-link{padding-left:.6rem;padding-right:.6rem} }` (use the site's own nav classes). Template-level. *Verified live on a child site at 375, 992 and 1200 px, 2026-11-18.*

### style3 — Two-Row Center Logo (default)

- Row 1: Social media icons (left, `d-none d-lg-flex`) + center logo (absolute positioned) + account/cart (right)
- Row 2 (`nav.main-menu`): Product navigation links centered
- Row 2 suppressed on `page.url == 'checkout-single-page'`
- Mobile: logo left + hamburger toggler; nav links collapse into mobile accordion
- Suppresses nav when `admin/checklist/clean-checkout == 'TRUE'`

### Navigation links (parent defaults)

Both style1 and style3 define the same default nav link set in a `{% capture navigation_links %}` block:

- Prints → `navigation/megamenu/prints`
- Wall Art → `navigation/megamenu/wall-art`
- Stationery → `navigation/megamenu/stationery`
- Photo Books → `navigation/megamenu/photo-books`
- Gifts → `navigation/megamenu/gifts`
- Lab Services → `navigation/megamenu/services`
- Business → `navigation/megamenu/business` (hidden: `d-none`)

**Client sites override this by editing the nav style snippet directly** — the `{% capture navigation_links %}` block at the top of the snippet is the right place to make those edits.

### `#cart-link-icon` is used on more than one element (open defect)

`modals/cart-notification` binds the "added to cart" tooltip with `$('#cart-link-icon').tooltip(...)`, and `navigation/menubar` documents `#cart-link-icon` as the cart badge target. But the parent `navigation/style3` also wraps the **search** icon in `<span id="cart-link-icon">`, and the search `li` comes before the cart `li`, so on every Shopper 24 site with search on, the first `#cart-link-icon` in the DOM is the search icon and the cart tooltip targets it. Child overrides of `navigation/*` copy the pattern. What the shopper actually sees from the misplaced tooltip is not verified. *Verified by reading source and by query on shopper24.pixfizz.com, 2026-09-30.*

- **Parent fix (paste block, never a tar):** remove `id="cart-link-icon"` from the search icon span in `navigation/style3` and any other `navigation/*` style that wraps a non-cart icon. First list every child that overrides a `navigation/*` snippet, because those keep their own copy.
- **Audit check:** `document.querySelectorAll('[id="cart-link-icon"]').length` must be `1`, and that element must sit inside the `#modalShoppingCart` link.

### `clean-checkout` flag

When `admin/checklist/clean-checkout == 'TRUE'`, both nav styles suppress the main navigation links, leaving only the logo and cart icon visible. Used for a distraction-free checkout experience.

### When a child page needs a wider frame than the header, widen the header instead (2026-10-11)

Page content must use the header's frame (§ 14, *Page content uses the header's frame*). When a child genuinely needs a wider frame (a catalog or microsite homepage), widen the header to match in the child's `style/custom.css` rather than letting the page run past it:
- `body nav.navbar { padding-left: 0 !important; padding-right: 0 !important; }`
- `body nav.navbar > .container { max-width: <page max> !important; width: 100% !important; margin: 0 auto !important; padding-left: <page gutter> !important; padding-right: <page gutter> !important; }`
- style1 centers its links (`ul.navbar-nav.mx-auto`); to push them right on desktop: `body nav.navbar .navbar-nav.mx-auto { margin-left: auto !important; margin-right: 0 !important; }`.
- When the cart, account and search icons are hidden, also hide their now-empty list (`body nav.navbar .navbar-nav.flex-row { display: none !important; }`): its `ml-lg-3` margin pushes the links 4 px past the content edge.

Color and capitalization overrides on nav links must out-specify `.navbar-light .navbar-nav .nav-link` (3 classes, wins over a 2-class selector even with `!important`; match it with `body nav.navbar.navbar-light .navbar-nav .x > a.nav-link`), and the parent capitalizes nav links (`text-transform: none !important` for sentence case). See § 18. The parent also sets `.navbar-light .navbar-nav .nav-link:hover`, `:focus` and `.navbar-light .navbar-nav .show>.nav-link` to `color:#000 !important`, so a dark header whose child rule leaves out `.navbar-light` (for example `body>nav.navbar .navbar-nav .nav-link`) still turns black on hover and while a dropdown is open: include `.navbar-light` and cover `:hover`, `:focus` and `.show>.nav-link`. A custom chevron on `.dropdown-toggle::after` sits high because the link is `display:block`: make the link `display:inline-flex; align-items:center` and draw the chevron with `transform: translateY(-2px) rotate(45deg)` (translate first). *Verified live on a child site, 2026-12-16.* A local render without the parent CSS does not show any of this: measure on the live URL. Template-level (Shopper 24). *Verified by query on a child catalog site at 1024 and 375 px, 2026-10-11.*

---

### Stage a new header on a live child behind a switch (2026-11-24)

A child site can put a whole new header on the live site without customers seeing it. Template-level (Shopper 24). *Verified live on a customer site, 2026-11-24.*

1. Override a parent nav snippet the layout does not wire (for example `navigation/style5`) on the child with the new header.
2. At the top of the active nav snippet (`navigation/style3` for CENTER) add a switch, for example `{%- assign new_header = 'PREVIEW' -%}`: `LIVE` renders the new snippet only; `PREVIEW` renders the old header plus the new one inside a `<template>` element; `OFF` renders the old header only.
3. In PREVIEW, a small inline script reads `?<param>=1` / `?<param>=0`, keeps the flag in `localStorage`, and when it is set clones the template content in place, recreates its `<script>` tags (guard the header script with a window flag so it runs once) and adds a class to `<html>` that hides `body>nav.navbar`.

- Why a `<template>`: its content is inert (no image loads, no script runs, no layout), and the gate is client-side, so the CMS page cache cannot serve the wrong header to customers. Cost: the hidden header HTML ships with every page while in PREVIEW.
- `{% dynamic %}` blocks inside the `<template>` render normally (cart count and login link were correct).
- Never name the parameter `preview` (reserved by the platform, `50_LIQUID_REFERENCE.md` § Request).

## 3. Megamenu System

### How megamenus work

Each nav item is a Bootstrap dropdown with `position-static`. The dropdown content is a full-width panel (`dropdown-menu w-100`) containing a card with a container/row grid.

Standard megamenu structure:
```liquid
<div class="dropdown-menu w-100">
  <div class="card card-lg">
    <div class="card-body">
      <div class="tab-content">
        <div class="tab-pane fade show active" id="navTab">
          <div class="container">
            <div class="row justify-content-center">
              <!-- columns here -->
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</div>
```

**The hover megamenu needs `data-toggle="dropdown"` on the anchor.** `theme.min.js` opens a `.navbar-nav .dropdown` item on mouseenter by calling `.dropdown("show")` on its anchor, and only for anchors with `data-toggle="dropdown"`. Without it the dropdown never opens on desktop. The anchor can keep a real `href` (no need for `href="#"`). Template-level (Shopper 24). *Verified by query, 2026-10-14.*

### Mega menu panels: layout and loading rules (2026-10-26)

Template-level (Shopper 24, Bootstrap 4.6). *Verified by live DOM reads, 2026-10-26.*

- `.navbar .container` is `display: flex` (Bootstrap 4.6 uses a descendant selector, not a child one). Any `.container` placed inside a dropdown panel in the navbar becomes a flex row and squeezes its children. Set `display: block` on it.
- The header has two `body > nav.navbar` rows and `.navbar` has 16px side padding, so below about 1432px (where the 1400px container stops centering) the menu row sits 16px inside the page frame. `@media (min-width:992px){body>nav.navbar{padding-left:0;padding-right:0}}` fixes it. From 576 to 991px the header container has 0 side padding while page containers have 16px, so add 16px to `body>nav.navbar>.container` in that range only.
- The theme sets `.navbar-light .navbar-nav .nav-link` color and hover color with `!important`; custom top-link colors need `!important` too (see § 18).
- The account dropdown (`.myaccount .dropdown-menu`) is `display:block; visibility:hidden` and sticks out of the right edge by a few pixels, causing a sideways scroll at some widths. `left:auto; right:0` fixes it.
- `loading="lazy"` does nothing for a panel hidden with `visibility:hidden` or `opacity:0`: the panel still has a layout box inside the viewport, so every image loads on page load (17 lazy images measured). Hide closed panels with `display:none` and fade in with a keyframe animation instead of a transition.
- The site sets `scroll-behavior: smooth` on `html`; use `window.scrollTo({top, behavior:'instant'})` for scripted jumps.

### Megamenu column patterns

**Text link column** (standard):
```liquid
<div class="col-12 col-md-2">
  <div class="mb-4 font-weight-bold"><b>Section Heading</b></div>
  <ul class="list-styled mb-6 mb-md-0 font-size-sm">
    <li class="list-styled-item">
      <a class="list-styled-link pl-3" href="/site/path">Link Text</a>
    </li>
  </ul>
</div>
```

**Image tile column** (desktop only, `d-none d-lg-block`):
```liquid
<div class="col-2 d-none d-lg-block">
  <div class="card">
    <a href="/site/path">
      <img class="card-img" src="{{ 'image.webp' | asset_url }}" alt="...">
    </a>
    <b style="font-size:0.9rem">Tile Heading</b>
    <span style="font-size:0.8rem">Tile subtext</span>
  </div>
</div>
```

### Available megamenu snippets (parent library)

These exist in the parent and can be used or adapted for client sites:

`navigation/megamenu/all-products`, `archiving`, `art-services`, `bound-products`, `business`, `calendars`, `cards`, `cards-calendars`, `create`, `custom`, `digitize-media` (blank — stub), `digitizing`, `education`, `film`, `film-cameras`, `gifts`, `leaflets`, `photo-books`, `press-printing`, `print-services`, `prints`, `services`, `sports-events`, `stationery`, `studio`, `wall-art`, `wall-decor`, `wide-format-simple`

**Checking the open state.** Shopper 24 megamenus open on hover through theme JS, which adds `.show` to the `li.dropdown`. In a hidden or background browser tab the opacity transition freezes and `getComputedStyle` keeps reporting `opacity: 0`, so test `li.classList.contains('show')`, not the opacity. *Verified by query, 2026-09-30.*

### Simple dropdown (non-megamenu)

For single-column dropdowns, use `navigation/dropdown` — standard Bootstrap dropdown without the full-width card panel.

---

## 4. Theming System

### How theming works

Shopper uses a two-layer theming system:

1. **`style/*` snippets** — small snippets each containing a single value (color, size, weight, etc.). These are the source of truth for all theme values.
2. **`pages/custom.css`** — the CSS delivery page that outputs all theme-aware CSS. It includes `{% snippet 'style/custom.css' %}` plus a large block of CSS that references the style snippets inline via `{% snippet 'style/...' %}`.

### CSS delivery

- The CSS page at URL `/site/custom.css` is loaded in `html.head` via: `<link rel="stylesheet" href="/site/custom.css">`
- The snippet `style/custom.css` is **blank in the parent** — it is the stub where per-site custom CSS goes.
- **Child site: all CSS customisations go in the `style/custom.css` snippet override** — this is what gets injected into the CSS page.
- **Master parent (shopper24): CSS goes in the CMS page `custom.css`, never in the `style/custom.css` snippet**, which must stay empty on the parent because it is the stub children override.
- **The cascade runs the other way from what people expect.** The parent's `custom.css` page opens with `{% snippet 'style/custom.css' %}`, so a child's CSS is printed at the **top** of the served stylesheet and every parent rule comes after it. At equal specificity **the parent wins**. A child rule that restates a parent selector needs higher specificity (for example a leading `body`), `!important`, or a selector the parent does not use. New parent feature blocks belong at the end of the parent page. See § 18 and § 18.1. *Confirmed by Pixfizz and verified by reading source, 2026-09-19.*
- Do NOT write CSS inline in Liquid/HTML snippets.
- **`request.path` inside `style/custom.css` is the CSS request, not the page.** The stylesheet is Liquid-rendered, but it is its own request (`/site/custom.css`), so a page test on `request.path` there never matches a storefront page. Scope page-specific rules with `:has()` on something only that page renders, for example `body:has(.breadcrumb-item a[href="/site/shop/<collection path>"]) ...`. Template-level. *Verified in page on a child site, 2026-10-21.*

### Dark child sites: override the tokens, not just the background (2026-09-30)

Template-level (Shopper 24). *Stated as found during a dark child site build, 2026-09-30; color values read from the parent CSS. Not verified live.* The parent styles that tokens do not reach (checkout, modals, stepper, toggle, upload window, swatches, icons) are in § 18.2.

- A dark child site that overrides only `style/color-background` and `style/color-font` still ships the stock light-theme accents: cyan buttons (`#32c5ff`), black links (`#000`), red hovers (`#ff0000`), white option pills and orange pressed states (`#faa21b`). The parent's settings CSS prints after the child's `style/custom.css` with `!important`, so restating colors in CSS is not enough. Override the token snippets too: button, primary, link, nav hover, pill, badge, footer and the light background tokens (about 30 on one dark child site).
- **`.form-control { color: #111 }` is hard-coded in the parent `pages/custom.css`, not a token.** On any dark child, typed text in every form field (checkout included) is invisible until the child adds `html body .form-control { color: <light> !important }`. Candidate parent fix (not done): read it from `style/color-font`.
- Image-swatch option names carry an inline `style="color:#111111"` in the variant template, so a dark site needs `!important` to recolor them.
- Shared pxt tools (Live Finish and the custom design tools) take their ink from `--pxt-ink`; see `27_LIVE_FINISH_AND_3D_PREVIEWS.md` § 2.7.

### Sites meant to be cloned: pages read tokens, never hard-coded colors (2026-11-19)

Template-level (Shopper). On one school store audited for cloning to further schools, 13 Pages instances each hard-coded the school colors in their own `<style>` block and the site CSS asset repeated them, so every clone needed a find and replace in 15 places plus the `style/*` snippets. For any site meant to be cloned (school stores, franchise sites), pages read their colors from the `style/*` snippets (or one site CSS asset with `:root` variables) and the store name from `website/title`, so a clone changes a handful of snippet values and nothing else. *Found auditing a client site, 2026-11-19 (a recommendation, not a platform behavior).*

### Reading the brand color from JavaScript (2026-10-26)

The CSS variable `--primary` on `:root` is the Bootstrap default and does not follow the site's theme (it read `#ff6f61` on a child whose buttons are orange). A script that needs the brand color must read `getComputedStyle(document.querySelector('.btn-primary')).backgroundColor`. Template-level (Shopper 24). *Verified by query on two sites, 2026-10-26.*

### Style snippet inventory

**Colors:**
- `color-primary` — primary brand color (buttons, link hover) — default: `#faa21b`
- `color-secondary` — secondary / dark button color — default: `#2d2d2d`
- `color-secondary-50` — secondary at reduced opacity
- `color-button-bkg` — button background — default: `#32c5ff`
- `color-button-bkg-hover` — button background on hover
- `color-button-label` — button text — default: `#ffffff`
- `color-button-label-hover` — button text on hover
- `color-button-outline` — button border color
- `color-button-outline-hover` — button border on hover
- These button tokens also color the platform upload window's "This Device" button (`btn-primary`): background `color-button-bkg`, text `color-button-label`, hover `color-button-bkg-hover` / `color-button-label-hover`, border `color-button-outline`; `color-primary` drives the pressed state. Check label on background (and hover on hover) is at least 4.5:1 per site: a stock white label fails on light brand colors. Template-level. *Verified by query on three lab sites, 2026-11-04.* See `26_CUSTOM_DESIGN_TOOLS.md` § Open the platform upload dialog standalone.
- `color-font` — body text color
- `color-font-secondary` — secondary body text color
- `color-font-hover` — body text hover
- `color-footer` — footer background (`.bg-dark`) — default: `#2d2d2d`
- `color-highlight` — highlight/accent (used in photo prints UI)
- `color-highlight-light` — lighter version of highlight
- `color-background` — page background color
- `color-bg-v-light` — very light background for sections (`.bg-very-light`)
- `color-announcement-bar` — top bar background (`.bg-light`)
- `color-promotion-bar` — promotion bar background
- `color-promotion-text` — promotion bar text
- `color-pill-btn-outline` — outline color for pill/variant buttons
- `color-bullet-point` — bullet point color in lists
- `link-color` — default link color
- `link-hover-color` — link hover color
- `nav-hover-bkg-color` — nav link hover background (animated underline effect)
- `nav-hover-text-color` — nav link hover text
- `navbar-hover-text-color` — active nav item text color
- `badge-bkg-color` — badge background
- `badge-text-color` — badge text

**Fonts:**
- `fonts` — custom font-face declarations (if any)
- `custom-body-font` — font-family string when `font-body == 'custom'`
- `body-font-size` — default: `1rem`
- `body-font-weight` — default: `400`
- `nav-font-size` — default: `0.9rem`
- `nav-font-weight` — default: `400`

**Borders & radius:**
- `btn-border-radius` — standard button border radius — default: `6px`
- `btn-pill-border-radius` — pill/variant button radius — default: `6px`
- `btn-pill-bkg-color` — pill button background
- `btn-pill-bkg-color-hover` — pill button hover background
- `btn-pill-text-color` — pill button text
- `btn-pill-text-color-hover` — pill button hover text
- `content-border-radius` — cards/content border radius — default: `6px`
- `text-input-border-radius` — form input border radius — default: `6px`
- `var-img-border-radius` — variant image border radius
- `color-swatch-border-radius` — color swatch border radius
- `color-swatch-width` — color swatch width
- `pill-img-outline-width` — outline width on selected variant image

**Logo & footer:**
- `header/logo` — rendered logo element
- `header/logo-height-desktop` — logo height on desktop
- `header/logo-height-mobile` — logo height on mobile
- `footer/logo` — rendered footer logo
- `footer-color-background` — footer section background
- `footer-color-font` — footer text color
- `scroll-to-top-color-background` — scroll-to-top button background

---

### Read the brand color from `.btn-primary`, not `--primary` (2026-11-25)

**`--primary` is often not the brand color on a child site.** On Shopper 24 children the CSS variable `--primary` is frequently a leftover `#ff6f61` (coral) from the parent that no longer matches the branding; the real brand color is whatever the site gives Bootstrap's `.btn-primary`. A shared component that should pick up the brand color appends a hidden probe element with class `btn btn-primary`, reads its computed `background-color`, removes it straight away, and falls back to `--primary` only when that color is transparent or near white. Template-level (Shopper 24). *Verified by query on three client sites, 2026-11-25.*

### One radius across a site, studios and Live Finish included (2026-11-25)

**Corner radius comes from five places.** The four `style/*-radius` snippets, the site's `style/custom.css`, the shared `px-tool-theme` tokens (studios, Live Finish, 3D previews), and hardcoded parent CSS (delivery box 12/16 px, option images 6/5 px, account pages 14/18 px). Changing the snippets alone leaves studios and Live Finish on 8/10/999/20 px.

- Studios, Live Finish (`.lf-stage` carries `.pxt`) and shadow-root tools such as Custom Sized Prints follow one override in `style/custom.css`: `.pxt { --pxt-radius: X; --pxt-radius-sm: X; --pxt-radius-btn: X; --pxt-radius-pill: X; --pxt-radius-modal: X; }`. The theme declares its tokens in `:where(.pxt)`, so plain `.pxt` wins, and custom properties inherit into shadow roots. A shadow-root tool takes radius and color from tokens, but its `text-transform` and `font-weight` cannot be set from the page.
- Do not round `.lf-print` / `.lf-face`: that is the product face rendering.
- **No visible hover on buttons:** check `style/color-button-bkg-hover`; when it equals `style/color-button-bkg` there is no hover.

Template-level (Shopper 24) plus platform (`px-tool-theme`). *Verified live on a client site, 2026-11-25.*

## 5. Admin Checklist System

### How it works

Each checklist key is a snippet at `admin/checklist/<key-name>`. The snippet contains a plain text value (e.g. `TRUE`, `FALSE`, a color, a domain name, or blank). The layout and other snippets `{% capture %}` these snippets and branch logic based on the value.

**Convention:**
- Boolean flags: `TRUE` or blank (blank = false/disabled)
- `FALSE` is also used explicitly in some cases
- Non-boolean settings contain the actual value (color hex, domain, font name, etc.)

### Value-bearing checklists — never assume boolean

Many checklist snippets hold a value the parent **interpolates directly**.
Overwriting one with `TRUE` does not disable a feature; it produces a
render-time failure. `cart-icon` set to `TRUE` resolves
`{% snippet 'icons/' + value + '.svg' %}` to `icons/TRUE.svg`, and because the
header renders on every page the whole site goes down with
`Liquid error: Snippet not found`.

Known value-bearing keys: `cart-icon`, `user-icon`, `font-body`
(`avenir` / `lato` / `open-sans` / `custom`), `header-logo-position`
(`LEFT` / `CENTER`), `gallery-thumb-position`, `align-collection-card`,
`align-collection-title`, `variant_columns` (`col-md-6`),
`variant_columns_mobile`, `country-filter` (`United States`),
`description-position`, `pricing-tab-position`, `upload-btn-style`.

**Rules when editing checklists on an existing site:**

1. **Read the seed value first.** Never assume a key is a boolean.
2. **Preserve the site's own vocabulary** — value type *and* token case. A site
   using `FALSE` (not blank) for off, and `LEFT` (not `left`), must keep both.
   Comparisons against `'TRUE'` are case-sensitive.
3. **Override only where the build genuinely requires it.** On one rebuild, 14
   of 26 changed checklists were reverted as unnecessary; every one had been an
   unforced risk.
4. **Capture cleanly.** A `{% capture %}` of a checklist snippet includes
   surrounding newlines and indentation. Always `| strip` (and `| upcase` where
   case is uncertain) before comparing, or every comparison silently falls
   through to the default.

**Token sets for radio-type keys.** The storefront compares exact tokens, and the `setup/*` pages write them. The `manage/*` pages wrote the human label instead for every key below, so a value such as `Version 2` or `mm/dd/yyyy (US)` found on a site is a manage/* write that the storefront does not recognize (see § 15). *Verified by reading source, shopper24 backup 2026-09-28; label values found on live sites by query, 2026-09-30.*

| Key | Tokens the code compares (setup/* writes) | Label manage/* wrote |
|---|---|---|
| `align-collection-card` | `LEFT`, `CENTER` | Left Align, Center Align |
| `align-collection-title` | `LEFT`, `CENTER` (code tests `CENTER`, or `TRUE`) | Left Align, Center Align |
| `checkout-column-positions` | `LEFT`, `RIGHT` | Order Summary on left/right |
| `collection-card-shadow` | `TRUE`, `FALSE` | Shadow, No Shadow |
| `date-format` | `MM`, `DD` | mm/dd/yyyy (US), dd/mm/yyyy |
| `description-position` | `ABOVE`, `BELOW` | Above Fold, Below Fold |
| `font-body` | `avenir`, `lato`, `open-sans`, `custom` | Avenir, Lato, Open Sans, Custom |
| `gallery-thumb-position` | `BOTTOM`, `LEFT` | Bottom, Left |
| `gallery_version` | `v1`, `v2` | Version 1, Version 2 |
| `account_saved_projects_version` | `v1`, `v2` | Version 1, Version 2 |
| `payment-gateway` | `stripe`, `square`, `authorizedotnet`, `braintree`, `bridgepay`, `paypal`, `other` | Stripe, Square, Authorize.net, ... |
| `pricing-display` | `PRODUCT`, `CART`, `BOTH` | Below Product Name Only, Add to Cart Button Only, Both Locations |
| `pricing-tab-position` | `Header`, `Footer` | Header Tabs, Footer Accordion Tabs |
| `prints-autoselect` | `true`, `false` (code tests `false`) | Select All, Do Not Select |
| `bullet-point-style` | `disc`, `circle`, `square` (a CSS value) | Disc, Circle, Square |
| `variant_columns` | `col-md-6`, `col-md-4`, `col-md-3`, `col-md-2` | 2 per row, 3 per row, ... |
| `variant_columns_mobile` | `col-6`, `col-4`, `col-3`, `col-2` | 2 per row, 3 per row, ... |

**Rule:** the value written to a checklist snippet must be the exact token the storefront code compares, matching case; a label is display only. Every admin control must write the snippet the storefront reads, so grep the template for the key before shipping a control.

**`custom-X-page` flags against an empty target snippet.** A key such as
`admin/checklist/custom-faq-page` set to `TRUE` with an empty `website/faq_page`
renders a blank page with no error. Worth checking on any site you touch — it is
frequently pre-existing rather than introduced.

### Full checklist key inventory

#### Navigation & Header
| Key | Values / Notes |
|---|---|
| `header-logo-position` | `LEFT` = style1; `CENTER` (default) = style3; `CUSTOM` = conditional |
| `top-promotion-bar` | `TRUE` = show promotion bar above nav; text in `header/promotion` |
| `bottom-promotion-bar` | Intended to show a promotion bar below the nav, but **no layout includes `header/bottom-promotion-bar`**, so the setting does nothing (Corrected 2026-10-06; verified by reading source, shopper24 backup 2026-09-28) |
| `back-to-top` | `TRUE` = show scroll-to-top button |
| `search` | `TRUE` = show search icon in nav |
| `cart-icon` | Controls cart icon style (see icon variants below) |
| `user-icon` | Controls user icon style (see icon variants below) |

**Cart icon style options:**
`bag-outline`, `bag-outline-thin`, `bag-solid`, `basket-outline`, `basket-outline-thin`, `basket-solid`, `cart-outline`, `cart-outline-thin`, `cart-sharp-outline`, `cart-sharp-outline-thin`, `cart-sharp-solid`, `cart-solid`

**User icon style options:**
`user-circle-outline`, `user-circle-outline-thin`, `user-circle-solid`, `user-outline`, `user-outline-thin`, `user-person-outline`, `user-person-outline-thin`, `user-person-solid`, `user-sharp-outline`, `user-sharp-outline-thin`, `user-sharp-solid`, `user-solid`

#### Cart Behavior
| Key | Values / Notes |
|---|---|
| `cart-editable-options` | `TRUE` = options editable directly in cart |
| `cart-note` | `TRUE` = show order note field in cart |
| `cart-show-text-options` | `TRUE` = show text options in cart display |
| `cart-top-continue-shopping-link` | `TRUE` = show "continue shopping" link |
| `hide-coupon-form-cart` | `TRUE` = hide promo code input in cart |
| `hide_pricing_cart` | `TRUE` = hide pricing in cart |
| `activate-cart-cross-sell-section` | `TRUE` = enable cross-sell section in cart |
| `activate-cart-product-url-path` | Controls product URL path in cart |
| `hide-template-options-from-cart` | `TRUE` = hide template options from cart display |

#### Checkout Policy
| Key | Values / Notes |
|---|---|
| `clean-checkout` | `TRUE` = suppress nav links (logo + cart only) |
| `guest-checkout` | `TRUE` = allow guest checkout (default: `TRUE`) |
| `disable-delivery` | `TRUE` = disable delivery option |
| `default-delivery-option` | Preselects a delivery method on `/site/checkout`. Accepted values are **`public`** (in-store pickup), **`private`** (deliver to my address) and `none` (nothing preselected, the parent default) — see §17 |
| `display-shipping-options` | `TRUE` = show shipping options |
| `disable-user-registration` | `TRUE` = hides only the New Customer column on `/site/login`; the registration forms in `account/login-form`, `checkout/login-form` and the anonymous checkout step still render, so it is not a gate on its own (verified by reading source, 2026-10-20). Approved-users-only checkout: `21_SHOPPER_CHECKOUT_POLICY.md` § Restricting checkout to approved users |
| `checkout-disclaimer` | `TRUE` = show checkout disclaimer text |
| `checkout-rush` | `TRUE` = enable rush delivery option |
| `checkout-rush-special` | `TRUE` = enable special rush option |
| `checkout-rush-style` | Rush control style: blank (default) = radios, `DROPDOWN` = a select. Use `DROPDOWN`: the radio style loses the visible choice after the autosubmit re-render (see `21_SHOPPER_CHECKOUT_POLICY.md`). *Verified by reading source, 2026-10-10.* |
| `checkout-column-positions` | Checkout column order: `LEFT` or `RIGHT` |
| `cash-on-delivery` | `TRUE` = enable cash on delivery |
| `pay-in-store` | `TRUE` = enable pay in store |
| `pickup-in-store` | `TRUE` = enable pickup in store |
| `dont-require-pickup-contact-details` | `TRUE` = skip contact details for pickup |
| `pickup-phone-not-required` | `TRUE` = pickup orders can check out with no phone number; the contact block still shows. Storefront Settings: "Do NOT Require phone number for pickup contact" |
| `autofill-pickup-phone` | `TRUE` = when the cart is pickup, has no phone and the signed-in user has one, writes `user.telephone` to `cart.telephone`. No Storefront Settings toggle. See `21_SHOPPER_CHECKOUT_POLICY.md` § Pickup contact phone. *Verified by reading source, 2026-10-15.* |
| `note-contact-details-required` | `TRUE` = mark contact details as required |
| `require-billing-address` | `TRUE` = require billing address |
| `require-billing-address-company` | `TRUE` = require company name in billing |
| `require-last-name` | `TRUE` = require last name at checkout |
| `require-telephone` | `TRUE` = require telephone at checkout |
| `require-telephone-registration` | `TRUE` = require telephone at registration |
| `input-public-address` | Public/system address for digital-only orders |
| `billing-address-state-global` | `TRUE` = show state field globally |
| `minimum-charge` | Minimum order charge amount |
| `max-cart-total-pay-in-store` | Maximum cart total for pay in store. Number only, inclusive, blank = no limit. See `21_SHOPPER_CHECKOUT_POLICY.md` |
| `confirm-start-date` | `TRUE` = require start date confirmation |
| `confirm_start_date_label` | Label for start date field |
| `confirm-with-invoice` | `TRUE` = offer the Invoice method only to users whose `user.category` is `invoice`; it does not enable invoice for everyone (Corrected 2026-10-17: was "confirm order with invoice"). Pro Portal users (`pro-portal` TRUE and the brand collection has `custom.pro_portal`) get Invoice as their only method. The method posts to `/site/payment_success?manual_order=e` with `cart[custom][pay_in_store] = invoice`. Such orders land in Pending (no production, Order Pending email) unless Auto Confirm Orders is on for the site (Super Admin). *Verified by reading source, 2026-10-14.* |
| `payment-link` | `TRUE` = enable payment link option |
| `payment-gateway` | Active gateway: `stripe`, `square`, `authorizedotnet`, `braintree`, `bridgepay`, `paypal`, `other`; default `stripe` (Corrected 2026-10-06: the token is `authorizedotnet`, not `authorize.net`). These six have on-page checkout forms; any other gateway is `other` and goes through the platform `cart_payment` redirect (one client site runs `payu_latam` this way; whether every redirect gateway works through `other` is not verified). The gateway the site actually charges through is set in Super Admin, website form, `website[gateway]` (no payment screen in the site admin); the full platform list is in `21_SHOPPER_CHECKOUT_POLICY.md` § Payment Gateway Notes. *Verified by reading the admin page, 2026-11-17.* |
| `digital-only-delivery` | `TRUE` = enable digital-only delivery mode |
| `proof-order-checkout` | `TRUE` = enable proof before checkout |
| `promocode-checkout` | `TRUE` = show promo code at checkout |
| `hide-film-order-checkout` | `TRUE` = hide film processing at checkout |
| `film-order-drop-off-id` | Film drop-off location ID |
| `film-order-drop-off-id-label` | Label for film drop-off field |
| `enable-film-mailer-label` | `TRUE` = enable film mailer label printing |
| `custom_checkout_condition` | Custom checkout condition logic |
| `custom_checkout_logic` | Custom checkout logic |

#### Kiosk Mode
| Key | Values / Notes |
|---|---|
| `kiosk-mode-enabled` | `TRUE` = enable kiosk mode |
| `kiosk-mode-domain` | Alternate domain for kiosk detection |
| `kiosk-pay-in-store-only` | `TRUE` = restrict pay-in-store to kiosk only |
| `kiosk-remove-captcha` | `TRUE` = remove CAPTCHA in kiosk mode |
| `kiosk-tip-enabled` | `TRUE` = show the associate tip panel at kiosk checkout (`kiosk/associate-tip`, see `21_SHOPPER_CHECKOUT_POLICY.md`) |
| `kiosk-tip-fixed-below` | Cart subtotal below which the tip tiles are fixed amounts rather than percentages |

**Kiosk captcha is per-subdomain.** Kiosk mode usually runs on its own subdomain (`kiosk-mode-domain`). CAPTCHA configuration does not carry across from the main storefront to the kiosk subdomain — captcha must be removed/configured on the kiosk subdomain specifically (e.g. `kiosk-remove-captcha` set on the kiosk site). Symptom if missed: customers hit a CAPTCHA on the kiosk that the main storefront does not show.

#### Product Display
| Key | Values / Notes |
|---|---|
| `pricing-display` | Where the price shows: `PRODUCT`, `CART` or `BOTH` |
| `pricing-tab-position` | Position of pricing tab: `Header` or `Footer` |
| `description-position` | Position of product description: `ABOVE` or `BELOW` |
| `collection-description-position` | Position of collection description |
| `align-collection-card` | Card alignment in collection |
| `align-collection-card-center` | Center-align collection cards |
| `align-collection-card-left` | Left-align collection cards |
| `align-collection-title` | Title alignment in collection |
| `collection-card-shadow` | `TRUE` = add shadow to collection cards |
| `variant_columns` | Number of variant columns (desktop) |
| `variant_columns_mobile` | Number of variant columns (mobile) |
| `upload-btn-style` | Upload button style variant |
| `display-color-palette` | `TRUE` = show color palette option |
| `hide-color-label` | `TRUE` = hide color label |
| `bullet-point-style` | List bullet style (disc, circle, etc.) |
| `pill-btn-outline` | `TRUE` = use pill/outline button style |
| `display-print-original-filename` | `TRUE` = show original filename for prints |

#### Photo Prints
| Key | Values / Notes |
|---|---|
| `prints-autoselect` | `true` / `false`, lowercase; the code tests `false` (Corrected 2026-10-06: previously listed as `TRUE` = auto-select first print size) |
| `prints-thumbnails` | `TRUE` = show print thumbnails |
| `prints-thumbnails-crop` | `TRUE` = crop thumbnails |
| `prints-thumbnails-photo` | `TRUE` = show photo thumbnails |
| `enable-image-filters-image-upload` | `TRUE` = enable image filters for upload options |
| `enable-image-color-image-upload` | `TRUE` = enable color adjustment for upload options |
| `enable-image-filters-photo-prints` | `TRUE` = enable filters for photo prints |
| `enable-image-color-photo-prints` | `TRUE` = enable color adjustment for photo prints |

#### Print Product Sizes
Standard prints: `product-print-3x5`, `4x5`, `4x6`, `4x8`, `5x5`, `5x7`, `6x8`, `6x9`, `8x8`, `8x10`, `10x10`, `10x13`, `10x15`, `11x14`, `12x12`, `product-print-no-bleed`

Enlargements/large format: `product-enlargements-bleed-1-8`, `product-enlargements-no-bleed`, `product-large-16x16`, `16x20`, `16x24`, `18x24`, `20x20`, `20x30`, `24x24`, `24x30`, `24x36`, `30x40`, `40x60`

#### Fonts
| Key | Values / Notes |
|---|---|
| `font-body` | `lato`, `open-sans`, `avenir`, `custom` — default: `avenir` |
| `font-lato` | Lato font activation flag |
| `font-open-sans` | Open Sans font activation flag |

#### Account & User
| Key | Values / Notes |
|---|---|
| `home-page-login-form` | `TRUE` = whole-site login gate for anonymous visitors, on every page (not only the home page). Breaks password reset unless the site overrides `account/home-login-form`; see § 14 Whole-site login gate. *Corrected 2026-10-29: was "show login gate on home page".* |
| `account_nav_version` | Account navigation version |
| `account_saved_projects_version` | Saved projects version: `v1` or `v2` |
| `account_saved_projects_view` | Default view for saved projects |
| `hide-saved-projects` | `TRUE` = hide saved projects from account |
| `hide-galleries` | `TRUE` = hide galleries from account |
| `hide-personal-dates` | `TRUE` = hide personal dates |
| `gallery_version` | Gallery version: `v1` or `v2` |
| `gallery_tile_layout` | Gallery tile layout style |
| `gallery-thumb-position` | Gallery thumbnail position |
| `gallery-download` | `TRUE` = enable gallery download |
| `gallery-image-download` | `TRUE` = enable individual image download |
| `gallery-image-filename` | `TRUE` = show image filename in gallery |
| `gallery-order-prints` | `TRUE` = enable order prints from gallery |
| `custom-registration` | `TRUE` = use custom registration form |
| `account-v2` | `TRUE` = account v2 pages. Blank on the parent, so a new child starts on v1. Not enough on its own: see § 19 *Switching a site to account v2* |
| `account-v2-dashboard`, `-projects`, `-carts`, `-orders`, `-galleries`, `-dates`, `-addresses`, `-info` | `TRUE` on every v2 site (one key per account page) |
| `account-v2-dashboard-layout` | `two-col` on the v2 sites checked (2026-11-06) |
| `multiple-personal-calendars` | `TRUE` = allow multiple personal calendars |

#### Integrations
| Key | Values / Notes |
|---|---|
| `setup-google-tag-manager` | GTM container ID |
| `activate-klaviyo` | `TRUE` = load Klaviyo (see § 20.1) |
| `activate-constant-contact` | `TRUE` = enable Constant Contact |
| `activate-stamped` | `TRUE` = enable Stamped.io reviews |
| `activate-shareme` | `TRUE` = enable ShareMe chat |
| `activate-google-reviews-ai-widget-domain` | `TRUE` = enable Google AI reviews widget |
| `google-reviews-ai-widget-domain` | Domain for Google reviews widget |
| `activate-contributions` | `TRUE` = enable contributions feature |
| `activate-group-projects` | `TRUE` = enable group projects |
| `activate-free-shipping-progress-bar` | `TRUE` = enable free shipping progress bar |
| `pixfizz-ai-chatbot` | `TRUE` = enable Pixfizz AI chatbot |
| `pixfizz-ai-chatbot-admin-only` | `TRUE` = show chatbot to admins only |
| `activate-vat-rate` | `TRUE` = show a VAT line at checkout (needs `vat-rate`; see § 17 VAT line) |

#### SEO & Metadata
| Key | Values / Notes |
|---|---|
| `no-index` | `TRUE` = add noindex to entire site |
| `seo-tdks` | SEO title/description/keywords settings |
| `update-website-title` | Website title |
| `update-website-description` | Website description |
| `update-website-domain` | Website domain |
| `update-website-logo` | Website logo asset |
| `update-branding-design-tool` | Branding in design tool |
| `schema_loop_all_products` | `TRUE` = include all products in schema |

#### Content & Pages
| Key | Values / Notes |
|---|---|
| `blog` | `TRUE` = enable blog section |
| `custom-blog-page` | `TRUE` = use custom blog page |
| `custom-blog-post` | `TRUE` = use custom blog post template |
| `custom-home-page` | `TRUE` = use custom home page |
| `custom-contact-page` | `TRUE` = use custom contact page |
| `custom-faq-page` | `TRUE` = use custom FAQ page |
| `custom-terms-page` | `TRUE` = use custom terms page |
| `gdpr-banner` | `TRUE` = show GDPR cookie banner |
| `hide-contact-business-page` | `TRUE` = hide contact on business pages |
| `hide-contact-service-page` | `TRUE` = hide contact on service pages |
| `date-format` | Date display format: `MM` (month first) or `DD` |
| `country-filter` | Country filter for the address form: newline-separated country names exactly as the platform names them, blank = every country. Filters only (see § 17 One address form) |
| `filters-sticky` | `TRUE` = sticky collection filters |

---

## 6. Snippet Namespace Conventions

Shopper uses a consistent `namespace/name` path convention. In the file system, `/` is stored as `__`.

| Namespace | Purpose |
|---|---|
| `admin/checklist/` | Feature flags and config values |
| `admin/forms/` | Admin form components |
| `checkout/` | Checkout-specific components |
| `collection/` | Collection/shop page components |
| `email-notifications/` | Legacy email template components |
| `email-shopper/` | Current Shopper email templates |
| `footer/` | Footer sub-components |
| `header/` | Header sub-components (logo, promotion bars) |
| `helpers/` | Utility snippets (e.g. `helpers/is-kiosk-mode`) |
| `icons/` | SVG icon snippets |
| `integrations/` | Third-party integration scripts |
| `modals/` | Modal dialogs |
| `navigation/` | Nav components |
| `navigation/megamenu/` | Individual megamenu panels |
| `product/` | Product page components |
| `product/cards/` | Product card variants |
| `product/details/` | Product detail components |
| `sections/custom/` | One-off custom sections |
| `sections/dynamic/` | Dynamic/AJAX sections |
| `sections/static/` | Reusable static sections |
| `services/` | Services page components |
| `services/cards/` | Service card variants |
| `social-media/` | Social media URLs and OG tags |
| `style/` | Theme variable snippets |
| `website/` | Site-level data (contact info, title, etc.) |
| `website/contact/` | Contact detail snippets |

---

## 7. Website Contact & Data Snippets

These snippets store site-specific content that varies per client:

- `website/title` — site name
- `website/description` — meta description
- `website/brand` — brand name (used in footer copyright). The parent-rendered Terms and Shipping pages and the services heading print the company name as `{{ website.title }}`, the platform **Website title** setting (Settings > General, `/site/<site>/admin/site/index`, field `website[title]`), not this snippet, so setting `website/brand` alone leaves the old or blank name there. *Verified by reading the Shopper 24 parent backup, 2026-11-02, and by use on client sites, 2026-11-03.* Write route: `61_PIXFIZZ_API.md` § 13h.
- `website/contact/support-telephone`
- `website/contact/support-telephone-label`
- `website/contact/support-email-address`
- `website/contact/support-hours`
- `website/contact/support-text`
- `website/contact/address`
- `website/contact/city`, `city-state`, `state`, `zip-code`
- `website/contact/location`
- `website/contact/title`, `meta_title`, `meta_description`
- `website/contact/faq_path`
- `website/contact/geo-location`, `geo-map`: on `pages/contact-us`, `website/contact/location` renders full width under the form (`col-12 mt-10`) and is the place for a Google Maps embed iframe; `geo-location` is the href of the "Find Us" address link; `geo-map` is read by nothing on that page. *Verified by reading source, 2026-10-12.*
- `website/contact/services-telephone`, `services-telephone-label`
- `website/contact/sla-note`
- `website/google-review-link`: **not read by the reviews widget.** The widget reads `admin/checklist/google-review-link`; the manage/store "Google Review Link" field wrote this `website/` key (Corrected 2026-10-06; verified by reading source, 2026-09-30)
- `website/gtag` — Google Analytics 4 tag ID
- `website/meta-pixel` — Facebook Pixel ID
- **Google Ads conversion tracking:** there is no dedicated built-in preset or snippet for a Google Ads conversion tag in Shopper (only GTM, GA4, and Meta Pixel exist). Deploy the Google Ads site tag (`AW-...`) and the purchase conversion event through GTM using the existing `setup-google-tag-manager` key (conversion linker + conversion action tag + thank-you-page event). A hardcoded gtag conversion snippet, if used instead, is site-specific code with no checklist key reserved for it.
- `website/px-subdomain` — Pixfizz subdomain
- `website/film-delivery-address` — for film mail-in orders
- `website/trust-badges` — trust badge images
- `website/current-promotions`: promotional content. On the parent it holds hard-coded 2024 sale HTML: do not reuse it
- Store address: the address keys are `website/contact/address`, `city`, `state`, `zip-code`, and the info bar location reads `admin/checklist/menubar-location`. `website/contact/store-location` (written by manage/store "Store Location") is read by nothing
- `website/sitewide-promotion` — sitewide promo text

---

## 8. Footer Structure

The footer (`snippets/footer`) has two sections:

**Top section** (`py-6 py-md-12 border-bottom border-gray-700`):
- Newsletter signup (hidden by default). The footer newsletter form is a hidden placeholder and does not subscribe anyone to Klaviyo (see § 20.1)
- 4-column grid: logo + social links | support (phone/email/hours) | resources (Contact, FAQs, Shipping, Order Status) | company (Our Story, Blog if enabled)

**Bottom bar** (`py-3 bg-dark`):
- Copyright line using `website/brand`
- "Powered by Pixfizz" logo (desktop only)
- Terms & Privacy + Sitemap links
- Payment logos: Mastercard, Visa, AMEX

Footer background: `style/color-footer` (`.bg-dark`) and `style/footer-color-background`. Social icons only render if their `social-media/<platform>` snippet is non-blank.

---

## 9. HTML Head (`html.head`)

Key elements in order:

1. GTM script (if `integrations/google/tag-manager` set)
2. GA4 gtag (if `website/gtag` set)
3. Facebook Pixel (if `website/meta-pixel` set)
4. Pixfizz CMS JS (`cms.js`) + CSS (`cms.css`) via `pixfizz_asset_url`
5. Prefetch for editor assets
6. Stamped.io script (if API key set)
7. Theme CSS: `flickity-fade.css`, `jquery.fancybox.min.css`, `flickity.min.css`, `vs2015.css`, `simplebar.min.css`, `theme.min.css`, `px-shopper.css`, `feather.css`
8. Custom CSS: `<link rel="stylesheet" href="/site/custom.css">`
9. Title, meta description
10. Open Graph tags (`social-media/open-graph`)
11. Canonical URL
12. Favicon
13. No-index if `admin/checklist/no-index == 'TRUE'`
14. Ahrefs script, custom links
15. Fonts (Google Fonts for Lato/Open Sans; custom via `style/fonts`)

**The favicon is the site asset named exactly `favicon.png`.** `html.head` emits one icon link, pointing at that asset served as a 96px WebP (`.../thumbnail/96/-/format/webp/~/favicon.png`). An icon uploaded under any other name (for example `brand-favicon-512.png` or `apple-touch-icon.png`) is referenced by nothing, and the site keeps showing the default icon. Every site build ships a 512x512 transparent PNG of the brand mark named `favicon.png` (Website > Assets), and the install steps say so. After upload, check that the icon link in the live head points at the new file. Template-level (Shopper 24). *Verified by query (live DOM on a child site), 2026-09-25.*

**A child-level `favicon.png` takes over from the inherited one within about a minute, with nothing removed first** (Corrected 2026-10-17: this was listed as not verified; verified live on a child site, 2026-10-11). A child with no asset named exactly `favicon.png` inherits the parent default (a white "C" on a blue circle), so the site looks branded everywhere except the browser tab. Check logged out: the head `<link rel="icon">` href must not contain `vwjhuVAjc2Dw74UZ`, the token of the inherited default (`curl -s https://yoursite.pixfizz.com/ | grep -o '<link rel="icon"[^>]*>'`). Build the icon from the live brand mark, not an old logo file, and check it at 16 and 32 px before upload. The launch gate is in `80_ONBOARDING.md` § Pre-Launch Handoff Checklist.

**The social sharing image is the asset named `og-preview-image.jpg`**, which `setup/seo` uploads. The manage/seo "Social sharing image" control uploaded an asset named `social-media/open-graph`, which the head never reads. Template-level. *Verified by reading source, shopper24 backup 2026-09-28.*

**Every child needs its own `og-preview-image.jpg` (2026-11-06).** Template-level (Shopper 24, `html.head` and `social-media/open-graph`). *Verified by reading source on the Shopper 24 parent and on a child site, 2026-11-06.*
- Link previews (Slack, iMessage, Facebook, WhatsApp) take `og:image` from the asset `og-preview-image.jpg` on the home page and on every Pages instance and other non-product page. Product pages use the design preview; `/site/shop/` pages use the collection image (below).
- **A child without its own copy inherits the parent's**, a stock vintage camera photo, so every shared link from that site shows the camera. Assets inherit parent to child (`13_TEMPLATE_BOUNDARIES.md`).
- **Fix per site, no snippet change:** upload a 1200 x 630 JPG named exactly `og-preview-image.jpg` to the child's Assets; it shadows the parent's. At least the site logo on the brand background; better, logo, site name, one line and a brand photo. Keep it evergreen (no dates or seasonal deadlines). The name must stay `.jpg`, because the snippet asks for that name.
- Add it to every launch checklist and storefront audit next to `favicon.png`. Social platforms cache previews: re-scrape (for example Facebook's Sharing Debugger) or wait after changing it.
- **On Pages instances `og:title` is the site title, not the page title** (`page.assigns['pages']` is empty there). Not changed on the parent.

**On a collection page the collection image is also the `og:image`.** The collection's image (`theme_category[asset_name]`) is emitted as the page's `og:image`, so an AVIF collection image becomes an AVIF `og:image`, which most link-preview crawlers do not show. Use JPG or WebP for the image of any collection that will be shared on social media. Template-level. *Verified by reading the live head, 2026-10-10.*

**Sitewide fonts or head tags on a child go in `integrations/custom-links`.** The parent snippet is empty and renders in the head of every page. Override it on the child and put the Google Fonts `<link>` (or any other head tag) there. Do not load fonts inside one page snippet: a font loaded only in `website/homepage` leaves every other page on system fonts. Template-level (Shopper 24). *Verified live on home, about, shop, a Pages instance and contact, 2026-10-12.*

---

## 10. Key Page Inventory

All pages live at `/site/<url>`.

**Account:** `account`, `account-address`, `account-address-edit`, `account-address-new`, `account-carts`, `account-galleries`, `account-galleries/gallery?gallery=<id>`, `account-orders`, `account-orders/details`, `account-personal-calendars`, `account-personal-dates`, `account-personal-info`, `account-saved-projects`

The account gallery page is `/site/account-galleries/gallery?gallery=<id>` (it redirects to `/site/account/galleries/gallery?gallery=<id>`); `/site/account-galleries/<id>` is 404. *Verified by query on the headline demo site, 2026-11-06.*

**Commerce:** `cart`, `checkout`, `checkout2`, `checkout-order`, `checkout-print`, `confirm`, `thank-you`, `payment_success`, `payment_failed`, `payment-link`, `draft-order/<order_id>`, `group_order_success`, `add-to-cart`

**Shop/Products:** `shop`, `shop/<collection>` (1–3 levels), `product/<path>` (1–3 collection levels + url-path), `photo-prints`, `prints`, `productview`, `project-edit`, `promotions`

**Auth:** `login`, `login-checkout`, `login/email-sent`, `password-reset`, `reset`

The parent page `password-reset` (`/site/password-reset`, the page the reset email links to) is a parent Page, not a snippet, so a child cannot override it. Until 2026-11-24 it had hardcoded English placeholders and button and no heading; since then the parent carries a heading, one help line, and `t: ns: 'account'` on both placeholders and the button, so translated sites show their language. English output is unchanged. *Verified live, 2026-11-24.*

**Content:** `__home` (home page), `blog`, `blog/<post>`, `contact-us`, `contact-thankyou`, `faq`, `shipping-and-returns`, `terms-conditions-privacy`, `our-work`, `sections-gallery`, `services`, `services/<path>`, `business`, `business/<path>`, `gallery-shop`, `gallery-shop/<gallery>`, `sitemap`, `404`

**Special:** `custom.css` (CSS delivery), `editor-scripts.js`, `editor.css`, `robots.txt`, `feed/products.xml`, `feed/products-custom.xml`, `search/index.json`, `search/worker.js`, `order-management`, `setup/*` (admin setup wizard). *Updated 2026-11-21:* the parent page `search/index.json` was renamed `search/index-unused.json` (it still renders on children), `/site/search/index.json` now returns 404, and `search/worker.js` reads the platform route `/feed/products.json` instead (§ 17, *Site search reads the product feed*). *Verified by query, 2026-11-17.*

On a Shopper 24 child, `/site/editor-scripts.js` serves the parent's `editor/scripts.js` (a cart-click analytics block of about 72 lines) followed by the child's override, with CRLF line endings. To compare a release with its build, strip `\r`, start at the child's first line, then compare. *Verified by query, 2026-11-24.*

**Not routes:** `/site/register` and `/site/search` return 404 (also on the demo site). Registration is part of `/site/login`; search is the `#modalSearch` fly-out. *Verified by query, 2026-11-18.*

**Generic catch-alls:** `-page-path-1`, `-page-path-1/-page-path-2`, `-page-path-1/-page-path-2/-page-path-3`

**`add-to-cart` renders inside the site layout.** The backup YAML for `pages/add-to-cart` says `layout_name: -1`, but the live page is served at `/site/add-to-cart` with the full layout (header, footer, cart modal); `/add-to-cart` without `/site/` is a 404. A full-screen overlay on that page (the add-to-cart loader) needs `position: fixed` and a high `z-index`, or positioned layout sections paint over it. A child page with the same path in admin may not be the one served: check the live `/site/add-to-cart` before editing a child copy. Template-level (Shopper 24). *Verified by query on two sites, 2026-10-28.*

**`project-edit` (the edit-from-cart page).** The shopper24 Pages entry "Edit Project" renders `section.project-edit > .row > .col-12 > .row` with a `.col-md-6` gallery column (`product/gallery/standard`) and a `.col-md-6.pl-lg-10` column holding `form#project_update` with `product/px-options`. Every template option renders there as `px-option[code="<code>"]`, hidden ones included, so `px-option[code="px_mount"]` reliably marks a line made with a Pixfizz custom tool. Since 2026-10-27 the parent page carries one style block: when the row holds `px-option[code="px_mount"]`, the gallery column is hidden and the form column takes 100% (15px left padding, matching the header frame), so a tool needs no edit-page layout code of its own. Tools still mounted from an older option code (not `px_mount`) do not get this; move them to `px_mount`. Template-level (Shopper 24). *Verified by query, 2026-10-27.*

---

## 11. Email Templates

Two parallel systems exist. The current system is `email-shopper/`.

**Templates:**
- `email-shopper/templates/abandoned-cart`
- `email-shopper/templates/order-confirmed`
- `email-shopper/templates/order-draft`
- `email-shopper/templates/order-shipped`
- `email-shopper/templates/password-reset`
- `email-shopper/templates/user-signup`

**Style sub-snippets:** `email-shopper/style/background-light`, `brand-color`, `muted-color`, `text-color`

**Layout components:** `email-shopper/layout`, `header`, `logo`, `banner`, `trust-block`, `social-links`

> Email templates run outside the storefront session. Project previews in email require `share: orderline.project.share_code`. See `40_PLAYBOOK.md`.

**Current state (2026-10-06).** The 14 notification templates are per site and not inherited, and from 2026-10-03 the supported setup is the **email kit** (`email-kit/*` on shopper24), which keeps each site's template bodies to one line calling parent snippets. The kit, its cart reminder settings and how templates behave in admin are in `32_ORDER_LIFECYCLE.md`; Liquid rules for email context are in `50_LIQUID_REFERENCE.md`. Emails use the asset `logo.png`; the `email-logo.png` uploaded by manage/branding and manage/emails is read by no email template. Inline SVG (`icons/*.svg`) does not render in Gmail or Outlook, so use PNG. *Verified by reading source and by query, 2026-09-30 and 2026-10-03.*

**Email kit logo: a PNG asset named `email-logo.png`.** `email-kit/brand/logo` uses `asset_url` of `email-logo.png`, falling back to `logo.png` (ignored when that resolves to the shopper24 parent's asset). Any other logo name, or an SVG logo, gives a header with the store name in text only; mail clients do not show SVG reliably anyway. Standard for every kit switch: upload a transparent PNG about 960 px wide as `email-logo.png` on the child site. The width in the email is `email-kit/settings/logo-width` (default 160). Template-level (Shopper 24 email kit). *Verified by reading source (shopper24), 2026-10-23.*

**Old default bodies print every option; the kit filters them.** A site still on the old platform default notification bodies prints every template option and variant on the order email: empty print-file rows, hidden variants and zero quantities. The kit's line (`email-kit/parts/line` with `checkout/orderline-pieces`) hides upload options, `hide_from_cart` options, blank values and `db:` values, and prints the quantity and product as `6 x <product>`. So a custom tool or studio install is not finished until the site's order emails use the kit (at least `email-kit/parts/lines`) and a test order email has been read. Note that `hidden` on an option is not `hide_from_cart`: an option with only `hidden` still prints in the cart and in kit emails. Template-level (kit) and site-level (bodies). *Verified by query on a child site, 2026-10-22.*

---

## 12. Section Library

**Static sections (`sections/static/`):**
`2-column-cards`, `2-column-collection-spotlight` (+ `-2`), `2-photo-feature` (+ `-2`), `3-column-cards` (+ `-1`, `-2`, `-2nd-row`), `3-features`, `3-steps`, `4-block-best-sellers`, `4-company-values`, `6-across`, `6-categories`, `7-across`, `8-feature-spotlights`, `8-photo-feature`, `about`, `banner-alt`, `carousel`, `carousel-features`, `carousel-products`, `checklist-feature`, `coming-soon`, `countdown-promo-fullwidth`, `custom`, `features`, `hero-3-columns-fullwidth` (+ `-2`), `hero-4-features`, `hero-carousel`, `home-page__3-columns-fullwidth`, `home-page__digitize-services-cards`, `home-page__hero-banner-fullwidth`, `home-page__trusted-brands`, `image-slider-comparison`, `newsletter`, `our-blog`, `parallax-banner`, `parallax-text-block`, `project-gallery`, `projects`, `promo-banner-color`, `promo-countdown`, `reviews`, `reviews-1-across`, `services-contact-footer`, `shop-by-brand`, `top-item-feature`, `top-picks`

**Dynamic sections (`sections/dynamic/`):**
`blog`, `carousel-products`, `collection-block`, `free_shipping_progress_bar`, `product-carousel`, `product-description-tabs`, `services`

Dynamic sections re-inject into the DOM on AJAX updates. Use the `style onload` pattern for any JS that must survive re-injection (see `01_CODE_GOVERNANCE.md`).

### Blog (`blog_post` Custom Type)

Template-level (Shopper 24). *Verified by reading source (shopper24 backup 2026-09-24) and live on a child site, 2026-09-30.*

- `blog_image` and `blog_thumbnail` on `blog_post` are **asset-type** fields rendered with `| asset_url`. Write the **asset name**, never a URL. An asset uploaded by API can be referenced by the name the upload returns (`61_PIXFIZZ_API.md`).
- **The post page renders unpublished posts.** `/site/blog/<blog_path>` returns 200 for a post whose `blog_unpublished` is true; only the listing hides it.
- **`sections/dynamic/blog` (the homepage blog section) applies no filter.** It lists every `blog_post` instance sorted by `custom.blog_title`, with no `blog_unpublished` or date filter, so unpublished and future-dated posts appear wherever the section is used.
- The post page BlogPosting JSON-LD prints `blog_title` and `blog_description` without `escape_json`, so a double quote in either breaks the JSON-LD.
- The `blog_post` type and its fields are per site and vary between sites (some lack `blog_title` or `blog_unpublished`). Check the site's fields before relying on any of the above.

### Promotions fly-out and bars

Template-level (Shopper 24). *Verified by reading source, shopper24 backup 2026-09-24.*

- **Fly-out.** `modals/promotions` reads the Custom Type `promotions` with fields `promo_name`, `promo_message`, `promo_code`, `promo_cta`, `promo_link`, `promo_img`, `promo_start_date` and `promo_end_date`. It shows only entries whose dates include today, so entries expire by themselves. The panel is always in the layout; a site still needs something that opens it.
- **Top bar.** `admin/checklist/top-promotion-bar`, with the text in `header/promotion`. The bottom (sub-nav) bar does nothing, see § 5.
- **Bundles engine.** `bundles/config`, `bundles/landing` and `bundles/landing-style` are on shopper24 (as of 2026-09-24).

### Shop All page

A Shopper page that displays an image for every top-level collection, giving
shoppers a single visual entry point to all categories. Addresses the visual
navigation gap when a store has many top-level collections. Live as of mid 2026.
**Collection `custom.unpublished` hides the collection's Shop All tile only;** the collection page still opens by direct link. Unpublishing every design in a collection makes `/site/shop/<path>` show "Coming soon". Template-level (Shopper 24). *Verified by query, 2026-11-03.*
The exact page or snippet name should be confirmed against the live deployment or
with Pixfizz support.

---

## 13. Practical Notes for Development

- **Editing nav links:** Always check which nav style is active before editing. `admin/checklist/header-logo-position` value `LEFT` renders `navigation/style1`; `CENTER` (default) renders `navigation/style3`. Edit the `{% capture navigation_links %}` block at the top of the **active** snippet only — editing the wrong one has no effect. Do not edit the HTML structure below the capture block. Confirm on the live page first: read which navigation snippet's markup is in the HTML; an edit to `navigation/style3` on a site whose header is `navigation/style1` changed nothing (*verified by query, 2026-11-24*).
- **Adding a megamenu panel:** Create or edit `navigation/megamenu/<name>`. Use the patterns in section 3 above. Register the nav item in the `navigation_links` capture block.
- **CSS changes:** child site → `style/custom.css` snippet override; shopper24 parent → the `custom.css` page. Never inline in Liquid/HTML.
- **Theme color changes:** Edit the relevant `style/<token>` snippet. The CSS page picks them up automatically.
- **Checklist changes:** Edit the `admin/checklist/<key>` snippet value. Boolean flags expect exactly `TRUE` or blank.
- **New sections:** Use an existing section snippet from `sections/static/` or create a new one. Include in `pages/__home` or the relevant page.
- **Email project previews:** Always include `share: orderline.project.share_code` in the preview URL.
- **Font changes:** Set `admin/checklist/font-body` to `lato`, `open-sans`, `avenir`, or `custom`. For `custom`, populate `style/custom-body-font` with the font-family string **without a trailing semicolon** (`"Nunito Sans", sans-serif`). The parent `custom.css` page prints `{% snippet 'style/custom-body-font' %} !important;`, so a trailing semicolon ends the declaration early and the `!important` is dropped as an invalid declaration. The parent snippet's own Description says to include the semicolon; it is wrong (see `52_SNIPPET_INVENTORY.md`, Known Parent Defects). *Verified by reading source (shopper24 `pages/custom.css` and `style/px-tool-theme`), 2026-09-29.*
- **Shared snippets:** If a snippet is used across multiple client sites, follow the Shared Snippet Contract Rule in `01_CODE_GOVERNANCE.md` — do not remove existing variables, IDs, or JS hooks.
- **Custom home page content:** Place home page content in the snippet `website/homepage`. It is gated on the value snippet `admin/checklist/custom-home-page`, which `pages/__home` reads as:

  ```liquid
  {%- capture home-page-custom %}{% snippet 'admin/checklist/custom-home-page' %}{% endcapture -%}
  {% if home-page-custom == 'TRUE' %}
  ```

  **There is no `| strip` on that capture**, so the snippet body must be byte-exact: `'TRUE\n'` is not `'TRUE'` and the else branch silently serves the seed demo homepage. Every single-line value snippet in the shopper24 seed ends without a newline. See §17, *A trailing newline in a value snippet silently breaks every flag*.

  **PENDING CONFIRMATION — two records conflict.** A 2026-08-24 diagnosis recorded a Custom Admin → Storefront Settings checkbox as also required and not settable from a tar; a 2026-08-27 reading of the parent source found the checklist snippet to be the only gate, with the earlier symptom fully explained by the trailing newline. Until this is settled on a live site, ship the snippet byte-exact **and** check the Storefront Settings toggle after import.

  **Diagnosis.** Load the homepage and look for the wrapper class the custom homepage emits. Wrapper absent while `style/custom.css` tokens resolve and header and footer are branded = the tar imported and the gate is off. Wrapper absent and theme tokens unresolved = the tar did not import. Wrapper present with stale content = caching or a different snippet.

  **Delivery rules for a custom homepage with motion or widgets** (template-level, held on a child homepage build, 2026-10-04):
  - CSS goes in the child `style/custom.css` under **one wrapper class**, with two-class selectors (child CSS prints before the parent's, see § 18.1).
  - JS goes inline at the end of `website/homepage`, with **no Liquid inside the script**.
  - A `prefers-reduced-motion` block turns all motion off.
  - Any price shown on the homepage must first be readable on a live product page; a hard-coded copy must be re-checked after every price edit.
  - Check at 1440 px and 390 px wide for overflow and broken images before handing over.

## 14. Creating Pages on Child Sites

Child sites of Shopper cannot create real CMS pages. New pages are
created by adding instances of the `pages` Custom Type instead.

**Test pages belong on the parent, or behind a snippet switch.** In one test a child site could hold its own CMS Home page, but its other CMS pages returned 404 (Pages Custom Type instances are unaffected). Put test pages on the parent, or put test code behind a snippet switch the child overrides. *Verified by test on a test site, 2026-10-29.*

**Navigation path:** Main Admin → Website tab → Custom Types → Pages

Create a new instance with these field values:
- `page_path` — must match the URL path exactly. At level 1 this is the single
  segment (`graduation` → `/site/graduation`). At levels 2 and 3 it is the
  **full slash-joined path**, not just the final segment
  (`services/framing` → `/site/services/framing`)
- `page_title` — page title
- `page_description` — snippet field, optional
- `page_content` — snippet field — main page content goes here
- `page_schema` — leave blank unless you need structured data. It is printed into the body exactly as stored and is **not** wrapped in a script tag, so raw JSON appears as visible text. Store the whole `<script type="application/ld+json">...</script>` block. *Verified live, 2026-10-10.* `page_description` and `page_schema` are absent from an instance's `custom` hash until they are first written; read the type definition (`GET /v1/admin/custom_types/<id>.json`) to see every field. *Verified by query, 2026-10-10.*

No redirect needed. The page resolves automatically once the instance is saved.

How it works:
- Shopper has catch-all pages at `/:page-path-1` (and level 2/3 variants)
- The catch-all page looks up a `pages` Custom Type instance where
  `custom.page_path` matches the URL segment
- If no match → 404
- Page content renders from `custom_page.custom.page_content`
- Full CMS context is available inside the content snippet

Constraints:
- Real CMS pages always take priority over Custom Type instances on the
  same path — always use a path that has no real page equivalent
- **A collection landing route can already hold the path.** `/site/photo-prints` answered 200 with the prints collection landing page (rendered by `product/product-details-prints`) on a child site that had no Pages instance on that path. So `/site/<path>` can be taken by a collection or built-in page, not only `/site/shop/<path>`. Before choosing a `page_path`, load `/site/<path>` and confirm it returns 404. **Settled for `photo-prints` (2026-10-08):** shopper24 has a real page `pages/photo-prints`, and a real page beats the Pages catch-all, so a Pages instance at `page_path: photo-prints` never renders (verified by reading source, shopper24 backup of 2026-10-07). For other paths, do not find out on a live site. Platform-level routing. *Verified live, 2026-09-25.*
- **Replacing `/site/photo-prints` on a child.** shopper24 `pages/photo-prints` captures `product/photo-prints-landing` (an empty parent stub, `fallback_content ''`), strips it, and renders it when it is not blank; otherwise it renders the standard `product/product-details-prints`. A child replaces the page by overriding `product/photo-prints-landing` only. Do not fork `product/product-details-prints` on a child: it also renders shop collections that set `collection.custom.print_ux`. Strip a capture before testing `!= blank`, because whitespace-only output is not blank. A paste meant for a child must never go on the parent stub: on 2026-10-08 a child landing pasted into the parent went live on every child for three minutes, so after any parent stub edit, check one other child. A child override edit can take about a minute to reach the cached page; a cache-busted fetch (`?nc=`) shows it first. Template-level (Shopper 24). *Verified by reading source and live, 2026-10-08.*
- **What the standard `/site/photo-prints` landing reads.** It is the photo prints collection rendered as a landing page, and it reads the collection's `display_name` and `description`, the collection custom fields `starting_at`, `pricing` and `features`, and site assets named `photo-prints*.webp`. With those empty the page is bare: only an ORDER PRINTS button. Fill them as part of any launch. Template-level (Shopper 24). *Verified by live fetch on four child sites, 2026-11-02.*
- **Built-in content pages shadow a Pages instance too (2026-11-18).** A child CMS tar
  carries snippets and assets only; pages (`faq`, `shipping-and-returns`, `contact-us`,
  `terms-conditions-privacy`, `cart`, `login`, `404`, account pages) always come from the
  parent, and a Pages instance whose `page_path` equals one of them is never shown. On two
  child sites, instances at `shipping-and-returns` and `faq` were dead: the footer links opened
  the parent pages, with the parent's demo shipping prices, lab hours and phone number, and an
  English FAQ heading on a Spanish site. No error, so the site shows defaults nobody set.
  Replace those pages through the parent's own hooks:

  | Page | Hook |
  |---|---|
  | FAQ | `admin/checklist/custom-faq-page` = `TRUE` + `website/faq_page` |
  | Shipping and returns | `website/shipping-returns-policy` |
  | Terms | `admin/checklist/custom-terms-page` = `TRUE` + `website/terms_page` |
  | Contact | `admin/checklist/custom-contact-page` = `TRUE` + `website/contact_page` |
  | 404 | `website/404` |
  | Thank you | `checkout/payment-success` |

  Or move the instance to an unused path (for example `shipping`) and add a Website Redirect
  `^/site/shipping-and-returns/?(\?.*)?$` to it. **Launch check, every site:** for each Pages
  instance load `/site/<page_path>` and assert the instance's own heading is in the DOM; on any
  non-English or rebranded child, fetch every footer link and assert its H1. Template-level
  (Shopper 24). *Verified by query and live on two child sites, 2026-11-18.*
- **Parent page titles and `lang` cannot be changed by a child snippet, except contact.** A
  parent page's `<title>` is `page.meta_title | default: page.title` of the parent page record
  (`html.head`); only contact-us has a hook (`website/contact/meta_title`). For other pages a
  child can only rewrite the title with a script loaded from `website/head-tag-scripts`. The
  layout hard-codes `<html lang="en">`, which the same script can correct. Candidate parent
  fix: `meta_title` snippet hooks for cart, login, faq, checkout, 404, account and shipping,
  with the current English as default. Template-level. *Verified by reading source and live,
  2026-11-18.*
- **Nothing stops two instances having the same `page_path`.** Admin accepts a duplicate with no warning, and the storefront renders the **older** instance, so the new content never appears and it looks like caching. To replace a page, edit the existing instance; before pasting, list the instances for that path, and after pasting confirm a marker unique to the new content in the live DOM. *Verified live, 2026-09-22.*
- Levels 1, 2 and 3 each have their own catch-all page. Each one builds
  `page_path` by joining its own path params with `/`, so a level 3
  instance stores all three segments in that single field
- **Never use a Pages instance under `services/`.** shopper24 has real pages
  `/services` (In-Store Services), `/services/:service-path` and
  `/services/:service-path-1/:service-path-2`. `/services/:service-path` looks up
  `website.custom_types.service | where: 'custom.service_path', request.path_params['service-path'] | first`
  and runs `return_404` when nothing matches. Real pages beat the Pages catch-alls, so
  a Pages instance with `page_path` `services/<x>` always 404s, which looks like
  "slashes do not route" (they do; other two-segment paths work). A service page needs
  the **Service Custom Type** on the site (import it from shopper24, see
  `13_TEMPLATE_BOUNDARIES.md`) and one Service record per page; `service_no_layout`
  renders `service_content` raw, with breadcrumbs still above it. Template-level.
  *Verified by reading source and live, 2026-10-05.*
  **The services index cards read `service_thumbnail`** (an asset filename) and
  `service_thumbnail_alt`; a record with no value renders `<img src="">`. The field
  definitions are per site, so check the site's Service type has both before filling
  records. *Verified by query on child sites, 2026-11-02.*
- **`admin_only` on a Pages instance is not access control.** A signed-out fetch of a
  page with `admin_only` on returned 200 and the full `page_content`, including a page that
  loads a custom tool. `admin_only` only adds a `noindex` and keeps the page out of the
  crawler's `sitemap.xml`; the page still renders for a logged-out visitor by direct URL.
  To park a page, give it an unguessable `page_path` or leave `page_path` empty.
  Template-level. *Verified by query on two child sites, 2026-10-10, 2026-10-12 and 2026-10-14.*
- **Reading an instance back exactly.** `/site/<site>/admin/custom_types/<type>/custom_type_instances/<id>/export`
  returns a tar.gz holding `__custom_type_instances.yml`, with `page_content` exactly as stored.
  Before overwriting a live page, compare a hash of that `page_content` (CRLF folded to LF) with
  the local source. The instance edit page has no plain `page_content` field to read (the Pages
  fields are Ace editors mounted client-side); write through the instance update, sending every
  Pages field (`page_path`, `page_title`, `page_description`, `page_content`, `admin_only`).
  Create and update routes: `61_PIXFIZZ_API.md` § 13c, *Custom types*. Platform-level.
  *Verified by query, 2026-10-19.*

### Page content uses the header's frame

Header, page content and footer share **one frame**: the same max-width and side gutter. A landing page or section wrapper must never invent its own max-width (1180, 1240, 1320 px...): content then starts inside the logo and stops short of the cart icon.

- The Shopper 24 header is `.navbar.navbar-expand-lg` (16 px side padding) > `.container`. The header's visible edges are the edges of that `.container`: Bootstrap 540 / 720 / 960 / 1140 px at 576 / 768 / 992 / 1200 and up on the parent defaults, and 16 px from the screen edge below 576. A child's `style/custom.css` often raises the 1200+ width, so read the live values before reusing the numbers. Below 992 px Bootstrap removes the `.container` padding inside `.navbar-expand-lg`.
- Pattern: outer full-bleed element `padding-inline: 16px` (mirrors `.navbar`), inner wrapper `class="container ..."`, and below 992 px `padding-inline: 0` on the inner wrapper. Content edges then equal the header edges at every width.
- When the wrapper markup cannot change, set the wrapper to the header content width per breakpoint with `padding-inline: 0; margin: auto`. Page CSS assets load after `style/custom.css`, so the override needs a stronger selector (a `body` prefix) to win (§ 18).
- When a page genuinely needs a wider frame, widen the header to match instead (§ 2, *When a child page needs a wider frame than the header*).
- Check on the live URL, not in a local render: the left edge of the logo, of the page's first heading and of the first footer link must match within 2 px at 375, 768, 1200, 1600 and 2560 px, with no horizontal scroll:
  `const L = s => Math.round(document.querySelector(s).getBoundingClientRect().left); [L('nav.navbar a'), L('main h1, section h1, h1'), L('footer a')]`

Template-level (Shopper 24). *Verified live on three child sites, 2026-10-11, 2026-10-12 and 2026-10-15.*

### Pages instances: frame, booleans and cache (2026-12)

- **`page_content` renders straight into `<body>`, with no `.container` around it.** A studio mount whose snippet brings its own frame (for example `main.wrap`) lines up; one that does not runs full-bleed. Wrap such a mount in `<div class="container">...</div>` in `page_content` and check the edges against the footer (§ Page content uses the header's frame). *Verified live, 2026-12-14.*
- **`page_hide_navbar` is a boolean field.** Writing the string `"False"` (connector or API) stores true and hides the navbar. Send the boolean `false`. *Verified by query, 2026-12-14.*
- **A Pages instance saved through the API can keep serving the old page for more than five minutes** at its plain URL while `?v=1` already shows the new one. Check with a query parameter before calling a save failed. *Seen live, 2026-12-17.*

### Services v2 (gated, off by default; built 2026-10-13)

A redesigned services hub and service page on the shopper24 parent, shipped behind a flag (§ 21.4).
- Parent snippets: `admin/checklist/services-hub-v2` (flag, blank, Allow Override), `services/hub-v2`, `services/page-v2`, `services/hub-hero` (Allow Override), `services/visit-band`, `style/services-v2`, `style/services-v2-theme` (blank, Allow Override). The parent pages `services` and `services/:service-path` read the flag; with it blank, the old output is byte-identical.
- Hub groups come from the existing Service fields `service_preheading` (group), `service_position` (order), and cards from `service_thumbnail`, `service_title`, `service_meta_description`. Records with a blank `service_preheading` go under a "More services" group. No new fields are needed, but **check the site's Service type first**: some child Service types lack `service_preheading`, `service_meta_description` or `service_unpublish`; add the definitions before switching on.
- `service_meta_description` also feeds each service page's meta description, so filling it changes SEO metadata.
- A service page uses v2 only when the flag is TRUE **and** its `service_content` contains `svc-page`; page-v2 prints breadcrumbs, the record's content, up to four related services (same preheading first) and the visit band (`website/contact/address`, `city`, `state`, `zip-code`, `support-hours`, `support-telephone`, `support-email-address`). A site whose service pages use their own layout gets the hub only.
- To switch a site on: override the flag to `TRUE`, override `services/hub-hero` (copy, optional `<dl class="svc2-facts">`), override `style/services-v2-theme` for fonts and colors (CSS variables on `.svc2`; the hero and facts strip are dark by default, so a light site sets them light there; the theme snippet is included at the end of `style/services-v2`, so same-specificity rules win), and fill each Service record.
- `services/:service-path` 404s only when no record matches the path; `service_unpublish` does not hide the page, only (where the field exists) the hub card.

Template-level (Shopper 24). *Built and live on three child sites, 2026-10-13; routing verified by reading source, 2026-10-13.*

### Liquid inside `page_content`

- **Liquid output renders in `page_content`.** On a Shopper 24 child, `{{ 'x' | asset_url }}`
  and `{{ 1234.5 | currency }}` resolve inside a Pages instance's `page_content`. Meta title,
  description and noindex come from the instance fields, not the layout. A whole unlisted
  page can therefore ship as one instance plus one JS asset and one CSS asset, with its config
  in a `<script type="application/json">` block that Liquid fills (money format, asset URLs):
  no snippet, no tar. *Verified by query on a child site, 2026-10-04.* This answers the
  "does `page_content` render Liquid" question left open in `01_CODE_GOVERNANCE_UPDATED.md`.
- **Variables do not reach a snippet called from `page_content`.** On another child,
  `{% assign %}` and `{% capture %}` values set in `page_content` were empty inside a called
  snippet, and so were values passed as keyword arguments; an HTML comment written just before
  the call did not appear either. The `{% snippet %}` call itself ran, and the snippet's own
  assigns worked. *Verified live, 2026-09-17.* The two observations are not yet reconciled.
  Until they are, keep `page_content` to a single snippet call when a snippet needs per-page
  settings, and give the site its settings through an overridable parent stub instead:
  1. On the parent, a generic stub such as `bundles/config` containing `{}`.
  2. On the child, **Override Snippet** with the site's JSON.
  3. In the snippet: `{% capture j %}{% snippet 'bundles/config', fallback_content: '{}' %}{% endcapture %}` then `{% assign all = j | strip | parse_json %}`.
  4. Pick the entry for the current page with `request.path | split: '/' | last`.

  A captured snippet's output does not depend on variable scope. This pattern is verified in a
  local render only.

### Head-level dependencies must repeat the lookup

`html.head` renders **before** `{{ page.content }}`. A `custom_page` variable
assigned inside the catch-all page body therefore does not exist yet when the
head snippet runs. Anything in the head that depends on the Custom Type
instance (meta title, meta description, canonical, robots) has to repeat the
path build and the lookup inside `html.head` itself.

This is the usual reason meta title and description come out blank on Custom
Type pages while the visible page content renders correctly.

The head-side lookup rebuilds the path from the request params, appending
levels 2 and 3 only when they are present, then queries the same collection:

```liquid
{% assign cp_path = request.path_params['page-path-1'] %}
{% if request.path_params['page-path-2'] != blank %}
	{% assign cp_path = cp_path | append: '/' | append: request.path_params['page-path-2'] %}
{% endif %}
{% if request.path_params['page-path-3'] != blank %}
	{% assign cp_path = cp_path | append: '/' | append: request.path_params['page-path-3'] %}
{% endif %}
{% if cp_path != blank %}
	{% assign cp_page = website.custom_types.pages | where: 'custom.page_path', cp_path | first %}
{% endif %}
```

The `!= blank` guard matters. Without it the lookup runs on every page on the
site, not only on the catch-all pages.

**Suppressing indexing per page.** Add a boolean custom field to the `pages`
Custom Type and emit the robots tag from the head block above. `hide_from_index`
matches the naming already used for products and designs. Two platform rules
apply:

- Boolean custom fields are real booleans. Test with
  `{% if cp_page.custom.hide_from_index %}`, never against the strings
  `'true'` or `'false'`.
- Custom fields do not inherit from parent to child, so the field has to be
  created on every site that needs it.

The same head block is what fixes meta title and description on Custom Type
pages, so it is worth doing all of it in one pass rather than only the robots
tag.

### Whole-site login gate (members-only store)

`admin/checklist/home-page-login-form` = `TRUE` makes `layouts/index` render only `account/home-login-form` for anonymous visitors, on every page: home, product, cart, checkout, account, login. It is server-side Liquid, not a JS redirect. This is the answer to "closed store", "members only" or "forced login" requests; no custom code is needed. Template-level (Shopper 24). *Verified by reading source (shopper24 `layouts/index`) and live on a child site, 2026-10-27.*

- Pair it with `admin/checklist/disable-user-registration` = `TRUE` to remove the register column from `account/login`. The Reset Password modal stays.
- `user.custom.locked` on a signed-in user shows an "account awaiting approval" message instead of the site (the approval pattern).
- The heading reads "Please login or register to access the site" (translation key in namespace `account`), even with registration off.
- The public `/v1/products.json` listing is not gated (see `61_PIXFIZZ_API.md`).
- **The gate also swallows the password pages.** Unlike the kiosk gate, which exempts `/site/login`, `/site/register` and `/site/password`, this gate has no path exemption. Signed-out visitors on `/site/login/email-sent` and on the reset link `/site/password-reset?reset_token=...` get the sign-in form and cannot set a new password. Any site that turns the gate on needs a site override of `account/home-login-form` that branches on `request.path` (`password-reset`, `email-sent`) and `request.params.view` (`forgot`) and renders, each inside `{% dynamic %}`: `{% form 'forgotten_password', page: 'login/email-sent', reset_page: 'password-reset' %}`, `{% form 'password_reset', page: 'login' %}` with a hidden `reset_token`, and `{% form 'user_login' %}`. Rendered fields: login posts to `?login_user=t` (email, password); forgot to `/password/reset` (target, reset_target, email); reset to `/password` (target, reset_token, password, password_confirmation). *Verified by reading source and live, 2026-10-27.* Candidate parent fix: exempt the password pages in `layouts/index` (not done).
- With `guest-checkout` = `TRUE`, `account/login` also shows the "Placed an order as a guest?" box, and the Reset Password modal carries a guest-checkout note; adjust copy for a members-only site.

### Product landing pages (`product-landing/*` engine)

- `product-landing/landing` reads its config with `{% snippet 'product-landing/config' %}` **before** `parse_json`, so Liquid inside the config renders first. `{{ 'file.webp' | asset_url }}` inside an `html` block string gives the storefront asset URL. Keep the rendered value free of double quotes and line breaks, or the JSON breaks. Template-level (Shopper 24). *Verified by query, 2026-10-26.*
- Never paste an asset URL copied from the admin Assets list (`admin.pixfizz.com/fz/...`) into storefront content: it is signed for the admin host and the same path on `cdn.pixfizz.com` answered 403. Use `asset_url`. Platform-level. *Verified by query, 2026-10-26.*
- The engine's `.pl-wrap` (max 1240px, 20px sides) does not match the Shopper 24 `.container` frame. Per page, override `.pl[data-pl="<key>"] .pl-wrap` to the container widths (100% / 540 / 720 / 960 / 1400) with 16px sides so the page lines up with header and footer.
- A Website Redirect rule on `/site/shop/<collection path>` overrides the live collection page. Product URLs `/site/product/c/<collection path>?...` are not caught by a `^/site/shop/...` rule. Platform-level. *Verified by query, 2026-10-26.*
- **A new landing at `/site/<slug>` needs two things:** an entry for it in `product-landing/config`, and a Pages custom type instance at that path whose `page_content` renders `product-landing/landing`. Template-level (Shopper 24). *Verified live, 2026-12-17.*
- `product-landing/config` is large (about 280 KB on one site). The Pixfizz connector refuses snippet writes over 64 KB: edit it in the admin snippet editor, then read it back with the connector's snippet read and compare the text. *Verified, 2026-12-17.*
- **Gap:** this file does not yet document the `product-landing/config` schema (its block types and the rule that a site adds its own key and never replaces other keys). Pending: a schema reference from the Holiday Page Kit source.

### `navigation/breadcrumbs` on a Pages entry prints "Wildcard Page" (2026-11-23)

`{% snippet 'navigation/breadcrumbs' %}` at the top of a Pages entry's `page_content` renders "Home > Wildcard Page": the snippet does not know the entry's title. Write the breadcrumb out on Pages entries instead (Bootstrap 4.6 markup):

```html
<nav class="py-5" aria-label="Breadcrumb"><div class="container"><div class="row"><div class="col-12"><ol class="breadcrumb mb-0 font-size-xs text-gray-400"><li class="breadcrumb-item"><a class="text-gray-400" href="/">Home</a></li><li class="breadcrumb-item active" aria-current="page">Page name</li></ol></div></div></div></nav>
```

Check older Pages entries that use the snippet for the same label. Template-level (Shopper 24). *Verified live, 2026-11-23.*

### The FAQ page: how entries render (2026-11-23)

- The parent `/site/faq` page lists the FAQ custom type (code `faq`): `faq_order` (number), `faq_header` (the question), `faq_content` (snippet, the answer). See `51_CUSTOM_FIELDS_REFERENCE.md` (FAQ Posts).
- `faq_content` is rendered as Liquid, so `{% snippet 'website/contact/...' %}` works inside an answer: use it for address, phone, hours and email so answers stay in sync with the site.
- The parent wraps each answer in `<p class="mb-0 text-gray-500">`. A `<p>` or `<ul>` inside `faq_content` closes that wrapper early and the rest of the answer loses the gray style. Write answers as inline HTML with `<br><br>` between paragraphs.
- The page outputs FAQPage JSON-LD from the entries automatically.
- An empty FAQ type leaves `/site/faq` with only its H1: write entries from facts already on the site rather than hiding the link.

Template-level (Shopper 24). *Verified live on a customer site, 2026-11-23.*

## 15. Custom Admin — Shopper v2 (`/site/manage/`)

The Shopper v2 custom admin is a replacement for the legacy `setup/` wizard pages. It uses the `shopper-admin` layout and provides a sidebar navigation to all configuration pages.

### Access control

The `shopper-admin` layout includes a `{% if user.is_admin %}` gate. Only admin users can access `/site/manage/*` pages. Non-admin users see nothing.

### Critical dependency

The `shopper-admin` layout must include `cms.js` and `cms.css` (loaded via `pixfizz_asset_url`). Without `cms.js`, all `{% form %}` tags with `async: true` / `autosubmit: true` render as static HTML — checkboxes and snippet-saving forms will not submit.

### Page inventory

| Path | Content |
|---|---|
| `manage/dashboard` | Overview / home page |
| `manage/branding` | Colors, fonts, logo, brand identity |
| `manage/store` | Storefront settings, collection layout, product page options |
| `manage/homepage` | Homepage content configuration |
| `manage/navigation` | Nav links, megamenu, footer links |
| `manage/collections` | Collection display options |
| `manage/products` | Product page configuration |
| `manage/gallery` | Gallery feature settings |
| `manage/cart` | Cart page options |
| `manage/checkout` | Checkout flow, rush fees, shipping display |
| `manage/payments` | Payment gateway settings |
| `manage/account` | Customer account area configuration |
| `manage/seo` | SEO settings, meta defaults, llms.txt management |
| `manage/emails` | Email template configuration |
| `manage/integrations` | Third-party integrations (GTM, Klaviyo, etc.) |
| `manage/advanced` | Advanced settings |

### Tools pages

| Path | Content |
|---|---|
| `manage/tools/product-importer` | CSV-based static product importer |
| `manage/tools/download-images` | Live preview image downloader (per-collection ZIP download) |

#### Static Product Importer — CSV format

The Static Product Importer (`manage/tools/product-importer`) is a Shopper template-level
tool, not a Pixfizz Core feature. It is gated by the `shopper-admin` layout's admin check,
so only admin users can reach it. On upload, it creates products via the Pixfizz API and
assigns them to a selected collection. A blank CSV template can be downloaded from the tool
page itself. Recommended for stores with large static catalogues (standard print sizes,
fixed products without personalization).

CSV column order (the tool reads columns positionally):

`name, code, price, description, category, asset_image_name, fulfillment_code, track_inventory, current_inventory, tax_exempt, min_quantity, max_quantity`

| Column | Type | Notes |
|---|---|---|
| `name` | string | **Required** |
| `code` | string | **Required** — the product code/SKU |
| `price` | number/formula | **Required** |
| `description` | string | Optional |
| `category` | string | Optional |
| `asset_image_name` | string | Optional — filename of an asset already uploaded under Website > Assets |
| `fulfillment_code` | string | Optional |
| `track_inventory` | boolean | `"true"` / `"false"` |
| `current_inventory` | integer | Whole number |
| `tax_exempt` | boolean | `"true"` / `"false"` |
| `min_quantity` | integer | Whole number |
| `max_quantity` | integer | Whole number |

- A header row is skipped **only when its first cell is exactly `name`**. Columns beyond those listed are ignored.
- `name` and the image filename are capped at **64 characters** on create; codes are unique **case-insensitively**; `description` is sent but **not stored** (an API defect, `61_PIXFIZZ_API.md` § 13g).
- **The importer can hang after creating the products, before assigning them to the collection.** The products exist but sit in no collection. Assign them from the admin host instead (the collection page's Add Static Product picker, or `POST /site/<site>/admin/theme_categories/<id>/add_products` with `products[]`, about 10 ids at a time; the GET link answers 404 since 2026-11-10, see `18_ADMIN_NAVIGATION.md` § Import and publish routes). **If a customer says the importer hung, check whether the products already exist before re-running the file**: a re-run duplicates every product. One target collection per upload run. *Verified by query, a 1,092-product import, 2026-09-23.*
- This tool drives the same product-creation path as the Pixfizz API; it does not create
  personalization templates or designs, only static products.

### Sidebar navigation

The sidebar is defined in a shared snippet. When adding new pages, update the sidebar snippet with the new nav item. The sidebar uses the `shopper-admin` design system CSS classes (`s-card`, `s-field`, `s-field-label`, etc.).

### File inputs and sample downloads on shopper-admin pages

- **The layout styles every file input itself: never override it.** `layouts/shopper-admin` runs `initFileInputs()` on `DOMContentLoaded` and on `px.fragmentsReloaded`. It walks `.s-main input[type="file"]` and injects, as siblings, a `.s-file-btn` button ("Choose file") and a `.s-file-label` span ("No file chosen"); `setup/css/shopper-admin.css` hides the native input. A page that forces the native input visible (an inline `position: static !important; opacity: 1 !important` block written because the input "looked missing") ends up with two Choose file controls side by side. Write the input plain, for example `<input type="file" id="js-csv-file" accept=".csv" required />`. `fileInput.files[0]` in page JS is unaffected, the injected label updates itself, and the injected handler re-enables `button[type="submit"]` or `button.btn-primary` in the enclosing form (safe outside a form). *Verified live on shopper24, 2026-09-18.*
- **Build sample-file downloads in the page, not as a site asset.** For a "download an example CSV" control on a parent Shopper page, build the file client-side from a `Blob` and a synthetic anchor rather than linking an uploaded asset with `asset_url`. The sample then travels with the page to every child, stays in step with the column order documented on the same page, and needs no per-site upload. Keep sample rows free of apostrophes (Pixfizz Liquid has no backslash escape) and use single-quoted JS strings so double quotes in quoted CSV fields need no escaping.

### Known defects in the manage/* pages (audit of 2026-09-30)

Template-level (Shopper 24). Read from the shopper24 backup of 2026-09-28; the manage/* pages were unchanged on the live parent (compared by content hash, 2026-09-30). Findings on live sites were checked by query (93 overrides across 17 sites). **Do not set any of the settings below through `/site/manage/*`**; use the matching `setup/*` page or set the snippet directly.

1. **Radio controls write the label, not the token**, for at least 17 radio-type checklist keys. The storefront then does nothing or falls back. The token table is in § 5. Effects seen live: `date-format` = `mm/dd/yyyy (US)` fell to the `DD` branch (day-first dates on a US store); `gallery_version` = `Version 2` rendered the v1 gallery inside account v2; `account_saved_projects_version` = `Version 2` was dormant because account v2 redirects the old saved projects page.
2. **Radio groups that write a snippet literally named `put`.** manage/account (Navigation Version), manage/gallery (Image Tiling, Gallery Download, Image Download, Order Prints Button), manage/homepage (Custom Homepage), manage/navigation (cart and user icon Style), manage/payments (Pay In Store) and manage/products (Upload Button Style) call `admin/forms/radio-button` with `snippet_name: 'put'`. Every one writes the same snippet, `put`, and none changes its setting. Nothing reads `put`; a `put` snippet found on a site can be deleted.
3. **Fields that write the wrong key:**
   - manage/store "Google Review Link" writes `website/google-review-link`; the reviews widget reads `admin/checklist/google-review-link`.
   - manage/seo "Hide from search engines" writes `admin/checklist/launch-no-index`; the site reads `admin/checklist/no-index` (see `81_SEO_AND_GEO_REFERENCE.md`).
   - manage/seo "Social sharing image" uploads an asset named `social-media/open-graph`; the head reads `og-preview-image.jpg` (§ 9).
   - manage/branding and manage/emails "Email Logo" upload `email-logo.png`; the old default email templates do not read it (they use `logo.png`). *Corrected 2026-10-29:* the email kit's `email-kit/brand/logo` reads `email-logo.png` first (§ 11), so on a kit site this upload works.
   - manage/integrations "Google Ads tag" writes `integrations/google/ads-id`, which nothing reads (§ 20).
   - manage/store "Store Location" writes `website/contact/store-location`, which nothing reads (§ 7).

**Lesson for audits.** Audit settings against the **live** parent, not only a backup: the live checkout changed between two backups two days apart. Compare by content hash through the CMS API with `?sitename=`. Before fixing a bad value on a live site, trace what it gates today: a "wrong" value can be dormant, or it can be what the site currently renders (day-first dates, the v1 gallery), in which case the fix is a visible change for the client.

---

## 16. Kiosk Touchscreen Mode

**Status:** Partially implemented. Login gate and cart/checkout overlays not yet built. **Amended 2026-08-29:** `kiosk/idle-screen` now exists on the parent (see the defect note in §17) — the "idle screen not yet implemented" line below is stale for the snippet itself, though the idle timer JS that triggers it is still outstanding. Verify against the parent before quoting this status.

Kiosk mode is a checklist-gated feature designed for in-store photo lab kiosks. When enabled, it transforms the Shopper storefront into a touch-friendly, simplified UI for two primary use cases: ordering photo prints and submitting film processing orders.

### Architecture

- **Gate:** The `admin/checklist/kiosk-touchscreen-mode` snippet controls activation. When set to `TRUE`, the `index` layout adds the class `kiosk-touchscreen` to the `<body>` tag.
- **9 checklist snippets** created on the parent template:
  - `admin/checklist/kiosk-touchscreen-mode` — master toggle
  - `admin/checklist/kiosk-prints-collection` — collection path for the prints workflow
  - `admin/checklist/kiosk-film-collection` — collection path for film processing
  - `admin/checklist/kiosk-other-collection` — collection path for secondary products
  - `admin/checklist/kiosk-prints-image` — hero tile image for prints
  - `admin/checklist/kiosk-film-image` — hero tile image for film
  - `admin/checklist/kiosk-other-image` — hero tile image for other products
  - `admin/checklist/kiosk-prints-label` — tile label for prints
  - `admin/checklist/kiosk-film-label` — tile label for film

- **Content snippets:** `kiosk/top-rail` (simplified header bar with logo + Start Over button) and `kiosk/home` (tile-based landing page).

### CSS scoping

All kiosk CSS is scoped under `.kiosk-touchscreen` so it has zero impact when the mode is off. CSS lives in the child site's `style/custom.css`.

### UX constraints

- No navigation bar (hidden via CSS)
- Large buttons, large tiles — designed for touch
- Minimal scrolling
- Login gate required (not yet implemented)
- Idle timeout with attractor screen (not yet implemented)

### Remaining work

1. Login gate + login page styling
2. Idle screen / attractor
3. Cart/checkout CSS overlays
4. PDP CSS overlay
5. Start Over + idle timer JS
6. Custom admin section for kiosk settings

### Kiosk mode is not touchscreen mode — the minimum key set (2026-09-09)

`kiosk-touchscreen-mode` is the **UI** switch documented above. `kiosk-mode-enabled` is the
**mode** switch, and a lab can run one without the other. The minimum a site needs for kiosk
mode itself:

| Checklist key | Value |
|---|---|
| `kiosk-mode-enabled` | `TRUE` |
| `kiosk-mode-domain` | the exact host the kiosk points at |
| `kiosk-remove-captcha` | `TRUE` — **must be set on the kiosk subdomain specifically, it does not carry over** (see §5) |
| `kiosk-pay-in-store-only` | `TRUE` only where pay-in-store should be kiosk-only |

`helpers/is-kiosk-mode` compares `request.host` against the **single** value in
`kiosk-mode-domain`. There is one kiosk domain; individual terminals are distinguished by
`?terminal=N` on the URL. For per-order terminal attribution add `kiosk-terminal-enabled` /
`kiosk-terminal-ids` and the `kiosk/terminal-capture` snippet.

**`is-kiosk-mode` fails silently on any host mismatch.** It renders nothing and every feature
gated on it goes dark, which presents as "the feature never appears". Check `kiosk-mode-domain`
against the actual host **before anything else** when a kiosk-gated feature is missing.

**Design tokens are defined on `.kiosk-touchscreen`, not on kiosk mode.** `--k-accent`,
`--k-radius-lg` and the rest of the kiosk token block are **declared inside `kiosk/style`
scoped to `.kiosk-touchscreen`**. A feature gated on **kiosk mode** rather than touchscreen
mode therefore resolves none of them, and ships an unstyled panel with dead custom properties
onto a live checkout. Any such feature must carry its own self-sufficient token block and, if
it wants the kiosk look where touchscreen mode is on, remap onto the kiosk tokens under
`.kiosk-touchscreen .<its-own-class>`.

*Verified by reading source — shopper24 CMS backup 2026-09-09.*

### Tools in an iframe reset no idle timer (2026-12-16)

The kiosk idle screen (shopper24 `kiosk/scripts`, active only on `body.kiosk-touchscreen` pages) resets on events on the page's own document only. A tool that runs in its own iframe must report activity to the page, or the idle screen appears while the customer is working: `26_CUSTOM_DESIGN_TOOLS.md` has the rule and the one-line fix. Template-level. *Verified by reading source, 2026-12-16; not run on a kiosk.*

### Kiosk checkout styling (2026-10-02)

The parent `kiosk/style` now carries two blocks for touchscreen checkout, "Kiosk checkout store location cards" and "Kiosk opening hours button and modal", plus the associate tip panel (`21_SHOPPER_CHECKOUT_POLICY.md`). Two rules came out of building them:

- **Nested cards inherit the outer card reset.** On kiosk checkout the store address cards (`.card.card-outline-address`) sit inside an outer `.card.px-rounded`, and the existing rule `.kiosk-touchscreen .checkout-page .card.px-rounded .card { border: 0 !important; ... }` zeroes their borders, so a plain `.kiosk-touchscreen .card.card-outline-address` override loses on specificity. Prefix inner-card rules with `.kiosk-touchscreen .checkout-page .card.px-rounded`, and read the matched rules on the element before writing an override. Checked custom radios in kiosk now use `--k-accent`, which also restyles the Delivery radios.
- **A modal rendered inside a component inherits its text alignment and fonts.** The store hours modal (`#storeHours-<id>`, a Bootstrap modal) is rendered inside the card's `.text-right` column, so the whole modal was right-aligned and the title ran under the absolutely positioned close button. Always open modals and dropdowns when restyling a component, not only the closed state.

Template-level (Shopper 24). *Verified live by computed styles and screenshot on a client kiosk, 2026-10-02.*

### Kiosk UI skin: cart and checkout overrides (2026-11-04)

Template-level (Shopper 24 Kiosk UI skin, `body.kiosk-ui`). *Verified on the live URL of a client kiosk, 2026-11-04.*

- **The skin's inline `#checkoutBtn` rule beats `style/custom.css`.** The skin injects `html body.kiosk-ui.kiosk-touchscreen .main.cart #checkoutBtn, html body.kiosk-ui .cart #checkoutBtn {display:block!important}`. It loads after the site CSS with higher specificity, so a child rule such as `.kiosk-touchscreen.kiosk-ui .main.cart #checkoutBtn{display:flex!important}` loses and the button text sits at the top of a tall button. Out-specify it: `html body.kiosk-ui.kiosk-touchscreen .main.cart a#checkoutBtn.btn.btn-primary{display:flex!important;align-items:center!important}`. Candidate parent fix (not made): change the inline skin rule so every Kiosk UI child gets a centered button.
- **Cart remove link** (`form.px-rm-line > button`, label in `span.d-none.d-md-block`): side padding on the button makes the word overflow past the price column. Use `width:auto;padding:8px 0 8px 12px;white-space:nowrap` so its right edge sits flush with the price.
- **`body.kiosk-ui` is added by script after inline body scripts run.** A script that checks `document.body.classList.contains('kiosk-ui')` once at load silently does nothing. Check on every pass (a `MutationObserver` on `documentElement`, including the `class` attribute).
- Kiosk checkout behavior (hidden `cart[location_id]`, single pickup option, signed-out summary copy): `21_SHOPPER_CHECKOUT_POLICY.md` § Kiosk mode.

### `kiosk/login` hides registration errors (open parent defect, 2026-11-20)

Template-level (Shopper 24 parent `kiosk/login`). Affects every site in kiosk touchscreen mode. *Verified by reading source and a live test on a client kiosk, 2026-11-20 (support ticket #1328).*

- The Sign In tab and panel are hard-coded active; the Create Account panel is a hidden `tab-pane fade`.
- After a failed registration the platform re-renders `/site/login` with `form.errors`, but the alert sits inside the hidden Create Account panel. The customer lands on Sign In and sees nothing (a POST without captcha returned "Captcha invalid" inside `#kPanelRegister` while `#kPanelSignin` was `show active`).
- The register fields carry no `value="{{ form.values.user.* }}"`, so everything the customer typed is wiped.
- **Rule for any tabbed form:** open the tab that holds `form.errors`, and refill fields from `form.values` (`50_LIQUID_REFERENCE.md` § Form).

---

### Photo prints: Shrink to fit and Crop icons need hover (2026-11-26)

**On a touchscreen kiosk running the desktop layout, shoppers never see Shrink to fit or Crop on photo print tiles.** Platform-level (photo prints component). *Verified by reading the component source, 2026-11-26; not checked on a kiosk screen.*

- Every tile on the cropping and options step has a Shrink to fit button next to Crop. Shrink to fit is shown only when Crop preview size is set to single (`admin/checklist/prints-thumbnails-crop`) on the desktop layout.
- All tile icons (shrink, crop, delete) are invisible and not clickable until the tile is hovered. A touchscreen has no hover.
- On the mobile layout the tile icon is hidden instead: tapping the photo opens the crop window, whose adjust tool has its own Shrink to fit button whenever the size has a crop ratio.
- Fix per site: CSS on the kiosk host that makes `.px-img-wrapper .px-icon` visible (`opacity:1; pointer-events:auto`) and touch-sized.

## 17. Known Gotchas

These are recurring issues worth warning yourself about. Not fix recipes — the fix
is in the code or the commit history. These are "things to watch for when you are
debugging a symptom that matches one of these patterns".

### The live navbar is taller than a render harness shows

On live Shopper 24 pages `.navbar` carries 16 px vertical padding at phone width from a stylesheet that a local harness (theme.min.css plus px-shopper.css) does not load. A custom header that set `padding-top: 0; padding-bottom: 0` measured 63 px in the harness and 95 px live. Zero a custom navbar's vertical padding with `!important`, and measure the header on the live URL at 390 px before reporting it done. Template-level. *Verified by live DOM measurement, 2026-10-07.*

### An admin.pixfizz.com login does not open `user.is_admin` pages

The storefront needs its own admin sign-in before `manage/*`, `setup/*` or any other `user.is_admin` page shows anything (`61_PIXFIZZ_API.md` § Admin UI host vs API host). A site with no storefront login page needs one: `{% form 'user_login' %}` inside a narrow `{% dynamic %}` block, as in shopper24 `account/login-form`. *Verified by query, 2026-10-07.*

### Image slider not refreshing after gallery updates (2026-02-23)
**Symptom:** Customer uploads / changes images in a gallery, the gallery data
updates, but the image slider on the product or cart page does not reflect the
change until the user does a hard page reload.
**Cause:** Slider initialization happens once on page load and does not observe
gallery data changes.
**Workaround:** Trigger a slider re-init hook after any gallery mutation, or
force a reload as a last resort on pages where the issue is visible.

### Date input failure in some Chrome / older Safari (2026-03-16)
**Symptom:** Customer cannot select a date on a form date-picker input in certain
Chrome versions and older Safari builds.
**Cause:** Browser-level `<input type="date">` implementation bug — not a Pixfizz
bug, but it affects Pixfizz forms.
**Workaround:** Where date selection is critical, use a JS-based date picker
rather than relying on the native `<input type="date">`. Document the affected
browsers in customer-facing support docs so they know to update their browser.

### Worker JS impacting site speed / SEO (2026-03-31)
**Status:** Under investigation as of 2026-03-31. No fix documented yet.
**Symptom:** Worker JS loading is impacting Core Web Vitals and Lighthouse SEO
scores on at least one site.
**Action:** Track separately — do not assume a fix is available when scoping SEO
work on a site that depends on Worker JS. Confirm current status before
committing to a performance target.

### CSV export filter excludes anonymous projects (Rapid)
**Status:** Known bug, 2026-03-16. To be fixed.
**Symptom:** CSV export of projects, when filtered, does not include anonymous
projects on the Rapid site.
**Workaround:** Export without filters and filter in a spreadsheet, or wait for
the platform fix.

### Logged-out app error on custom-admin pages (2026-06-08)
**Status:** Platform rendering-order behaviour. Confirmed, with a working fix.
**Symptom:** Visiting a `shopper-admin` custom-admin page (e.g. `manage/dashboard`) while
logged out throws an app error.
**Cause:** The page body document renders **before** the `shopper-admin` layout's
`{% if user.is_admin %}` gate is evaluated. Admin-only snippet calls placed in the page
body (for example `{% snippet 'admin/forms/checkbox' %}`) therefore execute for
unauthenticated visitors and throw, because the layout gate has not run yet.
**Fix:** Wrap the entire page-body content in its own `{% if user.is_admin %} ... {% endif %}`
guard rather than relying on the layout gate. Alternatively, pass `fallback_content` to any
admin-only snippet call so a missing/blocked snippet degrades gracefully instead of erroring.
**Related:** Bootstrap modal CSS/JS is **not** active on the `shopper-admin` instance, so a
Bootstrap `.modal` renders as unstyled inline content. For modals inside custom admin, use a
pure-CSS `:target` toggle (or another no-JS pattern) scoped under a `pf-` prefix to avoid
clashing with the `s-` design-system classes.

### Add to Cart button carries no `type` attribute (2026-08-10)
**Status:** Confirmed on live product pages.
**Symptom:** Custom JavaScript that resolves the cart button as
`form.querySelector('button[type="submit"], input[type="submit"]')` gets `null`, so any
programmatic enable or `.click()` does nothing. A `.click()` on a still-disabled button is
silently swallowed — no error, no navigation, and the user simply stays on the page.
**Cause:** The real control is
`<button class="btn btn-block btn-primary add-to-cart-button">ADD TO CART · $20.00</button>`.
A `<button>` inside a form submits by default, but an attribute selector matches only the
*literal* attribute, and `type` is absent.
**Fix:** Resolve by class and visible text — `.add-to-cart-button`, or
`/add[\s_-]*to[\s_-]*(cart|basket|bag)/i` — never by `button[type="submit"]` alone.

### The photo upload window is a native modal `<dialog>`: no z-index paints over it (2026-09-28)
**Status:** Confirmed live. Platform-level: the upload window is the same component on every site.
**Symptom:** A site-wide overlay element (a custom cursor, a toast, a banner) set to the maximum z-index disappears while the photo upload window is open. On a site that sets `cursor: none` for a custom cursor, the shopper sees no cursor at all.
**Cause:** The upload window is `<px-upload-dialog>` wrapping `<dialog class="px-upload-dialog">`, opened with `showModal()`. A modal dialog renders in the browser's **top layer**, which paints above every z-index on the page. Bootstrap `.modal` (z-index 1050) is not a top-layer element and is not affected.
**Fix:** Move the element inside the open modal dialog while one is open, and back to `<body>` when none is. Run the check on the event that drives the element (for a cursor, `mousemove`) and keep the node reference in JS, so it is re-attached to `<body>` if the dialog leaves the DOM:

```js
var top = null;
try { var open = document.querySelectorAll('dialog[open]');
  for (var i = 0; i < open.length; i++) { if (open[i].matches(':modal')) { top = open[i]; } } } catch (e) {}
var host = top || document.body;
if (el.parentNode !== host) { host.appendChild(el); }
```

`position: fixed` children of the dialog still position against the viewport only while the dialog has no `transform`, `filter` or `contain`. `.px-upload-dialog` has none (verified by computed style); check before reusing this on another dialog.
**Diagnosis in one call:** `document.querySelector('dialog:modal')`. Anything returned means the page is in top-layer territory and z-index is irrelevant.
**Related:** with `html { scroll-behavior: smooth }` in the site CSS, setting `scrollBehavior = 'auto'` and calling `scrollTo` in the same tick still scrolls smoothly, because style has not been recomputed yet. Read `getComputedStyle(document.documentElement).scrollBehavior` before `scrollTo` to force it.
**Related, button classes:** the dialog's buttons get their look only from the class attributes the caller passes; the canonical set is the one the standard Shopper upload (`product/px-option`) passes (`26_CUSTOM_DESIGN_TOOLS.md` § Open the platform upload dialog standalone). A parent safety net, `helpers/px-upload-dialog-defaults` (a `MutationObserver` in `layouts/index`, before `custom-body-scripts`, that gives any unclassed dialog button the Shopper classes and logs a console warning), is **proposed, not shipped**; it was tested only by injection on one dark child, 2026-10-22.

### CSS filters on the product preview must target the parent of `px-design-preview` (2026-10-21)
**Status:** Confirmed in page. Platform-level (the `px-design-preview` web component) plus template-level (Shopper PDP gallery markup).
**Symptom:** A `filter` (for example `grayscale(1)` for a black and white range) set on the product page preview computes but changes nothing on screen.
**Cause:** `px-design-preview` draws its image inside a shadow root whose host is `:host { display: contents; }`, and the inner `<img>` has no `part` attribute. A `display: contents` element has no box, so `px-design-preview { filter: ... }` has no visible effect; `px-design-preview::part(img)` matches nothing; `.px-product-gallery img` does not reach into the shadow root.
**Fix:** put the filter on the parent: `.px-product-gallery .px-item:has(> px-design-preview) { filter: grayscale(1); }`. Scope it to the page with `:has()` (see § 4, `request.path` in `style/custom.css`).
**Note:** preview only. The print file still goes to production in color, and storefront CSS does not reach the design tool editor (`17_DESIGN_TOOL.md`). *Verified in page on a child site, 2026-10-21* (computed filter on the host with no visual change; the same filter on `.px-item` turned a color test gradient grey).
**Reading the preview image from script (2026-11-03).** The image is a blob-URL `<img>` inside the shadow root: read it with `el.shadowRoot.querySelector('img')`, not `el.querySelector`. It draws to a canvas without tainting it, so `canvas.toDataURL('image/webp')` works. **Some designs return 403 to a logged-out render**, and their preview stays an empty `<img>` (6 of 19 designs on one client site): capture logged in, or plan stand-ins. Platform-level. *Verified by query, 2026-11-03.*

### Styling the checkout Order Summary rows and thumbnails (2026-11-02)
Template-level (Shopper 24 checkout). *Verified live on a client site, 2026-11-02.*
- **Design product thumbnails in the Order Summary are `px-project-preview`, not `<img>`.** The element is `display: contents` with a shadow root, and the inner image carries `part="img"`, so CSS on the element does nothing. Size it with `px-project-preview::part(img){width:48px;height:48px;object-fit:contain}` (the general rule is in `41_IMPLEMENTATION_PATTERNS_UPDATED.md` § `px-project-preview`). Static products use a plain `<img class="img-fluid">`, so style both.
- **Row structure:** `section.checkout-page .col-md-5 .px-rounded-top > ul.list-group > li.list-group-item`, each a `.row` with `.col-4` (thumbnail) and `.col` holding one `<p class="mb-4 ...">` with the title link, quantity span, `<br>`s and price span. `p{display:contents}` on that paragraph, a flex `.col` and hidden `br` put quantity, price and any appended note on one line without touching the markup. `mb-4` carries `!important` in Bootstrap 4, so margin overrides need `!important` too. On a 9-line cart this cut the list from 1,364 px to 633 px with no sideways scroll at 375 and 1200 px.

### A theme stylesheet gives `<label>` `display: contents` in page content (2026-10-19)
**Status:** Confirmed live on experience.pixfizz.com. Template-level.
**Symptom:** A pill, tile or card built on a `<label>` inside page content ignores its padding, background and border.
**Cause:** a cross-origin theme stylesheet sets `label { display: contents }` in that context, so the label has no box of its own.
**Fix:** give the component `display: inline-flex !important` (or `grid`) scoped to its own class.

### CSS-only filters built from radios jump the page to the top (2026-10-19)
**Status:** Confirmed live on experience.pixfizz.com. Template-level (Shopper 24 pages).
**Symptom:** On a CSS-only filter (hidden radio inputs plus labels, `#r:checked ~ .grid ...`), every click on a label scrolls the page back up to the filter bar.
**Cause:** clicking a label focuses its radio and the browser scrolls the focused element into view. With the radios at the top of the section (`position: absolute` in a positioned wrapper), each click scrolls there.
**Fix:** `position: fixed; top: 0; left: 0; opacity: 0; width: 1px; height: 1px; margin: 0; pointer-events: none` on the radios. A fixed element is always in the viewport, so focus does not scroll, and the sibling selectors keep working because the DOM order is unchanged. *Measured: scroll position 1142 to 0 before the fix, 937 to 937 after.*

### Animated GIF product images are served full size on shop tiles (2026-10-26)

WebP and JPG product images on collection tiles are served through the CDN thumbnail path (`cdn.pixfizz.com/.../thumbnail/500/~/<file>`, 10 to 30 KB). Animated GIF product images were served from the original path at full size: 8.5 to 8.8 MB each for a 600x600, 50-frame GIF. Never use an animated GIF as a product or design image. Use a WebP still for the tile; for motion use an animated WebP (about 0.8 MB at 500px) or a lazily loaded MP4. Platform-level (CDN). *Verified by query, 2026-10-26.*

### The photo prints page renders the whole catalog on the server (2026-10-26)

`/site/prints?collection=<path>` renders the entire collection inline (`product/photo-prints` and its recursive option snippets). Server time grows with the number of print sizes (collections of 50 to 71 sizes measured at 4.7 to 8 s). Keep prints collections to the sizes a lab actually sells. Template-level (Shopper 24). *Verified by query (`x-runtime`) on three sites, 2026-10-26.*

**The CMS page cache shows in a response header.** `x-cms-cache-hit` reads `false` (miss or cache off) or `partial` (served from cache, about 0.2 s). Two sites returned `false` on every request; another returned `partial` on repeats. Test any site by fetching a page twice and reading `x-cms-cache-hit` and `x-runtime`. Platform-level. *Verified by query, 2026-10-26.* How the cache is enabled per site is not verified (pending confirmation).

**After a snippet write, some pages keep serving the earlier render for a while** (seen minutes after the write). Add a throwaway query string (`?nc=1`) when verifying, and do not report a page as not updated until a cache-busted load has been checked. Platform-level. *Observed live, 2026-10-26.*

**A snippet served as a page can lag on some servers for about two minutes.** After a snippet write was applied and read back, `/site/<snippet>.js` still served the old version from some servers for about 2 minutes, with no HTTP cache involved (`x-cms-cache-hit: false`, `max-age=0`). Before testing, request the served file 10 or more times and wait until every response matches the new version. Platform-level. *Verified by repeated requests, 2026-11-06.*

### Site search results can link into test or hidden collections (2026-09-30)
**Status:** Open. Platform-level indexing behavior, mechanism unknown.
**Symptom:** On a child site, a search for a main product word returned nine results, all with URLs inside a `...-test` or `...-old` collection, while the same products also sat in the real, visible collection.
**Rule until the mechanism is known:** before turning on `admin/checklist/search` for a site, run three searches for its main product words and check that no result URL contains a test, old or hidden collection path. Clean those collections out first. How the index chooses a collection path for a product that sits in several collections is not verified.
*Verified by query on a live child site, 2026-09-30.*

### Site search reads the product feed (2026-11-17)
Template-level (Shopper 24 parent `search/worker.js`) on a platform route. Admin side (the daily crawl feeds it): `18_ADMIN_NAVIGATION.md` and `40_PLAYBOOK_UPDATED.md` § *A Product Is Missing From Storefront Search*.
- `/site/search/worker.js` builds its lunr index from `/feed/products.json` (fetched with `credentials: 'omit'`), not from `search/index.json`. Indexed fields: `custom.collection`, `design_name`, `design_code`, `design_msp_code`, `product_name`, `description`. `custom.hide_from_search = 'true'` drops a product; the result link is `custom.search_link`, else `link`. *Verified by reading source, 2026-11-17.*
- **An empty feed means empty search.** On one child `/feed/products.json` returned `products: []` (the demo site returned 1,085), and its `/feed/products.xml` (loops `website.collections`) had no entries either. Likely cause: the feeds see none of that site's collections; not verified. **Launch and audit check:** open `/feed/products.json` and confirm the product count is not zero before turning on `admin/checklist/search`. *Verified by query, 2026-11-17.*
- lunr splits only on spaces, so titles run together (`P1ChallengingMaths(6ED)`) match almost no word search. A split-words field (camelCase, digits, punctuation) took one search from 0 to 28 results. Candidate for the parent worker.
- **A child cannot fix it with child pages** (pages are parent-only, `13_TEMPLATE_BOUNDARIES.md`): child `search/index.json` and `search/worker.js` were never served. What works: override `modals/search` and start the worker from an inline `<script type="text/plain">` source with `new Worker(URL.createObjectURL(new Blob([...])))`. In a blob worker `self.location.origin` is the page origin, so use absolute URLs. A child built this way on the old parent page `search/index-unused.json` depends on it: do not delete or rename that page without moving such children first. `{{ 'lunr.min.js' | asset_url }}` in the child override resolves to the parent's asset. *Verified live on a client site, 2026-11-17.*

### `.btn { display: inline-flex }` collapses the Add to Cart price gap; tab underline offset (2026-11-18)
- If site CSS sets `.btn { display: inline-flex }`, the Add to Cart label and `<px-product-price>` become separate flex items and the space between them collapses. Fix: `body .add-to-cart-button { gap: 0.35em; }`.
- The product page `.nav-tabs` has 1px `padding-bottom` from the parent. A custom 3px active-tab underline over a custom 2px tabs border needs `margin-bottom: -3px` on `.nav-link` (border plus padding), not `-2px`, or a 1px line shows under the active color. Give inactive links `border-bottom: 3px solid transparent` so heights match.

Template-level (Shopper 24). *Verified live at 1280 and 375 px on a client site, 2026-11-18.*

### One address form for checkout and My account; country filter limits (2026-11-22)

- **Checkout and My account render the same snippet, `account/address-form`** (`checkout/checkout-standard-addressform` and `checkout/ncu-addresses` both call it). Change country lists there.
- **`admin/checklist/country-filter`** is a newline-separated list of country names, exactly as the platform names them. Blank means every country. It only filters: it cannot set the order, and the default selection is fixed to `US`. To change the order or the default, override `account/address-form` on the child.
- The State field shows a free-text region input for countries other than US, Canada and India, and it is not required.

Template-level (Shopper 24). *Verified by reading source and live, 2026-11-22.*

### VAT line: keys, where it shows, what it computes (2026-11-25)

**`admin/checklist/activate-vat-rate` and `admin/vat-rate`.** `vat-rate` is 1 plus the rate (`1.20` for 20%; parent default blank); the switch is `TRUE`/`FALSE` (parent default `FALSE`). Set `vat-rate` first, then the switch, so the switch is never on with a blank divisor.

- The line is the VAT share of a VAT-inclusive price: the total does not change (subtotal 5.00, tax 0.83, total 5.00 at 1.20). *Verified live at checkout, 2026-11-25.*
- It shows at checkout only, never on the cart page, signed in or out. Checkout totals render only after sign-in, so it cannot be read from a signed-out cart. *Verified live, 2026-11-25.*
- From the checkout source (not verified live): line = (orderlines total + extra fees) minus that divided by the rate; shipping is left out and promo and automatic discounts are not deducted. The label is the `Tax` translation in namespace `cart`, so a non-English site needs that translation.

Template-level (Shopper 24). See also `21_SHOPPER_CHECKOUT_POLICY.md` § Tax model.

### A filter on `<body>` makes fixed modals page-tall; the dissolve page loader did this until 2026-12-14

Any `filter` or `transform` on `<body>` makes it the containing block for `position: fixed`, so the cart fly-out, search and login modals grow as tall as the whole page and their bottom buttons drop below the fold. `admin/checklist/page-loader-style` = `dissolve` left `filter: blur(0px)` on `<body>` after its fade (animation fill mode `both`). Fixed on the shopper24 parent on 2026-12-14 (`helpers/page-loader`, `animation-fill-mode: backwards`); a child stopgap for it can be removed. Template-level. *Verified live, 2026-12-14.*

### Pickup contact name boxes revert to the signed-in user's name (open parent defect, 2026-12-17)

`checkout/pickup-contact-details` defaults First and Last Name to `form.values...` and then `user.first_name` / `user.last_name`, with no `cart.custom` step. After any other async `cart_update` re-render of the checkout section, the boxes show the signed-in user's name again instead of what the customer typed. Rule for every cart field input: default `form.values` -> the cart's value -> the user's value, as the phone field already does. Template-level (Shopper 24), parent fix candidate. *Verified by reading source, 2026-12-17.*

## The Add to Cart control

Measured on a live Shopper product page, 10 Aug 2026.

```html
<form class="project_create">
	…
	<px-option code="…">…</px-option>
	…
	<button class="btn btn-block btn-primary add-to-cart-button">ADD TO CART · $20.00</button>
</form>
```

Three things matter to anything that scripts against it:

- **The form is `.project_create`**, not `.product-form`. The artwork/option elements are
  inside it, so `closest('form')` from a `px-option` reaches it reliably.
- **The button carries NO `type` attribute.** A `<button>` inside a form submits by
  default, but `form.querySelector('button[type="submit"]')` matches only the *literal*
  attribute and therefore **returns null**. This is a silent failure: the selector finds
  nothing, whatever depended on it quietly does not happen, and no error is raised.
- **Resolve it by text and class instead:**

```js
	/add[\s_-]*to[\s_-]*(cart|basket|bag)/i
```

  tested against the element's `textContent`, `value`, `aria-label`, `title`, `id` and
  `className`. That matches both the visible label and the `add-to-cart-button` class.

**A disabled button ignores `.click()` silently.** Anything that programmatically submits
the product form must re-enable the button first, and must therefore be able to find it.
The two failures compound: a resolver that returns null cannot re-enable anything, so the
click is swallowed and the customer stays on the product page with no error shown.

### Reading the product price from JavaScript (2026-08-10)
**Status:** Confirmed. Applies to any custom tool or snippet mirroring the live price.
- The price is rendered by a `px-product-price` web component, not by static markup.
  Read that element, and fall back to its `initial` attribute.
- **Do not scrape `.product-price` text.** On any product with
  `product.custom.regular_pricing` set, `product/product-details` renders the struck-through
  pre-discount price **first** inside the same block, so a non-global regex returns the wrong
  number. Verified: a product selling at $29.00 reported $45.00. If a text scrape is
  unavoidable, strip `<s>` and `<del>` content first.
- **A `MutationObserver` must sit on the `px-product-price` element itself.** It replaces its
  own contents, so watching a parent leaves the reader stale after a variant change.
- **Do not compute per-unit price by dividing total by quantity in JavaScript.** It disagrees
  with the platform on rounding, and on any ladder with a fixed component it is a different
  number. When `display_each_pricing: true` is set on the product, the page already renders
  the platform's own per-unit figure in a second `px-product-price` instance carrying
  `unit-price="true"` — read that.

### Hide, don't replace, a computed price (2026-09-09)

Extends the price-reading entry above. The four reading traps — read the `px-product-price`
custom element directly, fall back to its `initial` attribute then to a `.product-price`
scrape, strip `<s>` and `<del>` from any scrape because `product/product-details` renders the
struck regular price alongside the sale price when `regular_pricing` is set (verified: a $29.00
product reporting as $45.00), and take per-unit price from the second instance carrying
`unit-price="true"`, which needs `display_each_pricing: true` **on the product** — are all
recorded above and are unchanged. What follows is the writing side.

**Leave `px-product-price` in the DOM and merely hide it** with an inline style, once a figure
has been computed successfully, restoring it whenever the total quantity is zero. If the added
code ever throws, the platform's own figure is still on screen and the button looks untouched.
Select the **in-button instance specifically** —
`.add-to-cart-button px-product-price:not([unit-price])` — so a `display_each_pricing` unit-price
instance is left alone.

Compute from Liquid-supplied numbers (`data-value-price` on each input, `{{ product.price |
plus: 0 }}` as the base), never by parsing the component's rendered text.

**Any duplicated price arithmetic drifts, and the drift conditions belong next to the code.**
The figure becomes wrong the moment the product gains any of:

- a quantity break or tiered pricing ladder on the base price
- a second option carrying a price
- `regular_pricing` strike-through discounts
- a Ruby pricing formula doing anything other than a flat per-unit rate

For a flat base plus per-value adders it is exact. Beyond that, pull it. Same warning as the
"do not divide total by quantity" rule above, and it applies with equal force.
*Verified live on a child site (adult sizes billed at $17 against a $15 base while the button
read $15 — a display fault only, the cart was correct), 2026-08-20.*

### A price shown outside `px-product-price` must include default-variant surcharges (2026-09-27)

On a collection-driven PDP (`product/details-filter-dual-mode`) each size is a separate sibling product, and reading a sibling's price in Liquid gives its **base** price. The figure the shopper sees in `px-product-price` is the base **plus** the surcharge of every preselected default variant. Where a default variant carries a surcharge (for example a mounting option preselected on the smaller sizes), a size pill or "from" label built from sibling base prices disagrees with the headline price on the same page.

- Before shipping any price-in-pill or listing price, check whether any default variant carries a surcharge. Either add the default surcharges into the figure, or make the no-surcharge value the default (a commercial decision for the lab, not a template one).
- When auditing a product, read which radios are checked, not only the base price.
- **Quick check:** on the PDP, compare the `px-product-price` element's `initial` attribute with its shadow-root text. Different values mean a surcharged default.

Template-level (Shopper 24). *Verified by query on live child PDPs, 2026-09-24 and 2026-09-27.*

### Gallery arrows and driving the platform gallery (2026-09-09)

**Stock Shopper hides the gallery arrows until hover, which on touch means never.** That is why
a second image goes unnoticed on mobile. An always-visible override is correct, but **scope it**
— `:has(.px-item + .px-item)` — so single-image galleries keep the clean look.

**Do not reach into the gallery's IIFE.** `product/gallery/standard` ends in an IIFE that owns
scroll, snap, arrows and `data-selected-idx`, and exposes nothing. To move the gallery from
outside, **dispatch a click on its own thumbnail**: the gallery binds its click handler to the
gallery **element** rather than the navigation div, specifically so it survives fragment
reloads, so a bubbling click drives it through its own code path.

Keep external buttons in step with a `MutationObserver` on `data-selected-idx`, which also
covers the customer swiping or using the arrows.

**`data-selected-idx` changes only after the scroll settles (2026-11-01).** `.px-display` is a
horizontal strip (`scroll-snap` on x, `scroll-behavior: smooth`). Arrows and thumbnails call
`scrollTo` on it; `data-selected-idx` and `data-selected-ridx` are set only by an
`IntersectionObserver` (threshold 0.99) once a slide is fully in view. Anything layered over
slide 1 must not depend on that observer firing. Site CSS that forces `overflow-x: hidden` on
`.px-display` (seen on two client sites) also stops customers swiping the strip by touch.
Template-level. *Verified by reading the live page script, 2026-11-01.*

**The auto-switch pattern (a value carrying a preview-face marker moving the gallery on
selection) is not verified live** — written and render-tested offline, nothing loaded on a live
Shopper URL.

### Editor locale needs editor-namespace translations imported (2026-09-09)

Passing the locale in the theme `setup()` call and enabling the language under
**Settings → Translations** does **not** translate the editor. Editor translations live in the
**`editor` namespace**, which is not populated by enabling a language: they must be **exported
from a site that already has them and imported here**.

Admin path: `/admin/translations?namespace=editor&locales[]=<iso>`

*Confirmed by Pixfizz, not independently verified.*

### A child's CMS backup can hold a stale copy of a parent snippet (2026-08-10)
**Status:** Confirmed on a live child site.
**Symptom:** A snippet present in the child's CMS backup is **not** what the site renders.
Observed on `collection/collection-filters-static`, where the backup's version built product
cards one way and the live render (inherited from the parent) built them another, with markup
and scripts in the live version that appear nowhere in the backup.
**Cause:** The child had no active override. The parent's newer snippet was rendering, and the
backup carried an inherited copy from whenever it was last synced.
**Two consequences:**
1. The backup is not a reliable picture of the parent. A snippet being *present* in the
   backup does not mean its *content* matches the parent's.
2. "Copy it down and edit it" silently reverts parent improvements — filter fixes,
   accessibility work, new card fields — with nothing in the diff to notice, because the diff
   is against the stale copy.
**Rule:** Before overriding any snippet, get its current source from the parent admin or from
the rendered page, never from the child's backup. Then change only what must change and leave
the rest verbatim.
**Prefer not to override at all when the change is presentational.** Scoped CSS on the
section wrapper does the job without freezing hundreds of lines of parent logic, and stays
correct when the parent snippet moves on.
**Corollary:** the parent-first rule (a child can only override a snippet the parent already
has) still holds, but the inverse does not — a snippet **absent** from the child's backup may
well exist on the parent and be perfectly legal to override for the first time. Confirm from
the parent admin rather than treating absence as proof it does not exist.

### Parent defects that silently disable a setting (2026-08-26)

1. **`font-body` is matched lowercase only.** `html.head` loads the Google Fonts link when
   `admin/checklist/font-body` is exactly `lato`. `pages/setup/storefront` writes `lato` /
   `open-sans`, but **`pages/manage/branding` writes `Lato` / `Open Sans` with capitals**, so
   setting the body font from the branding page does nothing.
2. **The kiosk idle-screen logo test is inverted.** `kiosk/idle-screen` tests
   `has_logo != blank`, but the parent ships `update-website-logo` = `FALSE`, and
   `'FALSE' != blank` is true — so the idle screen renders `header/logo` on every site that
   explicitly said it has no logo. The correct test is `has_logo == 'TRUE'`.
3. **`admin/checklist/admin/checklist/kiosk-picker-idle-seconds` exists** as a double-prefixed
   snippet path, a creation typo. `kiosk/style` also has a doubled `}` closing the token block.

### A trailing newline in a value snippet silently breaks every flag (2026-08-24)

**A value snippet written into a CMS tar must be byte-exact against the parent, including its
trailing newline or the absence of one.** Checklist and other value snippets on shopper24 carry
**no trailing newline**: the body of `admin/checklist/search` is exactly `TRUE`, four bytes.

The parent reads them by capture-and-compare, and `capture` does not trim. A generator that
writes `"TRUE\n"` produces a capture of `TRUE\n`, `TRUE\n == 'TRUE'` is false, and **every
comparison of that flag fails, silently, forever.**

The signature sends you the wrong way: the tar imports with no error, the snippets are present
in admin at the right paths with the right descriptions and values that look correct on screen,
the logo and theme colours and contact details are all visibly right — and the homepage, the
promotion bar and the logo position are all still the parent template's. The natural reading is
"checklist flags do not import". They import perfectly; they just never match.

**The tell:** interpolated values are unaffected, because a trailing newline in printed output
is invisible. Only compared values break. So if the brand colours took and the flags did not,
this is the bug, every time.

Anything read through `{% capture %}` and tested with `==` is affected — in practice the whole
of `admin/checklist/*`, and any `style/*` or `website/*` value used in a conditional rather
than emitted. When unsure, assume compared and write it byte-exact. The one-line generator fix
is to carry the seed's own trailing whitespace:

```python
seed_tail = seed_body[len(seed_body.rstrip("\r\n")):]
body = body.rstrip("\r\n") + seed_tail
```

Two companions found in the same session:

- **Which navigation style renders is an admin setting a tar cannot read or set.** Overriding
  one `navigation/style*` and writing "confirm the style" into a checklist has produced a
  wrong-navigation first delivery repeatedly. Override **every** navigation style the parent
  ships, and put anything that sits in the header beside the nav — currency picker, language
  switcher — into all of them too.
- **`admin/checklist/no-index` ships `TRUE` on the parent.** Any live storefront needs it set
  to `FALSE`. Nothing on the page shows it.
- **Build stamps.** Every structural override should carry
  `<!-- <slug>-build <date> :: <snippet name> -->` as its first body line. It survives into the
  rendered page and turns "is this surface mine or the parent's?" into a view-source check, and
  it names which navigation style is actually rendering.

### Splitting snippet output on a captured newline: strip every item (2026-10-13)

The checkout page builds its payment list by splitting the output of `checkout/available-payment-methods` on a `newline` captured at the top of the page. The snippet was stored with CRLF line endings and the page with LF, so every method name kept a trailing carriage return, the `case` matched nothing, and checkout showed the **Payment** heading with no methods under it, on every site using the page. It surfaced after an ordinary one-line save of the page in the admin editor. Fixed on the parent by `assign px_pm = payment_id | strip` and `case px_pm` inside the loop, which works for either line ending. The same hazard hit `collection_filters` (§ 21.1).

- Any Liquid that splits snippet output on a captured newline must `strip` each item.
- After any checkout page save, load a real checkout down to the Payment block before reporting done; a matching page body does not prove payment works.
- Check line endings against the live API raw read. CMS backups strip CR on export, so a backup cannot show the fault.

Template-level (Shopper 24). *Verified by query, 2026-10-13.*

### Production time "1 day" prints the collection's value (2026-10-13)

The product page variants that print "Production Time:" (`product-details` and siblings) have a branch for `product.custom.production_time == 1` that prints `{{ collection.custom.production_time }} day`, so a product set to 1 day shows the collection's number, or nothing. Fix in an override: print `product.custom.production_time` in that branch. Separately, `product/production-time` (the dynamic variant) expects string values (`'2 days'`, `'same day'`) while the static branch treats `production_time` as a number: one field, two conventions. Not checked against the live parent after 2026-10-02. Template-level. *Verified by reading source, shopper24 backup 2026-10-02.*

### `delivery-box-style` and `new-checkout-ui` are per-child keys (2026-11-18)

`admin/checklist/delivery-box-style` (`CLASSIC` default, `TIMELINE`, `BAND`) and `admin/checklist/new-checkout-ui` (`FALSE` default) are per-child checklist overrides; a child without an override runs the parent default. `TIMELINE` drops its ready-by header when products have no production time, so collect production days before switching. Template-level. *Seen in a live site audit, 2026-11-18.*

### `default-delivery-option` values are `public` / `private` (2026-08-24)

`admin/checklist/default-delivery-option` controls which delivery method is preselected on
`/site/checkout`.

| Value | Effect |
|---|---|
| `public` | Preselects **In-store pickup** |
| `private` | Preselects **Deliver to my address** |
| `none` | Nothing preselected — the shopper must choose (parent default) |

The naming is **address type, not delivery type**: a public address is a store or pickup
location owned by the site, a private address is the customer's own. Anyone guessing from the
checkout UI would try `pickup` / `delivery` and get silent no-ops, because the radios carry ids
`checkoutPickup` / `checkoutDelivery` and `value="on"`.

Proved by `account/v2/order-details`
(`{% if order.address.is_public %}Pickup Address{% else %}Shipping Address{% endif %}`) and by
`checkout/shipping-options`, which renders shipping services only
`{% unless cart.address.is_public %}`.

**No Liquid snippet in the shopper24 tree consumes this key** — the platform's own checkout
page reads it, like the `/site/cart` shell. It cannot be traced by grepping snippets. The
parent ships it as `none` with an **empty Description**, which is why the value set is
undiscoverable from the CMS; any site override should carry a Description listing the accepted
values.

Two traps: the trailing-newline rule above applies, and the importer is wipe-and-replace, so
setting this in admin and later importing a CMS bundle that does not carry the override
silently reverts it to `none`. Related keys: `pickup-in-store` (`TRUE` enables the pickup
option at all), `disable-delivery`, `display-shipping-options`,
`dont-require-pickup-contact-details`. Setting a default does not remove the other option.

Sites migrated to the r3w settings architecture read this through `shopper/config` and the
`shopper_settings` Custom Type delta rather than the checklist snippet — same values, different
storage.


### Live `selectors:` re-renders patch the DOM, they do not replace it

A live form re-render (`selectors:` on an async form) is applied with a DOM-diffing patch. **An unchanged node survives**, so a one-shot hook on it (an `onload` on a `<style>`, an insertion-triggered script) fires once and never again while the node is unchanged. Any automatic write driven this way must (a) wait for `.px-live-fragment-loading` to clear before posting, because concurrent `cart_update` posts can each save a stale `custom` hash and wipe each other's field, and (b) re-check its own result and retry a capped number of times rather than relying on re-insertion. Give the hook element a stable `id` so a retry can find the current node. *Verified by reading the live platform bundle, 2026-09-21.*

## 18. Generated CSS Is Appended After `style/custom.css`

`/site/custom.css` is not just the `style/custom.css` snippet. Shopper serves one stylesheet
containing that snippet **followed by** rules it generates from the `style/color-*` value
snippets. The generated rules carry `!important` and use three-class selectors. Confirmed in
the live DOM, all from the same sheet, in this order:

| Order | Selector | Value | Source |
|---|---|---|---|
| 1 | `a` | site token | the snippet |
| 2 | `.navbar .nav-link` | site token `!important` | the snippet |
| 3 | `.brand-nav-cta .nav-link` | `#ffffff !important` | the snippet |
| 4 | `a` | generated colour | generated |
| 5 | `.navbar-light .navbar-nav .nav-link` | generated colour `!important` | generated, from `style/color-font` |

Rule 5 is `(0,3,0)` with `!important` and comes last, so it beats rules 2 and 3, which are
`(0,2,0)`. **Adding `!important` to a two-class selector does nothing about this** — the
generated rule already has it and wins on specificity.

**The rule: any nav colour set in `style/custom.css` must out-specify
`.navbar-light .navbar-nav .nav-link`.** Scope under `.navbar-light .navbar-nav` to reach
`(0,4,0)`:

```css
.navbar-light .navbar-nav .nav-link { color: var(--brand-ink) !important; }
.navbar-light .navbar-nav .brand-nav-cta .nav-link { color: #ffffff !important; background-color: var(--brand-accent) !important; }
```

Observed cost of getting this wrong: a nav CTA rendering the generated font colour on the
brand background at a contrast ratio of **2.28:1**, live and unnoticed for six days. After the
specificity fix, 5.88:1.

Assume the same applies to anything else the platform generates from a value snippet. Before
assuming a custom colour has landed, read the computed style off the live element rather than
the snippet. Thirty-second diagnostic in the console on the live page:

```js
const el = document.querySelector('.brand-nav-cta .nav-link');
Array.from(document.styleSheets).flatMap(ss => { try { return Array.from(ss.cssRules) } catch(e) { return [] } })
  .filter(r => r.selectorText && r.style && r.style.color && el.matches(r.selectorText))
  .map(r => [r.selectorText, r.style.color, r.style.getPropertyPriority('color')]);
```

The last matching rule with the highest specificity wins. Reading the snippet source will not
tell you this, because the snippet is only half of the served file.

Related, same cause: `theme.min.css` carries
`.navbar-light .navbar-nav .nav-link { text-transform: capitalize }` at higher specificity, so
a nav label written in sentence case renders title-cased unless the override matches that
specificity.

---

### 18.1 The parent's own CSS in `pages/custom.css` also outranks a child

The ordering in § 18 is not limited to generated color rules. The parent's `custom.css` page also carries the parent's own large feature-build CSS (one observed block ran to about 7,000 lines), printed **after** the child's `style/custom.css`. At equal specificity the parent's rule wins, including over a child's `!important` when the parent's rule is also `!important`. Observed offenders include an unscoped `h1, h2, h3, h4 { margin: 0 }` reset and `!important` colors on `.btn-primary` and form inputs.

**Rule for a child theme:** prefix a global element or Bootstrap-class override with one extra type selector (`body h1`, `body .btn-primary`) to outrank the later parent rule. A class of the child's own is unaffected. Confirm with the live computed style, not by reading either file. *Verified by reading source, shopper24, 2026-09-23.*

**The unscoped heading rule sits in the film builder block and does more than reset margins.** The parent `custom.css` page carries, inside the film builder (`pxfb`) CSS but not scoped to `.pxfb`:

```css
h1, h2, h3, h4 { color: inherit; font-family: var(--font-display); font-weight: var(--display-weight); letter-spacing: var(--display-tracking); line-height: 1.08; margin: 0; }
```

The three variables are defined only inside `.pxfb` scopes. Everywhere else they are undefined, so on every Shopper 24 page headings fall back to the inherited body font, `font-weight` falls back to normal (400), `margin` is 0 and `line-height` is 1.08. A child `h1, h2, h3 { font-family: ... }` loses to it at equal specificity.

- **Child workaround:** define the variables on `:root` in the child `style/custom.css` (`--font-display: <display stack>; --display-weight: 700; --display-tracking: -0.01em;`). The `.pxfb` scopes still override them for the film builder. The `body h1` prefix above also works.
- **Proper fix (parent, needs Pixfizz):** scope the rule to `.pxfb h1, .pxfb h2, .pxfb h3, .pxfb h4`, then check Shopper 24 sites for headings that lost weight or spacing since the block was added.
- Same file: at `max-width: 767.98px` the parent sets `.btn { font-size: 90% }`, which beats a child button class of equal specificity. Use `.btn.<class>` in child CSS.

Template-level (Shopper 24 parent). *Verified by query (CSSOM rule list on a live child page) and by reading source (parent backup), 2026-09-29.*

### 18.2 Dark child themes: the parent styles the tokens do not reach

Template-level (Shopper 24 parent CSS), so every dark child hits these. The fixes live in the **child's** `style/custom.css`; nothing changes on the parent. Found on a dark child, 2026-10-01; the full checkout was confirmed reading correctly on dark after the fixes. **The checkout is high risk: after any change here, walk the whole checkout on the live site** (address, delivery, payment, store-closed notice) before handing over.

| Where | What the parent hard-codes | Child fix |
|---|---|---|
| Checkout page | `.checkout-page { background-color: #f6f6f6; }`, so every heading and label in the ink color disappears on a dark child | `html body .checkout-page { background-color: var(--color-bg) !important; }`, plus `.card` and `.list-group-item` borders and `.custom-control-label::before` for the radios |
| Checkout delivery icons | `icons/store.svg` uses `fill="currentColor"`, but `icons/ship.svg` has paths with no fill, so the truck renders black | `html body .checkout-page .list-group-item .ml-auto svg { color: var(--color-ink); }` and the same selector with `svg path:not([fill]) { fill: currentColor; }` (verified live) |
| Bootstrap modals | `.modal-content` is white, so the cart's store-closed notice and the password reset pop-up print ink on white | Style `.modal-content` dark site-wide |
| Cart quantity stepper | `.main.cart .quantity input { color:#111 }` and `.main.cart .input-group button { color:#222 }` (specificity 0,3,1) beat an `html body .quantity ...` override (0,2,3); the minus icon's path has no `fill="currentColor"` | Use `html body .main.cart .quantity ...` and set `svg path { fill: currentColor }` |
| Two-way toggle (`px-toggle`) | Selected label `#191c1d` and a white track, so on dark the selected label vanishes | Restyle the label names, the track and the knob |
| Photo upload window (`dialog.px-upload-dialog`) | White; its back and close icons are background-image SVGs with a dark fill, so `color` does nothing | `filter: invert(1)` on those icons. The QR code `img` sits in a fixed 180 px box; adding padding needs `box-sizing: border-box` or the bottom is clipped |
| Image swatches | Two outlines: the parent's ink outline on the hovered `img` plus the selected outline on `span.label-img` | On round swatches use one ring on the span with `border-radius: 50% !important` |
| New checkout UI (`checkout/ncu-assets` 1.0.1) | Light colors outside its variables: `.pxn-store.pxn-on` background `#fff`, `.pxn-store:hover` `#f8f9fa`, `.pxn-pill` background `#fff`, `--pxn-line` `#dee2e6`; headings inherit the light `--pxn-fg` `#212529` (observed live on a dark client site, 2026-11-03) | Remap the `.pxn` variables and those four rules, scoped `html body .pxn...`. See `21_SHOPPER_CHECKOUT_POLICY.md` § New checkout UI on dark sites |
| Stripe Payment Element (`checkout/stripe-checkout`) | Mounted with no `appearance`, so Stripe draws its light default (dark labels) inside its own iframe, where site CSS cannot reach (verified by reading source, 2026-10-02) | Not CSS: override `checkout/extra-checkout-code` with a script that calls `stripeElements.update({ appearance: { theme: 'night', ... } })` on the `px-stripe-form` element. See `21_SHOPPER_CHECKOUT_POLICY.md` § Payment Gateway Notes |

**General rule for dark children:** any parent SVG icon whose paths carry no `fill` renders black. When an icon vanishes on dark, check the snippet for `fill="currentColor"` before touching colors.

**Finding the winning rule** when a cross-origin stylesheet hides it from `document.styleSheets`: query the browser DevTools protocol (`CSS.getMatchedStylesForNode`), for example from Playwright.

## 19. Account v2 (`acv2`) Theming

Applies to any Shopper site running the v2 account area (`admin/checklist/account-v2-*`).

### Switching a site to account v2 (2026-11-06)

Template-level (Shopper 24).

- **The parent `admin/checklist/account-v2` is blank**, so a new child starts on the v1 account pages. *Verified by query on the Shopper 24 parent, 2026-11-06.*
- **Setting only `account-v2` is not enough.** The sites running v2 set `account-v2` plus every sub-flag (`account-v2-dashboard`, `account-v2-projects`, `account-v2-carts`, `account-v2-orders`, `account-v2-galleries`, `account-v2-dates`, `account-v2-addresses`, `account-v2-info`) to `TRUE`, and `account-v2-dashboard-layout` to `two-col`. Copy that full set when switching a site. *Verified by query on the headline demo site and a client site, 2026-11-06.*
- **The v1 URLs redirect on a v2 site:** `/site/account-orders` opened `/site/account/orders`. Old menu and email links keep working. *Verified live, 2026-11-06.*
- **v1 child overrides are not used by v2.** Overrides of `account/navigation`, `account/gallery-*` or `account/personal-info` stop applying once a site is on v2. List the site's overrides before switching and port anything they carried (four client sites had such overrides on 2026-11-06).
- **Dashboard defects, read 2026-11-06.** The v2 dashboard order status pill handled only the statuses C, S, M, D and P; any other status printed the raw letter (the orders and order-details pages handle all of them). The dashboard and the Saved Projects page used different rules for the edit link (the dashboard tested only `product.custom.add_to_cart`). *Verified by reading source, 2026-11-06.* Whether either has been fixed on the parent since is not verified.

The account area is its own token-driven design system. It does **not** use Bootstrap card or
list markup; it renders a bespoke `acv2-*` class system from
`account/v2/{sidebar,dashboard,orders,projects,carts,galleries,addresses,info,dates,calendars,order-details,empty-state}`.
Its CSS is generated into `/site/custom.css` **after** the site's own `style/custom.css`
snippet (§18), so equal-specificity overrides lose. Site CSS must out-specify:

- tokens: `div.acv2 { … }` `(0,1,1)` beats their `.acv2` `(0,1,0)`
- components: `div.acv2 .acv2-card` `(0,2,1)` beats `.acv2-card` `(0,1,0)`
- stateful: `div.acv2 .acv2-sidebar__item.is-active` `(0,3,1)` beats `(0,2,0)`

**One rule retokenises the whole area.** The platform block defines `--acv2-accent`,
`--acv2-accent-soft`, `--acv2-text`, `--acv2-text-muted`, `--acv2-bg-page`, `--acv2-bg-card`,
`--acv2-border`, `--acv2-radius`, `--acv2-radius-lg`, `--acv2-shadow`, `--acv2-shadow-sm` on
`.acv2`. `--acv2-accent` and `--acv2-text` are generated from `style/color-primary` and
`style/color-secondary`, so brand colour and ink already inherit; usually only the surface
tokens need restating. Stock defaults that clash with most brand systems:
`--acv2-bg-page: #f5f6f8`, `--acv2-bg-card: rgba(255,255,255,0.55)` with
`backdrop-filter: blur(14px)` (a glass look), `--acv2-radius-lg: 18px`. Glass must be removed
separately — `backdrop-filter` is a property, not a token:
`div.acv2 .acv2-card, div.acv2 .acv2-sidebar { backdrop-filter: none; }`

**Platform defect — `--acv2-accent-soft` is malformed.** The generator builds it by appending
an alpha suffix to the primary colour. Because the `style/color-primary` value snippet body
ends with a newline, the emitted token is literally `#RRGGBB\r\n1a` — an invalid colour. On
every site whose colour snippet ends with a newline (likely all of them) the stock active-nav
tint (`.acv2-sidebar__item.is-active`) and `.acv2-pill--primary` background both resolve to
transparent. It reads as "the active nav item has no highlight" rather than as an error. The
fix belongs in the generator (trim the value before concatenation); the site-side workaround is
to define the active state yourself.

**Buttons.** The theme emits generated button colours as
`.btn-dark { background-color: … !important; border-color: … !important }` and the same for
`.btn-primary`, so selector weight alone will not override them — those two need `!important`
too. `.btn-outline-secondary` and `.btn-light` carry no `!important` and override normally.
`btn-dark` does double duty in the account markup: `<a class="btn btn-dark">` is navigation and
`<button type="submit" class="btn btn-dark">` is the page's primary action. Split them by
element selector rather than restyling both.

**Inline styles in the parent snippets.** `account/v2/dashboard` writes `border-radius: 12px`,
`background: #f5f6f8` and `background: #eee` inline on the project thumbnail and gallery tile
wrappers. Only an attribute selector plus `!important` reaches them:
`div.acv2 [style*="border-radius: 12px"] { border-radius: 4px !important; }`

**The stock dashboard types the user's name out.** `.acv2-typing` sets `max-width: 0` and
reveals the name via the `acv2Type` keyframes with a blinking caret. Disabling it requires
resetting the width too — `animation: none` alone leaves `max-width: 0` and the name
disappears: `div.acv2 .acv2-typing { max-width: none; animation: none; border-right: 0; }`

**Testing gotcha — transitions mask computed values.** `.acv2-sidebar__item` and `.btn` both
transition `background-color`. Injecting or mutating CSS on a live page and reading
`getComputedStyle` immediately returns the transition's **start** value, which looks exactly
like "my rule lost the cascade" and persists long enough to fool a delayed re-read. Even inline
`!important` appears to fail, because transitions sit above `!important` in the cascade.
Reliable check: append a **fresh** element carrying the target classes and read its computed
style — new elements get initial style computation with no transition, which is the page-load
case you are trying to predict.

**Copy, not CSS.** The stock account strings are consumer photo-lab voice and come through
`{{ '…' | t: ns: 'account' }}`. On a B2B or trade site they read wrong and no amount of CSS
fixes them. Whether they can be retargeted through the translations mechanism rather than by
overriding the parent snippets is **UNCONFIRMED** — do not promise it.

---

### Saved project cards: show the front of a book cover (2026-11-23)

**A photo book on Saved Projects can show mostly white with a sliver of photo.** The project preview renders page 0, which on a book is the whole cover spread, and the account CSS crops it to the card (`object-fit: cover`), so the card shows the back cover and spine. *Seen live, 2026-11-23.* The parent snippet `account/v2/book-cover` (switched on with `admin/checklist/account-v2-book-covers`) draws the front half of the platform render with a hinge shade and drop shadow; it falls back to the platform preview for mapped previews, preview sets and timeouts. Cut prints and flat-preview tools are left out; `template.max_page_count > 2` marks books and calendars. Detecting a spread: `61_PIXFIZZ_API.md` (px-project-preview). Template-level.

### Show-more lists in account pages: use a plain `<button>` (2026-11-26)

A `<details>`/`<summary>` toggle inside the account v2 Orders page (summary styled as `.btn`) did not open on the live page; a `<button>` with an inline `onclick` that shows a `display:none` block works. Template-level (Shopper 24 account v2). *Verified live on a client site, 2026-11-26.*

## 20. Analytics — GA4 Tagging Defects on the Parent

Audited 2026-08-22 against the shopper24 parent. All of these are parent-level and affect every
child site unless overridden.

**`view_item` is double-counted on a GTM site.** Shopper ships two tagging paths and both fire:
an inline `gtag("event","view_item",{…})` call, and a
`dataLayer.push({event:"view_item", ecommerce:{…}})`. On a site with a GTM container GA4
receives `view_item` twice per product-page view — once with a numeric Google taxonomy category
code and once with the readable category. Any product-view count or view-to-cart rate is
inflated roughly 2×. The three snippets carrying the duplicate are `product/product-details`,
`product/product-details-filter` and `product/details-filter-dual-mode`: each already renders
`product/design-now`, which owns the dataLayer push, **and** also ends with
`{% snippet 'integrations/google/event/view-item' %}`. `product/product-details-fullpage` is
already correct. (Update 2026-10-17: since 2026-10-12 `view-item` is a `dataLayer.push` that is
skipped when the page already pushed `view_item`, which removes this duplicate; see the parent
facts list below.)

**Photo-prints pages emit no ecommerce event at all.**
`product/product-details-prints` does not render `product/design-now`, so its only `view_item`
is the gtag include — dead on any GTM site. (Update 2026-10-17: since 2026-10-12 that include
is a `dataLayer.push`, so photo-prints pages push `view_item`; not separately verified on a
photo-prints page.)

**`purchase` re-fires on refresh.** It is pushed unconditionally on render on `thank-you`,
`payment_success` and `confirmedorder`. A refresh re-fires with the same `transaction_id` and
GA4 counts it as new revenue. All three also fall back to
`user.orders | where: 'status', 'C' | first` when `order` is unset.

**Design products never joined item-level funnels.** `pages/editor-scripts.js` sent `item_id`
as `theme.code:product.code` — a different SKU from every other event. The theme belongs in
`item_variant`.

**`pages/editor-scripts.js` is the dataLayer copy of an older CMS add-to-cart trigger**: wait
for the editor project to load (`mobx.when(editor.store.project.loaded)`), then listen for
clicks on `.px-cart-button` (editor hooks: `17_DESIGN_TOOL.md` § Driving the Editor From a Script). It calls `fbq()`
unguarded, so it throws on every site without Meta Pixel. Template-level. *Verified by reading
source, 2026-10-21.*

**`integrations/google/gtag` is orphaned.** Nothing includes it, yet its Description reads
*"Enter in your Analytics account id — replacing 'ABCDE12345' below"*. Editing it does nothing.
**The snippet that works is `website/gtag`.** The same applies to
`integrations/google/event/add-to-cart`, `…/begin-checkout` and `…/purchase`; keep only
`…/view-item` as the no-GTM fallback.

**Free funnel step.** GA4 enhanced measurement fires `form_start` with
`form_id=project_create` when a shopper launches the design tool — a "started designing" step
with no tagging work.

**More parent facts, from the 2026-09-28 parent backup** (verified by reading source):

- `html.head` loads GTM when the container ID is set, and gtag.js plus `gtag('config')` when `website/gtag` is set, **independently**. Nothing stops both.
- `integrations/google/event/view-item` is included on `product/product-details`, `product/details-filter-dual-mode`, `product/product-details-filter` and `product/product-details-prints`. **Since 2026-10-12 it is a `dataLayer.push`**, skipped when the page already pushed `view_item` (`design-now` pushes inline, earlier, in all three design layouts), so it no longer throws `gtag is not defined` on GTM sites. Its `item_category` is `product.category`, never `google_category` (a numeric taxonomy code). Before 2026-10-12 it called `gtag()` and threw **`gtag is not defined`** on every product page of a GTM-only site. (Corrected 2026-10-17, *verified live, 2026-10-12*.) The guard only looks back: the snippet still renders before any site script later in the body, so a child that removes or replaces the `design-now` `view_item` push must also override `integrations/google/event/view-item` empty, or the snippet's push becomes the first `view_item`. *Verified by query on a live child, 2026-10-21.*
- gtag.js ignores the plain `dataLayer.push({event: ...})` objects Shopper emits, which is why a `website/gtag`-only site recorded nothing past product views. Since 2026-10-12 the GA4 bridge (below) forwards those events to `gtag('event')` on such sites, unless the child overrides `html.head`.
- The cookie banners (`cookie-consent/banner`, `gdpr-banner`) do **not** gate any tag, and there is no Consent Mode.
- `integrations/google/ads-id` is not in the parent backup and `html.head` never reads it. An Ads ID entered there loads nothing; Google Ads goes through the container.
- `ga_client_id` and `ga_session_id` are captured by `checkout/utm-cart-code`, which `pages/cart` includes. The UTM landing cookie `_pf_utm` is set by `integrations/google/utm-capture`. See `85_GA4_SERVER_SIDE_PURCHASE.md` § 2.

**Rule:** the dataLayer is already complete, so a new ecommerce event is added as a `dataLayer.push` only, never as a parallel gtag snippet.

### The technical standard: GTM only (decided 2026-09-02)

**Set the GTM container ID. Leave `website/gtag` blank.** Both fields sit on the Shopper custom admin page `manage/integrations` (layout `shopper-admin`), which also carries `integrations/google/ads-id` and `website/meta-pixel`. `setup/integrations` has no Google fields, and the older `setup` and `setup/dashboard` pages hide the GA4 field with `d-none` and point to GTM. *Verified by reading source (shopper24 backup), 2026-09-28.* The admin menu path **"Setup and Manage → Integrations"** used in earlier notes is **not verified**: Pixfizz staff did not recognise it (2026-09-28). Do not give it to a customer until the real click path is confirmed.

| Field | Checklist key / snippet | Standard value |
|---|---|---|
| Google Tag Manager | `setup-google-tag-manager` → renders `integrations/google/tag-manager` | `GTM-XXXXXXX` |
| Google Analytics 4 tag ID | `website/gtag` | **blank** |

Why, in order:

- **The gtag path cannot carry the funnel.** Only `view_item` is wired through `gtag()`.
  `add_to_cart`, `begin_checkout` and `purchase` exist as gtag snippets but are **orphaned**
  (see the entry above). A `website/gtag`-only site gets page views and product views and
  nothing past them. (Update 2026-10-17: since 2026-10-12 the GA4 bridge forwards the
  dataLayer funnel to gtag on such sites, unless the child overrides `html.head`; see
  *GA4 bridge for gtag-only sites* below.)
- **The dataLayer path is complete** — `view_item`, `add_to_cart`, `view_cart`,
  `begin_checkout`, `purchase` all push.
- **Both fields set is roughly 2× double counting**, which is the duplicate `view_item`
  recorded above.
- **Google Ads conversion tracking has no Shopper preset** and must go through GTM anyway.
  Search Console also verifies through the container with nothing pasted into the theme.

**The half-a-chain trap, and it is the first thing to check on any "analytics is connected but
I see nothing" report:** a container on the site is only **half** the chain. If the container
carries no GA4 event tags listening for those five events, GA4 shows traffic and **no revenue**.
The container ID being present in the page proves nothing about whether anything is being
recorded.

Related: when a site arrives with an unidentified tag, read the live page to find which
container is loading and which measurement ID that container carries **before creating
anything**. A new property created next to a working one is the expensive mistake, not a week
of lost history.

*Verified by live inspection of a client storefront, 2026-09-02.*

### Cross-reference: `purchase` is also sent server-side on myPixfizz brands

On brands wired to myPixfizz, `purchase` is **additionally** sent server-side through the GA4
Measurement Protocol from the Pixfizz order webhook. See `70_MYPIXFIZZ_OVERVIEW.md` and
`85_GA4_SERVER_SIDE_PURCHASE.md`.

**Consequence for this file:** on those brands, leaving `purchase` in the GTM eCommerce trigger
regex **double-counts revenue**. Check the container's trigger regex before trusting any
revenue figure from a myPixfizz-wired brand.

**Missing `_ga` cookie — a storefront fault that looks like a server-side one.** When the
storefront never captured a `_ga` cookie, the server-side function invents a `client_id`
(`pixfizz-<order_id>`) and omits `session_id` entirely. Those purchases land in GA4 as
**Direct / (not set)**. Revenue still counts; attribution does not.

The root cause is a **broken storefront analytics bootstrap** — no gtag stub, no dataLayer
push, so GA4 never initialises and there is no cookie to read. **Fixing the storefront snippet
fixes that brand's attribution, and nothing server-side can.** One client lab in the window had
18 of 19 purchases in this state.

*Verified by query against the myPixfizz database, 2026-09-02.*

### GA4 bridge for gtag-only sites (live since 2026-10-12)

**Status: live on the shopper24 parent since 2026-10-12 22:45 UTC** (Corrected 2026-10-17: the 2026-09-28 status was "built and unit-tested, not deployed"). `html.head` renders `integrations/google/ga4-bridge` only when `website/gtag` is set and `integrations/google/tag-manager` is blank. It wraps `dataLayer.push` and forwards Shopper's GA4 ecommerce events to `gtag('event')`, sends `view_item` once per product per page and `purchase` once per transaction. The real gtag.js replaces `dataLayer.push` but calls the previous push through, so the bridge keeps forwarding after gtag.js loads (*verified live on baseline, 2026-10-12*; this was the open "not verified" item).
- `admin/checklist/ga4-server-side-purchase` ("myPixfizz sends purchases to GA4") = `TRUE` stops the browser `purchase` when myPixfizz sends it server-side; `FALSE`, or the key absent, is the default. **It works only in direct gtag mode** (it is read by the bridge, which renders only without a GTM container). On a GTM site the lab's own container keeps firing its `purchase` tag whatever the key says, so sending every order server-side there risks counting online orders twice. Found on a live GTM child site, 2026-10-17. The myPixfizz side (the per-brand server purchase setting) is in `85_GA4_SERVER_SIDE_PURCHASE.md`.
- Add `?pf_ga4_debug=1` to see `[pf-ga4]` lines in the console (and events in DebugView).
- **A child with its own `html.head` override does not get the bridge**, so list the overrides first.
- On a GTM site where myPixfizz sends purchases, the container's GA4 trigger must not include `purchase`, or revenue doubles (see the cross-reference above).
- The GTM-only standard above is unchanged until a new standard is confirmed (a myPixfizz flow that writes `website/gtag` from the brand's GA4 card is built but not published).

Template-level (Shopper 24). *Verified live on baseline, 2026-10-12.*

### 20.1 Klaviyo integration and email consent

Template-level (Shopper 24). *Verified by reading source (shopper24 backup 2026-09-24), and live on a client site and its Klaviyo account, 2026-09-30.*

- **Loading and identify.** `layouts/index` loads `klaviyo.js?company_id=<integrations/klaviyo/api-key>` when `admin/checklist/activate-klaviyo` = `TRUE`, and identifies logged-in users with email, first name and last name only.
- **What is not sent.** No consent flag, no Started Checkout, no Placed Order, and no Fulfilled, Cancelled or Refunded events. Order events in Klaviyo need a separate feed from the order webhook.
- **Viewed Product** is included only in `product/design-now`, so static product pages send nothing. Its `ProductID` is `product.code`.
- **Added to Cart** is inline in `pages/cart` (identical to `integrations/klaviyo/added-to-cart`) and fires on **every cart page view**, not on add. `AddedItemPrice` reads `itemPrice` (wrong case, always undefined); `ProductCategories`, `ImageURL` and `ProductURL` are never set; `ProductID` is the numeric `product_id`, which does not match Viewed Product.
- **Escaping.** `product.name` and `user.first_name` are printed unescaped inside JS strings, so a double quote in a name breaks the script.
- **Email consent.** `user[custom][newsletter]` comes from a pre-ticked registration checkbox that is commented out in both `account/login` and `account/login-form`, so it never renders: **registration collects no marketing consent**. `user[custom][email_opt_in]` and `sms_opt_in` are on the account info pages, gated by `admin/checklist/activate-email-opt-in` and `activate-sms-opt-in`. Neither field syncs to Klaviyo, and the footer newsletter form is a hidden placeholder.
- **Klaviyo custom catalog from the product feed (2026-11-19).** *Verified by reading the live feed and by query (Klaviyo account and events) on a client site, 2026-11-19.*
  - Use `/feed/products.xml`, not `/feed/products.json`: the JSON nests Pixfizz fields under a `custom` object and Klaviyo needs items one node deep.
  - Klaviyo strips namespace prefixes (`g:id` shows as `id`, `px:product_id` as `product_id`) and auto-maps by name, so two feed fields can land on `$id` and the mapping screen says "Cannot have duplicate targets". Keep `id` on `$id` and map the other (here `product_id`) to a custom field.
  - `g:price` is text (`50.0 USD`) and Klaviyo `$price` must be numeric, so do not map it to `$price`; catalog prices stay empty until the feed carries a plain numeric price field.
  - Leading CRLF and spaces in `g:id` / `g:mpn` on static items are trimmed by Klaviyo; no feed fix needed.
  - **Design items will not match events.** The feed's `g:id` for a design item is `design_code:product_code`, while Viewed Product sends `ProductID` = product code only (and `SKU` = `design_code:product_code`). The catalog `$id` must equal the event `ProductID` for recommendations, so design items do not match until tracking sends the SKU value as `ProductID` or the feed changes. Static items match.
  - That client's feed is RSS with a `px:` namespace, while the shopper24 parent page `feed/products.xml` (backup of 2026-11-02) is Atom with `g:` only; where its feed is served from (platform route or a page override) is not verified.

---

## 21. Parent-Safe Changes to Shopper 24

The shopper24 parent drives every lab. Everything in this section exists because a change there
is a change to ~50 storefronts at once.

### 21.1 `collection_filters` has two syntaxes

**This was a KB gap and it cost most of an afternoon.** Recorded here so it does not cost
another one.

| Consumer | Page | Fields |
|---|---|---|
| `collection/collection-filters` | the standard shop page | **three** fields |
| `product/details-filter-dual-mode` | a collection using `pdp_layout` | **five** fields |

The five-field form is:

```
label | url_name | filter_attribute | default_value | snippet_args
```

`snippet_args` is a set of `key: value` pairs joined by pipes, and is consumed by
`product/filter-controls`. With `asset_images: true` the **field value must be an asset
filename, not a label**. **The label under an `asset_images: true` tile is the asset's
Description**: set it to Portrait / Landscape / Square (`PUT /v1/admin/assets/<id>.json` with
`asset[description]`, `61_PIXFIZZ_API.md` § 13c). *Verified by reading source and live,
2026-10-13.* Without `asset_images`, **filter tile labels are the raw `product.custom.<field>`
values**: to split two product lines that share sizes, give each a distinct value on a field
(for example `style` = Fine Art Canvas / Standard Canvas) and add a filter row on that field.
*Verified live, 2026-10-13.*

Using the three-field form where the five-field form is expected fails in the way filter
configuration always fails — quietly, with the control rendering and doing nothing.
*Verified live on a client PDP, 2026-09-08.*

**Three-field filters are independent facets with no empty state.** On
`collection/collection-filters`, a combination no product matches (for example a Type that has
no sizes plus a Size) shows an empty grid with no "no results" message. Only add a facet that
applies to every product in the collection; leave out facets that apply to some types only.
*Verified live on a child site, 2026-10-12.*

**A product with no value for a filter field drops out.** In a `Label | param | product.custom.<field>`
(or `design.custom.<field>`) line, a product with no value for that field disappears as soon
as the customer ticks any value, and its values never appear as choices. A one-value filter on
`design.custom.num_of_photos` hid every design that lacked the field (older single-design
products). A field can also hold values on imported products (MSP imports carry `group`) with
no Product custom field definition on the site; values written later through the API or admin
need the definition, so filter on a defined field. **Launch check:** for each filter field,
every product (and design, for `design.custom`) in the collection has a value, and the field is
defined on the site. Platform-level filtering plus site data. *Verified by query on a client
site, 2026-11-17.*

**A `pdp_layout` collection with no `collection_filters` shows no product.**
`product/details-filter-dual-mode` only picks the design product inside the filter loop, so an
empty field gives a page with the collection description and no product form. And **a
`pdp_layout` collection does not list ordinary design products added to it**: put any other
range in its own collection. *Verified by reading source and live, 2026-10-13, and by query,
2026-10-14.*

**A multi-design product published into a `pdp_layout` collection turns each design into a fake
"size".** Every collection row becomes a filter choice, so a product published with all its designs
shows the design names as size options. Check the collection's `pdp_layout` flag before publishing a
multi-design product into it; give such a product an ordinary collection. *Observed on a child site,
2026-10-26 (not re-tested).*

**Separate Width and Height dropdowns read as fake sizes.** With
`Width | width | product.custom.width | 36 | control_type: dropdown` followed by a Height line,
the Height list shows only the heights that exist for the current Width (default 36 gave only
24). Customers read it as "only one height", and a width next to an unrelated height as a size
that does not exist. For products sold in fixed size pairs use one Size filter on
`product.custom.size` (`WxH`, `control_type: radio`, `show_prices: true`) behind an Orientation
radio, and keep `custom.size` in one convention (width x height) across the collection.
Template-level. *Seen on a client site, 2026-11-18.*

**Scope: wall art style ranges only, never everyday prints** (standard confirmed by Pixfizz,
2026-10-04). Five-field `collection_filters` size pickers are for ranges sold one size per
product on a `pdp_layout` shop page: canvas, fine art, metal, acrylic, wood and similar.
Everyday (cut) prints never get `collection_filters` and never go through a `pdp_layout` shop
page; they go straight into the photo prints bulk workflow (for example `/site/prints`).

**`show_prices: true` on the size line, as standard** (confirmed by Pixfizz, 2026-10-04). Every
`pdp_layout` `collection_filters` setup carries `show_prices: true` on the size line, with
radio tiles, so each size tile shows its price. It also works on dropdowns (`8x10 ($X.XX)`).
The tile price is the **base price** of the product the option leads to, before variants (so a
surcharged default variant is not included, see § 17). It does not follow a variant choice either: where a variant (for example paper)
changes the price, set `show_prices: false` so the tiles do not show a wrong price. *Verified live, 2026-12-12.* The code is on the shopper24 parent
since 2026-10-04 (`product/details-filter-dual-mode` and `product/filter-controls`, plus
`.px-filter-price` CSS on the parent `custom.css` page). A site with its own **Override
Snippet** of either snippet does not get it: list the site's overrides before relying on it.
After any setup, load the page logged out and look for `px-filter-price`. *Verified by query on
a child site, 2026-10-04.*

Reference setup (metal prints, size default chosen per orientation by Liquid):

```
Orientation | orientation | product.custom.orientation | metal-portrait-thumb.jpg | control_type: radio | asset_images: true
{%- if request.params['orientation'][0] == 'metal-portrait-thumb.jpg' or request.params['orientation'][0] == blank %}
    Size | size | design.name | 5x7 | control_type: radio | show_prices: true
{%- elsif request.params['orientation'][0] == 'metal-landscape-thumb.jpg' %}
    Size | size | design.name | 7x5 | control_type: radio | show_prices: true
{%- elsif request.params['orientation'][0] == 'metal-square-thumb.jpg' %}
    Size | size | design.name | 8x8 | control_type: radio | show_prices: true
{% endif %}
```

- `collection_filters` is Liquid-rendered.
- The orientation switch sends `orientation[]=<value>`, which is why the Liquid reads
  `request.params['orientation'][0]`.
- **When design names are long or uniform** (products published from a template provider
  carry names like "8 x 10 in Metal Print" and no product custom fields), `design.name` makes
  poor tiles and there is nothing to filter orientation on. Write `product.custom.size` (`WxH`)
  and `product.custom.orientation` (`Portrait` | `Landscape` | `Square`) on each product
  (`61_PIXFIZZ_API.md` § 13g; the definitions must exist on the site), then filter on
  `product.custom.size` and `product.custom.orientation` in place of `design.name` and the
  asset-image orientation above. *Verified by query on a child site, 2026-10-14.*
- **Filter values must match the product custom field values exactly.** A filter line's
  values and default (`portrait` / `landscape`) are compared with the values stored on the
  products. When the products carry different words for the same thing (`vertical` /
  `horizontal`), every filter combination matches nothing and the size filters look broken.
  Read the values off the products (`/v1/products.json` or the product page) and use the same
  words (match the case too, to be safe) in `collection_filters` and in its `request.params` branches.
  Template-level (Shopper filter snippets). *Diagnosed by Pixfizz on a child site, 2026-10-18; a
  generic lesson, not verified by a controlled test.*
- **A default size can depend on a second filter.** When one product line in a `pdp_layout`
  collection lacks an orientation's default size, nest an `if` on the other filter's parameter
  inside that orientation branch, for example:
  ```
  {%- elsif request.params['orientation'][0] == 'Square' %}
  {%- if request.params['material'][0] == 'Standard Canvas' %}
  Size | size | product.custom.size | 10x10 | control_type: radio | show_prices: true |
  {%- else %}
  Size | size | product.custom.size | 12x12 | control_type: radio | show_prices: true |
  {%- endif %}
  ```
  *Verified live, 2026-10-13.*

**Size tile order is the collection's Design Products order**, not size order. Products added
later land at the end of the list, so a range built in two passes shows the second pass last
(4x6 after 40x60), and an alphabetical bulk add gives 16x20 before 8x10. Fix in admin:
Products > Collections > <collection> > Design Products. Each row's arrow handle opens a popover
with **Move to Top** and **Move to Bottom**, and rows can be dragged; every move saves
immediately (it POSTs `/site/<site>/admin/theme_categories/<id>/order`), with no Save button.
Fastest full re-sort: click Move to Bottom on every row in the target order (short side, then
long side, so each orientation ascends). When bulk-adding through the API, add in size order,
because rows append in call order. Add to every launch audit: load each `pdp_layout` collection
logged out and check the size tiles ascend in every orientation. Platform admin behavior plus
template rendering. *Verified by query on a child site (two collections, 67 rows), 2026-10-04.*

**Pasting a multi-line `collection_filters` value by hand can drop its first line.** On one
canvas collection the Orientation line was lost, and the page then listed every size of every
orientation. After any filters paste, count the orientation and size inputs on the live page.
*Observed live, 2026-10-01.* (Possibly the line-ending fault below.)

**`collection_filters` and line endings (fixed on the parent 2026-10-14).** The filter snippets
split the field on a captured `newline`, and the snippets are stored with CRLF, so the split
expected `\r\n` (`product/details-filter-dual-mode` used `{% capture newline %}\r\n{% endcapture %}`).
A value stored with LF only was read as **one** line. The admin collection editor (Ace) saves
LF only, and API, import and script writes are often LF, so after such a write only the first
line parsed: on the standard shop page the sidebar rendered empty; on a `pdp_layout` page the
next line's arguments landed in the first line's `snippet_args`, the last `control_type` won,
`asset_images: true` no longer equaled `true`, and the first filter rendered as a dropdown of
raw values (`portrait.jpg`) with every later filter missing. Re-saving from the admin Save
button did not help (Ace writes LF again). Older values (tar imports, pre-editor saves) still
carry CRLF. Fix applied on shopper24 in seven snippets:
`{% assign filters = filters | strip | split: newline %}` became
`{% assign filters = filters | strip | newline_to_br | split: '<br />' %}` in
`collection/collection-filters`, `collection/collection-filters-static`,
`collection/collection-filters-collapse`, `collection/collection-filters-top`,
`collection/collection-load-more`, `product/details-filter-dual-mode` and
`product/product-details-filter`; the later `| strip` per filter removes the leftover `\r`, so
CRLF and LF values both parse.
- **A child override of any of these snippets keeps the old split.** List a site's overrides
  when its filters render empty, and keep joining lines with `\r\n` in any API or script write
  until no site overrides them.
  Audit any site: `GET /v1/admin/cms_snippets.json?sitename=<site>`, find overrides of the seven
  snippet names above, and grep each for `split: newline`. Fix: the same one-line find/replace in
  the override. Seen on a child override of `product/details-filter-dual-mode` after the
  client re-saved collections in admin (LF-only): only the first filter line rendered.
  *Verified by query, 2026-10-26.*
  A second case: a site-level copy of the collection filter snippet, made earlier only to keep
  filter values in natural rather than alphabetical order, still carried the old line that
  reads `collection_filters`; it did not split the list, so **no filter showed at all**,
  including a newly added `design.custom.*` filter. Fix: update that one line from the current
  parent and keep the custom ordering. **When filters vanish on one site, diff its filter
  snippet overrides against the parent first.** *Reported, 2026-11-05.*
- Check from the storefront: view source, find `<!-- FILTERS: ... -->`; or add
  `?<first url_name>=zzzz` (0 cards) and `?<second url_name>=zzzz` (no change means only one
  filter parsed). On a `pdp_layout` page, load it logged out and count the selector blocks.
- **Still seen on a child after the parent fix (2026-10-18 and 2026-10-19).** On a supplier child
  site, `pdp_layout` collections whose `collection_filters` were stored LF-only rendered only
  their first line (Orientation), and size parameters in the URL were ignored; collections stored
  with CRLF worked. Re-saving one LF value with the same text but CRLF fixed it at once (every
  orientation's sizes appeared). *Verified by query, 2026-10-18 and 2026-10-19.* Whether that site
  overrides one of the seven snippets was not checked, so the old split in an override is the
  likely reason; until it is ruled out, store `collection_filters` with CRLF on every site.
  Liquid `{% if %}` blocks inside the field worked on the same site.
- **Ace keeps the value's existing newline mode**, so re-saving an LF value in the admin editor
  leaves it LF. To convert, re-post the admin collection form with the field's newlines turned
  into `\r\n`. Check on the admin collection page: the Ace mount script's `const content = "..."`
  JSON for the field contains `\r\n`.
- The same CRLF split still exists in `account/address-form` (`country_filter`) and the
  checkout pages (`tentatively_available_payment_methods`). Not changed yet. The checkout
  payment list had the same fault (§ 17, *Splitting snippet output on a captured newline*).

Template-level (Shopper 24). *Verified by reading source and live, 2026-10-12 and 2026-10-13;
parent fix verified by reading admin source and live on a child site, 2026-10-14.*

**Driving filters from script.** The platform bundle exposes `Px.CMS.ThemeFilters` with
`updateCheckbox`, `updateRadioButton`, `updateSelect`, `pushFilterChange` and
`getFilterWrapper`. `updateRadioButton(input, opts)` sets `<name>[]=<value>` on the current URL
and calls `pushFilterChange(url, input, opts)`, which adds `px-live-fragment-loading` to each
selector in `opts.selectors`, pushes history, fetches the URL and swaps those fragments
(`main`, `#product-schema`). To change two filters in one swap (for example a size that only
exists under another orientation), build the URL with both params and call
`Px.CMS.ThemeFilters.pushFilterChange(url, anyFilterInput, { selectors: ['main', '#product-schema'] })`.
Anything a script inserted into the filter area does not survive the swap: re-run the
enhancement afterwards (a `MutationObserver` on `document.body` that looks for an unenhanced
filter works). Platform-level (CMS bundle). *Verified by reading the live bundle and by query,
2026-10-15.*
- **The swap fades the product area for the whole fetch (2026-10-31).** A product page filter
  radio carries `onchange="Px.CMS.ThemeFilters.updateRadioButton(this, {selectors: ['main', '#product-schema']})"`.
  While `px-live-fragment-loading` is on, `main` computes to `opacity: 0.5`; where the site also
  dims `.page-content` inside it, anything in the product area shows at about 25 % until the
  fetch returns (1.7 to 2.8 s measured on one site). The pathname stays and only the query
  changes. A custom tool that must stay visible during the swap can set inline
  `opacity: 1 !important` on its own ancestors up to `main` (inline `!important` beats the class
  rule) and dim its siblings itself; clean that up on the next mount, because `main` itself is
  not replaced. A capture-phase `change` listener on `document` runs before the inline
  `onchange`, so a tool can react to the click before the fetch starts. Platform-level (CMS
  bundle). *Verified live on a client site, 2026-10-31.* Tool-side detail: `26_CUSTOM_DESIGN_TOOLS.md`.
- Template-level (`product/details-filter-dual-mode`): the crawler prefetch links
  (`<link rel="prefetch">`) skip each filter's selected value **and** its configured default,
  so they are not a complete list of filter URLs. Build the URL yourself; dropping a child
  filter's param makes the server fall back to its default, then the first value.

**The photo prints flow lists one size row per design product**, in collection order
(`/site/prints?collection=<path>`): a template with a borderless and a bordered design gives
two rows per size. *Verified by query, 2026-10-14.* More on the prints flow: § 25.

**`collection_pdp_filters` drives the product page filter rows, also without `pdp_layout`
(2026-10-29 and 2026-10-30).** Template-level (Shopper 24).
- A collection with `pdp_layout` false still takes its **product page** filter rows from the
  collection custom field `collection_pdp_filters` (five-field form), while
  `collection_filters` (three-field) drives the collection page. Designs that share one
  `url_path` are told apart on the product page by these rows (`?size[]=`). So a choice that is
  only a collection page filter (for example Orientation) does not appear on the product page
  until it is added to `collection_pdp_filters`. Example that showed only Size on the product
  page while the collection page offered Orientation and Size:
  `Size | size | product.custom.size | | control_type: radio |`.
  *Verified by query and live page read on a client site, 2026-10-29.*
- **It is Liquid-rendered on a non-`pdp_layout` collection too.**
  `{% unless request.params['size'][0] == '4x4' %}Orientation | ... |{% endunless %}` on the
  second line hid the Orientation row on the 4x4 page and showed it elsewhere. A blank resulting
  line is harmless.
- **Rows are dependent.** The second row lists only the values of designs (same `url_path`)
  that match the first row's choice: Size first, then Orientation, gave Square only on 4x4 and
  Portrait and Landscape on the others.
- **Default and fallback.** A row's default applies when the URL has no value; when that
  default does not exist for the chosen first-row value, the page falls back to the value that
  does (a landscape-only design opened on Landscape with `Portrait` as the default).
- Tile order within a row follows the collection's Design Products order (above). To show
  Portrait first everywhere, order the collection by size, then Portrait before Landscape.
- Check the product custom fields before filtering on one: on one site every product carried
  a leftover `orientation` value (an asset filename) while another field held the real
  Portrait / Landscape / Square.
  *Liquid, dependency and fallback verified by query on a client site, 2026-10-30.*

**Collection description and features on a `pdp_layout` page (2026-10-29).** Template-level
(Shopper 24, `product/details-filter-dual-mode`). *Verified live on a client site, 2026-10-29.*
- The collection description renders as **raw HTML** inside `#description .mb-4`, and a
  `<script>` in it runs. It sits **above** the variant selectors, so an inline script finds no
  selectors: run it on `DOMContentLoaded` and again on `px.fragmentsReloaded`.
- Target `.product-details > .variant-selector` (`:scope >`), not `.variant-selector`: the
  form below also holds variant-selector blocks (for example edge options on canvas), the last
  of them below the Add to Cart area.
- **When the design product has its own description, the product page shows that instead**,
  so content added to the collection description does not appear. The collection description
  still feeds the meta description. The collection custom field `features` (the Product
  Features panel, `#collapseFeatures`) still renders as raw HTML on that page when the product
  has no `features` of its own, so a script placed there runs with one edit on the collection
  and none per product. *Verified by reading the live page HTML, 2026-10-29.*
- Writing the description by script: the admin collection page `/theme_categories/<id>`, the
  form that contains `theme_category[description]` (`_method` patch); the first form on that
  page is DELETE (`18_ADMIN_NAVIGATION.md`).
- **`help_video` is the one-edit slot for an entry card or banner on every size page.**
  `product/details-filter-dual-mode` outputs the collection field raw
  (`{{ collection.custom.help_video }}`) in the right column of every `pdp_layout` size page,
  above the description and the filter rows. Older children lack the definition: create it on
  `/admin/custom_field_definitions/new?type=ThemeCategory` (snippet type, Description
  "Embedded help video on product details page."). *Verified by reading source and live on a
  client site, 2026-11-17.* A script placed in `help_video` runs on the first page load only:
  a size or orientation swap inserts the new page's copy without executing it. Guard it with a
  window flag and re-apply its effect from a MutationObserver. A per-option script that lived in
  a `shopify/px-option` override does not carry over to Shopper pages. *Verified live,
  2026-12-16.*
- A script that saves a `pdp_layout` collection must resend `collection_filters`; the
  textarea value read from the live admin form is LF, so convert it to CRLF before posting
  (line endings above). *Verified by query, 2026-11-17.*

### 21.2 A free-form arguments string is an opt-in that needs no code and no deploy

Parent snippets that take a free-form arguments string **parse it at the top into named
values**. `product/filter-controls` does exactly this, and the string comes from **admin data**,
not from a snippet body. So **adding a new argument name is an opt-in that needs no code change
and no deploy** on any site that does not use it — the sites that do not pass it are, by
construction, unchanged.

Three properties make such a change parent-safe, and each has to be **proven rather than
asserted**:

1. **Opt-in, not opt-out.** Grep the corpus to confirm the new flag string appears **nowhere**
   before shipping. If it already appears anywhere, it is not an opt-in.
2. **Degrade to byte-identical output.** Render the current parent against the patched parent
   across fixtures covering every branch, and assert a marker per fixture proving it reached
   the branch it names. (A harness that passes everything while every fixture silently falls
   through one branch is the normal first result — the marker assertions exist because of it.)
3. **Preserve parallel-array alignment.** Where the parser builds parallel arrays, push the new
   array **outside** the conditional, so an entry exists for every row whether or not the new
   argument was supplied.

**Unverified and it decides the design:** whether `{% snippet %}` passes **only** its named
arguments, or whether the callee inherits caller scope. If arguments are isolated, a generic
argument name is safe; if scope is inherited, every new name must be namespaced against
collisions with whatever the caller happens to have assigned. A two-minute test on baseline
settles it: assign a distinctively named variable in a caller, render a snippet that does not
declare it, and see whether it resolves. **Namespace until proven otherwise.**

**Partly answered (2026-10-06).** In **email templates** a snippet receives only its named
arguments plus `website`; a caller's assigns do not reach it (verified by query in admin
Preview, 2026-10-03, `50_LIQUID_REFERENCE.md`). The storefront case is still not tested, and
a Pages `page_content` caller behaved differently again (§ 14), so keep namespacing.

**Storefront, 2026-10-14:** a storefront snippet does not see the caller's `collection` unless
it is passed as an argument, and a nested `{% snippet %}` call inside a snippet clears that
snippet's own params for the rest of its body (save and restore them around the call). Both
verified live; details in `50_LIQUID_REFERENCE.md` § snippet. Keep namespacing argument names.

### 21.3 The admin action is **Override Snippet** — not copy, fork or duplicate

The action that creates a site-level version of a parent snippet is called **Override
Snippet**. Use that exact name in any instruction; the others send people looking for a control
that is not there.

What the action does, stated on client calls (2026-09-28): **Override Snippet** starts the site's copy from the parent snippet's current body, the override applies to that one site only, and it is live as soon as it is saved. A browser still showing the old version needs a hard refresh. Pages cannot be overridden or edited on a child at all (`13_TEMPLATE_BOUNDARIES.md`).

Two consequences to state **every time** an override is instructed:

- **An override pins that snippet.** The site stops inheriting parent changes to it, silently
  and for good. Every later parent fix to that snippet — filter fixes, accessibility work, new
  card fields, SEO corrections — stops arriving, with nothing in any diff to notice.
- **A promotion to the parent is only finished when the override is removed.** Moving a change
  up to the parent while leaving the child override in place means the child is still running
  the old copy and the parent version is never exercised.

Prefer **not to override at all** where the change is presentational — scoped CSS on a wrapper
does the job without freezing hundreds of lines of parent logic (see §17).

**On a snippet edit page the first `_method` form is DELETE.** Its inputs are `_method=delete`,
a submit button and the token, and nothing on it says it deletes. The content form is the one
carrying `_method=patch` and `snippet[name]`. Submitting the first form by script deleted a
child override on 2026-10-06. Before posting any form from a snippet edit page by script, assert
`_method === 'patch'`. Same trap as the template option edit page (`18_ADMIN_NAVIGATION.md`
§ Bulk Update Tools). Platform-level (Pixfizz CMS admin). *Verified by use, 2026-10-06.*

### 21.4 Everything ported into the parent ships gated, off by default

*"Shopper is being used by many sites. So let's make very safe upgrades that are always gated
behind an option we can turn on."*

Any change ported into the shopper24 parent ships **behind an option that is off by default**,
because the parent drives every lab. A child that changes nothing must render byte-identical
output.

The working method for deciding what to promote: hand over **three backups side by side** — the
current shopper24 parent CMS backup, the site's own Shopper CMS backup, and the non-Shopper
custom CMS backup where the upgrade was developed — diff the individual snippets, then propose
what to promote.

Note the mechanics that make the gate real: the flag snippet is created **on the parent** with
the off value and **Allow Override** ticked, then overridden `TRUE` on the child. See
`52_SNIPPET_INVENTORY.md`, *Creating a new snippet*.

### 21.5 A child that overrides `pages/custom.css` wholesale inherits no parent CSS

Any child site that overrides `pages/custom.css` wholesale **will not inherit** CSS blocks added
to the parent's copy, and needs them pasted into its own file. Check before promising a child
that a parent CSS change will reach it — a child with no `pages/` directory in its backup
inherits the parent file and is fine.

The parent `pages/custom.css` already calls `{% snippet %}`, so it **is Liquid-rendered** and
can carry gated blocks, not just static CSS. *Verified by reading source — shopper24 CMS
backup, 2026-09-08.*

### 21.6 A site-level checklist key set on the parent moves for every child

A key that is **site level** belongs on the **child site** or on the **product**, not on
shopper24, unless the value is genuinely the house default.

Observed consequence: a bleed key left empty on the parent meant artwork built to one bleed was
checked at another. Because that check is **warn level rather than fail level**, it generated
noise on valid files rather than rejecting them — which is probably why it went unnoticed for
weeks. A key that silently mis-checks is worse than one that is obviously off.

---

### 21.7 Products published from a POD supplier can land in collections that render empty (2026-10-26)

Template-level (Shopper 24). *Verified by query on a consumer site, 2026-10-26.*

- A `pdp_layout` collection renders no product at all when `collection_filters` is empty, and needs `orientation` and `size` custom fields on every product (§ 21.1). POD-published products carry no custom fields, so they do not appear until the filters and the product fields are both set.
- A collection with `sub_collections` on (`sub_collections_position` ABOVE) lists only its child collections. With no children it renders empty, even with products published to it. Turn `sub_collections` off, or give the products a child collection.
- Collection `btn_add_to_cart` and `btn_design_tool` off: product pages show Upload photo but no Add to cart.
- After publishing, load each target collection page logged out and check a product renders; checking the product URL alone misses all three.

### 21.8 Parent CSS must never target a platform component bare (2026-11-03)

Template-level (Shopper 24 parent), so it reaches every child. A crop-screen polish block appended to the parent `custom.css` page used the bare selector `.px-image-adjust-tool` with `!important`. That class is a platform component used in several places: the `px-image-upload` Adjust modal (`.px-image-upload-crop-modal-wrapper .px-image-adjust-tool`), every print tile in the Photo Prints tool (`.px-photo-prints .px-print .px-image-adjust-tool`, sidebar hidden, crop padding 0) and the Photo Prints cropping overlay (`.px-photo-prints .px-cropping-overlay .px-image-adjust-tool`). Tested only in the Adjust modal, it forced the sidebar visible inside every print tile, shrank the crop area from 180 px to 115 px and broke cropping on every child, web and kiosk. Fix: scope every selector to `.px-image-upload-crop-modal-wrapper`. *Reported and fixed, 2026-11-03.* The rules that follow (scope every `px-*` selector, no unscoped `!important`, list every context a class is used in, the parent regression set, one child first) are in `01_CODE_GOVERNANCE_UPDATED.md` § Parent CSS Must Scope Platform Components.

### A child asset with the parent's name overrides it for that site (2026-11-23)

- **Uploading an asset with the same name as a parent asset on a Shopper 24 child overrides it for that site only**, served from the child's own path (for example a tool's `.js` file). A safe way to ship a tool version to one customer before promoting it to the parent. After every upload, check the served file: fetch the script `src` from the page and hash the bytes against the build. *Verified live, 2026-11-22 and 2026-11-23.*
- Before writing a child override of a parent snippet, read the live parent snippet and apply the change to that text: a repository copy can differ from what the parent actually serves. *Verified live, 2026-11-23.*

Template-level (Shopper 24).

## 22. SEO Defects Found and Fixed at Parent Level (2026-09)

Recorded as a list because every one of them is **generic** — they were parent-level, so they
applied to every child site, and the same classes recur on any new template work.

- **Paginated listings were invisible to crawlers.** Paginated product and static listings —
  pages 2 and beyond — were being missed by every search-engine tool. Fixed on the parent.
- **A footer link hard-coded to `http://` multiplied into hundreds of phantom broken pages**,
  one per originating page. A single wrong scheme in a sitewide component scales with the page
  count.
- **The Google reviews widget ships without structured-data markup.** It renders, and it is
  correctly connected, but it is **never picked up as a rich snippet** because there is no
  markup for a crawler to read. Existing Google Reviews help articles predate this finding and
  are now incomplete.
- **Snippet headings used `h3` with no `h1`.** A hidden `h1` was added.
- **Preview modules and pop-up design tools are not recognised as product imagery** by
  crawlers, so the page reads as having **no images at all**. Remedy: ship two or three static
  images alongside any preview module.
- **Sitemap and robots.txt must be explicitly enabled.** They are not on by default. Shopper
  admin also carries AI-search settings that expose descriptions and summaries to AI
  assistants.
- **Legacy kiosk landing pages get crawled and scored as broken.** A split-screen film page
  with no menu links was indexed anyway. Anything reachable is crawlable regardless of whether
  it is linked.

*Stated from a working session, not independently verified against a live crawl.*

**Footer sitemap link with no protocol (2026-10-05).** Child footers copied from the parent
carry `href="{{ website.hostname }}/sitemap.xml"`, which has no protocol, resolves as a relative
path and 404s. Use `/sitemap.xml`. `/sitemap.xml` itself exists only after the first run of
Admin > Website Crawls. Template-level, likely on the parent; seen on two child sites.
*Verified live, 2026-10-05.* See `81_SEO_AND_GEO_REFERENCE.md` Part G.

---

**Missing H1s on parent pages, fixed 2026-11-26.** `pages/business` (title was an H2), `pages/terms-conditions-privacy` (H3) and `pages/prints` (no heading; the prints component mounts into an empty div) now carry an H1 on shopper24. Pattern that keeps the look: `<h1 class="h3 ...">` (Bootstrap 4.6 heading classes), or an `sr-only` H1 where the page has no visible title area. Still open on the parent: `website/terms_page` (H3), `collection/shop-all` ("Shop All" is an H3), and the `pages/business` list loop iterates a misspelled variable (`businesss`) so it never lists anything. Template-level. *Read from the parent backup and verified live, 2026-11-26.*

## 23. Static Product Collections — Filtering and Aggregation

- **A parent collection does not aggregate its subcollections' products.** It lists its own static products plus subcollection cards; every product must sit directly in the collection meant to list it.
- **`collection/collection-filters` can filter on `category` with no custom field.** Its three-field syntax maps `filter_attribute` over `collection.static_products`, and `category` is a Product property the Static Product Importer already writes.
- **The collection still needs a `collection_filters` custom field definition (snippet type)** on the site before any collection there can be given a filter.
- **Collection paths are `/`-separated** (`film/processing`); `collection.path | split: '/' | first` gives the top-level parent.
- **Deep links that preselect every choice** on a collection rendered as a single product with filters (PDP layout): `<url_name>%5B%5D=<value>` per filter, for example `size%5B%5D=` and `orientation%5B%5D=`, with the filter value exactly as stored (including any stray text or trailing spaces, URL-encoded), plus `variants%5B<variant type>%5D%5Bvalue%5D=<variant value>` once per variant type. Portrait sizes resolved without the orientation parameter; landscape and square sizes needed it. Landing pages, emails and ads can link straight to a configured product. Platform-level. *Verified live on a child site, 2026-09-24.* Still not verified: the same shape on a three-field `collection/collection-filters` listing page. The array form is required: a plain `orientation=Portrait` is ignored (the Liquid reads `request.params['orientation'][0]`) and the page falls back to the default orientation. *Verified live, 2026-11-26.*

*Verified by reading source (shopper24, 2026-09-18 backup) and a live catalogue build, 2026-09-23.*

**Static product page.** URL: `/site/product/c/<collection path>?product=<id>-<slug>`. The form posts to `/cart/add_product` with `product_id` and `variants[<code>]`. There is no quantity box on the page; quantity is set in the cart (`orderline[quantity]`). A POST that includes `quantity` adds that quantity. Template-level. *Verified 2026-10-05.*

## 24. Product URLs, Titles, Shop Tiles and Card Prices for Design Products

Template-level (Shopper 24) unless marked.

- **Clean product URLs.** The design custom field `url_path` (fallback `url_slug`) makes the collection card link `/site/product/<collection path>/<url_path>`, served by the parent wildcard page `product/:collection-level-1/:url-path`. Works in `collection-filters` and `collection-load-more`. Without it the link is `/site/product/c/<collection>?product=<id>-<slug>&theme=<id>-<slug>`. `url_path` must be unique on the site: clear it on the old design before giving it to a new one. Menu links pointing at the pretty URL then follow without a menu edit. *Verified by query, 2026-10-03 and 2026-10-06.*
- **Old links follow `url_path`, and the clean URL needs the collection.** Once a design has `url_path`, the old `/site/product/c/<collection>?product=<id>&theme=<id>` link redirects to `/site/product/<collection path>/<url_path>`, so menu and email links keep working, and a `custom_script` tool still mounts and prices there. The clean URL only resolves in a collection the design is published in: the same `url_path` under another collection path, or after the design is unpublished from that collection, returns 404. A tool that opens sibling products by `url_path` needs them published in the same collection as the page. *Verified by query, 2026-10-13 and 2026-10-14.* **The redirect makes an unpublished design hard to check:** a design that is in no collection, reached with `?product=<id>&theme=<id>`, redirects to the clean URL, which 404s. Check it in the admin editor instead (`/v1/editor?sitename=<site>&theme_templates=<design id>`, close without saving). Platform-level. *Verified by query, 2026-10-18.* **The redirect drops every other query parameter.** `/site/product/c/<collection>?product=<id>&theme=<id>&design=...` 302-redirects to the canonical `/site/product/<collection path>/<product code or url_path>` and loses `?design=`, `?start=` and any tool parameter. A deep link that must carry a parameter has to use the canonical path, which keeps the query string. Platform-level. *Verified by query on a client site, 2026-11-02.* (`16_PRODUCT_HIERARCHY.md` records the old link still rendering by direct link after a design was unpublished from one collection, 2026-10-13 and 2026-10-14; the two cases differ and are not yet reconciled, pending confirmation.)
- **A shared design `url_path` needs the size picker.** One `url_path` can be shared by every size, with `?size[]=<size>` resolved by the site's size picker; on a site without it every size opens the first one, so give each size its own `url_path` there. When setting `url_path` by script, it is not in the static design form's FormData: set it explicitly. *Seen on a lab site, 2026-10-29; not verified by query.*
- **A blank `url_path` on a design that a menu or landing link targets gives a 404.** The clean URL `/site/product/<collection path>/<slug>` resolves through the design custom field `url_path`; a design with it blank returned 404 where a design with it set returned 200, and setting it fixed the link at once. Install check for any pack or studio: set `url_path` on every design that a link targets and load each URL logged out (200, tool ready). *Verified by query on a child site, 2026-10-22.*
- **The `theme` parameter is required on the non-clean route.** `/site/product?product=<id>` alone renders no product form (an HTML comment reads "Required parameter missing: design"). A design product page does render under **any** existing collection path, `/site/product/c/<any collection path>?product=<id>-<code>&theme=<design id>`, but without `&theme=` the template options, and any `custom_script` mount, do not render. *Verified by query, 2026-10-14 and 2026-10-16.*
- **Product page title and H1** come from the design's `meta_title` when set. Without it the wildcard page title is design name + product name (doubled when they match). *Verified by query, 2026-10-03.* Shopper appends the store name to the page title, so a `meta_title` that already ends in `| <store name>` shows the name twice: leave the store name out of `meta_title` (`81_SEO_AND_GEO_REFERENCE.md` Part D). *Verified by query on a client site, 2026-11-03.*
- **Collection `title_format` / `breadcrumb`** are text fields; `product` makes the breadcrumb's last item the product name. *Verified by query, 2026-10-03.* `title_format` = `both` makes the product page H1 design name + product name on the `/site/product/c/<collection>?product=..&theme=..` route, with no design custom field needed. That suits linked designs whose custom fields live on another site. The document title does not change. *Verified on a live URL, 2026-10-10.*
- **Product breadcrumb links honor the collection `url_path` (parent changed 2026-11-05).** `product/breadcrumbs` builds Home / top collection / sub-collections / design name, and `product/breadcrumb-schema` mirrors it as JSON-LD. Each collection crumb links to `collection.custom.url_path` as its **full href** when set (for example `/site/stationery`), otherwise to `/site/shop/<path>`. Before 2026-11-05 only the top collection crumb did; since then every sub-collection crumb does too, so set `url_path` on the sub-collections a landing page stands for, or their crumbs fall back to `/site/shop/<path>`. The collection field definition `url_path` (text) must exist on the site (`51_CUSTOM_FIELDS_REFERENCE.md`). **Never set it on a parent collection that holds other products or children**, or every product under it gets a crumb to that one landing page. Verify by reading the crumb hrefs on a live product page. *Verified by reading source and by query on several child sites, 2026-11-03 and 2026-11-05.*
- **`product/custom-breadcrumb` is not called on product pages.** It is an empty parent hook, but only `collection/collection-filters` calls it (after Home); `product/breadcrumbs` does not. So adding a landing page crumb to product pages today means overriding `product/breadcrumbs`, which forks it from parent changes (two child sites had done so by 2026-11-03). Candidate parent change (not made): call `product/custom-breadcrumb` after Home in `product/breadcrumbs`, as collection pages do, after checking which children already override `product/custom-breadcrumb`. *Verified by reading source on the Shopper 24 parent, 2026-11-03.*
- **Standard: every multi-page storefront flow keeps a breadcrumb back to the previous page.** A product reached from a landing page shows that landing page in its breadcrumb (Home / Stationery / Notebooks / Botanical). *Standard stated by staff, 2026-11-03.*
- **Card "from" price.** `collection-load-more` prints "As low as" + product `from_pricing` whenever `from_pricing` is set. `collection-filters` only uses `from_pricing` when `product.price == 0`. Collection `load_more` switches the page to the load-more snippet. `from_pricing` is static: re-check it when the lab changes prices. *Verified by query, 2026-10-03.* (`52_SNIPPET_INVENTORY.md` corrected to match, 2026-10-06.)
- **Delivery / pickup box** (`product/shipping-available`, "This item can be picked up in our store"): every product page variant (product-details, details-filter, prints, dual-mode) skips it when collection `hide_delivery_options` is ticked. Per collection only; a site with no pickup needs it on every collection. *Verified by query, 2026-10-03.* The snippet reads only `product.custom.shipping_unavailable`, `product.custom.pickup_unavailable` and `product.custom.extra_charge`; it does not look at the site's pickup or delivery settings. The parent callers pass only `product`, so collection fields (for example a collection-level `production_time`) do not reach it unless an override passes them, and an override that calls another snippet (for example a checklist read) must restore `product` afterwards (`50_LIQUID_REFERENCE.md` § snippet). *Verified by reading source, 2026-10-02, and live, 2026-10-14.*
- **Shop tile image for design products.** `collection/collection-filters` draws a live preview when the design has preview pages, else `design.preview_images`, else `design.image` (the design's preview_img). The live preview is `px-design-preview` of `preview_page_names[0]`, with `[1]` shown on hover. With `disable_live_preview_on_shop` set (design or collection, below) the card uses `design.preview_images`: the first image is the front and the last is the hover back; with one image, front only. `collection/collection-load-more` does the same. *Verified by reading source (shopper24 backup of 2026-11-01), 2026-11-16.* The product image is not used. Set the design preview image, and give each product its own design when two products share one, or both tiles show the same picture. *Verified by reading source and by query, 2026-10-06.* **Imported designs arrive with neither**, so a design product shows no image anywhere until both are set: the collection tile reads the design's `preview_img` (Admin > design > Choose Asset Image, `print_theme[preview_img]`, an asset name), and the product page gallery renders the design pages ticked **Use as preview** (`set_page_as_preview`, `18_ADMIN_NAVIGATION.md`). Set both before publishing a range. *Verified live on experience.pixfizz.com, 2026-10-19.*
- **Shop tile image for POD supplier designs.** `collection/collection-filters` skips the live preview when either `design.custom.disable_live_preview_on_shop` or `collection.custom.disable_live_preview_on_shop` is true, then uses `design.preview_images`, then `design.image`. For a POD design the design belongs to the supplier site, so setting `disable_live_preview_on_shop` and `preview_img` on the supplier design fixes the tile on every consumer site at once. An asset uploaded only to the supplier site's Assets resolves as the consumer's tile image (*corrected 2026-10-29:* an earlier note said a same-named asset must also exist in the shopper24 parent's Assets). An empty POD design whose first preview page is set renders as a grey placeholder; fix it at the supplier, not per collection. *Verified by reading source (shopper24) and by query on two consumer sites, 2026-10-28.*
- **Two products that share one design share one URL:** the page shows the first product and the second is unreachable from the collection card. *Verified by query, 2026-10-05.*
- **Product `unit_intervals` takes a list:** `100,250,500,1000` gives exactly those quantity choices (custom design tools' quantity chips follow it). Platform-level. *Verified by query, 2026-10-06.*

## 25. Photo Prints Flow (`/site/prints`): Collection Setup Rules

The bulk photo prints flow is `pages/prints`, which renders `product/photo-prints` around the platform component `Px.CMS.PhotoPrintsComponent`. Related entries elsewhere: one size row per design product (§ 21.1), server render cost (§ 17), the collection landing page `/site/photo-prints` (§ 14), the component's script hooks and health check (`41_IMPLEMENTATION_PATTERNS_UPDATED.md` § PhotoPrintsComponent hooks), cart behavior (`20_SHOPPER_CART_RULES.md` § Photo prints).

**Always link `/site/prints?collection=<cut print collection path>`.** `/site/prints` with no `collection` parameter lists nothing. Template-level. *Verified by query on child sites, 2026-11-02.*

**The prints page takes one gallery, not a list of photos.** `product/photo-prints` reads only `request.params.gallery_id` (plus `collection` and `image_sources`); there is no parameter for a list of image ids. *Verified by reading source (Shopper 24 parent snapshot, Aug 2026).* To order prints of a subset: create a gallery, copy the chosen images into it with `POST /upload/image?gallery_id=<new>` (`url` + `name`), open `/site/prints?collection=<path>&gallery_id=<new>`, and delete the gallery afterwards with `DELETE /v1/galleries/<id>.json` (`61_PIXFIZZ_API.md` § 6). *Verified by query on the headline demo site, 2026-11-06.*

**A prints collection takes cut print templates only (2026-11-02).** Never publish a product that is not a cut print (a custom design tool, a custom sized prints tool, a static product, any template without a single image placeholder) into a collection the prints flow uses. The component loads `/v1/themes/<theme id>.json` for every design product in the collection and reads the placeholder image node on the print page (its width and height). A template with no placeholder throws inside the theme load, `loaded` never turns true and the product list stays empty: photos upload, but Popular and All Sizes show no sizes and nothing can be ordered. The customer sees no error. On one client site cut prints could not be ordered for several hours until the stray product was unpublished. Before publishing anything into a collection, check whether it is a prints collection; if it is, stop. Offer custom sizes as a link from the prints page ("Can't find your size?") to the custom size tool, never as a size inside the collection. **A custom size product (the custom sized prints tool, codes `cp-*`) is published only into its own collection** (for example `custom-sizes`), never into a collection that holds fixed-size products, and never into a cut print collection: the prints page lists it as a size for every photo, with a number variant and no fixed size, and the whole collection's print ordering breaks (seen on two sites, 2026-11-17, one of them the demo site's `photo-prints` collection). Size collections link to it with a card or strip pointing at `/site/product/custom-sizes/<url_path>`. Enumerate the target collection before any add: fixed sizes plus a `cp-*` product means stop. Pulling a `cp-*` product out of a size collection 404s any strip that links `/site/product/<size collection>/<url_path>`, so repoint the strip in the same pass. Template-level and site configuration. *Verified by reading source and by query, 2026-11-17.* Health check: `41_IMPLEMENTATION_PATTERNS_UPDATED.md` § PhotoPrintsComponent hooks. Platform-level (photo prints component). *Verified by query on the live page after the fix, 2026-11-02.*

**Sizes are grouped by sub-collection (2026-11-04).** Template-level (`product/photo-prints`) on the platform component. *Verified by reading source (Shopper 24 parent and the live CMS bundle) and live on a client site, 2026-11-04.*
- `product/photo-prints` passes `design_product_categories`: one entry per sub-collection of the prints collection (`collection.collections`, label `subcollection.name`), then a last entry with label `''` for the design products sitting directly in the parent collection.
- The component renders each entry as a `<div class="px-category">label</div>` header followed by its `.px-print-size` rows, on the size step and in the bottom bar. A header renders whenever the label is set or there is more than one entry, so with sub-collections the trailing parent entry still emits an empty header. Hide it per site with `.px-photo-prints .px-print-sizes>.px-category:last-child{display:none!important}` (the header holds whitespace, so `:empty` does not match).
- The heading shows the sub-collection's display name. *Corrected 2026-11-13:* **groups come out in alphabetical order of the sub-collection display name**, not the path and not creation order. Numbered paths (`prints/1-popular`, `prints/2-enlargements`, `prints/3-square`, `prints/4-panoramic`) rendered as Enlargements, Panoramic, Popular, Square. To force an order, choose display names that sort that way. *Verified live on a client site, 2026-11-11; not verified by reading source.*
- **A size published in both a sub-collection and the parent shows twice.** Publish each size into its sub-collection only and remove it from the parent (the collection page's `remove_theme` forms).
- **Plain `/site/prints` loads no sizes.** `pages/prints` looks the collection up from `?collection=`, so a link to bare `/site/prints` renders the flow with zero sizes. Every "Upload photos" link carries `?collection=<path>`. One site-wide fix: the redirect `["^/site/prints/?$", "/site/prints?collection=<default prints collection>"]`; links that already carry `?collection=` or `?project=` are not caught. *Verified live, 2026-11-10.*
- **The size label is the design name**, so a duplicate imported design shows as `8x8-1` (`18_ADMIN_NAVIGATION.md` § More Admin Screens). Keep the copy without "-1" in the prints collection.
- **At widths up to about 1100 px the size panel can be pushed off screen (seen at 1024 px).** `.px-main-area` is flex with `min-width: auto`, so the top bar sets its minimum. Per-site fix in `style/custom.css`: `.px-photo-prints .px-main-area { min-width: 0; }`. *Verified live at 1024 and 1280 px, 2026-11-11; not applied on the parent.*
- **An empty published multiple-choice variant** (no values) on a cut print renders an empty heading on Cropping & Options. Unpublish the variant type. *Verified live, 2026-11-11.*
- Each size row shows an info bubble with the design product's `description` when set.
- Build route: the Publish Products wizard's last step, Create and Tick with `parent_id=<prints collection id>`, creates the sub-collection (display name as typed, path slugged); publish each size into it, then remove the rows from the parent.
- Use it to group sizes by film format (35mm, half frame, 6x6, 6x7 and so on) or any family, with no code.

**Print options appear per size on Cropping & Options only (2026-11-02).** Platform-level (photo prints component). *Verified by reading the live CMS bundle and the Shopper 24 backup, 2026-11-02.*
- The flow has two screens: photo selection with the size steppers, then Cropping & Options. A print size product's options (its product variants and template options) render only on Cropping & Options, in the sidebar under "Product Options", one block per size that has prints. Nothing about finish or border can be chosen on the size screen without platform work.
- Only `multiple_choice` options are listed; a chosen value's triggered children follow. The control is `option.custom.selector` when set, else image buttons when the values have images, radio buttons under 5 values and a dropdown otherwise (`product/photo-prints-option`). Defaults come from `is_default`. **`custom.hidden` is not passed to the component, so a hidden variant still shows here.** Rendering rules for the product page: `22_OPTION_VARIANT_RENDERING.md`.
- The lab sites checked carry finish (for example lustre / glossy) and border (full bleed / white border) as product variants on each cut print, *Verified by query on two client sites, 2026-11-02.* Order lines carry variant values as `options` key/value pairs (*verified by query on a kiosk order line, 2026-11-02; a cut print line with a border variant not yet checked*). A border can be (a) a variant value that the lab's print driver acts on (page padding), with a borderless print file, or (b) a bordered design per template, which adds a second size row (§ 21.1). Element substitutions for borders are unreliable on this flow (`17_DESIGN_TOOL.md`).
- Thumbnail size: `.px-thumb-size-selector` with three buttons (`data-size` single, large, small) on both screens, written to `data-thumb-size` on `.px-photo-prints`; defaults from `prints-thumbnails`, `prints-thumbnails-photo` and `prints-thumbnails-crop` (§ 5).

**The flow keeps its state in `sessionStorage`.** Key `photo-prints-session-<session_key>` (`session_key` is `collection.id` in `product/photo-prints`), saved on change and reloaded on page load; removed only by the component's own `removeStateFromSession`. A kiosk reset must clear `sessionStorage`: one that wipes other storage but skips it brings the previous customer's photos back after a reload (`21_SHOPPER_CHECKOUT_POLICY.md` § Kiosk mode). Platform-level. *Verified by reading the live CMS bundle, 2026-11-02.*

**Keep prints orderable only through the flow (2026-11-06).** A prints collection with `print_ux` off renders a normal shop grid at `/site/shop/<collection>`, and every size links to its own product page (`/site/product/c/<collection>?product=...`), so a customer can order a print outside the flow. Standard setup for a prints collection:
1. Collection custom field `print_ux` = `TRUE`. The shop page then renders `product/product-details-prints`, whose only link is `/site/prints?collection=<path>`.
2. Website redirects, so direct and old links land in the flow (`50_LIQUID_REFERENCE.md` § Website Redirects):
   ```
   [["^/site/product/c/<collection>/?(\\?.*)?$","/site/prints?collection=<collection>"],["^/site/shop/<collection>/?(\\?.*)?$","/site/prints?collection=<collection>"]]
   ```
   The `/site/product/c/<collection>` path is per collection, so other collections' product pages are not affected.

Launch check: no `href` to `/site/product/c/<prints collection>` on any storefront page, and that product URL resolves to `/site/prints`. Template-level with site-specific settings. *Verified live on a client site (redirect followed, flow loaded, another collection's product page unaffected), 2026-11-06.*

**Cut print collection cards do not use `product.image`;** they read a template preview or thumbnail value, so setting the product image alone changes nothing. *Not verified (inferred, 2026-11-02; the exact template field is not confirmed).*

## 26. Collection Pages, Product Pages and the Page Frame (2026-11)

Template-level (Shopper 24) unless marked.

**Collection URLs.** A collection page is `/site/shop/<collection path>`. `/site/shop/c/<path>` does not 404: it renders the Shop All list, so a hand-coded menu using `/c/` makes every category look empty. Design product pages are `/site/product/c/<collection>?product=<id-slug>&theme=<id-slug>`. *Verified live, 2026-11-10.*

- **Why `/c/` showed Shop All, and what the parent does now.** `/site/shop/c/<path>` is a platform route that renders the CMS page `shop` with `collection` assigned (the page's `meta_title` `{{ collection.name }}` picks up the collection name); an unknown path is a real 404. Shopper 24's `shop` page only calls `collection/shop-all`, so every `/c/` URL showed the full Shop All grid with a self-referencing canonical: duplicate pages. `/site/shop` itself has no `collection`, so `request.path contains '/shop/c/' and collection` separates the two. Platform-level route, template-level consequence. *Verified by query, 2026-11-26.*
- Since 2026-11-26 the shopper24 parent's `collection/shop-all` starts with a `redirect_to` to the collection's `url_path`, or `/site/shop/<collection.path>`, under that guard. `/site/shop/c/photo-prints` now lands on the collection page, an unknown path still 404s, `/site/shop` is unchanged. The redirect is a 302 (`50_LIQUID_REFERENCE.md` § redirect_to). A child that overrides `collection/shop-all` does not get the fix until it copies the guard. *Verified live, 2026-11-26.*

**Shop All (`/site/shop`, `collection/shop-all`)** shows one card per top-level collection; the card links to the collection's `url_path` when set, otherwise `/site/shop/<path>`; collections with `unpublished` true are left out. *Verified by reading source, 2026-11-11.* The kiosk "Browse all products" button lands here. **Every studio install:** give the studio's main collection `url_path` = the studio page (for example `/site/calendars/create`), and set `unpublished` = true on its feed collections (extra design sets, test collections). A studio still reads an unpublished collection through `/v1/theme_categories`. Also check the site's own navigation snippets for links to an old `/site/shop/<collection>` the studio replaced. *Verified live on a client site, 2026-11-11.*

**Collection fields that print on the storefront.**
- `collection_footer` prints raw under the collection grid (`collection/collection-filters`), and its admin row is hidden, so a leftover placeholder value shows with no visible field. Clear it. *Verified 2026-11-10.*
- `pricing`, `options`, `additional`, `features` and `production` each open a product page tab or accordion when not blank. Placeholder values left from setup show as live tabs: clear them at launch. *Verified 2026-11-10.*

**A wall art range is one product page.** Canvas, metal, fine art and acrylic ranges are sold on one page where the customer switches orientation and size: the publish step always ends with the collection set to `pdp_layout` = true plus `collection_filters` (Orientation on `product.custom.orientation`, Size on `product.custom.size` with `show_prices: true`, default size per orientation). Links into the range use the collection path with filters, never a single product URL: `/site/shop/<collection>?orientation%5B%5D=<value>&size%5B%5D=<WxH>`. Filter labels are free text, so write them in the site language; the value tiles are the raw `product.custom` values, so a non-English site needs those values translated too. *Verified live, 2026-11-11.*

**Size filter prices at $0.** `product/details-filter-dual-mode` with `show_prices: true` shows "-" for any matched product priced 0, so a catalog priced at $0 looks broken. A child override that tests the match instead of `price > 0` shows $0.00. Candidate for the parent. *Verified live, 2026-11-10.*

**A size or orientation swap replaces `<main>`.** The filters fetch the new product URL and morph `main` and `#product-schema`. Nodes a script inserted inside `main` disappear on the next swap (insert before `main`). The `px-image-upload` element is kept but its `value` is overwritten with the new page's blank value, so **an uploaded photo is lost on every size change**. Fix pattern: capture `px-image-upload` values on the filter controls' change (capture phase) and restore `image:<id>` (without the crop, which is per aspect ratio) into empty `px-image-upload` elements on `px.fragmentsReloaded`. `data-px-no-rerender` is not the fix: it would also freeze the crop ratio and name from the old size. The parent `product/filter-controls` behaves the same, so every collection-filter product page is affected. *Verified by query, 2026-11-11; the restore pattern was tested in the page but not end to end with a real upload.* For keeping an uploaded photo across the swap (with its crop when the aspect ratio matches), see `26_CUSTOM_DESIGN_TOOLS.md` § 4 Rules for a mount block.

**Product page fixes on the parent, November 2026.** Child overrides of these snippets do not get the fix:
- `product/shipping-available` v2.2 reads the collection's production time, but its callers passed only `product`. Since 2026-11-10 the four parent callers (`product/product-details`, `product/product-details-filter`, `product/product-details-prints`, `product/details-filter-dual-mode`) pass `collection: collection`. Without it, a product whose production time is set only on the collection shows no ready-by date. *Verified live, 2026-11-10.*
- `product/design-now` carries `<input type="hidden" name="exit_target" value="{{ request.fullpath | escape }}" />` in `form#project_create`, so the design tool's close button returns to the product page (`17_DESIGN_TOOL.md` § Where the editor's close button goes). Rolled out to the existing child overrides on 2026-11-12; any new override must keep the line.
- `account/v2/sidebar` shows the Pro Portal link only when `admin/checklist/pro-portal` is TRUE **and** the user has a category (2026-11-10). Before, any user with a category saw a dead link on sites without a Pro Portal.

**Design `meta_title`.** With the design's `meta_title` empty, some product pages build the `<title>` as product name + design name, which reads doubled when the two are the same. Set the design `meta_title`. *Verified live, 2026-11-10.*

**Product page labels in another language.** The parent prints them through `t: ns: 'product'` ("Add to cart", "Description", "Production & Shipping"). A child sets its wording at `/site/<site>/admin/translations?namespace=product&locales[]=<iso>` (key = the English string); keys show lowercased in the list and apply on the next page load. Photo prints labels are in the namespaces `photo-prints`, `upload-dialog` and `image-adjust-tool`. *Verified 2026-11-09 and 2026-11-10.*

**Collection pages and filter tiles in another language.** A blank base collection description can still print the word "description" on the product page: fill the base description before launch. pdp_layout filter tiles (`product/filter-controls`) print `option | t: ns: 'product'`: translate the product custom values (Landscape, Portrait, Square) with product-namespace keys `landscape`, `portrait`, `square`. Filter labels (the first field of each `collection_filters` line) are not run through `t` in `product/details-filter-dual-mode`: write them in the site's main language. Live Finish reads the page language from `data-lf-lang` on the mount or `<html data-px-locale>`; a store can set the latter from `{{ request.locale }}`. Labels written in the mount stay as written, so write them in English on a multilingual site and let the translation table translate them. Template-level (Shopper 24). *Verified by query and live, 2026-11-23.*

**Translating the photo prints flow needs more than the obvious keys.** Admin > Translations, key = the English text exactly. Template-level (Shopper 24) plus the platform photo prints component. *Verified live on a site in four languages, 2026-11-26.*
- Namespace `photo-prints`: `{{count}} photo`, `{{count}} photos`, `{{count}} selected`, `{{count}} prints total` (counters on the size and options steps) and the loader lines `Getting your print sizes ready`, `Loading sizes, papers and prices`, `Almost there`, `Still working, thanks for waiting`.
- Namespace `upload-dialog`: `Uploading {{count}} of {{total}}...`, `File is too large. Maximum allowed size is {{max_size}}`.
- Namespace `cart` (print line strip and sum): `photo`, `photos`, `print`, `prints`, `each`, `See all photos`, plus `Details` and `Qty` (the parent's `checkout/cart-page-fast` and `checkout/cart-popup-light` read these keys since 2026-11-26; English sites are unchanged through the key fallback). The older cart page (cart performance off) was not checked.
- Collection display names and product names are model translations (Product, ThemeCategory), needed for the English view when the base text is not English.
- The `/site/prints` page title comes from the page name "Photo Prints"; a site that translates titles in `html.head` needs a `page.url == 'prints'` branch.
- The component has only one/other plural forms. For languages with more forms (Serbian, Croatian, Bosnian and other Slavic languages) use count-neutral wording, for example "Izabrano: {{count}}".
- To check: upload a photo on `/site/prints?collection=<path>` in each language through the site's own language switcher (a bare `POST /session/set_locale` can be overridden by a domain default), read the step texts, add to cart, read the cart line and the pop-up.

**Checking a translation per locale from outside.** `POST /session/set_locale` works with only the session cookie from that response, so a script can read a page in each language. A locale the site does not support falls back to the site default: compare against the default before calling a translation present. Children inherit the parent's translation rows for keys they lack (seen for older keys on every Shopper 24 child); whether a child with its own rows still falls back for a missing key was not tested. *Verified by query, 2026-11-25.*

**Where checklist values and labels come from.** The shopper24 parent keeps the old custom admins as pages (`pages/manage__*`, `pages/setup__*`); each `admin/checklist/*` key is rendered there through `admin/forms/*` with its label, hint and accepted values. Examples: `payment-gateway`: stripe, square, authorizedotnet, braintree, bridgepay, paypal, Other. `prints-thumbnails-photo` and `prints-thumbnails-crop`: small, large, single (Full Page). `pricing-tab-position`: Header or Footer. *Verified by reading source, 2026-11-09.* `header-logo-position` defaults to CENTER on shopper24 (`navigation/style3`); overriding `navigation/style1` does nothing until the child sets it to LEFT. *Verified by live DOM measurement, 2026-11-11.*

**The page frame.** Header, breadcrumbs, product, cart and checkout use Bootstrap `.container` (540/720/960 px, then 1400 px from 1200 px wide, 16 px padding). Page CSS must mirror those breakpoints exactly; a custom container width matches at no width. Traps that offset the logo:
- `.navbar` has 16 px side padding, so between 1200 and about 1430 px the header container sits 16 px inside the page.
- Below 992 px, `.navbar-expand-lg > .container` loses its side padding.
- Fix: `.navbar-expand-lg{padding-left:0;padding-right:0}` and `.navbar-expand-lg>.container{padding-left:16px;padding-right:16px}`.
- Never put `padding:` shorthand on a section that also carries `.container`: it wipes the side padding.
- The account dropdown can cause sideways scroll near 1200 px; `right:0; left:auto` fixes it. When the theme centres the menu with `left:50%` plus `translateX(-50%)`, overriding left and right alone moves it 50% sideways: use `right:0` plus `translate: 50% 0`. Check a dropdown fix with the menu open, not by measuring the hidden element.
- A footer `.row` that is not inside a `.container` gives about 16 px of sideways scroll on every page. Check the home page for `scrollWidth > innerWidth` before blaming a tool on that site. *Seen 2026-11-24.*
- `film/roll-builder` renders outside `.container` with its own max-width; wrap its markup in `.container` and keep only vertical padding.
- A custom nav built as `<nav class="navbar navbar-expand-lg ..."><div class="container">` hits the same two traps (logo about 16 px inside the content edge at 1200 to 1399 px, about 16 px outside it at 768 px) and lines up above about 1400 px, so a desktop-only check misses it. Same fix, scoped under `body` and the site's own nav class so it beats the parent. *Verified live on another client site, 2026-11-18.*
- Long URLs in legal text (privacy policies) push a phone page sideways; `overflow-wrap: anywhere` on static-page paragraphs stops it. *Verified live, 2026-11-18.*

*Verified live on client sites at 375 to 2560 px, 2026-11-10 and 2026-11-11.*

**`.card-img` with width and height attributes stretches.** `.card-img` sets `width:100%` but not `height:auto`, so `height="600"` fixes the height while the width shrinks. Keep the attributes and add `style="height:auto;aspect-ratio:1/1;object-fit:cover"` (or the image's real ratio). *Verified live, 2026-11-10.*

**Collection page script error (pending parent fix).** The collection page script calls `addEventListener` on `#lightbox` without a null check and throws on every collection page that has no lightbox markup. *Seen live on a client site, 2026-11-10.*

**Data shapes that fool automated store checks.** A `/site/shop/<collection>` address can be a full product page (PDP layout), so a collection with no tiles is not necessarily empty. A product with price 0.00, no formula and no variants can still be priced on the storefront through template options. Product copy usually lives in custom fields (`features`, `details`, `options`, `pricing`, `production`), not in `product.description`. Every contact page carries "Review our FAQs", and "preview" contains "review": never detect reviews with the bare word. *Verified by query and live, 2026-11-11.*

**`print_ux` and `pdp_layout` together.** With both true on one collection, the shop page renders the PDP layout; `print_ux` alone renders the prints entry with one Order Prints button (§ 25). *Seen on two sites, 2026-12-16.*

**`#customize-more-btn` adds sideways scroll at 768 to 991 px (open parent defect).** On a `pdp_layout` page the "I want to customize my design more" button does not wrap in the 300 px column and adds about 50 px of horizontal scroll. Child fix: `.product-form .btn.btn-block { white-space: normal; }`. *Verified live on two sites, 2026-12-16.*

**With every product at $0 the GRID size picker shows no tile prices** and no "from" lines, and the title shows $0.00. Expected on a catalog not priced yet; check prices before judging the picker. *Seen live, 2026-12-16.*

**A collection description with HTML leaks into the meta description.** The description renders HTML on the collection page (a link works). When the collection's `custom.meta_description` is empty, Shopper uses the raw description, tags included, as `<meta name="description">`. Whenever a description holds HTML, also set `meta_description` as plain text. *Verified by query, 2026-12-12.*

## 27. Findings 2026-12 (template-level, Shopper 24)

- **`product` is nil in `html.head` on product URLs.** `layouts/index` calls `{% snippet 'html.head', product: product, ... %}` before the page body runs, and on `/site/product/c/<collection>` or `/site/product/<collection>/<url-path>` the body assigns `product` itself. Inside `html.head` (and anything else rendered from the layout before the body) `product` is nil unless the URL carries `?product=<id>`. To detect a product page there, use `{% if product or request.path contains '/site/product/' %}`. *Verified by query, 2026-12-01.*
- **There is no change-password form in the Shopper account.** `account/personal-info` and `account/v2/info` only open the password reset modal (reset by email). A new password is set in exactly three places: registration (`account/login`, `account/login-form`, `checkout/login-form`, `kiosk/login`), the inline registration on the checkout page (guest checkbox), and `pages/password-reset` (form `password_reset`). *Verified by query, 2026-11-30.*
- **`--pxt-*` theme tokens only exist where `style/px-tool-theme` is included** (tool pages). A component meant for login, account or checkout pages carries its own token block. *Verified by query, 2026-11-30.*
- **A snippet's Description is not proof of behavior.** A parent snippet's Description claimed a failed sign-up reopens Create Account with the fields refilled; the content does not do that. Read the content. *Verified by query, 2026-11-30.*
- **The header menu is the snippet `navigation/<style>`** (for example `navigation/style3`), not the storefront `/site/manage/navigation` screen, which only holds icons and features. List snippets with no name filter before deciding a menu change is browser-only.
- **Renaming a service or page: sweep the URLs too.** The Pages instance `page_title` and `page_path`, the collection display name and its path, product `custom.details`, `custom.meta_title` and description, the menu, the footer, the homepage and other Pages content. Check every link before anything goes to a customer.
- **Hooking extra UI onto the size picker.** `[data-spk-root]` is only the hidden config div. The picker renders into `.pxt.spk.spk--grid` inside `.product-details` (`.spk-block > .px-title | .spk-groups | .spk-tiles`); group buttons are `.spk-group[data-spk-group="<index>"][aria-pressed]`, index in `admin/checklist/size-picker-groups` order. The picker re-renders on every group click and after a size swap, so re-apply extra UI from a MutationObserver (childList plus `aria-pressed`). *Verified live, 2026-12-01.*
- **Product URLs resolve the design by its leading id.** `?theme=<id>-new-words`, `?theme=<id>-old-words` and `?theme=<id>` return the same page, so renaming a design needs no redirect. Open defect: the canonical tag echoes the requested slug, so old and new slugs can both be indexed. *Verified by query, 2026-12-03.*
- **The photo prints page opens the upload window on load.** `Px.CMS.PhotoPrintsComponent` calls `triggerUploadDialog()` on mount when there are no uploaded images and no `project_id` / `gallery_id`. No data option or checklist key switches it off (cms_bundle 20261202). Per-site fix: in the child's `product/extra-prints-code` override, find `px-upload-dialog` and call its `onCancel()` until the shopper's first pointerdown or keydown, or 4 s; the Add photos button still opens it. *Verified by reading source and live, 2026-12-03.*
- **Photo prints: per-photo copy counts** are the direct `span` children of `.px-quantity-bubble`, on both the photo step and the crop step. *Verified live, 2026-12-04.*
- **A child override of `account/gallery-show-v2` must keep `{% snippet 'account/gallery-shop' %}`** at the end. That include adds the hearts, the Favorites tab, Select all and the order bar; without it they disappear with no error. `gallery-shop` finds photos by container `.account-g2-show .image-container`, tiles `[data-image-index]` with `data-image-url` = `image | thumbnail_url: 1600`; tiles need `position: relative`, and the attribute belongs on the grid cell (`li`), which the Favorites tab hides. *Verified live, 2026-12-08.*
- **A script on one child's account pages without copying a parent snippet:** append `{% snippet '<name>', fallback_content: '' %}` to the child's own `integrations/custom-body-scripts` and gate inside the snippet on a checklist and `request.path contains '<part>'`. *Verified live, 2026-12-02.*
- **`account/address-form` region toggle fails after an async checkout reload (open parent defect).** The form renders three region inputs (US select, Canada select, free text) and relies on an inline `refreshStateInput()` to hide two. When the checkout loads in pickup mode and the customer then picks delivery, the section is swapped in asynchronously and the inline script does not run: all three show, the Canada select is required, so checkout is blocked. A site override of `checkout/states-usa` that renames the select also changes the shipping form, because `address-form` calls that snippet. Workaround: render only the right region field in Liquid and use inline `onchange` handlers, which survive async reloads. *Verified live, 2026-12-11.*

## Changelog
- 2026-03-14: Added website/homepage snippet pattern and Custom Admin checkbox requirement to Section 13.
- 2026-03-19: Added how to create pages with Custom Types to Section 14.
- 2026-04-08: Updated how to create pages with Custom Types to Section 14.
- 2026-04-10: Added Section 15 — Known Gotchas (image slider refresh, date input browser bug, Worker JS SEO, CSV export anonymous projects).
- 2026-04-20: Section 13 — clarified nav link editing must target the active nav style snippet based on header-logo-position checklist value.
- 2026-05-19: Added `shopper-admin` layout to layouts table. Added Section 15 — Custom Admin manage/ page inventory including tools pages. Added Section 16 — Kiosk Touchscreen Mode architecture and status. Renumbered Known Gotchas to Section 17.
- 2026-06-01: Added Shop All page feature note.
- 2026-06-15: Added Static Product Importer CSV column spec under Tools pages. Added Google Ads conversion-tracking note (no built-in preset; deploy via GTM). Added Known Gotcha: logged-out app error on custom-admin pages (page body renders before the layout user.is_admin gate; Bootstrap modal CSS inactive in custom admin).
- 2026-07-20: Added kiosk captcha per-subdomain note — captcha config does not carry from the main storefront to the kiosk subdomain and must be set on the kiosk site.
- 2026-08-05: Corrected `page_path` to store the full slash-joined path at levels 2 and 3, not only the final segment, and corrected the constraint that wrongly stated level 1 only. Added Head-level dependencies must repeat the lookup, covering the `html.head` before `page.content` render order, the paste-ready head lookup block, the `!= blank` guard, and the per-page noindex pattern via a boolean `hide_from_index` custom field.
- 2026-08-11: Added Value-bearing checklists to Section 5 — many `admin/checklist/*` keys hold interpolated values, and overwriting one with a boolean takes every page down; includes the known value-bearing key list, the case-sensitivity and `| strip` capture rules, and the `custom-X-page` flag against an empty target snippet. Added three Known Gotchas: the Add to Cart button carries no `type` attribute; reading the product price from JavaScript (`px-product-price`, the `regular_pricing` strikethrough trap, observer placement, and `unit-price="true"` instead of JS division); and a child's CMS backup can hold a stale inherited copy of a parent snippet.
- 2026-08-29: Added §18 generated CSS is appended after `style/custom.css` (nav colour overrides must out-specify `.navbar-light .navbar-nav .nav-link`, with the console diagnostic and the `text-transform: capitalize` companion). Added §19 Account v2 theming — specificity ladder, token list, the malformed `--acv2-accent-soft` platform defect, `!important` on `.btn-dark`/`.btn-primary`, inline styles in the parent dashboard, the typing animation, and the transition-masks-computed-values testing gotcha. Added §20 GA4 tagging defects on the parent — duplicate `view_item`, photo-prints emitting nothing, `purchase` re-firing on refresh, the `item_id` mismatch for design products, and the orphaned `integrations/google/gtag`. Added §17 gotchas: the trailing-newline value-snippet rule with its signature and generator fix, the `default-delivery-option` `public`/`private` value set, and three parent defects (lowercase-only `font-body`, inverted kiosk idle-screen logo test, double-prefixed checklist path). Corrected the custom home page gate to the `admin/checklist/custom-home-page` capture with no `| strip`, flagged pending on whether the Storefront Settings checkbox is also required. Amended the §16 kiosk status.
- 2026-09-09: Added §21 Parent-Safe Changes to Shopper 24 — the two `collection_filters` syntaxes (three fields for `collection/collection-filters`, five for `pdp_layout` via `product/details-filter-dual-mode`, with `snippet_args` consumed by `product/filter-controls` and `asset_images: true` requiring an asset filename); a free-form arguments string is an opt-in needing no code and no deploy, with the three properties that must be proven and the unverified `{% snippet %}` scope question; the admin action is Override Snippet, an override pins the snippet, and a promotion is unfinished until the override is removed; every parent port ships gated and off by default; a child overriding `pages/custom.css` wholesale inherits no parent CSS blocks, and the parent file is Liquid-rendered; a site-level checklist key set on the parent moves for every child. Added §22 SEO defects fixed at parent level. Added to §20 the GTM-only technical standard (`setup-google-tag-manager` set, `website/gtag` blank, both set is ~2x double counting, only `view_item` wired through gtag, Google Ads has no preset), the half-a-chain trap as the first check on any "connected but I see nothing" report, and the cross-reference to the myPixfizz server-side `purchase` pipeline including the double-count risk from leaving `purchase` in the GTM trigger regex and the missing `_ga` cookie landing purchases as Direct / (not set). Added to §16 the minimum kiosk-mode key set, the silent host-mismatch failure of `helpers/is-kiosk-mode`, and the fact that kiosk design tokens are defined on `.kiosk-touchscreen` inside `kiosk/style`. Added §17 gotchas: hide-don't-replace for a computed price with its drift conditions; always-visible gallery arrows and driving the platform gallery by dispatching a click on its own thumbnail; editor locale needs `editor`-namespace translations exported and imported.
- 2026-09-24: CSS delivery split by site: child → `style/custom.css` snippet override, parent → `custom.css` page; the parent wins at equal specificity (and new § 18.1 for the parent's own feature CSS). Pages Custom Type accepts duplicate `page_path` values silently. Static Product Importer: header rule, 64-character caps, case-insensitive codes, description not stored, the hang before collection assignment. Live `selectors:` re-renders are DOM patches. Added § 23 Static Product Collections.
- 2026-09-29: §9 favicon is the asset named exactly favicon.png. §13 custom-body-font takes no trailing semicolon. §14 check /site/<path> is a 404 before choosing a page_path. §17 native modal dialog top layer beats any z-index; move overlays inside the open dialog. §17 prices outside px-product-price must include default-variant surcharges. §18.1 the unscoped h1-h4 rule is in the pxfb block and strips heading font and weight; child :root workaround and parent fix. §20 CORRECTED where the GTM and GA4 fields live (manage/integrations); the Setup and Manage path is unverified. §20 view-item gtag include throws on GTM-only sites, no consent gating, ads-id unused, capture snippets named; new events go to the dataLayer only. §23 CLOSED the open item: query-string shape for deep links that preselect filters and variants. §21.3 Override Snippet copies the parent body, is per site, live on save, may need a hard refresh.
- 2026-10-06: §1 Shopper 24 has no layouts/main and no px-tag layout (Shopify integration host does); the sign-in modal on every page (`#modalLoginCheckout`, `?login_user=t`, never send mid-flow shoppers to /site/login). §2 `#cart-link-icon` duplicated on the search icon (open defect, parent fix, audit check). §3 check megamenu open state by `.show`, not opacity. §5 token table for radio-type keys and the token-not-label rule; CORRECTED rows `bottom-promotion-bar` (does nothing), `payment-gateway` (`authorizedotnet`), `prints-autoselect` (lowercase true/false); value sets on several rows; kiosk tip keys. §7 CORRECTED google-review-link (widget reads the checklist key); current-promotions not reusable; store address keys. §8 footer newsletter is a placeholder. §9 social image is `og-preview-image.jpg`. §11 email current state and pointer to 32. §12 Blog (asset-name fields, unpublished posts render, homepage section unfiltered, unescaped JSON-LD) and Promotions fly-out. §13 custom homepage delivery rules. §14 never a Pages instance under services/; Liquid inside page_content (renders; variables to called snippets did not arrive; config-stub pattern). §15 manage/* known defects and audit lesson; file inputs are styled by the shopper-admin layout (never override), sample CSV downloads built with a Blob. §16 kiosk checkout styling lessons. §17 search results linking into test collections. New §18.2 dark child themes (checkout high risk). §20 GA4 bridge status (not deployed); new §20.1 Klaviyo integration and email consent. §21.1 wall-art-only scope, `show_prices: true` standard, tile order = Design Products order, filters paste hazard. §21.2 snippet scope partly answered. §22 footer sitemap link. §4 dark child sites: override the token snippets, hard-coded `.form-control` color, inline swatch name color. §21.3 the first `_method` form on a snippet edit page is DELETE. §23 static product page form and quantity. New §24 product URLs (`url_path`), titles, breadcrumbs, card "from" price, delivery box, shop tile image, shared designs, `unit_intervals`.
- 2026-10-09: § 14 settled which wins at `/site/photo-prints` (the real page) and added the `product/photo-prints-landing` gate for replacing it on a child, with the parent-stub paste incident. § 17: the live navbar is taller than a harness shows; an admin.pixfizz.com login does not open `user.is_admin` pages.
- 2026-10-17: §1 there is no `#modalLogin`; custom modal triggers must target an id the layout renders (launch check). §2 widen the header, not the page, when a child needs a wider frame. §3 hover megamenu needs `data-toggle="dropdown"` on the anchor. §5 new rows `checkout-rush-style`, `pickup-phone-not-required`, `autofill-pickup-phone`; CORRECTED `confirm-with-invoice` (Invoice only for `invoice` users, Pro Portal, Pending unless Auto Confirm). §7 contact page map hooks (`location`, `geo-location`, `geo-map` unread). §9 CORRECTED child `favicon.png` takes over within a minute (inherited-default token check); collection image is the `og:image`; sitewide fonts in `integrations/custom-links`. §14 `page_schema` printed raw; `admin_only` is not access control (noindex, out of sitemap, still renders); new *Page content uses the header's frame* (pattern and 5-width edge check); new Services v2 (gated). §17 strip every item when splitting on a captured newline (checkout payment list fixed 2026-10-13); production time "1 day" prints the collection value. §20 CORRECTED GA4 bridge live on the parent since 2026-10-12 (gtag.js keeps the wrapped push, `ga4-server-side-purchase`, `html.head` overrides excluded); `view-item` is a dataLayer push (no more `gtag is not defined`, duplicate removed). §21.1 three-field facets have no empty state; empty `pdp_layout` filters show no product; asset Description is the tile label; size/orientation product fields for provider products; default size by a second filter; line endings (parent split fixed 2026-10-14, child overrides keep the old split); driving filters from script (`Px.CMS.ThemeFilters`); prints flow one row per design product. §21.2 storefront snippet scope (no caller `collection`, nested call clears params). §24 old links follow `url_path` and the clean URL needs the collection; `theme` parameter required; `title_format` = `both`; delivery box reads product fields only.
- 2026-10-22: §4 `request.path` in `style/custom.css` is the CSS request (scope with `:has()`). §5 `disable-user-registration` row: hides only the New Customer column, not a gate. §11 old default email bodies print every option, the kit filters them (install check). §14 read a Pages instance back exactly through its export. §17 upload dialog button classes and the proposed (not shipped) `helpers/px-upload-dialog-defaults`; new gotchas: CSS filters on `px-design-preview` go on the parent `.px-item`, `<label>` `display: contents` in page content, CSS radio filters jump to the top. §18.2 Stripe Payment Element row. §20 view-item guard only looks back (override empty when removing the design-now push); `pages/editor-scripts.js` is the dataLayer copy of the CMS add-to-cart trigger and calls `fbq()` unguarded; `ga4-server-side-purchase` works only in gtag mode. §21.1 filter values must match the product custom field values exactly (portrait/landscape vs vertical/horizontal); LF `collection_filters` still seen on a child after the parent fix, Ace keeps the newline mode, CRLF re-post. §24 unpublished design redirect to a 404 clean URL, blank `url_path` 404 install check, imported designs need `preview_img` and Use as preview pages.
- 2026-10-29: §3 mega menu panel rules (nested `.container` is flex, frame padding, lazy images in hidden panels). §4 brand color from `.btn-primary`, not `--primary`. §5 `home-page-login-form` is a whole-site gate (corrected). §10 `add-to-cart` renders in the layout; `project-edit` structure and the `px_mount` full-width rule. §11 email kit logo `email-logo.png` (and § 15 correction). §14 whole-site login gate with the password-page override; product-landing engine (Liquid in config, admin asset URLs 403, frame override, redirects). §17 animated GIF tiles, prints page server cost, `x-cms-cache-hit`, cache after snippet writes. §21.1 child override audit. New §21.7 POD-published products in empty collections. §24 supplier design tile image (corrected).
- 2026-11-09: §4 button tokens also color the upload window button (contrast check). §5 account v2 checklist rows. §7 Terms and Shipping company name is `website.title`. §10 account gallery URL. §12 collection `unpublished` hides the Shop All tile only. §14 test pages belong on the parent. §17 a snippet served as a page can lag about two minutes. §24 a shared design `url_path` needs the size picker. §25 the prints page takes one `gallery_id`. §9 every child needs its own `og-preview-image.jpg`; `og:title` on Pages is the site title. §14 what the `/site/photo-prints` landing reads; services index cards need `service_thumbnail`. §16 Kiosk UI skin: `#checkoutBtn` specificity, remove link, late `kiosk-ui` class. §17 reading the `px-design-preview` image and logged-out 403s; new *Styling the checkout Order Summary rows and thumbnails*; gallery `data-selected-idx` set by an IntersectionObserver. §18.2 new checkout UI (`ncu-assets`) row. New §19 *Switching a site to account v2* (sub-flags, v1 redirects, v1 overrides ignored, dashboard defects). §21.1 second child-override case (diff filter overrides first); the filter swap fades the product area and how a tool stays visible; `collection_pdp_filters` drives product page rows without `pdp_layout` (Liquid, dependent rows, fallback); collection description and features on a `pdp_layout` page. New §21.8 parent CSS must never target a platform component bare. §24 the `product/c` redirect drops query parameters; breadcrumbs honor collection `url_path` on every crumb, `product/custom-breadcrumb` not called on product pages, breadcrumb standard; store name appended to `meta_title`. New §25 photo prints flow (link with `collection`, cut print templates only, sub-collection groups, options per size on Cropping & Options, `sessionStorage` state, prints only through the flow).
- 2026-11-13: § 25 CORRECTED sub-collection groups sort by display name, not path; bare /site/prints loads no sizes (link with ?collection= or redirect); size label is the design name (-1 duplicates); size panel overflow at 992 to 1100 px; empty published variant heading. New § 26: collection URLs (/site/shop/c/ is not a collection page), Shop All and studio collections (url_path, unpublished), collection fields that print, a wall art range is one pdp_layout page, size filter $0 prices, a filter swap morphs main and blanks the uploaded photo, parent fixes (delivery box collection param, design-now exit_target, Pro Portal link), design meta_title, product labels via translations, checklist values from the manage/setup pages, header-logo-position default, the page frame and navbar traps, .card-img stretch, collection lightbox error, data shapes that fool store checks. Importer hang: the add_products pointer now names the picker or POST (GET is 404).
- 2026-11-21: § 2 style1: check 992 px after adding a top menu item (sideways scroll, lg-only padding fix). § 4 new: sites meant to be cloned read colors from tokens. § 5 `payment-gateway` row: `other` uses the `cart_payment` redirect, real gateway set in Super Admin. § 10 `search/index.json` renamed `index-unused`, worker reads `/feed/products.json`; `/site/register` and `/site/search` are not routes. § 14 built-in content pages (faq, shipping-and-returns and others) shadow Pages instances, parent hooks to replace each, launch check; parent page titles and `lang` only changeable by script (contact excepted). § 16 new: `kiosk/login` hides registration errors and wipes fields (open defect). § 17 new: site search reads the product feed (fields, empty feed check, blob-worker child fix, lunr word split); inline-flex Add to Cart gap and tab underline offset. § 20.1 Klaviyo custom catalog from `/feed/products.xml` (namespace stripping, duplicate `$id`, text price, design item ids do not match events). § 21.1 a product with no value for a filter field drops out (launch check); Width and Height dropdowns cascade and read as fake sizes; `help_video` slot on every `pdp_layout` size page; scripted collection saves resend `collection_filters` as CRLF. § 24 shop tile front and hover images. § 25 custom size products only in their own collection. § 26 custom navbar frame traps, `overflow-wrap` for legal text. New: `delivery-box-style` and `new-checkout-ui` per-child keys.
- 2026-11-27: § 2 stage a new header on a live child behind a switch (`<template>` plus client-side flag). § 4 read the brand color from `.btn-primary` (`--primary` is often the parent coral); one radius across site, studios and Live Finish (`.pxt` radius tokens). § 5 `activate-vat-rate` and `country-filter` rows. § 10 `password-reset` parent page now translated; served `/site/editor-scripts.js` is parent plus child with CRLF. § 13 confirm the live nav snippet before editing. § 14 `navigation/breadcrumbs` prints "Wildcard Page" on Pages entries; how FAQ entries render. § 16 photo print tile icons need hover (kiosk fix). § 17 one address form for checkout and My account; VAT line keys and maths. § 19 book cover on saved project cards (`account/v2/book-cover`); use a button for show-more toggles. § 21 a child asset with the parent's name overrides it for that site. § 22 parent H1s fixed and still open. § 23 deep links need the array form. § 26 `/site/shop/c/<path>` renders the `shop` page and the parent now redirects it; translating collection pages, filter tiles, Live Finish labels and the photo prints flow; checking a translation per locale; footer row without a container scrolls sideways.
- 2026-12-11: New § 27 Findings 2026-12: `product` nil in html.head, password forms, token scope, Description is not proof, header menu snippet, rename sweep, size picker hook, design id slug, prints page auto-open upload, copy-count bubble, gallery-show-v2 override, account page hook, address-form async defect.
- 2026-12-21: § 2 dark header: parent hover, focus and open-dropdown nav colors, chevron alignment. § 14 new Pages instances: frame, booleans and cache (no `.container` round `page_content`, `page_hide_navbar` boolean, API save can lag five minutes); product landing pages: a new landing needs the config entry plus a Pages instance, 64 KB connector cap on `product-landing/config`. § 16 tools in an iframe reset no kiosk idle timer (pointer to 26). § 17 a filter on body makes fixed modals page-tall (dissolve loader fixed on the parent 2026-12-14); pickup contact name boxes revert to the user's name (open defect). § 21.1 `show_prices` does not follow a variant price; `help_video` scripts run on first load only. § 26 `print_ux` plus `pdp_layout`, `#customize-more-btn` sideways scroll, $0 GRID picker, collection description HTML in the meta description.
