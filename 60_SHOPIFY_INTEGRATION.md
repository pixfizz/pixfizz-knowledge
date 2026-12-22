# 60 — Shopify Integration

**Authority Scope:** Shopify + Pixfizz integration architecture, snippets, metafields, cart page, and order sync.

_Last updated: 2026-12-22_

---

## 1. Architecture Overview

In the Shopify deployment path:

- **Shopify** handles the storefront, cart, checkout, and payment.
- **Pixfizz** handles personalization (editor, options, photo prints), project storage, and production/order orchestration.
- Pixfizz runs on a **subdomain of the Shopify store's domain** (e.g. `create.myprintshop.com`). It must be a custom hostname — not the default `*.pixfizz.com` subdomain.
- A JavaScript API (`api.js`) is loaded from the Pixfizz host into every Shopify page. It provides the `Pixfizz.Shopify.*` methods used by all integration snippets.
- Customer identity is passed from Shopify to Pixfizz via an MD5 hash of the customer ID and email, signed with a shared secret.
- When a Shopify order is paid, a webhook fires to Pixfizz, confirming the order. Pixfizz changes the order status to "Confirmed".
- When an order is fulfilled in Shopify, a second webhook can fire to mark the Pixfizz order as "Shipped".

> **Shopify variant limit — catalog depth constraint:** Shopify enforces a maximum variant count
> per product. For print businesses with deep size/finish/paper combinations, this restriction
> can limit the catalog depth achievable on a Shopify storefront. Full Pixfizz deployment
> avoids this constraint entirely.
>
> Use Shopify + Pixfizz for existing Shopify stores adding personalisation. For new builds with
> deep product catalogs (many size/finish variants), recommend Full Pixfizz.


### Master Shopify CMS: staging vs production

Internally there are two master Shopify CMS sites: a **staging** master used to develop and test integration code, and a **production** master that live client sites inherit from. Only the actively synced pages/snippets (in practice `shopify/api.js` and `shopify/product`) are kept in step between them. Other pages and snippets on the staging master are likely outdated and should **not** be treated as canonical or copied from — always take known-good code from the production master. Workflow: build/test on staging, then copy the finished code across to production.

> Internal-infrastructure note: the specific master-site hostnames are internal; keep them out of the public KB and reference them from the private repo if needed.

**A fix on the production master does not reach a Pixfizz site that overrides the same snippet.** A Required variant (dropdown, no default) that did not block add to cart in the personalization modal was a defect in the master's `px-option` snippet. The core developer fixed it on the master on 2026-10-15, and one integration site that carried its own override of `px-option` kept the bug until its override was patched separately. After any master snippet fix, check which integration sites override that snippet and patch each override. *Confirmed by Pixfizz, 2026-10-15.*

---

## 2. Shopify Metafields

### Product Metafields (`pixfizz.*` namespace)

| Name | Namespace + Key | Type | Notes |
|---|---|---|---|
| Pixfizz Integration Type | `pixfizz.integration_type` | Single line text | One of: `editor`, `options-to-editor`, `options-to-cart`, `photo-prints`. Defaults to `editor` if blank. |
| Pixfizz Product SKU | `pixfizz.product_sku` | Single line text | `theme-code:product-code` from Pixfizz. Used for products without Shopify variations. |
| Pixfizz Extra Page Addon | `pixfizz.page_addon_product` | Product Variant | Links to the variant used to charge for extra pages (photo books). Price is per single page. |
| Pixfizz Option Addons | `pixfizz.option_addon_products` | Product | Products added to cart when a linked Pixfizz option is selected. |
| Pixfizz Option Type Code | `pixfizz.option_type_code` | Single line text | On addon products — links the addon to a Pixfizz option type code. |
| Pixfizz Adjust Cart QTY | `pixfizz.adjust_cart_qty` | True or False | Set to `false` to prevent customers changing cart quantity. Used for photo prints. |
| Pixfizz Photo Prints Collection Path | `pixfizz.photo_prints_collection_path` | Single line text | Collection path used when launching the photo prints flow. |
| SEO Hidden | `seo.hidden` | Integer | Set to `1` to hide addon products from search/Google. |
| Pixfizz Static Product Code | `pixfizz.static_product_code` | Single line text | Maps a non-personalized Shopify product to a Pixfizz static product by its `code`. Used for ingesting non-Pixfizz line items into Pixfizz orders via the webhook. |

### Variant Metafields (`pixfizz.*` namespace)

| Name | Namespace + Key | Type | Notes |
|---|---|---|---|
| Pixfizz Product SKU | `pixfizz.product_sku` | Single line text | Used for products WITH Shopify variations. Takes precedence over product-level SKU. |
| Pixfizz Extra Page Addon | `pixfizz.page_addon_product` | Product Variant | Variant-level override for the extra page addon. |
| Pixfizz Option Value Code | `pixfizz.option_value_code` | Single line text | Links this Shopify variant to a specific Pixfizz option value code. |
| Pixfizz Option Addons | `pixfizz.option_addon_products` | Product | Variant-level option addon override. |
| Pixfizz Static Product Code | `pixfizz.static_product_code` | Single line text | Variant-level override. Takes precedence over product-level value, same pattern as `product_sku`. |

**Creating the definitions in the Shopify admin (2026 UI).** The metafield definition form fills the namespace and key as `custom.<name>` and shows it under the Name field; click that line to edit it to `pixfizz.<key>`. A definition left in `custom` is never read by the integration. *Verified in a client store's admin, 2026-11-04.*

**Validation rule for `pixfizz.integration_type`.** Use `^(editor|options-to-editor|options-to-cart|photo-prints)$`. The rule published on the help page until December 2026 has no brackets, so `^` and `$` apply only to the first and last value and a wrong value such as `editor2` is accepted. *Verified by test of the expression, 2026-12-22.*

### SKU Precedence Rule

For products WITH Shopify variations: the SKU **must** be set on the variant metafield. The product-level SKU is the fallback only.

### Setting variant metafields in bulk

Shopify's native product CSV export/import carries **product metafields only**. Shopify
documents this directly: variant metafields are not supported for product CSV import/export.
Confirmed against a real export of a 106-variant product — 22 columns matching
`product.metafields.*`, **zero** matching `variant.metafields.*`. There is no column to fill
in and no header Shopify will read back.

Because of the precedence rule above, every multi-variant Pixfizz product hits this wall.

| Route | Bulk? | Notes |
|---|---|---|
| Native product CSV | **No** | Product metafields only. Dead end for `product_sku` on a varianted product. |
| Shopify variant bulk editor | Partly | Admin → product → select variants → Edit, then add a column for the variant metafield. Free, no app, but manual cell entry — fine for a dozen variants, painful at a hundred. |
| Matrixify | **Yes** | Exports and re-imports variant metafields. The route for any real catalogue. |

Matrixify column header format, which differs from the product-level convention:

```
Variant Metafield: <namespace>.<key> [<type>]
```

e.g. `Variant Metafield: pixfizz.product_sku [single_line_text_field]`. Product metafields use
`Metafield: ` with no `Variant` prefix, and the type in brackets is part of the header.

**Matching without variant IDs.** A native Shopify export carries no variant IDs, and on
Pixfizz-linked products `Variant SKU` is typically blank because the Pixfizz SKU lives in the
metafield. Matrixify matches on `Handle` + `Option1/2/3 Value`, which is sufficient — verify
that combination is unique across the rows first. Set `Command: UPDATE` and
`Variant Command: UPDATE` so a mismatch fails loudly instead of creating variants. The sheet
must be named `Products`; other sheets are ignored, so notes can travel in the same file.

**Building the column mechanically.** When the Pixfizz collection export is to hand,
`__theme_categories.yml` carries `print_theme_code` and `product_code` for every product
theme, and the SKU is `print_theme_code:product_code`. Match on the size token to the Shopify
Size option and the whole column can be built and asserted rather than typed.

**Expect a length mismatch.** The Pixfizz collection and the Shopify variant list are usually
not the same length — on one canvas product, 103 Pixfizz codes against 106 Shopify variants,
because three sizes had one depth and not the other. That gap is invisible until the columns
are aligned, and it is a real catalogue gap rather than a data error.

---

## 3. Integration Types

Set via `pixfizz.integration_type` product metafield. 

| Value | Behaviour |
|---|---|
| `editor` | Launches the Pixfizz editor directly. Default. Used for photo books and products where full customization is expected. |
| `options-to-editor` | Customer selects options first (e.g. calendar start month), then enters the editor. |
| `options-to-cart` | Launches a live preview modal. Customer selects options and sees a preview before adding to cart. No full editor. Used for notebooks and simpler products. |
| `photo-prints` | Launches the photo prints flow. Quantity is set inside Pixfizz, not in the Shopify cart. |

---

## 4. Cart Item Properties (Pixfizz-managed)

Pixfizz sets these line item properties on Shopify cart items. They drive all cart-page behaviour.

| Property | Meaning |
|---|---|
| `_pixfizz_project_id` | ID of the associated Pixfizz project. Present on all Pixfizz personalized items. Private (underscore prefix = hidden from customer display). |
| `_pixfizz_addon` | Present on addon orderlines. Value equals the `_pixfizz_project_id` of the parent orderline. Used to link addons to their parent and to suppress their independent display. |
| `_pixfizz_unit_quantity` | The per-unit quantity of an addon. Used by the quantity handler to scale addon quantities correctly when the parent quantity changes. |

