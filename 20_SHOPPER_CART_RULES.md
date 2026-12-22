# 20 — Shopper Cart Rules

**Authority Scope:** Cart behavior only.

_Last updated: 2026-12-21_

---

# 04 — Shopper Cart Rules

## Options visibility/editability
- Options visible unless image/file upload type.
- Editable in cart only if site-wide cart setting allows; otherwise change via project-edit/editor/photo prints UI.

## Hiding options and variants from the cart line

A boolean custom field `hide_from_cart` exists on both **variants** and **template options**. Where it is set, `product/px-option-cart` skips that entry when rendering the cart line. Use it for machine-set or internal values — tool settings, cut offsets, injected file references — that should not be shown to the shopper.

Two limitations apply, and both fail silently:

- **The editable cart branch ignores it.** When `admin/checklist/cart-editable-options` is `TRUE`, the cart renders options through `px-option-selector` / `px-option-selector-alt` rather than the loop, and those components do not honour `hide_from_cart`. A value correctly hidden in read-only mode reappears the moment a site turns on editable cart options.
- **Child orderlines are not filtered at all.** Options on child orderlines render unconditionally regardless of the field.

`hide_from_cart` must exist as a custom field on the specific site — custom fields do not inherit parent to child (see **13_TEMPLATE_BOUNDARIES**). Before adding a new "hide this from the cart" field, check whether `hide_from_cart` already covers the case; creating a duplicate field is a common and avoidable mistake.

**Text-type variants never show on the Shopper 24 cart line**, even with `hide_from_cart` false: the cart rendering skips `text` variants. The admin order page does show them. A value the customer must see in the cart needs another option type or a custom cart row. Template-level. *Verified by query (cart line empty), 2026-10-13; cause verified by reading source, 2026-09-09.*

**The cart's Edit link** (to `/site/project-edit?cart=t&project_id=`) is removed per product by the product custom field `hide_edit_in_cart`. Set it on any custom tool product with no edit path. Template-level. *Verified by query, 2026-10-13.*

**Where Edit goes is set per design by `cart_edit_url`:** `editor` opens the design tool, `project-edit` opens `/site/project-edit` (the options form). On products with both `btn_add_to_cart` and `btn_design_tool`, set `editor` so design-tool projects do not reopen in the options form; the account dashboard ignores the field. The definition is missing by default on Shopper 24 children. Details: `51_CUSTOM_FIELDS_REFERENCE.md` § Design. Template-level (Shopper 24). *Verified live, 2026-12-17.*

**Studio lines can keep Edit.** A studio that hands its work to a real project (`/cart/add_print_product` with `print_book_id`, as the calendar and collage studios do) gives an ordinary project line; the fast cart (`checkout/cart-page-fast`) hides Edit and links the picture to `#` only because of `hide_edit_in_cart`. With `hide_edit_in_cart` false, Edit opens `/v1/editor?book=<id>&cart=t`: the design tool's cart button saves the project and returns to `/site/cart`, the same orderline stays (no duplicate) and the price is unchanged; with no change it returns without rewriting the project. A tool that needs to know whether the design tool changed the project compares page write times (`61_PIXFIZZ_API.md` § books). Platform-level plus template-level (Shopper fast cart). *Verified live as a guest, 2026-11-26.*

**Chosen options run together on one row in the cart (open defect).** `checkout/cart-page-fast` and `pages/cart` print chosen variants and template options as loose text with `<br>` inside a flex row (`div.d-flex.align-items-center` with `font-size:0.8em`), so they run into each other. Site fix: in a child override of `checkout/extra-cart-code` (keep the parent's content), set that div to `display:block`. Template-level (Shopper 24), parent fix pending. *Verified live, 2026-11-23.*

**Set-selling tools: hide Edit per line, not per product (2026-11-02).** A tool that puts several cart lines in for one piece (a multi-panel wall set: "Wall <id> part <n> of <total>, ...") must not offer the per-line Edit link, which opens one line in the design tool and breaks the set. `hide_edit_in_cart` is a product field, so it would also hide Edit on the same product sold alone. The Shopper 24 parent cart page therefore sets `px_wall_line` from `orderline.project.name` (first word `Wall`, third word `part`), and every Edit link checks `hide_edit_in_cart or px_wall_line`. A new set-selling tool should name its lines the same way or extend that flag. Template-level (Shopper 24 `pages/cart`). *Verified by query on a client site, 2026-11-02.*

**A tool that shows a discount must round exactly like the Automatic Discount formula.** The formula does `sum | times: pct | divided_by: 100.0 | round: 2`, rounding the **saving** half up. Rounding the discounted total instead makes the shown saving a cent low on some carts (the cart charges one cent more than the tool showed). In JavaScript work in whole cents: `save = Math.round(cents * pct / 100)`, `net = cents - save`. See `30_PRICING_ENGINE.md` (automatic discounts). *Verified by query on a client site, 2026-11-02.*

## The cart line name: `cart_product_name_format`

The product custom field `cart_product_name_format` sets the cart line name: blank (default) shows the product name only, `design` shows `orderline.design.name` only, `both` shows the design name then the product name (for example "Photo Strip 4 x 10 in Notepad"). It works for custom design tool lines as long as the project carries a `theme_id`. Set it per product instead of editing a shared cart snippet. The definition already exists on Shopper 24 children. Write path: `PUT /v1/admin/products/<id>.json` with `product[custom][cart_product_name_format]=both` is a partial update (no other field touched). For extra text under the line name, `checkout/cart-extra-product-details` is an empty parent hook a child can override. Template-level (Shopper 24). *Verified by query on two children (write read back and diffed), 2026-10-26.*

## `checkout/extra-cart-code`: the cart page's child hook

`checkout/extra-cart-code` is empty on the parent and rendered by `pages/cart` inside the cart footer, in the **left** column (a `col-12 col-md-7` nested inside the outer `col-12 col-md-7`), before the summary column exists in the DOM. A child override is the clean way to add cart content on one site without overriding `pages/cart`. A script there that targets the summary column must wait for `DOMContentLoaded`; `closest('.col-md-7')` returns the footer's inner column, and the summary column is the outer column's next sibling: `inner.parentElement.closest('.col-md-7').nextElementSibling`. Template-level (Shopper 24). *Verified by reading source (shopper24 backup 2026-10-20) and live, 2026-10-28.* A progress bar toward an automatic discount should read `cart.orderlines_total`, the same value the discount reads, and keep its threshold in step with the discount. In an automatic discount formula, `ol.price` is the line total; one unit is `ol.price | divided_by: ol.quantity` (as in the bundle pattern in `30_PRICING_ENGINE.md`).

## Photo prints
- Quantity not editable in cart.
- Quantity is per-photo in Photo Prints UI; orderline priced via `cut_print_quantity`.
- **A cut print line stays at orderline quantity 1 (Dec 2026).** The admin refuses a maximum quantity above 1 on a product whose template has Cut Print ticked, and the cart refuses a higher quantity (422 "must be 1"), even with `if_in_cart=add_to_quantity`. A product that is shared between a single-print page (which sets orderline quantity) and a cut print flow (which sets `cut_print_quantity`) can therefore no longer sell more than one through the single-print page. Give the single-print page its own non cut print product, or carry the copies in `cut_print_quantity`. API detail: `61_PIXFIZZ_API.md` § 4. Platform-level. *Verified by query, 2026-12-14 and 2026-12-19.* Whether quantity above 1 will be allowed again outside bulk mode is pending.
- The photo prints component has **no minimum-quantity, maximum-quantity or order-threshold property**. A minimum order rule on photo prints is custom code, hooked into the component's client-side methods, and is a client-side guard only: anything that must genuinely hold needs a second check at cart or checkout. Hook surface and mount points: `41_IMPLEMENTATION_PATTERNS_UPDATED.md` (PhotoPrintsComponent hooks) and `52_SNIPPET_INVENTORY.md` annotations. *Verified by test on a live bundle, 2026-09-10.*
- **Image selection resets after a quantity update (from 2026-10-21).** In the photo prints flow, the image selection process is reset after a quantity update, so selecting images works more like Photo Finale's. Platform-level (photo prints component). *Confirmed by Pixfizz, 2026-10-21 (release commit "Reset image selection process after quantity update").* What the customer sees step by step was not described.

## Editing a photo prints cart line opens only that line

Edit on a cut print cart line opens that one cart item: the photos in it, at its size. Each print size is its own item, so editing a 4x6 line offers only 4x6, and photos the customer uploaded but did not add are not there. To order other sizes or more photos, start a new order from Photo Prints. Template-level behavior, not a fault. *From support ticket #1310, 2026-11-16.*

## The light cart pop-up (`admin/checklist/cart-performance`)

`admin/checklist/cart-performance` = `TRUE` makes `modals/shopping-cart` load `checkout/cart-popup-light`. It was switched on on the shopper24 parent on 2026-11-10, so every child that does not override the key has it. Template-level (Shopper 24). Two side effects found in the first ten days:

- **Its "Proceed to Checkout" button skipped the minimum order check.** Orders under a site's minimum went through from the slide-out cart. The button is now removed on sites with a minimum. Check this first when an order below the minimum reaches production. *Fixed and tested on a client site, support ticket #1344, 2026-11-20.*
- **It renders a hidden `<a href="/site/checkout" data-pxcl-checkout hidden>` in every page.** The website crawler follows it and Crawler reports "1 uncacheable page" (`/site/checkout`: Cart, User, Orderline not cacheable). No customer or SEO impact; children with `admin/checklist/checkout-disclaimer` = `TRUE` do not render the button. The proposed parent fix sets the `href` from script only when the cart has items. *Diagnosed from the crawl log and the connector change log, support ticket #1311, 2026-11-16.* Whether the parent fix is applied: not verified. General rule: the crawler follows every `href` in the static HTML, `hidden` elements included, so never render a per-shopper URL (`/site/checkout`, account or order pages) in static page markup; render the anchor without `href` and set it from script when needed.
- **Pop-up line markup.** Each line is `<li class="list-group-item"><span class="pxcl-n">name</span><span class="pxcl-p">$x</span><span class="pxcl-d">Qty n</span></li>`, with no orderline id; lines follow the orderline order of `/v1/carts/_mine.json`. A script that decorates pop-up prices must match lines by that order. *Verified live, 2026-11-18.*

- Pricing generally visible; tiered pricing may show strikethrough. On the cart page and the checkout summary the platform crosses out a quantity-tier saving on a tiered line (quantity x first-tier price struck): cart `<span class="ml-auto"><s class="text-muted pr-1">$250.00</s> $130.00</span>`, checkout `<s class="text-muted font-size-xs pr-1">$250.00</s> <span class="text-muted font-size-xs">$130.00</span>`. In the checkout summary design lines carry `px-project-preview`, static lines an `img`. **An Automatic Discount never shows on line prices**: product pages, collection "As low as", cart lines and the pop-up keep the full price, and the discount appears only as one row on the cart total (`30_PRICING_ENGINE.md` § Automatic Discounts). Template-level (Shopper 24). *Verified live, 2026-11-18.*

## The free shipping progress bar is display only

`sections/dynamic/free_shipping_progress_bar` (gated by `admin/checklist/activate-free-shipping-progress-bar`) hard-codes its threshold to `99` in the parent snippet. It is **not linked to the shipping rules**: changing a shipping method's free threshold does not move the bar. A different threshold needs a site **Override Snippet** of the section, kept in step with the shipping method by hand. The snippet also reads `config/free-shipping-note`, which does not exist on the parent. Template-level (Shopper 24). *Verified by reading source, shopper24 backups of 2026-09-24 and 2026-09-28.*

## Cart links and adding to the cart from outside the product page

**The first view of each new cart reloads the cart page once.** On Shopper 24, `pf-order-source-sync` (and `pf-utm-sync` when GA cookies exist) save to the cart by clicking a hidden form submit (`PUT /v1/carts/_mine`, target `/site/cart`), which reloads the whole cart page on the first visit of each new cart: about 1.5 s on every first cart view. A change is proposed, not built. Template-level (Shopper 24). *Verified by reading source and by live test, 2026-11-05.*

**`/v1/carts/_mine.json` is light enough for a cart pop-up.** It returns the cart with its orderlines (`product_name`, `unit_price`, `quantity`, template option codes) and the subtotal in about 0.36 s at 6 items. *Verified by measurement, 2026-10-29.*

**GET links.** `/site/add-to-cart?book=<project_id>&quantity=` and `/site/cart?add_print_product=<project_id>` add a **saved project** only. No GET link adds a static product, and no URL parameter applies a promo code. Template-level (Shopper 24). *Verified by reading source, shopper24 backup 2026-09-24.*

**A saved project can be added without opening the editor** (platform-level). The editor's own Add to Cart saves the project, then submits a plain form: `POST /cart/add_print_product` with `print_book_id`, `quantity`, `sum_quantities=false` and `target=/site/cart` (plus `parent_orderline_id` when the URL carries `parent_orderline`). No CSRF token. The same POST from a custom tool on the same origin added a saved, already-filled project that no shopper had opened in the editor; the response redirects to the cart. The project must already be saved and filled. A custom cart page or `cart_target` in the editor config changes where the editor goes afterwards; the POST does not depend on it. Concurrent posts race on the cart (`22_OPTION_VARIANT_RENDERING.md`). *Verified by reading the editor bundle and by query, bundle 20261002143509, 2026-10-04. Internal endpoint: re-check after platform updates.*

**Adding a project that is already in the cart adds to that line.** `POST /cart/add_print_product` with the same `print_book_id` updates the existing orderline and sums the quantities even with `sum_quantities=false`; the line's options follow the project. A tool that sends an edited project back to the cart reads the cart first and, if the line existed, sets the quantity back (`61_PIXFIZZ_API.md`). Platform-level. *Verified by query, 2026-11-27.*

**On the cart page the header mini-cart repeats each line's remove form with the same action.** A script that picks remove buttons by page order hits the mini-cart copy first. Scope cart scripts to the main cart list, never `document`. Template-level (Shopper 24). *Verified by query, 2026-10-13.*

## Removing a cart line asks for confirmation (parent, 2026-10-22)

Template-level (Shopper 24 parent). Two parent snippets, `checkout/remove-line-confirm` (script) and `style/remove-line-confirm` (its CSS), put a confirm box in front of a cart line's remove: **Keep it** cancels, **Remove** posts the remove and shows a Removing state. It works stacked over the cart fly-out without breaking it.

- **Opt-in by class.** The script acts only on `orderline_delete` forms that carry the class `px-rm-line`. On the parent, `pages/cart` (both of its `orderline_delete` forms) and `modals/shopping-cart` carry the class and include `{% snippet 'checkout/remove-line-confirm' %}`.
- **Child overrides keep the old instant remove.** A child site that overrides `pages/cart` or `modals/shopping-cart` gets no confirm until its override adds `px-rm-line` to the remove forms and the include.
- **Fails open.** If the script fails, the form is a plain post and remove works as before.
- **Translations.** The confirm box text runs through `t: ns: 'cart'` with four keys: `remove this item?`, `it will be taken out of your cart.`, `keep it`, `removing...` (`remove` was already a key). A site in another language shows these four in English until its translations have them: add them under `cart` in the site's translation import. Children inherit translations from the parent for keys they do not have. *Verified by reading source and on live sites, 2026-11-25.*
- **Removing a line from script.** Clicking the `px-rm-line` remove button from page script does not remove the line (the confirm box intercepts it). Post the button's own form instead: `POST /v1/orderlines/<id>` with `_method=delete` (form `orderline_delete`) and its `FormData`. It works from a same-site fetch without `_cms_form`. *Verified on a live cart, 2026-11-24 and 2026-11-26.*

*Verified live on experience.pixfizz.com, 2026-10-22* (confirm box, Keep it cancels, Remove removed a line, Removing state, stacked over the fly-out). Admin editing note: a Pages page body is the textarea `page[body]`, a snippet's is `snippet[content]`; both are Ace editors (`61_PIXFIZZ_API.md`).

## A guest who signs in keeps projects and cart lines

When a guest signs in, the guest's projects, saved and unsaved, move to the account, and the guest's cart lines move with them. A custom tool can therefore let a guest start immediately and ask for sign-in later without losing the project, the uploads or the cart. Signing in through the upload dialog's own form does not reload the page, so in-page tool state also survives. Platform-level. *Verified by query, 2026-10-04.*

## Digital-only
- No special cart behavior.

## A static product with no image shows no thumbnail anywhere

A static product line (any `add_products` product, for example a film roll builder) has no project, so the cart fly-out (`modals/shopping-cart`, `orderline.preview_url`), the signed-out summary, account order details and the email kit all draw the **product image**. A static product with an empty image field shows no thumbnail after Add to cart. Design product lines draw the project preview (`checkout/orderline-preview`), so an empty image on a design product has no cart effect. Launch check: every static product needs `product[image]`; filter an "image is null" check to products with `print_product_id` null, or design products flood it. Template-level. *Verified by reading source and by query, 2026-10-10.*

## The Cart Fly-Out Preview Block Has Never Rendered for a Custom Tool

Found 2026-08-27. **Live parent bug, not a documentation error.** Affects every
custom design tool, in the cart fly-out only.

`modals/shopping-cart` assigns the preview code list with an **underscore** and
tests it with a **hyphen**:

```liquid
{%- assign flat_preview_codes = 'sticker_preview,gangup_preview,bc_preview,facefan_preview,pu_preview,cvs_preview' | split: ',' -%}
{%- assign flat-preview-url = '' -%}
{%- assign flat-preview-class = 'img-fluid' -%}
{%- for opt in orderline.chosen_template_options -%}
    {%- if flat-preview-codes contains opt.template_option.code and opt.uploaded_file.url != blank -%}
```

`flat-preview-codes` is never assigned in this snippet. Liquid has no arithmetic
operators, so a hyphen is a legal identifier character — `flat-preview-codes` is a
valid variable name that happens to be nil. `contains` against nil is false for
every code, `flat-preview-url` stays blank, and **every line falls through to
`px-project-preview`**, which has nothing to draw for a custom-tool product.

The other two variables in the same block are hyphenated and internally consistent.
Only the codes list is mismatched.

**Blast radius:** every tool in the list shows an empty preview well in the cart
fly-out. The cart page itself is fine — it assigns `flat-preview-codes` with a
hyphen, matching its own read.

**Fix — one character, in `modals/shopping-cart`:** change the **assign** to
`flat-preview-codes`, not the read. The read is consistent with the two other
hyphenated variables in the block, so this is the smaller and safer edit.

Verified by extracting the block verbatim and rendering it through a Liquid engine
before and after, against three orderline shapes: a custom-tool line with an
uploaded preview code rendered `px-project-preview` (blank) before and an `<img>`
with the uploaded URL after, and an ordinary project line with no matching code was
**byte-identical** in both — which is the property that matters for a shared file.

### Two corrections that follow from it

1. **The fly-out snippet path.** Several build specs name it `shopper/cart-flyout`.
   On this parent it is **`modals/shopping-cart`**.
2. **The variable spelling is not a reliable identifier.** Those specs record cart
   and cart fly-out as using `flat-preview-codes` (hyphen) and projects/gallery as
   using `flat_preview_codes` (underscore). That is wrong here, and the deeper point
   is that the spelling is **per file and per line**: the `assign` and the
   `contains` must be read as a pair in the file being edited.

### The method lesson

Every spec that touched these files verified the edit the same way — render before
and after across many orderline shapes, assert byte-identical output for every shape
that is not the tool's own. **That test passes on a dead block.** Adding a token to a
list that is never read is byte-identical for every shape, including the tool's own.
Four tools were installed through this check and none of them caught it.

**A custom tool chooses its own cart image.** `checkout/orderline-preview` draws any option
whose code contains `_preview` and carries an uploaded file, ahead of `static_preview` and
`px-project-preview` (verified by reading source, shopper24 backup 2026-09-24). So a request to
show the product image in checkout is a tool change (the tool writes the catalog image as its
preview file, with a fallback), not a checkout change. See `26_CUSTOM_DESIGN_TOOLS.md` § 6,
*The tool chooses its own cart image*.

**A tool that rotates its art onto the template page needs its own cart picture (2026-11-03).**
A project-route tool that turns a horizontal design 90 degrees onto a vertical template page
gets a sideways picture from `px-project-preview` on the cart and order pages, and the cart
Edit link (the design tool URL, `/v1/editor?book=<id>&cart=t`) opens the editor with the art
turned. Fix the picture by storing the upright art in a hidden File Upload option
`<prefix>_preview` as `db:<id>` (`PUT /v1/books/<id>.json`), the `_preview` rule above. Until
the tool can reopen its own line, set the product custom field `hide_edit_in_cart` = true
(`pages/cart` then hides the button and unlinks the image). **The PUT accepts and echoes a
template option the design does not have**, and the cart ignores it, so a tool cannot detect a
missing `_preview` option from the PUT response: check the template's options list instead.
Template-level (Shopper 24) plus platform API behavior. *Verified live on a client site,
2026-11-03.*

**Rule: when extending a preview-code list, assert that the tool's own line now
renders an `<img>` with the expected URL.** The no-regression assertion is necessary
and is not sufficient — assert the customer-visible outcome, not the input.

**Second, smaller finding:** `pu_preview` is in the cart and fly-out lists but not in
`account/v2/projects` or `product/gallery`. Whichever tool owns that code shows a
thumbnail in the cart and an empty well in saved projects. Worth adding to both
lists, or confirming it is deliberate.

## Cart custom fields promote to order custom fields at checkout

A custom field written on the cart as `cart[custom][x]` becomes `order.custom.x` when the cart
converts to an order. It is then available in order management, in exports and in email
templates with no mapping step, **provided the site has an Order custom field definition for
`x`**. (Corrected 2026-10-06: the earlier text said "with no extra work".)

**Order and Cart are the same custom-field object.** There is no separate Cart object to
register a field against — register the field once and it serves both.

**The definition is a per-site install step.** Admin → Custom Fields has no Cart object type,
and cart custom values are stored freeform, so a value re-renders on the cart after a reload
whether or not a definition exists. That makes a checkout re-render useless as a test. Existing
Order definitions carry descriptions of the form "Required if ... Must be Public", which is the
platform pattern: one Order definition per field, type text, **Public** ticked where the
storefront writes it. Any feature or install guide that writes `cart[custom][x]` and expects it
on the order must create those definitions on each site before go-live, and test with a
**placed order**. Custom fields do not inherit parent to child (`13_TEMPLATE_BOUNDARIES.md`).
*Verified by reading admin on a client site, 2026-10-02.* Not verified: whether a value with no
definition is dropped at order creation or kept as an undefined field. Fields on the same site
were observed "reaching orders as undefined values" before definitions were added.

This is the mechanism a cart-level Extra Fee already relies on: a storefront snippet writes
`cart[custom][rush]`, the Extra Fee formula reads `cart.custom.rush` at pricing time (see
`30_PRICING_ENGINE.md`), and the completed order carries `order.custom.rush` for fulfillment
and reporting.

Verified by reading source (a live production fee and the storefront field that feeds it),
2026-09-09.

## A required upload on an unselected variant branch silently blocks Add to Cart

A `required` file-upload option sitting on a variant branch the customer did **not** select
still blocks Add to Cart. There is no visible error, nothing near the button, and **no network
request is issued at all** — the browser refuses to submit an invalid form and stops there.

**Diagnostic:** upload a file to *every* branch, including the ones the customer would never
choose. If the line then adds, that is the cause.

`disable_required_form` does **not** fix it. It clears the `required` attribute; it does not
clear a `setCustomValidity()` string, so the element stays invalid and the form stays
unsubmittable.

Verified live, 2026-09-08, and independently reproduced on a second occasion. The full
detail — the option-rendering mechanism and what does clear it — lives in
`22_OPTION_VARIANT_RENDERING.md` and is not repeated here.

## Add to Cart does nothing and no network request is issued

Treat this as **form validation**, immediately. It is not a JavaScript error, an AJAX failure
or a cart-service problem: none of those can prevent the request from being made in the first
place. No request means the browser never got as far as submitting.

Go straight to the form. From any option input, `el.form` gives the handle:

```js
form.checkValidity();
Array.prototype.filter.call(form.elements, function (el) { return !el.checkValidity(); })
	.forEach(function (el) {
		console.log(el.name, el.validationMessage, el.closest('px-option'));
	});
```

Enumerate the invalid elements and resolve each one back to its enclosing `PX-OPTION` — that
names the option the shopper cannot see and cannot fill in.

Console errors present at that moment are usually a red herring. Unrelated third-party noise
is normal on a storefront page, and it reliably attracts the debugging effort away from the
actual cause.

Verified live, 2026-09-08.

## A custom-tool product must be a design product, not a static product

Static products cannot carry template options, and every cart, cart fly-out and gallery
preview block loops `orderline.chosen_template_options` to find something to draw. A static
product therefore gives those blocks nothing to iterate, and gives a custom tool no route to
attach its output.

Any product that mounts a custom design tool is a **design product** — even when the customer
never opens the editor and the artwork arrives entirely by upload.

The `chosen_template_options` loop is verified by reading source (see the cart fly-out preview
block above). That static products cannot carry template options is stated in a build spec and
is **not independently verified**.

## Gate Add to Cart with `data-requires-design` on the tool root

To hold Add to Cart shut until a custom tool has attached artwork, put `data-requires-design`
on the **tool root** element.

**`requires_design: true` on the product is safe and correct on tool-driven and file-upload
products** (Corrected 2026-10-06: this section previously said never to set it). A dead Add to
Cart on such a product has been traced to the tool not releasing the button before clicking it,
never to the flag: a field-by-field diff of a working and a failing product on the same site
found zero differing fields, both with `requires_design: true` (verified by query, 2026-08-10).
See `51_CUSTOM_FIELDS_REFERENCE.md` § `requires_design` on custom-design-tool products. Do not
set `requires_design: false` as a workaround.

**The gate must fail open.** Release the button whenever the tool cannot tell whether artwork
is attached. Letting one unconfigured line through is recoverable; holding a live store's Add
to Cart shut is not.

The `data-requires-design` gate is stated in a build spec as the established pattern.
(Corrected 2026-10-06: the earlier "`requires_design: true` failure is verified live" claim is
withdrawn; see above.)

## Reorder, order details and emails for a custom tool line

Template-level (Shopper 24), read in the shopper24 backup of 2026-10-07 unless marked. Applies to every custom tool line, because a tool line has no project.

- **Reorder re-adds the product and its variants only.** On `account/v2/order-details`, Reorder for a line without a project goes to `/site/cart?add_product=<id>&variants[...]`. Template option files are dropped, so a tool line reorders as a priced line with **no artwork**, and a supplier can receive it without images. *Verified by reading source.*
- **`account/v2/order-details` prints every variant unfiltered**, hidden tool variants and zero counts included. *Verified by test.*
- **`email-kit/parts/line` draws `ol.project | preview_url` or the catalog photo**, so a tool line gets the catalog photo, never its `_preview` file. The fix follows the `_preview` convention of `checkout/orderline-preview` (`26_CUSTOM_DESIGN_TOOLS.md` § 6). *Verified by reading source and by test.*
- Whether a tool line submitted through the Add to cart button (which enables `book[saved]` when the product has `btn_add_to_cart`) carries a saved project is not verified. One real order settles it.
- **How the Add to cart workflow saves the project.** `product/design-now` carries `<input disabled type="hidden" id="save-add-to-cart-project" name="book[saved]" value="true">`; a disabled input is not posted, so by default the project is created unsaved. When the Add to cart workflow is on (`product.custom.btn_add_to_cart`, `collection.custom.btn_add_to_cart` or `design.custom.only_add_to_cart`, and not `design.custom.only_design_now`), the button posts `editor=add-to-cart` and its `onclick` enables that input, so the project is created saved and appears in the customer's saved projects. The boolean `product.custom.do_not_save` removes the enabling line: the project is still created and added to the cart but stays unsaved and out of saved projects. `do_not_save` is read on the **product only**; there is no collection or design equivalent. *Verified by reading source (shopper24 backup 2026-11-02, `product/design-now`), 2026-11-17.* The cart line with `do_not_save` on (expected: a line with an unsaved project) is not verified by order. The Shopify path (`options-to-cart`) creates no saved project and has no save switch (`60_SHOPIFY_INTEGRATION.md` § 15).

## Cut prints with autorotate show sideways in the cart

Platform behavior (`px-project-preview`). *Verified live on experience.pixfizz.com, 2026-10-08.*

`px-project-preview` draws a cut print in the template's page orientation. With prints autorotate on, a photo whose orientation differs from the page is placed turned 90 degrees, so the cart and the fly-out show it on its side. The page XML records it: the single image element carries `crotation="90"` and `tags="px:autorotated"`. `GET /v1/books/<id>/pages.json?page=1` returns that XML, in a guest session too, and the rendered preview is a same-origin blob that can be drawn to a canvas.

A parent snippet `checkout/cut-print-upright` was delivered as paste blocks on 2026-10-08: for each `px-project-preview` in a cart line whose page has exactly one `px:autorotated` image at 90 or 270 degrees, it draws the preview turned back into an `<img>` and hides the component; it is included once in `modals/shopping-cart`, which renders on every page. Its live install, the 270 case and the other surfaces (account order details, saved projects, checkout summary, emails) are not verified.

## Changelog
- 2026-07-28: Added hide_from_cart section covering the variant/template-option cart filter and its two silent limitations (editable-cart branch, child orderlines).
- 2026-08-29: Added the cart fly-out preview block defect — `modals/shopping-cart` assigns `flat_preview_codes` (underscore) and tests `flat-preview-codes` (hyphen), which Liquid accepts as a distinct nil variable, so every custom-tool line falls through to `px-project-preview` and shows an empty preview well; includes the one-character fix, the before/after verification, the correction that the fly-out is `modals/shopping-cart` rather than `shopper/cart-flyout`, the rule that preview-code variable spelling must be read per file as an assign/read pair, and the method lesson that a byte-identical no-regression test passes on a dead block.
- 2026-09-09: Added that cart custom fields promote to order custom fields at checkout — `cart[custom][x]` becomes `order.custom.x`, and Order and Cart are the same custom-field object with no separate Cart object.
- 2026-09-09: Added the silent Add to Cart blocker — a `required` file-upload option on a variant branch the customer did not select stops the form submitting with no error and no network request, and `disable_required_form` does not clear it; cross-referenced to 22_OPTION_VARIANT_RENDERING.md for the full detail. Added the diagnostic rule that Add to Cart doing nothing with no network request is form validation, to be resolved with `form.checkValidity()` and by resolving each invalid element to its enclosing `PX-OPTION`.
- 2026-09-09: Added that a custom-tool product must be a design product, because static products cannot carry template options and every preview block loops `chosen_template_options`; and that Add to Cart must be gated with `data-requires-design` on the tool root and never `requires_design: true` on the product, with the gate failing open.
- 2026-10-06: Photo prints: no min/max quantity property, minimums are client-side custom code. Added free shipping progress bar is display only (hard-coded 99). Added cart links (GET links add saved projects only, no promo-code URL parameter) and adding a saved project via `POST /cart/add_print_product`. Added a guest who signs in keeps projects and cart lines. CORRECTED cart-to-order promotion: needs an Order custom field definition per site, Public, tested with a placed order. CORRECTED the Add to Cart gate section: `requires_design: true` is safe on tool-driven and file-upload products (the 2026-09-09 "never set it" advice is withdrawn). Added that a custom tool chooses its own cart image via a `_preview` option.
- 2026-10-09: Added Reorder, order details and emails for a custom tool line (Reorder drops template option files, order details prints every variant, the email line shows the catalog photo). Added Cut prints with autorotate show sideways in the cart, with the delivered parent fix marked not verified live.
- 2026-10-17: Text-type variants never show on the cart line; `hide_edit_in_cart` removes the cart Edit link; the header mini-cart repeats each line's remove form (scope cart scripts to the main list); new section: a static product with no image shows no thumbnail anywhere (launch check filtered to static products).
- 2026-10-22: New section: removing a cart line asks for confirmation (parent snippets `checkout/remove-line-confirm` and `style/remove-line-confirm`, opt-in class `px-rm-line`, child overrides of `pages/cart` or `modals/shopping-cart` keep the instant remove, fails open). Photo prints: image selection resets after a quantity update (live 2026-10-21).
- 2026-10-29: New sections: the cart line name (`cart_product_name_format` values, partial PUT write, `checkout/cart-extra-product-details` hook) and `checkout/extra-cart-code` (left-column placement, finding the summary column, discount progress bar reads `cart.orderlines_total`).
- 2026-11-09: Cart links: the first view of a new cart reloads once (order source and UTM sync), `/v1/carts/_mine.json` is fast enough for a pop-up. Hiding options and variants from the cart line: set-selling tool lines hide Edit through `px_wall_line` (project name), and a tool's shown discount must round the saving like the Automatic Discount formula. The Cart Fly-Out Preview Block (The method lesson): a tool that rotates its art needs its own `_preview` picture and `hide_edit_in_cart`; the books PUT echoes options the design lacks.
- 2026-11-20: New sections: editing a photo prints cart line opens only that line; the light cart pop-up (`cart-performance`): minimum order bypass via its Proceed to Checkout (fixed) and the hidden checkout link behind the "1 uncacheable page" crawler warning.
- 2026-11-21: Light cart pop-up: general rule against per-shopper URLs in static markup, pop-up line markup. Pricing display: platform tier strike markup on cart and checkout, checkout summary preview elements, Automatic Discounts never show on line prices. Reorder, order details and emails for a custom tool line: how the Add to cart workflow saves the project (`book[saved]`, `do_not_save` product only).
- 2026-11-27: Studio project lines can keep the cart Edit link (design tool updates the same line); chosen options run together on the cart line (site fix in `checkout/extra-cart-code`); re-adding a project already in the cart sums the quantity; remove-line confirm: four `cart` translation keys, removing a line from script by posting the form.
- 2026-12-21: Hiding options: where Edit goes is set by the design field `cart_edit_url` (pointer to 51). Photo prints: a cut print line stays at orderline quantity 1 (admin cap, cart 422), with the shared-product consequence.