Properties with underscore prefix are not displayed to customers in Shopify's default rendering. The cart template already filters these out via `property_first_char != '_'`.

---

## 5. Core Shopify Snippets

Five snippets must be created in the Shopify theme. All are referenced by `{% render %}` calls in the product template and cart page.

---

### `pixfizz-setup.liquid`

**Purpose:** Loads `api.js` from the Pixfizz host and initialises the integration with customer identity.

**Rendered in:** `theme.liquid` `<head>`, via `{% render 'pixfizz-setup' %}`.

**Key configuration:**
- `pixfizz_host`: the Pixfizz custom subdomain (e.g. `create.myprintshop.com`)
- `shared_secret`: from Pixfizz superadmin API Settings

**How identity works:** If a Shopify customer is logged in, their ID and email are MD5-hashed twice (with the shared secret) and passed to `Pixfizz.Shopify.setup()`. If no customer, `null` is passed and Pixfizz uses an anonymous session.

---

### `pixfizz-launch-product-handler.liquid`

**Purpose:** Returns an inline JS handler (as escaped string) used in the product page "Personalize" button `onclick`.

**Usage in product template:**
```liquid
<button onclick="{% render 'pixfizz-launch-product-handler' %}">Personalize</button>
```

**What it does:**
- Builds a map of Shopify variant IDs → Pixfizz SKUs
- Builds an addon map (page addons + option addons) per variant
- Reads the selected variant from the product form
- Calls `Pixfizz.Shopify.launchProduct(sku, integration_type, product_id, variant_id, parameters)`, or for `integration_type = photo-prints` calls `Pixfizz.Shopify.launchPhotoPrints(parameters)` instead (§ 6, *Photo-prints products*)

**Note:** This snippet may need adjustment for themes other than Dawn, specifically the `form = document.querySelector('form[action*="/cart/add"]')` selector.

**Older installs may lack the photo-prints branch.** Some stores' installed copy of this snippet always calls `launchProduct(...)` and ignores `integration_type = photo-prints`, so a photo-prints product opens the single-photo editor (one photo, one size) instead of the photo prints editor. Check that the installed snippet branches, and wrap the call if it does not:
```liquid
{%- if integration_type == 'photo-prints' -%}
  Pixfizz.Shopify.launchPhotoPrints(parameters)
{%- else -%}
  Pixfizz.Shopify.launchProduct(...)
{%- endif -%}
```
The current snippet also passes `parameters.quantity`, and `parameters.draft` when it is rendered with `draft: true` (Buy Now, Personalize Later, `62_SHOPIFY_BUY_NOW_PERSONALIZE_LATER.md`). An older copy has neither.

**Addons can leak between variants.** The published snippet copies the product's addon list with `Object.assign({}, product_option_addons)`, which shares the inner lists. When a variant has its own addon for an option type the product also uses, that value then applies to every variant. Use `JSON.parse(JSON.stringify(product_option_addons))`. *Verified by test, 2026-12-22.*

Keep the store's existing `launchProduct` arguments in the `else` branch. Template-level for the integration (store theme snippet). *Verified, 2026-11-06 (customer confirmed the fix).*

---

### `pixfizz-orderline-preview-handler.liquid`

**Purpose:** Replaces the static product image in the cart with a live Pixfizz project preview, using a `<style onload>` pattern so it fires on DOM injection.

**Usage in cart template** (placed immediately after the `<img>` element inside `cart-item__image-container`):
```liquid
{% render 'pixfizz-orderline-preview-handler', item: item, width: 600 %}
```

**Parameters:**
- `item`: the cart line item object
- `width` or `height`: desired preview dimension (use one or both)

**How it works:** Uses `<style onload>` so the preview replacement fires every time the element is injected into the DOM (including after AJAX cart updates). Only acts if `item.properties._pixfizz_project_id` is present — safe to include unconditionally for all items.

**Resolution:** the underlying preview renders small by default, so omitting a size produces a blurry, upscaled thumbnail. This is the common cause of low-res cart and project previews. Pass a `width` of roughly **2x the rendered display size**, about **600** for a typical cart thumbnail. Apply the same fix to any Shopify saved-projects or my-projects page that calls the preview handler.

---

### `pixfizz-edit-orderline-handler.liquid`

**Purpose:** Returns an inline JS handler used on the cart item image link `onclick`, allowing the customer to re-enter the Pixfizz editor from the cart.

**Usage in cart template** (on the `<a>` element wrapping the cart item image):
```liquid
onclick="{% render 'pixfizz-edit-orderline-handler', item: item %}"
```

**Only rendered when** `item.properties._pixfizz_project_id` is present.

**What it does:** calls `Pixfizz.Shopify.launchProject(project_id, parameters, options)`.
- `project_id` is `item.properties._pixfizz_project_id`.
- `parameters` carries `cart: 't'`, `line_item_key`, `quantity`, `page_addon` and `option_addons`, so the existing cart line is updated.
- `options` depends on the product's integration type: `{push_state: false}` for `options-to-cart` (opens the options window), `{push_state: true, photo_prints_tool: true}` for `photo-prints`, and `{push_state: true, design_tool: true}` for the other types (opens the editor).

**It must not call `launchProduct`.** That starts a new project, so the customer's work looks lost. The help page showed the launch handler under this snippet's name (reported by May 2026, a corrected draft was written in December 2026), so a store installed from it can have the wrong code. Check: the snippet must contain `launchProject(`.

**Older copies have no photo prints branch.** The internal install page of March 2026 lacks it, so Edit on a photo prints line asks for the editor. Check: the snippet must contain `photo_prints_tool`.

Template-level for the integration (store theme snippet). *Verified by reading the code the Pixfizz Shopify demo store prints in a guest cart (`editor`, `photo-prints` and `options-to-cart` products), 2026-12-22. Edit itself was not clicked through with a real project.*

---

### `pixfizz-orderline-quantity-handler.liquid`

**Purpose:** Intercepts quantity changes and item deletions in the cart, ensuring addon orderlines are updated or removed in sync with their parent.

**Usage in cart template:**

On the quantity `<input>`:
```liquid
onchange="{% render 'pixfizz-orderline-quantity-handler', item: item, cart: cart %}"
onkeydown="if(event.keyCode===13)event.preventDefault()"
```

On the remove `<a>` button:
```liquid
onclick="{% render 'pixfizz-orderline-quantity-handler', item: item, cart: cart, delete_item: true %}"
```

**What it does:**
- When quantity changes: finds all addon items whose `_pixfizz_addon` matches this item's `_pixfizz_project_id`, and updates their quantities using `_pixfizz_unit_quantity * new_quantity`
- Uses `event.stopImmediatePropagation()` + `__pixfizz_addons_handled` flag to prevent double-firing
- When deleting: updates all quantities to 0 then reloads the page (native handler not reliable for deletions)
- Uses `fetch('/cart/update.js')` to apply all quantity changes in a single request

**Cart drawer:** the published snippet looks for `event.target.closest('cart-items')`. Dawn's drawer uses `cart-drawer-items`, so there the lookup finds nothing and the change stops with an error. In the drawer use `closest('cart-items, cart-drawer-items')`. *Verified by reading Dawn 15.3.0 source and by test, 2026-12-22. Not run on a live store.*

**Critical:** This handler must be present on every part of the UI that can modify or delete orderlines — not just the main cart page. In the drawer cart, on quick-buy, etc., the same handlers need to be applied.

---

### Installing the snippets as a Shopify collaborator

A Pixfizz staff member working in a store as a **Shopify collaborator** in the browser cannot write theme files through the API:
- Admin REST through the admin proxy (`https://admin.shopify.com/store/<store>/admin/api/<version>/...`) answers GET (theme list, theme assets), but an asset PUT answers **403**, and GraphQL through the same path returns HTML.
- Writes go through the theme **code editor** UI. Paste the whole file, save, then read it back with a REST GET and compare byte for byte. The first save after a paste sometimes does not take (the tab keeps its unsaved dot): always read back.
- A new template created in the code editor (`templates/product.<suffix>.json`) starts as a copy of `product.json`: replace all of it.

Shopify-side behavior, not Pixfizz. *Verified in a client store, 2026-11-04.*

---

## 6. Product Page Template

For Pixfizz products, the standard Shopify buy button block is replaced with a "Personalize" button.

**Recommended approach (Shopify 2.0 themes):**
1. Create a new product template called "Pixfizz Product" based on the default product template
2. Remove the buy button block
3. Add a Custom Liquid block with the personalize button

**Button code:**
```liquid
<button onclick="{% render 'pixfizz-launch-product-handler' %}" class="button button--full-width">
  Personalize
</button>
```

The button text can be changed freely. The `onclick` handler is what matters.

### Photo-prints products: hide the Shopify variant picker

For `pixfizz.integration_type = photo-prints` the size is chosen inside the Pixfizz photo prints editor. The Personalize button does not read the selected variant: it builds the full `pixfizz_sku_map` and calls `Pixfizz.Shopify.launchPhotoPrints({collection_path, shopify_product_id, shopify_sku_map, shopify_addons_map})`, so hiding the variant block (and the quantity selector) is safe.

- Duplicate the Pixfizz product template (for example `product.px-prints`), hide the variant selector block in that template's section Custom CSS, and assign photo-prints products to it. The block's class differs per theme, so read it from the theme rather than copying it from another theme.
- `/products/<handle>?view=<template suffix>` renders any alternate product template without assigning it, so test it there first: Personalize should open the photo prints modal with no JS errors.

*Verified by test on a client Shopify theme, 2026-10-11.*

### A custom design tool inside the Personalize window (no `api.js` change)

The Pixfizz-side page `shopify/product` (the options-to-cart window) creates the project by POSTing `#create-project-form` to `/v1/books.json`, then posts add to cart with `project.options.shopify_variant_id`. A custom design tool mounted by a template option's `custom_script` can take this page over without any change to `api.js`:
- The tool can rewrite the form's hidden `product_id`, `theme_id` and `custom[shopify_variant_id]` inputs (to switch to another template or Shopify variant), write its photo value into `template_options[<code>]`, then call `form.requestSubmit()`. Design options (for example an `image_upload` photo) render in the form as `template_options[<code>]`, like template options.
- **The master's `shopify/px-option` does not render `custom_script`.** A store's Pixfizz site needs a child override of `shopify/px-option` that adds `{{ option.custom.custom_script }}` after `</px-option>`. Same override caveat as § 1: a later master fix to `px-option` does not reach that override.
- **`launchProduct` never opens full screen.** The store theme's handler can call `Pixfizz.Shopify.openModal(url, {fullscreen: true, className: ...})` itself. In full screen there is no close button, so the page inside must post `{type: 'close'}` to close the window.
- Extra data the tool needs (Shopify variant ids and prices) can ride in the URL query the theme handler builds.

Platform-level (Shopify + Pixfizz master), with a site-level `px-option` override. *Verified by reading source (production master backup, 2026-11-04) and a local harness against a live store page; not yet verified in a real Shopify window.* Tool build rules: `26_CUSTOM_DESIGN_TOOLS.md`.

### Editor `domready` message (integration mode)

When the Pixfizz editor loads inside the Shopify integration, it posts a `domready` message once it is ready to receive instructions. Any code that posts messages **into** the editor iframe must wait for `domready` before sending — messages posted before the editor signals `domready` are lost. If a launch/config message appears to be ignored, confirm it is being sent only after `domready` is received. Added 2026-07-05.

### Editor CSS on a Shopify + Pixfizz site

A Shopify + Pixfizz site can use the same `style/editor.css` snippet route as Shopper: on one `shopify_standard` site the snippet `style/editor.css` exists and the editor shell carries `<link rel="stylesheet" href="https://<pixfizz host>/site/editor.css">`. Edit that snippet in admin; the Pixfizz connector's snippet tools refuse Shopify + Pixfizz sites ("doesn't use Shopper snippets"). Selector specificity against the stock editor CSS: `17_DESIGN_TOOL.md` § Editor CSS Customization. Platform-level. *Verified by query, editor bundle 20261116114834, 2026-11-17.*

---

## 7. Cart Page — Working Version (Dawn, inline_asset_content)

This is the production-tested cart page. It is based on Dawn theme using the `inline_asset_content` filter for SVG icons (a pattern introduced in later Dawn versions). It differs from the v13/v11 examples in the docs.

### Key differences from earlier documented Dawn versions

- SVG icons use `'icon-*.svg' | inline_asset_content` instead of `{% render 'icon-*' %}`
- Quantity lock uses `item.product.metafields.pixfizz.adjust_cart_qty.value == false` (metafield boolean check) instead of product type string comparison
- Edit handler does not have the `options-to-cart` exclusion present in v11 docs — simpler: any item with `_pixfizz_project_id` gets the handler
- Info button uses `small-hide medium-hide` classes

### Pixfizz modifications summary (what was added and where)

**1. Skip addon items at the top of the loop**
```liquid
{%- if item.properties._pixfizz_addon -%}
  {% continue %}
{%- endif %}
```
Addon items are rendered separately as sub-rows under their parent. They must not get a full independent row.

**2. Edit handler on the image link**
```liquid
style="z-index:1;"
{%- if item.properties._pixfizz_project_id -%}
  onclick="{% render 'pixfizz-edit-orderline-handler', item: item %}"
{%- endif -%}
```
`z-index:1` is required because the image container sits above the link in stacking order; without it the click doesn't reach the `<a>`.

**3. Project preview replacement**
```liquid
{% render 'pixfizz-orderline-preview-handler', item: item, width: 600 %}
```
Placed immediately after the `<img>` tag, inside `cart-item__image-container`.

**4. Quantity lock via metafield**
```liquid
{%- if item.product.metafields.pixfizz.adjust_cart_qty.value == false -%}
  <span>{{ item.quantity }}</span>
{%- else -%}
  <quantity-input ...>...</quantity-input>
{%- endif -%}
```
When `adjust_cart_qty` is `false`, renders a plain quantity display instead of the input controls. Used for photo prints.

**5. Quantity change handler on input**
```liquid
onchange="{% render 'pixfizz-orderline-quantity-handler', item: item, cart: cart %}"
onkeydown="if(event.keyCode===13)event.preventDefault()"
```

**6. Delete handler on remove button**
```liquid
onclick="{% render 'pixfizz-orderline-quantity-handler', item: item, cart: cart, delete_item: true %}"
```

**7. Addon sub-rows after each main item row**
After the closing `</tr>` of the main item, a second loop renders addon items as separate `<tr>` rows:
```liquid
{%- if item.properties._pixfizz_project_id -%}
  {%- for addon_item in cart.items -%}
    {%- if addon_item.properties._pixfizz_addon == item.properties._pixfizz_project_id -%}
      <tr class="cart-item">
        <td class="cart-item__media"></td>
        <td class="cart-item__details">
          {{ addon_item.product.title | escape }}
          {{ addon_item.final_price | money }}
          ...variants...
        </td>
        <td>{{ addon_item.final_line_price | money }}</td>
        <td>{{ addon_item.quantity }}</td>
        <td>{{ addon_item.final_line_price | money }}</td>
      </tr>
    {%- endif -%}
  {%- endfor -%}
{%- endif -%}
```
Addon rows: no media cell, no quantity controls, no remove button — display only.

---

## 7a. Cart Page — Focal / Maestrooo Theme Differences

Section 7 is written against Dawn. The Focal theme family (Maestrooo) structures
cart markup differently. The Pixfizz hooks are the same in intent but differ in
four ways:

1. Edit-design handler. On Focal, re-entering an existing project opens the
   project-edit modal via `openModal` with a `?project_id=` query parameter.
   Calling `launchProduct` on this theme starts a NEW project instead of editing
   the existing one. (Observed on a live Focal site. This is not Focal-only: the standard
   edit snippet calls `launchProject`, never `launchProduct`, see § 5.)
2. Preview image CSS. Focal's `.aspect-ratio img` rule uses absolute positioning,
   which hides the swapped-in preview. Scope an override under the line item image
   wrapper (`.line-item__image-wrapper`) to restore it.
3. Preview rendering. In the Shopify cart the preview is always a plain `<img>`
   src swap. It is never the `px-project-preview` web component (that component is
   CMS / Shopper only).
4. Variant source. The Focal cart has no add-to-cart form, so the variant must be
   read from `item.variant.id`, not from a form lookup.

The third-party SpurIt Product Options 2 include lines, where present, are app
glue and must not be removed.

---

## 8. Addon Products — Setup and Behaviour

### Extra Pages (photo books)

- Create a separate Shopify product representing "extra page" — price is per single page
- Link it to the main book product via `pixfizz.page_addon_product` metafield (Product Variant type)
- Pixfizz adds this product to the cart automatically when the user adds pages in the editor
- Pages are always added in pairs (or multiples) as set by the template; Shopify price is per page
- Hide addon product from search using `seo.hidden = 1`
- Recommended: disable pricing display in the Pixfizz editor for these products to avoid confusion

### Option Addons (variant-linked pricing)

- Create an addon product in Shopify. Set `pixfizz.option_type_code` on it to the code of the Pixfizz option type
- Create variants on the addon product. Set `pixfizz.option_value_code` on each variant to the corresponding Pixfizz option value code
- Link the addon product to the base product via `pixfizz.option_addon_products`
- Pixfizz adds the correct addon variant to the cart when the customer selects the linked option

### Cart handling (addon lines)

- **Addon lines are separate per unit quantity.** Addon lines carry `_pixfizz_unit_quantity`, so addons of different page counts for the same project are separate Shopify lines. Adding the same project twice merges the project line (quantity 2) but keeps both addon lines. Any cart cleanup for a project must remove **every** line whose `_pixfizz_addon` equals the project id (filter, not find), and replace the project line by `_pixfizz_project_id` rather than failing when the old line key is gone. Before the master fix of 2026-11-09, old addon lines accumulated and customers were billed for extra pages. *Verified by query on a live Shopify cart, 2026-11-09; repeat signal in two support tickets.*
- **A child page at the same URL as a master page is not served.** On the Shopify master CMS, a child page at the same path as a master page (for example the cart script) never loads; the master wins. Master changes cannot be trialled per child: test the logic against a real cart in the browser, then edit the master. *Verified 2026-11-09.*

---

## 9. Order Sync — Webhooks

### Payment webhook (required)
- **Event:** Order payment
- **Format:** JSON
- **URL:** not settled, see the note below
- **Effect:** Pixfizz marks the order as "Confirmed"

### Fulfillment webhook (optional)
- **Event:** Fulfillment Creation
- **Format:** JSON
- **URL:** Same endpoint pattern
- **Effect:** Pixfizz marks the order as "Shipped"

> **Webhook address: two versions, waiting for the core developer.** This file used to give `https://<pixfizz-host>/webhooks/shopify/orders`. The help page and the internal install page give `/custom/shopify/create_order` for payment and `/custom/shopify/update_order?order[status]=S` for fulfillment. No source was found for the first one. Do not change a store that receives orders. For a new store, use the help page addresses and prove them with a paid test order. *Checked 2026-12-22.*

### Webhook signing secret
After creating the webhook in Shopify (Settings → Notifications), copy the signing secret shown under the callback URL and paste it into the Pixfizz superadmin panel under Website → API Settings → Shopify Signing Secret.

**Updating Pixfizz order status from Shopify Flow.** When using Shopify Flow (or any external automation) to push an order status change into Pixfizz, for example moving an order from "ready for pickup" to a Pixfizz shipped status, use an HTTP **PUT** request, not POST.

**Project ownership on order sync.** When a Shopify order is synced and the created Pixfizz project has no owner, Pixfizz assigns the project to the user account that placed the order. This means Shopify-originated projects are owned by the ordering customer by default rather than being left unowned. Added 2026-07-07.

**All line item properties captured into orderline options.** Shopify order line item properties are now captured wholesale into the corresponding Pixfizz orderline's `options`, not only the Pixfizz-specific ones. Custom line properties set by the theme or by third-party apps flow through to the Pixfizz order and are available downstream (admin, fulfillment templates). For static-product routing to work, the line item property that carries the static-product code must **exactly match** the name the webhook expects (`_pixfizz_static_product`, see §9a) — a mismatched property name is the usual reason a static line item fails to route. Confirm the exact expected property string with the platform team if routing fails. Added 2026-07-20.

**Shopify orders are created in `P`, then moved: listen to `order.status_changed`.** A Shopify-originated order is always created in status `P` (Pending), so a Pixfizz order webhook consumer listening to `order.created` always sees `P`. Straight after creation the order is moved to `C` or `W` (see the status list in `32_ORDER_LIFECYCLE.md`), which fires `order.status_changed`. An automation that reacts to the order's real state (for example tagging the Shopify order, or skipping one kind of order) must listen to `order.status_changed`, not `order.created`. Platform-level. *Confirmed by Pixfizz, 2026-10-21.* Generated production files also appear only on the later events (`61_PIXFIZZ_API.md` § 13d).

---

## 9a. Static Product Ingestion (Non-Personalized Shopify Products)

Shopify stores that sell a mix of personalized and non-personalized products (frames, film, accessories, etc.) can route **all** line items into the Pixfizz order — not just those with a `_pixfizz_project_id`.

### How it works

1. **Define the metafield** — create a `pixfizz.static_product_code` text metafield on Products in Shopify (Settings → Custom Data → Products → Metafields). Optionally define the same metafield on Product Variants if different Shopify variants should map to different Pixfizz products.

2. **Create matching static products in Pixfizz** — the product `code` in Pixfizz must match the value set in the Shopify metafield.

3. **Inject the line item property** — modify the Shopify theme's product form so that products with the metafield get a hidden `_pixfizz_static_product` property added to the cart line item. The variant-level metafield takes precedence over product-level (same pattern as `product_sku`).

4. **Webhook processing** — when the order payment webhook fires, Pixfizz reads `_pixfizz_static_product` on each line item and maps it to the corresponding Pixfizz static product, creating an orderline for it on the Pixfizz order alongside any personalized orderlines.

### Theme implementation (Dawn v14 example)

In `snippets/buy-buttons.liquid`, add inside the product form:

```liquid
{%- assign pixfizz_static_product = product.selected_or_first_available_variant.metafields.pixfizz.static_product_code %}
{%- if pixfizz_static_product == blank %}
  {%- assign pixfizz_static_product = product.metafields.pixfizz.static_product_code %}
{%- endif %}
{%- if pixfizz_static_product != blank %}
  <input type="hidden" name="properties[_pixfizz_static_product]" value="{{ pixfizz_static_product | escape }}" />
{%- endif %}
```

### Key points

- The variant-level metafield is checked first; falls back to product-level. This is consistent with how `pixfizz.product_sku` works.
- The property is underscore-prefixed (`_pixfizz_static_product`), so it is hidden from the customer in the Shopify cart and checkout.
- The exact placement of the hidden input depends on the Shopify theme — `buy-buttons.liquid` is correct for Dawn but other themes may differ.
- Static products in Pixfizz must exist and have a `code` matching the metafield value, otherwise the line item will not be mapped.

#### Known limitation: options/bundle apps and static product ingestion

If a Shopify store runs a product-options or bundle app on a product that also carries `_pixfizz_static_product`, the app can expand a single cart line into a **bundle parent line plus component lines** at checkout, all stamped with the same `_pixfizz_static_product` property. The Pixfizz order webhook does **not** create an order from this grouped/bundled shape, so the static orderline silently fails to ingest.

- A plain single-variant product (no options/bundle app involvement) ingests correctly.
- If static products are not landing in the Pixfizz admin despite the property being present on the line item, check whether an options/bundle app is restructuring the line at checkout.

**JS gotcha in the injection snippet:** if the snippet builds its cart-property payload by looping qualifying lines in Liquid and declares `const line` once per line in the same script scope, two or more static-product lines in one cart produce a duplicate-declaration syntax error. Inline `line.key` / `line.quantity` into the pushed object (or use a block-scoped variable per iteration) so only one declaration exists.

---

## 10. Product Linking Rules

### Products WITHOUT Shopify variations
Required metafields on the product:
- `pixfizz.integration_type`
- `pixfizz.product_sku` (on the product, not variant)

### Products WITH Shopify variations
Required metafields:
- `pixfizz.integration_type` (on the product)
- `pixfizz.product_sku` (on **each variant**, not the product)

### General rules
- Shopify product must have "Track QTY" disabled
- For photo prints: set `pixfizz.adjust_cart_qty` to `false` on the product
- SKU format: `theme-code:product-code` (no spaces, no typos). A product code alone does not resolve.
- **Publish an imported design to a collection before testing it on the Shopify path.** The Pixfizz page `/site/shopify/product` resolves the SKU with `website.design_products | where: 'sku', params.sku`, and a freshly imported template's design is not in `design_products` until it is published to a collection (the publish link after an import: `18_ADMIN_NAVIGATION.md`). Unpublished, the window renders an empty options form. Platform-level. *Verified by query on a client integration site, 2026-10-31.*
- **Edit product/variant ID mapping CSVs in a plain-text editor, not Excel.** When preparing a CSV that maps Shopify product/variant IDs to Pixfizz codes, do not open or save it in Excel — Excel silently reformats long numeric IDs (scientific notation, dropped leading characters) and corrupts the mapping. Use a plain-text/code editor (e.g. VS Code) so the IDs stay intact.

---

## 10a. Third-Party Variant / Option Apps (Globo)

Some Shopify stores use a third-party options app such as **Globo Product Options** to add variant/option choices beyond Shopify's native limits. Globo has its own variant-count limit that can block complex setups (many options × many values). When a setup exceeds that limit, fall back to either **Shopify core variants** (within Shopify's own limits) or move option selection to the **Pixfizz Shopper frontend** instead of the Shopify product page.

---

## 10b. Shopify Native Variants Cannot Carry a Pixfizz Option Into the Editor

**Verified by reading source — confirmed by Pixfizz, 2026-09-09.** This is a
platform-level constraint of the Shopify path, not a configuration mistake and not something a
snippet can work around.

**A Shopify native variant selection does not propagate to a Pixfizz option.** The shopper picks a
variant on the Shopify product page, presses Personalize, and the editor opens on the Pixfizz
option's **default** value — whatever the shopper chose on the Shopify side is not carried in.

The damage is downstream of the editor, which is why it survives a casual test:

- The cart line then shows **two contradictory values on the same line** — the Shopify variant
  value and the Pixfizz project value.
- Shopify charges the price for the variant the shopper selected, so **the money is right**.
- The project that reaches production carries the Pixfizz default, so **the wrong attribute is
  manufactured**.

Nothing errors, nothing is flagged, and the order looks correct in Shopify.

### The decision rule

Three ways out, and the choice is made by one question: **do the options influence the design —
do they trigger element substitutions?**

| Do the options change the design? | What to do |
|---|---|
| **No** — no element substitutions | Remove the options from Pixfizz entirely. Let Shopify own them; they are a price and attribute axis only. |
| **Yes**, and you want one design | Use **options-to-editor**. The options are then modeled as **separate Shopify products, not variants**. |
| **Yes**, and you want to keep Shopify variants | Create **one design per value** and map each design to its Shopify variant. |

**In both of the "yes" cases the options must also be removed from Pixfizz.** Leaving them in
place is what recreates the contradictory cart line, whichever route is taken.

Practical consequence for scoping: a catalog where a finish, a stock or a paper type genuinely
changes the artwork cannot be modeled as Shopify variants over a single Pixfizz design. Decide
this before the metafields are built, because both fixes change the Shopify catalog shape and
§10's per-variant `pixfizz.product_sku` mapping along with it.

---

## 11. Troubleshooting Guide

### Project preview not showing in cart
- Check that `pixfizz-orderline-preview-handler` is placed immediately after the `<img>` element inside `cart-item__image-container`
- Check that `item.properties._pixfizz_project_id` is actually present (inspect cart item properties)
- The `<style onload>` pattern fires on DOM injection — if the preview worked once but stopped after a cart AJAX update, check that the snippet is not inside a `<script>` tag

### Edit link not firing on image click
- The `<a>` element needs `style="z-index:1;"` — without it, the image container sits above the link in the stacking order and swallows the click
- Confirm `_pixfizz_project_id` is present on the item

### Addon quantities not updating when parent quantity changes
- `pixfizz-orderline-quantity-handler` must be on the quantity `<input>` onchange
- If the theme has a drawer cart or other quantity controls elsewhere, the handler must be added there too — not just on the main cart page
- Check `_pixfizz_unit_quantity` is set on the addon item (Pixfizz sets this when adding to cart)

### Quantity selector showing for photo prints when it should be hidden
- `pixfizz.adjust_cart_qty` metafield must be set to `false` (boolean False, not the string "false")
- The check in the template is `.value == false` — if the metafield is missing or is the string "false", it will not match

### Addon items appearing as independent rows
- The `{%- if item.properties._pixfizz_addon -%} {% continue %} {%- endif %}` block must be at the very top of the `for item in cart.items` loop, before the `<tr>` is opened
- If this block is missing or misplaced, addon items render as full rows

### Orders not confirming in Pixfizz after payment
- Check the Shopify webhook is set to "Order payment" event (not "Order creation")
- Verify the Shopify signing secret matches what's in Pixfizz superadmin
- Check that the webhook URL matches the Pixfizz host exactly

### "Personalize" button text overwritten with "Add to cart" after variant change
- Cause: Dawn's Section Rendering API re-renders the product section on variant change and overwrites the `innerHTML` of any element with class `product-form__add-button` — including the Pixfizz personalize button — replacing it with the "Add to cart" translation string.
- **Recommended fix**: change the button's class away from `product-form__add-button` to a custom class (e.g. `pixfizz-launch-btn`) so Dawn's variant update logic does not target it. Add a small script to hide the native submit button if needed.
- **Simpler fix**: wrap the button text in a structured inner `<span>` rather than a plain text node. Dawn targets plain text nodes specifically; a structured span may survive the replacement depending on the Dawn version.
- This affects any Dawn theme using the Section Rendering API — confirm which fix is appropriate by fetching a section render response and inspecting the returned button HTML.

### `Pixfizz is not defined` JS error
- `pixfizz-setup` snippet must be rendered in `theme.liquid` before `</head>`
- The Pixfizz host in `pixfizz-setup.liquid` must use the custom subdomain, not `*.pixfizz.com`

### Customer receives duplicate order emails
When a store runs Shopify alongside Pixfizz, both systems can send order notifications, so the customer receives two of each. Disable or blank out the redundant Pixfizz email templates for the lifecycle events Shopify already covers, so only one system notifies the customer.

### `414 Request-URI Too Large` when launching a `photo-prints` product

The Personalize / Order Prints button renders nginx's `414 Request-URI Too Large` inside the
Pixfizz modal instead of the photo prints flow.

**Cause.** `pixfizz-launch-product-handler.liquid` builds `pixfizz_sku_map` and
`pixfizz_addons_map` in Liquid, one entry **per Shopify variant, unconditionally**, and the
`photo-prints` branch serialises both into the query string of
`https://<pixfizz-host>/site/shopify/photo-prints?…&shopify_sku_map=…&shopify_addons_map=…`.
On a variant-heavy product the request line exceeds nginx's default
`large_client_header_buffers` size (8 KB) and nginx rejects it before Rails sees it.

The addons map is emitted for every variant even when the product has no addon products at
all. With no addons each entry serialises to `{"page_addon":null,"option_addons":{}}` — 38
bytes of nothing, per variant.

Measured on a 116-variant photo-prints product (2026-08-28), verified by intercepting
`Pixfizz.Shopify.openModal` on the live page:

| Item | Value |
|---|---|
| Shopify variants | 116 |
| Unique Pixfizz SKUs in `shopify_sku_map` | 58 |
| `shopify_sku_map`, URL-encoded | 8,025 chars |
| `shopify_addons_map`, URL-encoded | 9,979 chars — all 116 entries empty |
| Full modal URL | **18,159 chars** |
| Same URL with `shopify_addons_map={}` | **8,186 chars — loads correctly** |

55% of the URL was the empty addons map. Encoded cost is roughly **69 bytes per variant** for
the SKU map alone, so after filtering the addons map the request line sat 28 bytes under the
8 KB ceiling: **one additional variant breaks it again.** Treat the snippet fix as a launch
enabler, not a fix.

**Fixes, in order.**

1. **Platform.** Stop passing the maps in the query string — POST them into the modal iframe,
   hand off via `sessionStorage`, or resolve the SKU map server-side from
   `shopify_product_id`. A cheaper interim: invert `shopify_sku_map` to be keyed by SKU with
   an array of variant ids (58 keys instead of 116, roughly 40% smaller), which needs a
   matching read change on the CMS side.
2. **Infrastructure.** Raise `large_client_header_buffers` on the Pixfizz host (e.g. `4 32k`).
   The 414 body identifies nginx as the terminating server, so there is no CDN in front also
   capping the URL.
3. **Snippet.** Filter empty entries out of `pixfizz_addons_map` before serialising, in the
   `photo-prints` branch only. Two edits inside `{%- if integration_type == 'photo-prints' -%}`:
   build a `pixfizz_addons_map_used` object containing only entries with a non-empty
   `page_addon` or a non-empty `option_addons`, and pass that to `JSON.stringify` instead. The
   parameter is always sent — `{}` when nothing qualifies — so the CMS page never sees a
   missing key. Leave the `else` branch alone: it dereferences
   `pixfizz_addons_map[selected_variant_id].page_addon` and would throw on a filtered map, so
   `editor`, `options-to-editor` and `options-to-cart` must keep the full map.
4. **Catalogue shape.** Variants resolving to half as many unique Pixfizz SKUs means one
   Shopify option axis duplicates every SKU without changing the Pixfizz product. Moving that
   axis into Pixfizz halves the map.

This is a second, lower ceiling on the same axis as the Shopify variant-count constraint in
§1 — the integration hits a URL-length wall well before Shopify's own variant limit.

**Not verified:** add-to-cart, cart preview, quantity lock and order sync with the filtered
map. Exercise the flow through to cart before shipping the snippet change.

### `photo-prints` Add to Cart hangs at "Please wait... 0%"

**Verified by reading source (cms bundle 20261007100426), 2026-10-09.**

Upload, sizes and cropping work, but Add to Cart shows "Please wait..." at 0% forever, with no error.

**Cause.** On add to cart the photo prints component calls `getShopifyVariantId(design_product.sku)`, an exact string match of the design product sku (`theme_code:product_code`) against the **values** of `shopify_sku_map` (built from each Shopify variant's `pixfizz.product_sku` metafield). No match leaves `shopify_variant_id` unset, the add-to-cart message is never posted, and the overlay never moves. So every design product in the `photo_prints_collection_path` collection must use exactly the `theme_code:product_code` of some Shopify variant's `pixfizz.product_sku`; the same theme with a different product fails.

**Check.** Load `https://<pixfizz-host>/site/shopify/photo-prints?collection_path=<path>`, read each design product's sku from the page source, and confirm each appears as a value in the product's sku map.

**Fix.** Make the Pixfizz collection match the Shopify mapping (swap the design products), unless the Shopify SKUs are wrong for fulfillment.

### Editor "Not Found" on one variant — check the page cache before the SKU

**Verified by reading source (the failing request) — underlying core bug fixed 2026-09-08.**

Symptom: one variant opens the editor fine, another returns a not-found error and the editor
opens with an undefined book. It reads as a mapping problem, and it is not.

**The tell is in the request that opens the editor.** On the failing variant, the POST that
creates the project goes out with the **product id and theme id empty**. Pixfizz therefore has
nothing to look up and correctly returns a not-found error. On the working variant both ids are
populated.

**Rule: empty product/theme ids in that POST mean the page was rendered stale.** The ids come
from the rendered page, so if they are blank the page was built before the data existed. Check
publish and cache state *before* re-checking SKUs, metafields or theme mapping — a stale CMS page
cache presents as an editor "Not Found", never as anything that looks like a caching symptom.

The underlying core defect — the CMS cache not refreshing when a previously unpublished design
product was published into a collection, so the page continued to be served from before the
product existed — was **fixed in core on 2026-09-08**. The triage rule is worth keeping anyway:
any future cache staleness on that page presents the same way.

### Some themes open, some return "not found", with the SKU confirmed present

**Not verified — open bug, escalated, unresolved as at 2026-09-09.**

Seen on a Shopify storefront that renders the Pixfizz theme list itself and opens the chosen SKU
on Personalize. Some themes open normally; others return "not found" or "error opening the
project". The SKU is confirmed present in the metafield and in the site's debug menu, and the
same theme can behave differently between attempts.

**Triage rule that came with it, and it generalizes past this case: if it sometimes works and
sometimes does not, it is a bug, not a missing link or a missing SKU. A missing link would never
work.** Intermittency rules out configuration as the cause, so do not spend the session
re-verifying mappings that are demonstrably correct — escalate it.

Distinguish it from the stale-cache case above by reading the request: stale cache sends **empty**
product and theme ids every time on the affected variant, and is therefore deterministic, not
intermittent.

---

### Order arrives in Shopify with no Pixfizz project

**Symptom.** The order is in Shopify but does not appear in Pixfizz order management, or it
appears with no personalization data. The order webhook fires and returns without error.

**Cause.** The cart line carries no `_pixfizz_project_id`, so the webhook has no project to
link. That happens whenever the theme adds a Pixfizz product to the cart without routing the
shopper through the Pixfizz product page: a quick-add button on a collection card, a sticky or
drawer buy control, an upsell or bundle app, or any custom code that posts straight to
`cart/add.js`. The project-ID injection lives in the Pixfizz product-page flow, so anything
that skips that page skips the injection.

**Why it is hard to spot.** Nothing errors. Shopify takes the order and the customer is
charged. The failure is visible only as an absence on the Pixfizz side.

**Fix.** Enumerate every add-to-cart path the theme offers, not only the one on the product
page, and for Pixfizz products either disable the alternate path or route it through the
Pixfizz product page first. Repeat the audit after any theme update or app install, since both
can reintroduce a quick-add control.

Related: §4 Cart Item Properties, §9 Order Sync.

*Stated, week of 2026-09-12. Not independently verified.*

### Order missing in Pixfizz: duplicate users

**Symptom.** A paid Shopify order never appears in Pixfizz, or a customer's projects seem to belong to someone else.

**Two causes seen on one integration site.**
- **Same `external_id`, different `external_source`.** Two Pixfizz users share the customer's details and the same `external_id` but differ in `external_source` (for example an older custom source and `shopify`). Many old accounts on that site had such a duplicate pair.
- **One order mixing two users' projects.** A customer with two Shopify accounts (different emails) managed to place one Shopify order that combined projects owned by both Pixfizz users. The order failed to come through.

**Fix.** Merge the duplicate user into the one that should stay (the `shopify` user in the first case), then **duplicate and confirm the order in Shopify** so Shopify sends a new order webhook and the order is created in Pixfizz. Merge direction matters: the user being deleted must not be the one holding the projects (the merge answered 403 when it was, *observed by Pixfizz staff, 2026-10-19*; cause not confirmed by Pixfizz), and the API needs `imsure=true` to skip the merge warning (`61_PIXFIZZ_API.md` § 7, Merging users). Platform-level behavior, seen on one site's data. Merge and duplicate-and-confirm fix *confirmed by Pixfizz, 2026-10-20 and 2026-10-22.*

### Add to Cart lands on an empty Shopify cart

**Symptom.** The customer clicks Add to Cart on a finished project and arrives at an empty Shopify cart.

**Cause seen once.** The project had been created without its `shopify_product_id` and `shopify_variant_id` options, so there was nothing to add. **Fix:** create a fresh project from the same design to read the right ids, then add those two options to the customer's project. The developer had not seen this before and attributed it to custom code on that site, so treat it as a one-off and check the site's own add-to-cart code first. *Confirmed by Pixfizz, 2026-10-22.*

## 12. Retrieval Pointer

For questions about:
- Cart item properties and addon row rendering → sections 5, 7 of this file
- Metafield setup → section 2
- Integration types → section 3
- Product linking → section 10
- Webhook/order sync → section 9
- Troubleshooting → section 11
- Pixfizz platform objects (order, orderline) → `50_LIQUID_REFERENCE.md`
- Order external source/reference fields → `50_LIQUID_REFERENCE.md` (Order object)
- Local pickup address mapping → section 13
- Variable pages (saved projects, galleries, Pixfizz.Shopify methods) → section 15

---

## 13. Pickup Orders — Webhook Address Handling

When a Shopify order is placed using a local pickup option, Shopify sends no shipping address in the order webhook. Pixfizz handles this by attempting to match the **shipping method name** from the webhook to a **public address** in Pixfizz.

### Matching logic

- Pixfizz reads the shipping method name from the Shopify webhook
- It searches for a public address in Pixfizz where the **Company** field matches that name exactly (case-sensitive)
- If a match is found, that address is assigned to the order automatically
- If no match is found, the order arrives in Pixfizz with no address and must be assigned manually

### Setup

1. In Shopify admin → **Settings → Locations**, note the exact **Name** of the pickup location
2. In Pixfizz admin → **Settings → Addresses**, create or edit a public address and set the **Company** field to exactly that name
3. Test with a pickup order and confirm the address is assigned in Pixfizz

### Notes

- The match is case-sensitive — `MyStore` and `mystore` are treated as different values
- If you have multiple pickup locations, create a separate public address in Pixfizz for each one
- Cart-page snippets are unaffected — this is purely webhook ingestion behaviour
- **Read the pickup name from a real order before creating the public address.** The value Pixfizz stores in the order custom field `shopify_shipping_service` is the pickup location name it matches against the **Company** field of a public address. A store whose Shopify location is named after its street ("455 Main Street") needs a public address whose Company is exactly that string. Set it from the `shopify_shipping_service` value on a real pickup order rather than guessing from Shopify Locations. An order that already came in without an address is fixed with **Assign** on the order page, then **Refulfill**. Platform-level. *Verified on a live order, 2026-11-24.*
- The same order also failed generating files because the site's `_additional_files.json` read `uploaded_file` on Shopify line item properties: `19_XML_TEMPLATE_REFERENCE.md` § `_additional_files.json`.

---

## 14. Multi-Site Product Inheritance

**Pattern, 2026-03-05.**

This pattern applies when a customer operates multiple brand storefronts that
share a **single underlying product database** across all brands, while each
brand has its own Shopify storefront + Pixfizz personalization configuration.

### How it works

- Products, templates, and fulfillment logic are defined once at the parent
  organization level in Pixfizz.
- Each brand's Shopify store references the same Pixfizz products via the
  usual `pixfizz.product_sku` metafield, but the Shopify-level surfaces
  (titles, prices, collection structure, theme) are independently managed
  per brand.
- Pixfizz Super Admin's **website inheritance** (see `18_ADMIN_NAVIGATION.md`)
  is how the shared product/design/tax/email configurations are exposed to
  each brand site.

### When to reach for this pattern

- A customer operates multiple consumer-facing brands that sell the same
  underlying photo products with different branding and pricing.
- Each brand needs its own storefront identity and checkout, but the
  production pipeline is centralised.
- The alternative — copying products into each site separately — creates
  unmanageable drift over time.

### Gotchas

- Price differences between brands need to be handled at the Shopify layer
  (different prices per brand on the same underlying Pixfizz product), not
  in the Pixfizz pricing formula.
- Brand-specific production overrides (e.g. different fulfillment destinations
  per brand) need per-site fulfillment configuration, set at the Pixfizz
  website level rather than on the product itself.

---

## 15. Variable Pages — Saved Projects and Galleries

Shopify stores can host customer-facing pages that display Pixfizz data (saved projects, galleries) by calling the Pixfizz REST API directly from JavaScript. This works because `api.js` establishes a Pixfizz session for the customer on every page load, and `fetch()` calls with `credentials: 'include'` carry that session to the Pixfizz subdomain.

No additional authentication is required beyond the standard `pixfizz-setup.liquid` integration.

### Confirmed `Pixfizz.Shopify.*` method list (as of 2026-04-12)

```
pixfizz_origin         — the Pixfizz host URL (use this instead of hardcoding the subdomain)
locale
cart_target
skip_draft_redirect
product_data_loader    — loads and caches Shopify product data from the pixfizz-product-api page
_user                  — object: { uid, email } for the logged-in customer. null if not logged in.
_hash
_modal
_session_established
setup
establishSession
openModal
closeModal
launchProduct
launchPhotoPrints
launchProject
launchSavedProject
loadProjectPreview
replaceImageWithProjectPreview
getSavedProjects
```

### Key values for variable pages

- `Pixfizz.Shopify.pixfizz_origin` — use this as the base URL for all API calls. Never hardcode the subdomain.
- `Pixfizz.Shopify._user.uid` — the **Shopify customer ID** for the logged-in customer (not the Pixfizz user ID). Sufficient for read-only API calls (GET endpoints).

### Pixfizz User ID vs Shopify Customer ID

**Critical distinction for user-scoped POST endpoints** (e.g. creating galleries, projects):

- `Pixfizz.Shopify._user.uid` returns the **Shopify customer ID** — this works for Shopify-side operations and for constructing GET API calls.
- The **Pixfizz user ID** (needed for POST endpoints like `POST /v1/users/{uid}/galleries.json`) must be extracted from the `_mine.json` redirect response.

To get the Pixfizz user ID:

```javascript
// Fetch _mine.json — the response URL contains the Pixfizz user ID
var resp = await fetch(Pixfizz.Shopify.pixfizz_origin + '/v1/galleries/_mine.json', {
    credentials: 'include'
});
// Parse the user ID from the response URL (redirected to /v1/users/{pixfizzUserId}/galleries.json)
var pixfizzUserId = resp.url.match(/users\/(\d+)/)[1];
```

**If you use the Shopify customer ID in a Pixfizz POST endpoint, the call will fail or create resources under the wrong user.** This applies to any variable page that creates user-scoped resources (galleries, projects), not just reads them.

**UX: drop the customer straight into the new gallery.** After a successful gallery-create call, immediately call the existing `openGallery(gallery)` handler inside the create success callback — place it *after* `addGalleryCard(gallery)` so the new gallery still appears on the index when the customer navigates back. This takes the customer into the upload flow instead of leaving them on the list view.

### Gallery API endpoints (authenticated via session cookie)

```
GET  {origin}/v1/galleries/_mine.json                  — list customer's galleries
POST {origin}/v1/users/{uid}/galleries.json            — create a gallery (FormData: gallery[name])
GET  {origin}/v1/galleries/{id}/images.json            — list images in a gallery
POST {origin}/v1/galleries/{id}/images.json            — upload an image (FormData: data = file)
```

All calls require `credentials: 'include'` (fetch) or `xhr.withCredentials = true` (XHR).

### Image thumbnail URLs

Gallery image `preview` URLs contain a path segment `thumbnail/250` where `250` is the rendered size. This is a path parameter, not a query parameter — `?height=N` has no effect. To get different sizes, replace the number in the path:

```javascript
url.replace(/thumbnail\/\d+/, 'thumbnail/800')   // grid thumbnails
url.replace(/thumbnail\/\d+/, 'thumbnail/1600')  // lightbox
```

### Page template pattern

Variable pages are created as Shopify page templates (`page.{name}.liquid`) — not snippets, and not sections. The `{% schema %}` tag is not valid in page templates. Padding must be handled with plain CSS, not `section.settings`.

This describes **Dawn-era themes**, where the page template is a single `.liquid` file that holds all markup, CSS, and JS. It does **not** hold on newer block-based themes (Horizon and similar) — see "Theme architecture" immediately below.

### Theme architecture: Liquid template vs JSON template (Dawn vs Horizon)

On Horizon (Shopify's newer theme architecture, and others like it), page templates are **JSON** files (`page.{name}.json`) that reference sections and blocks, not standalone `.liquid` files. If both `page.{name}.liquid` and `page.{name}.json` exist with the same name, the **JSON template wins** and the `.liquid` file silently renders nothing. Edits to the `.liquid` file then have no visible effect on the page.

**Symptom:** the page shows only the theme's default page section (page title as a heading plus an empty rich-text block) and nothing else. The custom markup (e.g. the gallery wrapper) is absent from the rendered page source.

**How to confirm:** view the live page source.
- `<main>` carries `data-template="page.{name}"`, so the template IS assigned and the session IS established (`Pixfizz.Shopify.setup(...)` runs in the theme `<head>` on every page). Those are not the problem.
- The `<main>` body contains only the default heading + empty rich-text block. The custom markup is nowhere in the source. That confirms the `.liquid` file is dead code being overridden by the JSON template.

**Reliable delivery on Horizon:** open the theme Customizer on the page's template, add a **Custom Liquid block** (or a proper section), and paste the entire variable-page file into it — the `{{ ... }}` line, the `<style>` block, the HTML, and the `<script>`. Because `pixfizz-setup` already runs in the theme `<head>`, the pasted script initialises on direct load. Delete the default heading block so the page does not show two titles.

**Notes:**
- Remove any `{{ 'customer.css' | asset_url | stylesheet_tag }}` line unless the theme actually ships that asset. Horizon does not, and it 404s in the console. Keep all CSS inline in the block.
- Horizon uses view transitions and section hydration for in-site navigation. Inline scripts run on direct load and refresh, but may not re-execute when the page is reached via an internal link. If that surfaces, it is the standard AJAX re-injection issue and needs a JS re-init pattern (escalate to the platform devs).

### Implementation reference

- Saved projects page: `pixfizz-saved-projects.liquid` snippet, also requires the `page.pixfizz-product-api.liquid` template and a corresponding Shopify page
- Gallery page: `page.pixfizz-galleries.liquid` — standalone template, no additional dependencies beyond `pixfizz-setup`

### Troubleshooting My Projects and My Galleries

Integration-level (Shopify + Pixfizz). *Verified by reading live source on a client store and on shopify-demo.pixfizz.com, fixed live and confirmed, 2026-09-30.*

- **My Projects: clicking a card does nothing and the product title is missing.** The Shopify **page** with handle `pixfizz-product-api` is missing; the template alone is not enough. `Pixfizz.Shopify.launchSavedProject()` reads `product_data_loader.get(product_id)`, which fetches `/pages/pixfizz-product-api?page=N`. When that answers 404 with an HTML body, the loader stays `loading: true`, the promise never resolves and the editor never opens, while the project grid still renders. Fix: create the page under Online Store → Pages with handle `pixfizz-product-api`, visible, using the `page.pixfizz-product-api` template. Check: the URL answers 200 with valid JSON (250 products per page).
- **My Galleries: "Something went wrong" on New gallery.** The create call used `Pixfizz.Shopify._user.uid`, the Shopify customer id. Use the Pixfizz user id from the `_mine.json` redirect (§ Pixfizz User ID vs Shopify Customer ID above), for example `r.url.match(/\/v1\/users\/(\d+)\//)`.
- **`customer.css` 404 in the console.** Not only on Horizon: any theme that does not ship the asset (seen on a non-Dawn theme). Remove the `{{ 'customer.css' | asset_url | stylesheet_tag }}` line.
- **Empty pages for a logged-out visitor are by design** (`_user` is null). Always test logged in.
- **`options-to-cart` products never create saved projects.** They skip the editor and its Save button. Test My Projects with an `editor` product. Unconfirmed: whether a save-or-skip setting exists.
- **Red herring: "Theme file is invalid" when saving.** Seen when editing an existing template in Shopify's newer admin code editor and renaming it to `.json`; the template itself was valid. `.liquid` page templates are allowed on Online Store 2.0 themes, so create these templates as Liquid (see the Horizon note above for when a same-named JSON template takes precedence).

---

## 16. Non-Pixfizz Product Passthrough (Static Products via Webhook)

Shopify stores selling a mix of personalized and non-personalized products (frames, film, accessories) can ingest non-Pixfizz line items into Pixfizz orders via the existing order webhook.

### How it works

1. Set the `pixfizz.static_product_code` metafield on the Shopify product (or variant) — this maps it to a Pixfizz static product by its `code`.
2. Add a hidden input to the product form in the Shopify theme so the code is passed as a line item property:

```liquid
{%- assign pixfizz_static_product = product.metafields.pixfizz.static_product_code -%}
{%- if pixfizz_static_product == blank -%}
  {%- assign pixfizz_static_product = product.metafields.pixfizz.static_product_code -%}
{%- endif -%}
{%- if pixfizz_static_product != blank -%}
  <input type="hidden" name="properties[_pixfizz_static_product]" value="{{ pixfizz_static_product | escape }}" />
{%- endif -%}
```

3. When the order webhook fires, Pixfizz reads the `_pixfizz_static_product` property on each line item. If it finds a match to a static product by code, it creates an orderline in Pixfizz for that item.

### Key points

- The `_pixfizz_static_product` property is underscore-prefixed, so it is hidden from the customer in Shopify cart and checkout.
- Static product orderlines in Pixfizz have no project, template, or production files — they are informational records for order tracking and fulfillment communication.
- If the static product code doesn't match any product in Pixfizz, the line item is silently skipped.
- Variant-level `pixfizz.static_product_code` takes precedence over product-level, same as `product_sku`.
- This is the mechanism for getting a single unified order view in Pixfizz admin for mixed orders.

---

## 17. Classic vs New Customer Accounts

Shopify has two customer account systems. The integration approach differs:

| Account System | Auth Method | `/account` Customizable? | Integration Approach |
|---|---|---|---|
| **Classic Customer Accounts** | Email + password | Yes (theme Liquid) | Embed Pixfizz snippets directly in `main-account.liquid` or create sections |
| **New Customer Accounts** | Passwordless (one-time code) | No (hosted by Shopify) | Use standalone Shopify pages (`/pages/my-projects`, `/pages/my-galleries`) |

### Implications for variable pages

- **Saved Projects / My Galleries / My Projects** built as standalone Shopify page templates (`page.*.liquid`) work with **both** account systems because they don't depend on the `/account` template.
- The legacy table-based saved projects approach (embedded in `main-account.liquid`) only works with **Classic Customer Accounts**.
- When documenting for customers, always specify which account system the setup targets.

---

## 18. Storefront UX — Add to cart vs direct checkout

A Shopify + Pixfizz store can send the shopper straight from personalization to checkout, or
back to the cart. **Prefer add-to-cart.** Direct checkout works for a single-item purchase and
actively obstructs a multi-item order, which is the common shape on a photo or print store —
the shopper has to complete a checkout per item. Reserve direct checkout for single-product
stores or a deliberate one-item funnel.

Not verified in a controlled test; recorded as the current recommendation.

## 19. Image Swatches in the Personalization Modal Render at Source Size

Variant-value image swatches in the Shopify modal take the image's natural width: `.pill-wrapper { flex: 0 0 auto; width: auto; max-width: none }` combined with the swatch image's inline `width: 100%` means a 600px source renders about 600px wide. Fix: `.variant-selector img.label-img { width: 104px !important; height: 104px; object-fit: cover; display: block; }` (`!important` is needed to beat the inline style). Serve swatch images at about twice display size (240 × 240), not at full source size. Candidate for the shared Shopify `product.css`. *Verified live, 2026-09-21.*

**Images inside the Personalize window are capped.** The window's product CSS caps `.card img` with `max-height: calc(100vh - 170px) !important`. A preview or tool that sizes images in percent inside `.card` (Live Finish does) is cut short on wide, short windows. Reset it scoped to the tool, for example `.card .lf-stage img { max-width: none !important; max-height: none !important; }` (the Shopify master's Live Finish snippet carries this since 2026-11-25). See `27_LIVE_FINISH_AND_3D_PREVIEWS.md` § 2.9.

## 20. Findings 2026-12 (setup, collaborator access, Horizon)

- **One Pixfizz site per Shopify store.** Each Shopify + Pixfizz store gets its own Pixfizz site, created by Pixfizz under the Shopify integration master, with its own custom host on the store's domain and its own secrets. A Shopify store is never attached to an existing Shopper site; a lab with a Shopper site and Shopify stores has one site for each.
- **Static products on a Shopify-type site** are created by API (`61_PIXFIZZ_API.md` § 13k), since the Shopper Static Product Importer does not exist there.
- **Metafield values as a collaborator.** From a logged-in Shopify admin tab, reads (`products.json`, `metafields.json`) work but `POST /store/<handle>/products/<id>/metafields.json` answers 403 CSRF, so values go in by hand on each product page. Multi-variant products show Variant metafields before Product metafields: target the field under the "Product metafields" heading. The page keeps re-rendering for 10 to 17 s after load; a value typed before it settles is lost with no error. Replace the auto-filled `custom.<name>` namespace with `pixfizz.<key>`. *Verified, 2026-12-04.*
- **Horizon cart redraws drop the Pixfizz preview.** Quantity change, removal and the drawer morph the cart section from server HTML; the `<style onload>` handler does not fire again and the product image comes back. Fix used: mark the image link with the project id and restore a cached preview (`Pixfizz.Shopify.loadProjectPreview`) from a MutationObserver (childList plus `src`), using `setTimeout`, not `requestAnimationFrame`. Option addon lines render best as Horizon's native nested rows (`cart-items__nested-line`, `data-parent-key` = parent line key), so Horizon removes them with the parent. Products without images need a placeholder `<img>`. *Verified live, 2026-12-11.*
- **A Shopify-type child site can override a master asset** by uploading an asset with the same name; `asset_url` then resolves to the child copy, and master releases stop reaching that site. *Verified, 2026-12-11.*
- **Draft Shopify products preview only with the published theme and default template.** Test a theme template on an active product with `?view=<suffix>&preview_theme_id=<id>`. `productDuplicate` copies inventory tracking on: a duplicate with tracked 0 stock can show sizes unavailable until tracking is turned off. *Verified, 2026-12-11.*

## Changelog
- 2026-03-13: Initial version. Compiled from public docs + working cart page (Dawn, inline_asset_content variant).
- 2026-03-21: Added Dawn button innerHTML overwrite troubleshooting entry (§11).
- 2026-04-10: Added pickup order webhook address handling (§13) and multi-site product inheritance pattern (§14).
- 2026-04-12: Updated §13 with specific pickup matching logic (Shopify location Name → Pixfizz address Company field). Added §15 Variable Pages — confirmed Pixfizz.Shopify method list, gallery API endpoints, thumbnail URL path pattern, page template conventions.
- 2026-05-19: CORRECTED §15 — `_user.uid` is Shopify customer ID, not Pixfizz user ID; added Pixfizz user ID extraction pattern via `_mine.json` redirect. Added §16 Non-Pixfizz Product Passthrough (static products via webhook). Added §17 Classic vs New Customer Accounts terminology and integration implications.
- 2026-06-01: Added Section 7a, Focal/Maestrooo cart differences.

- 2026-06-15: Added preview-resolution guidance to the orderline preview handler (pass ~600px; small default causes low-res thumbnails). Added §9 note: update Pixfizz order status from Shopify Flow with PUT, not POST. Added §11 troubleshooting entry for duplicate order emails when running Shopify alongside Pixfizz.
- 2026-06-29: Added §15 "Theme architecture" subsection — on Horizon and other block-based themes a same-named `page.{name}.json` template takes precedence over `page.{name}.liquid`, which then renders nothing; deliver variable pages via a Custom Liquid block on the template instead. Qualified the existing "Page template pattern" note as Dawn-era.
- 2026-06-30: Documented static-product ingestion limitation with options/bundle apps (bundle expansion stamps duplicate _pixfizz_static_product; webhook skips grouped shape) and the const-redeclaration JS gotcha in the injection snippet.
- 2026-07-04: Added §15 gallery auto-open (`openGallery` after `addGalleryCard` in create callback) and §10a Globo variant-limit fallback (core variants or Shopper frontend).
- 2026-07-11: Added §1 master-CMS staging-vs-production workflow note (only api.js/product kept in sync; do not copy from staging); §9 project-ownership auto-assignment on order sync (unowned project → ordering user); §6 editor `domready` message (wait before posting into the editor iframe); §10 plain-text-editor gotcha for product/variant ID mapping CSVs (Excel corrupts IDs).
- 2026-07-20: Noted all Shopify line item properties are now captured into Pixfizz orderline options, and that static-product routing depends on the exact expected property name.
- 2026-08-21: Added Shopify max variant limitation note in §1.
- 2026-08-29: Added §2 guidance on setting variant metafields in bulk (native product CSV carries product metafields only; use the variant bulk editor or Matrixify, with the `Variant Metafield: ns.key [type]` header and Handle + Option matching). Added §11 troubleshooting entry for `414 Request-URI Too Large` on `photo-prints` launches, with the measured URL breakdown, the empty-addons-map cause, and the four fixes in order. Added §18 add-to-cart vs direct checkout recommendation.
- 2026-09-09: Added §10b — Shopify native variants cannot carry a Pixfizz option through to the editor (editor opens on the Pixfizz default, cart line shows two contradictory values, Shopify charges the right price while the wrong attribute reaches production), with the core developer's three-way decision rule: no design influence means remove the options from Pixfizz; design influence means either options-to-editor with the options modeled as separate Shopify products rather than variants, or one design per value mapped to each Shopify variant — options removed from Pixfizz either way. Added two §11 troubleshooting entries: a stale CMS page cache presents as an editor "Not Found" and the tell is empty product/theme ids in the POST that opens the editor (underlying core bug fixed 2026-09-08), and the open, unresolved intermittent theme "not found" symptom with the triage rule that intermittency means a bug rather than a missing link or SKU.
- 2026-09-19: Added §11 troubleshooting entry for an order that reaches Shopify with no Pixfizz project, caused by any add-to-cart path that skips the Pixfizz product page and therefore the `_pixfizz_project_id` injection; the webhook then finds no project and fails silently.
- 2026-09-24: Added § 19 image swatch sizing in the personalization modal.
- 2026-10-06: § 15: Troubleshooting My Projects and My Galleries (missing `pixfizz-product-api` Shopify page hangs the project loader, gallery create needs the Pixfizz user id, `customer.css` 404 on any theme without it, logged-out empty states, `options-to-cart` creates no saved projects, the "Theme file is invalid" red herring).
- 2026-10-17: § 1 a master snippet fix does not reach an integration site that overrides the snippet (`px-option` Required variant case). § 6 photo-prints products: hide the Shopify variant picker on a duplicated product template (the Personalize button reads the whole sku map, not the selected variant). § 11 `photo-prints` Add to Cart hangs at 0% when a design product sku has no exact match among the `pixfizz.product_sku` values.
- 2026-10-22: § 9 Shopify orders are created in `P` then moved to `C` or `W`: listen to `order.status_changed`, not `order.created`. § 11 new troubleshooting entries: order missing in Pixfizz from duplicate users (same `external_id` with a different `external_source`, or one order mixing two users' projects; merge, then duplicate and confirm in Shopify; merge direction and `imsure`), and Add to Cart landing on an empty cart when the project lacks `shopify_product_id` / `shopify_variant_id` (one-off, custom site code).
- 2026-11-09: § 2 metafield definitions default to `custom.<name>`; edit to `pixfizz.<key>`. § 5 launch product handler: photo-prints branch, older installs may lack it (ticket); new Installing the snippets as a Shopify collaborator (asset PUT 403, write through the code editor and read back, new product template starts as a copy). § 6 new A custom design tool inside the Personalize window (no `api.js` change, `shopify/px-option` override for `custom_script`, `openModal` full screen needs a `close` message). § 10 publish an imported design to a collection before testing on the Shopify path; a product code alone does not resolve.
- 2026-11-13: Cart handling: addon lines are separate per unit quantity; cleanup must remove every addon line for a project (double billing fixed 2026-11-09); a child page cannot override a master page at the same URL.
- 2026-11-21: § 6 new subsection: Editor CSS on a Shopify + Pixfizz site (`style/editor.css` route works, edited in admin).
- 2026-11-27: § 13 read the pickup name from `shopify_shipping_service` on a real order, Assign then Refulfill. § 19 the Personalize window caps `.card img` height; reset it scoped to the tool.
- 2026-12-11: New § 20: one Pixfizz site per store, static products by API, metafield values as a collaborator, Horizon cart redraws and addon rows, child asset override, draft product preview, duplicate inventory tracking.
- 2026-12-22: § 5 edit handler corrected (`launchProject`, not `launchProduct`), addon leak between variants, quantity and draft, cart drawer. § 2 validation rule. §§ 5 and 7 preview width 600. § 7a edit note is not Focal-only. § 9 webhook address marked as not settled.
