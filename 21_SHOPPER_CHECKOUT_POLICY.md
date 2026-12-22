# 21 — Shopper Checkout Policy

**Authority Scope:** Checkout engine logic only.

_Last updated: 2026-12-21_

---

# 05 — Shopper Checkout Policy Engine

Shopper checkout resolves UI/flow by computing derived flags from cart orderlines and admin checklist toggles.

## Kiosk mode
- Alternate kiosk domain + helper snippet detection.
- Pay-in-store can be shown only in kiosk mode.
- Auto-logout after successful checkout.
- **Carts are per domain.** Changing `admin/checklist/kiosk-mode-domain` to a new host moves kiosk mode to that host only; the old host returns to the normal storefront, terminal launch URLs must move to the new host, and carts do not follow. *Verified live on a client kiosk, 2026-10-02.*
- **Known issue: the kiosk reset leaves the prints page state behind.** The photo prints page keeps its state in `sessionStorage` (key `photo-prints-session-<collection id>`, `50_SHOPPER_TEMPLATE_REFERENCE.md` § 25), not `localStorage`, and the kiosk app's reset button does not clear `sessionStorage`, so the next customer can see the previous customer's prints after a reload. A reset that clears `sessionStorage` is pending (Nov 2026). *Reported in team Slack, 2026-11-02, and on two client calls; fix pending. Storage key verified by reading the live CMS bundle, 2026-11-02.*
- **Kiosk UI checkout (`body.kiosk-ui`), template-level, verified on a client kiosk checkout, 2026-11-04:**
  - Kiosk checkout has a hidden `input[name="cart[location_id]"]` next to the store radio: select store radios with `input[type=radio]`, not by name alone.
  - The single delivery option `#checkoutPickup` (name `shipping-address`) selects pickup through its `onchange`, which clicks a hidden button in the preceding async form; `.click()` on the radio triggers it.
  - `body.kiosk-ui` is added after inline body scripts run, so test for it on every pass, not once at load (`50_SHOPPER_TEMPLATE_REFERENCE.md` § 16, *Kiosk UI skin*).
  - **`checkout/signed-out-summary` says "Shipping and tax are calculated after you sign in."**, which is wrong on any kiosk. One site hides it with CSS. Candidate parent changes (not made): fix that copy for kiosk mode, and move kiosk pickup auto-select and hide-single-delivery logic into a shared kiosk snippet so each Kiosk UI site does not need its own `checkout/extra-checkout-code` override.

### Kiosk associate tip (`kiosk/associate-tip`)

Template-level (Shopper 24 parent snippet, kiosk mode). The customer picks the staff member who helped them and a tip tile; the tip is charged as an **Extra Fee** whose formula reads the cart custom fields.

- **Gates.** `admin/checklist/kiosk-tip-enabled` = `TRUE` outputs `.kiosk-at-tipwrap`; the tiles show once a named staff member (not the shared option) is selected. `kiosk-tip-fixed-below` switches between fixed-amount tiles (cart subtotal below the value) and percentage tiles.
- **Fields written:** `cart[custom][associate_name]`, `tip_percent`, `tip_amount`, `tip_other`. The Extra Fee formula takes `tip_other` first, then `tip_amount`, then `tip_percent`.
- **Stale-mode defect, fixed 2026-10-02.** The Save form submitted only the current mode's field plus `tip_other`, so after the cart crossed `kiosk-tip-fixed-below` (or the setting changed) an old fixed amount stayed on the cart and beat the new percentage: one test order carried `tip_percent` 20 and `tip_amount` 3 and was charged the fixed amount. Fix on the parent, inserted after the hidden `tip_other` input, marker comment `kat-clear-other-mode`:

  `{%- if px_at_usefixed -%}<input type="hidden" name="cart[custom][tip_percent]" value="0">{%- else -%}<input type="hidden" name="cart[custom][tip_amount]" value="0">{%- endif -%}`

  *Snippet save verified by reload; rendered panel and order fields not yet verified with a placed order.*
- **Dead CSS selector, fixed 2026-10-02.** The install CSS showed the tiles with `.kiosk-at-form:has(.kiosk-at-radio-staff:checked) .kiosk-at-tipwrap`, but the markup never emits `kiosk-at-radio-staff` (every associate radio is `kiosk-at-radio kiosk-at-who`, and the shared option sits inside `.kiosk-at-card.kiosk-at-card-shared`), so the tiles never showed. The parent `kiosk/style` now uses `.kiosk-at-form:has(.kiosk-at-card:not(.kiosk-at-card-shared) .kiosk-at-who:checked) .kiosk-at-tipwrap`. Any older install guide or source copy carrying the old selector is wrong. *Verified live, 2026-10-02.*
- **Order custom field definitions are an install step.** Each site needs Order definitions (text, Public) for `associate_name`, `tip_percent`, `tip_amount`, `tip_other`, and for `order_source` and `kiosk_mode` when terminal capture is on; otherwise the fee lands on the order but who earned it may not (see `20_SHOPPER_CART_RULES.md`). Test with a placed order.
- **Lesson.** When a CSS block ships with a Liquid snippet, check that every class the CSS keys on exists in the **rendered** markup, by querying the live DOM rather than reading the guide.

### Walk-in kiosk checkout (`kiosk/ui/walkin-checkout`)

Template-level (Shopper 24 parent, `kiosk/ui/walkin-checkout` 1.0.0) unless marked.

- **Gates.** The walk-in checkout renders only when the request host is the kiosk host (`admin/checklist/kiosk-mode-domain`) **and** `admin/checklist/kiosk-ui-enabled` = `TRUE` **and** `admin/checklist/kiosk-guest-email` is set. Kiosk behaviors (walk-in checkout, Start Over, kiosk order tags) run only on that host, so read the live `kiosk-mode-domain` value and test there; do not take the kiosk host from older notes. *Verified by query and live DOM on a client kiosk, 2026-11-18.*
- **Kiosk host = main domain.** On a site whose kiosk host is its main storefront domain, turning on `kiosk-ui-enabled` replaces the whole storefront with the Kiosk UI skin. Site-level workaround used once: a child override of `kiosk/ui/walkin-checkout` without the `kiosk-ui-enabled` test. *Verified by read-back and live DOM, 2026-11-18.*
- **`checkout/ncu-on` (new checkout UI) prints nothing on a kiosk host** unless `kiosk-ui-enabled` and `kiosk-pickup-details` are both `TRUE`, so `admin/checklist/new-checkout-ui` alone does nothing on a kiosk-only site. *Verified by reading source, 2026-11-18.*
- **The robot check and `kiosk-remove-captcha`.** On the client kiosk tested, the checkout step 1 robot check was Google reCAPTCHA ("I'm not a robot"), not hCaptcha, so a `.h-captcha` selector finds nothing. With `kiosk-remove-captcha` = `TRUE` the widget was gone on the kiosk host, but the server still checked it: the guest form posted back "Captcha invalid". Setting the key to `FALSE` did not bring the widget back, so the platform seems to act on the key existing rather than its value. Platform behavior, cause not verified (pending confirmation by the core developer). *Verified live DOM, 2026-11-18.* A full walk-in order cannot be placed by automation; a person must run it.
- **`kiosk-pay-in-store-only` = `TRUE` hides Pay in Store on every non-kiosk host.** For a site that takes Pay in Store only, override `checkout/available-payment-methods` to `pay-in-store` and set `kiosk-pay-in-store-only` = `FALSE`, so no host ends up with zero payment methods. Site-level pattern, 2026-11-18.
- **What a walk-in order looks like.** A test order through a site override of the walk-in checkout read back as a guest user (`guest` true) with the kiosk guest email, Pickup, `custom.pay_in_store` true, `order_source` `kiosk`, status `C` (confirmed straight away). *Verified by query, 2026-11-18.* Not tested: an order with "Create an account" ticked, and whether `user[telephone]` is stored.

## Shipping unavailable
If any orderline has:
- `orderline.product.custom.shipping == 'false'` OR
- `orderline.product.custom.shipping_unavailable`

**A missing Product definition turns `false` into a blocking string.** On a child with no Product definition for `shipping_unavailable`, imported products carried the value as the text `"false"`. Checkout treats any value as set, so one such product in the cart greys out "Deliver to my address" ("Shipping is not available as you have a product that can only be picked up from our store"). Fix: import the shopper24 custom fields kit (or its Product Attributes file; "Product Attributes" on Settings > Custom Fields is the Product object). Once the boolean definition existed, the same products read back `shipping_unavailable: false` (boolean) with no per-product re-save. Platform-level storage, template-level effect. *Verified by query on a client site, 2026-11-17.* Same trap: `22_OPTION_VARIANT_RENDERING.md` § Unset Booleans Export as the String `'false'`.

## Pickup unavailable
If any orderline has:
- `orderline.product.custom.pickup_unavailable`

## Pickup contact phone

- **A pre-filled phone is not a saved phone.** The pickup phone box pre-fills from `user.telephone`, but `cart.telephone` stays blank until the contact form is submitted, so the "Phone Number Required to Checkout" gate still fires for a signed-in user with a saved phone. `admin/checklist/autofill-pickup-phone` = `TRUE` writes it automatically.
- `dont-require-pickup-contact-details` hides the whole contact block. `pickup-phone-not-required` removes only the phone gate. `autofill-pickup-phone` runs inside the contact block, so it does nothing when `dont-require-pickup-contact-details` is `TRUE`. Key table: `50_SHOPPER_TEMPLATE_REFERENCE.md` § 5 (Checkout Policy).
- Known gap: `checkout/pickup-contact-details` keeps `required` on the phone input even when `pickup-phone-not-required` is `TRUE`.
- Known gap: the First and Last Name boxes default to the form value, then the signed-in user's name, with no cart value step. After another part of the checkout re-renders the page, the boxes show the user's own name again instead of the name typed for this order. Every cart field input should default form value, then cart value, then user value, as the phone box already does (`50_SHOPPER_TEMPLATE_REFERENCE.md`). Parent fix candidate. *Verified by reading source, 2026-12-17.*
- Storefront Settings on a child is `/site/setup/storefront`, not `/setup/storefront`.

Template-level (Shopper 24). *Verified by reading source (live shopper24), 2026-10-15.*

## Multi-store pickup: the checkout posts the first public address

Template-level (Shopper 24 `pages/checkout`). *Verified by reading source (live checkout page and shopper24 backup of 2026-10-20), not by query, 2026-10-21.*

- When the cart has no address and pickup is the default, a hidden `cart_update` form posts `website.public_addresses.first.id` on `DOMContentLoaded`.
- The **In-store pickup** radio's hidden form also posts `website.public_addresses.first.id`.
- So on a site with several pickup stores, any script that chooses a different store must re-point those hidden `cart[location_id]` inputs, or it races the parent's own request. A plain `<script>` in `checkout/extra-checkout-code` renders before `section.checkout-page`, so its `DOMContentLoaded` listener registers first.
- **No fixed time locks on a checkout auto-click.** A re-render that lands inside the lock is never corrected. Wait on `document.readyState` and on `.px-live-fragment-loading` clearing (the parent's own kiosk film script does the same), and cap the attempts. Same rule as live re-renders in `50_SHOPPER_TEMPLATE_REFERENCE.md` § 17, *Live `selectors:` re-renders patch the DOM*.

## Switching between pickup and delivery

Template-level (Shopper 24). *Verified live on a demo site, 2026-10-28.*

- The "In-store pickup" and "Deliver to my address" rows are labels whose first labelable descendant is the hidden submit button of a form posting to `/v1/carts/_mine` (`_method=put`, `target=/site/checkout?...`, `data-px-live-reload-selectors=["section.checkout-page"]`). A click anywhere on the row submits that form directly; the radio's own `onchange` never fires from a row click. A script that reacts to the switch must hook the label click, not the radio.
- The switch is one server round trip: the cart PUT plus a full `/site/checkout` render returned for the live reload. Measured 3.0 to 4.2 s with an 8-line cart (`/site/checkout` alone 1.7 to 1.9 s server time). The delay is server-side, not the browser.
- The live reload morphs `section.checkout-page` in place (the section node survives), so do not detect new content by the section being replaced. Detect it by a marker element your script injected (one the server does not render) disappearing. An element inside a refreshed snippet that the server also renders can survive the morph, so its continued presence proves nothing. *Corrected 2026-11-09: this line said to detect new content by any injected element disappearing; the morph can keep server-rendered elements in place (verified live, 2026-11-02).*
- `checkout/extra-checkout-code` is empty on the parent and is the clean child hook for checkout scripts, for example an instant "Loading delivery options..." line and locking payment while the switch runs.
- **It renders once, above `section.checkout-page`, so the live reload never re-injects it.** That makes it a safe host for a checkout engine script: a `MutationObserver` on `body` that re-places the script's injected nodes survived the Rush, Delivery and Color Enhancement reloads. Data the script needs per cart line goes in a **hidden element** inside an AJAX-refreshed hook (`checkout/custom-cart-option`), never a script there. Template-level. *Verified live on a client site, 2026-11-02.*
  - **Conflicting observation, 2026-11-22:** on another site `checkout/extra-checkout-code` was printed inside `section.checkout-page` on `pages/checkout` and re-rendered with every checkout refresh, and its parent content was two kiosk snippet calls (not empty). A child override must keep those calls. Until this is settled, write scripts in this hook so they are safe either way: bind to `px.fragmentsReloaded` and make them idempotent. *Verified by reading source, 2026-11-22; pending confirmation.*
- **A site with one shipping method shows no shipping method picker**; the method appears as a fee line. Checkout scripts must not assume method radios exist. *Verified live on a client site, 2026-11-02.*
- A real speed fix needs the platform (a lighter live-reload target or a faster cart PUT). Pending: core developer.

## Film processing
If not disabled by `admin/checklist/hide-film-order-checkout`, and any orderline has:
- `orderline.product.custom.film_processing`

## Digital-only detection (if enabled)
If `admin/checklist/digital-only-delivery == 'TRUE'` and cart non-empty:
- All orderlines must have `chosen_variants['version']`
- All must equal `digital-only`
Then checkout:
- Ignores shipping
- Applies hidden public/system address
- Shows digital delivery state

## Tax model: US-style checkout tax vs European VAT expectations

Pixfizz uses a **US-style tax-at-checkout model**: tax is calculated and added at checkout, not included in displayed prices.

For European stores, this creates a UX mismatch — customers expect VAT-inclusive pricing (the price shown is the price paid). This is a known platform-level structural difference.

Current workarounds:
- **VAT exemption** (e.g. cross-border orders to Switzerland): apply an automatic discount as a negative fee to remove the VAT that was added at checkout. The storefront price remains unchanged.
- **Postal code-based tax rules** are managed via a CSV file that maps postal code ranges or prefixes to tax rates. Complex postal code formats (multi-region countries like France) require range or prefix matching logic in the CSV.

### Tax CSV format

The tax CSV has a single header row, then one row per rule. Header:

	country,region/state,zipcode,city,tax%

Rules are matched against the shopper's shipping address. Specificity stacks:
- Country + state: applies anywhere in that state.
- Country + state + zip: applies when state and zip both match.
- Country + state + zip + city: applies when state, zip, and city all match.

This only applies when product prices are NOT tax-inclusive. If prices already
include tax, no rules are needed and the price shown is the price paid. When
prices exclude tax, the matched rate is added on top of the orderlines at cart and
checkout. A customer-facing help article exists ("Setting Up Taxes").

**Tax rates take up to 6 decimals (from 2026-11-17).** Before that the rate was rounded at the
database level to two decimals, so a state rate of 8.238% was stored as 8.24% and orders drifted
a cent or more from a production or POS system that uses the exact rate. Enter the exact rate;
do not round it. Platform-level. *Confirmed by Pixfizz, 2026-11-17.*

Flag this to clients during onboarding if they are European and expect tax-inclusive display prices.

The Taxes screen is `admin.pixfizz.com/site/<site>/admin/taxes/index` (`/admin/taxes` is a 404); menu Shipping > Taxes. It has only an Import CSV form. *Verified live, read-only, 2026-11-24.*

### There are no tax-exempt products

**Tax applies to every product in the cart; a single product cannot be marked tax-exempt.** Tax is
matched by address against the tax CSV and added to the orderlines; there is no per-product exemption
flag. This bites hardest on **gift certificates and gift vouchers**, which are taxed when bought and
then taxed again on whatever they are redeemed against, so a customer who buys a voucher online and
redeems it in store pays tax twice.

- The only workaround seen is an **automatic discount** that matches the voucher product and deducts
  the tax amount back off the cart total. Pixfizz does not recommend it: automatic discounts act on
  the cart total rather than the line
  (`30_PRICING_ENGINE.md` § Automatic Discounts), so it does not make the line itself exempt.
- Proper support is **not built and is not scheduled**.
- Do not promise a lab tax-exempt products or untaxed gift certificates. Say it is not supported.

Platform-level (Pixfizz CMS). *Confirmed by Pixfizz,
2026-12-07. A `tax_exempt` field is referenced in `18_ADMIN_NAVIGATION.md`; what it covers is
**pending confirmation** and it is not a per-product exemption as far as this call established.*

## Test checkout as a stranger, not as yourself

**An admin account with a saved address will not reproduce a first-time customer's checkout.** A
required shipping field that blocks a new customer passes silently for anyone whose address is
already stored, because the stored address fills it. On one lab's site a required Province/State
field stopped first-time customers from completing checkout and the lab owner only found it by
watching a real customer fail; his own admin test orders had always worked.

Launch and bug-check rule: run the checkout in a clean browser profile as a guest, or as a newly
created account with no saved address, before calling a checkout working. *Reported by a lab,
10 Dec 2026. The cause of that Province field being required is **pending confirmation**.*

## Guest checkout: configurable fields

Guest checkout supports the following configuration:
- **Billing address**: can be set as mandatory
- **Customer ID field**: optional — can be added as an optional field (relevant for in-store or lab-account workflows)
- **Registration toggle**: controls whether the guest is offered account registration at checkout

These are checkout configuration options, not hardcoded behaviour.

**Guest contact fields are checked in the browser only.** The Shopper 24 `pages/checkout` guest form (`user_registration` with `user[guest]=true`) marks Email with the HTML `required` attribute and nothing more; Phone renders only when `admin/checklist/require-telephone-registration` = `TRUE`. Template-level. *Verified by reading source (shopper24 backup), 2026-10-20.* The platform has been seen to accept a guest with no email and no phone. Platform-level. *Confirmed by Pixfizz, 2026-10-21; not verified by query.* Until the core developer confirms otherwise, treat guest contact requirements as unenforced server-side: a script or a bot that skips the browser form can create a guest with neither.

**No guest checkout for film orders.** `pages/checkout` offers the guest option only when `film_order == false`, so a cart holding a film-processing line always needs a signed-in account. Template-level. *Verified by reading source (shopper24 backup), 2026-10-20.*

## Captcha on registration and guest checkout (required)

Account registration and guest checkout step 1 always carry a robot check. It is a platform requirement and is not switched off for one site: without it, a storefront's account creation is flooded with bot accounts straight away. *Confirmed by Pixfizz, 2026-11-27.* The in-store kiosk can hide the widget with `kiosk-remove-captcha`, but the server still checks it (see Kiosk mode, Walk-in kiosk checkout).

- **Which captcha shows.** A site with reCAPTCHA keys set up shows Google reCAPTCHA. A site without them, or whose keys were cleared, falls back to the default hCaptcha (`form.recaptcha` in `50_LIQUID_REFERENCE.md`). A script that looks for `.h-captcha` finds nothing on a reCAPTCHA site. *Confirmed by Pixfizz, 2026-11-27.*
- **reCAPTCHA keys are tied to domains.** The key pair is created in the lab's Google reCAPTCHA admin console and lists the domains it may run on. Every live domain the store answers on must be in that list: the custom domain (and each country domain, if the store has several), plus `yoursite.pixfizz.com` if shoppers can still reach it. A domain missing from the list makes the widget fail, and nobody can register or check out as a guest on that domain.
- **Moving a store to its own domain breaks reCAPTCHA until the key is updated.** Add the new domain to the key in Google before, or on the day of, the domain switch (`80_ONBOARDING.md` pre-launch checklist). If it has already broken, the quick fix is to ask Pixfizz support to clear the reCAPTCHA keys (only Pixfizz can set or clear them) so the site falls back to hCaptcha, then put reCAPTCHA back once the domains are added. *Confirmed by Pixfizz, 2026-11-27.*
- **Customers say the captcha is hard.** Removing it is not an option. Google reCAPTCHA offers key types that challenge less often (the invisible badge and score-based keys); whether the platform accepts those key types has not been verified.
- **Testing.** A captcha cannot be completed by an automated test or an AI assistant. A change to registration or the guest checkout address step is verified by a person loading the page, or with a signed-in test account.

## Restricting checkout to approved users on a child site

`admin/checklist/disable-user-registration` = `TRUE` **is not a gate on its own**: it hides only the New Customer column on `/site/login`. The registration forms in `account/login-form`, `checkout/login-form` and the anonymous checkout step still render. Template-level (Shopper 24). *Verified by reading source (shopper24 backup), 2026-10-20.*

To let only approved accounts check out (a trade or wholesale catalog site), override `checkout/extra-checkout-code` on the child (empty on the parent, rendered at the top of `pages/checkout`) with a block that hides `.checkout-page` and shows a sign-in notice unless the user carries an agreed category (`user.category == '<category>'`) or `user.is_admin`. Signed-out visitors and users without the category see the notice; a user with the category gets the full checkout. Combine it with `guest-checkout` = `FALSE` and `disable-user-registration` = `TRUE`. Site-level pattern. *Verified live on a supplier child site, 2026-10-20.* It is a display gate in the page, not a server-side permission.

- **Where the category is set.** The admin New User form (`/admin/users/new`) has only Email, Password, First Name and Last Name. Category, Telephone and the Admin box are on the user edit page (`/admin/users/<id>`), which also has **Send signup email** and **Log in as user**. Platform-level. *Seen in an admin screenshot, 2026-10-20.*
- **Use an existing parent key.** A child site can only override snippets that exist on the parent, so the gate goes in `checkout/extra-checkout-code`, not a new snippet path (`52_SNIPPET_INVENTORY.md` § Creating a New Snippet).

## Payment method selection and labels

**Which method is selected by default.** The default selected payment method is resolved in two layers:
- A URL parameter takes priority: `request.params['payment-method']`. If present and valid, it persists the customer's selection across page reloads.
- Each payment row's radio is `name="target"` with value `/site/<page>?payment-method=<id>`, and the selected method is read from `request.params`. A site cannot add a new server-side payment method from Liquid; one site added a client-side row that reuses the cash-on-delivery panel through `checkout/extra-checkout-code`. Template-level (Shopper 24). *Verified by query, 2026-11-26.*
- Weight-based delivery reads the template's `<weight>` element, not the product weight field (`19_XML_TEMPLATE_REFERENCE.md`).
- If no valid method is set via URL, the system falls back to the **first entry** in the `checkout/available-payment-methods` snippet.

So the effective default is determined by the **ordering** in `checkout/available-payment-methods`. To change the default, reorder that snippet - do not modify the `site/checkout` file.

The payment-method radio selector only renders when **more than one** method is enabled. With a single enabled method it is auto-selected and the selector is hidden.

**Payment heading with no methods under it** means the split of `checkout/available-payment-methods` kept a trailing carriage return on every name (CRLF snippet, LF page). Fixed on the parent 2026-10-13 by stripping each item; see `50_SHOPPER_TEMPLATE_REFERENCE.md` § 17, *Splitting snippet output on a captured newline*. *Verified by query, 2026-10-13.*

**Invoice is not a general method.** `admin/checklist/confirm-with-invoice` offers Invoice only to users whose `user.category` is `invoice` (and as the only method to Pro Portal users); orders placed with it land in Pending unless Auto Confirm Orders is on. Detail: `50_SHOPPER_TEMPLATE_REFERENCE.md` § 5 (Checkout Policy). *Verified by reading source, 2026-10-14.*

**A method in a child override of `checkout/available-payment-methods` is only a candidate.** `pages/checkout` still applies each method's own enable condition. A site that listed `confirm-with-invoice` as the only method for some countries ended up with no payment method at all there, because its customers are not `invoice` users. Before listing a method in that override, read its enable condition in `pages/checkout`. *Verified by reading source and read-back on a customer site, 2026-11-25; live checkout not yet tested.*

**Offering bank transfer to everyone, with no platform change.** Cash on delivery (`checkout/cashondelivery`) and Invoice (`checkout/confirm_order_invoice`) use the same mechanism: a cart update form posting to `/site/payment_success?manual_order=e`, differing only in `cart[custom][pay_in_store]` (`true` or `invoice`). Only the checkout page limits Invoice to `user.category == 'invoice'`. So with cash on delivery switched on, a child override of `checkout/cashondelivery` can render one button per manual method with `name="cart[custom][pay_in_store]"` and value `true` or `invoice`, chosen by `cart.address.country.code`; rename the method row through its translation (see Renaming a payment method label). Template-level (Shopper 24). *Verified by reading source and live, 2026-11-22.* Before asking for a platform change, check whether the existing manual-order form can carry the variant.

**Renaming a payment method label.** Payment method display labels (e.g. "Cash on Delivery") are set via the admin **Translations** system, not a dedicated config field. To rename a method - for example "Cash on Delivery" to "In House Billing" - edit the translation string for that label. See `18_ADMIN_NAVIGATION.md` section Built-in Translation Support.

## Extra fees and the VAT tax base — real defect

**Applies to VAT sites only.** Verified by reading source (`pages/checkout`, Shopper parent
backup of 2026-09-09, lines 447-451).

Every Extra Fee carries a **Taxable** checkbox in Main Admin -> Shipping -> Extra Fees, set
per fee and per site (see `30_PRICING_ENGINE.md`). The Shopper checkout page ignores it.

```liquid
{% assign total_fees = 0 %}
{% for fee in cart.extra_fees %}
	{% assign total_fees = total_fees | plus: fee.amount %}
{% endfor %}
{% assign taxable_total = cart.orderlines_total | plus: total_fees %}
```

This sums **every** extra fee into the tax base with no reference to the per-fee Taxable
checkbox — and it could not honour the checkbox if it tried: the template is only handed
`fee.name`, `fee.amount` and `fee.code`. There is no `fee.taxable` to test.

**Scope.** The block sits inside the `vat-active == 'TRUE'` branch. **US sales-tax sites are
unaffected** — they display the platform's `cart.tax` directly rather than computing a taxable
total in the template.

**Contained fix:** exclude the specific fee by its `code` while accumulating `total_fees`.
`fee.code` is available, so this needs no platform change. It is per-fee rather than general,
which is the trade for keeping the edit small on a page shared by every child site.

**Open question, one live test settles it — not verified:** whether the Taxable checkbox
reaches `cart.tax` server-side on a US sales-tax site. Reading the template cannot answer it,
because that calculation is server-side. Put a non-taxable fee on a test cart on a US site and
confirm `cart.tax` does not move.

Until that is answered: do not enable a fee that must not be taxed on a VAT site, and do not
tell a client the checkbox changes what the shopper sees at checkout.

## Kiosk Sessions — Logout, Carts and Unfinished Orders

- **Checkout is one page.** A customer who is not logged in first sees a login-or-guest block, which makes it feel like two steps; a logged-in customer goes straight to contact details and **Confirm Order**.
- **Only Confirm Order turns the cart into an order.** Until it is pressed, everything the customer did is a saved project, not an order. A customer who fills in details and walks away has placed nothing.
- **The order notes field autosaves.** A separate Save button next to it adds nothing and is a suspected cause of customers believing they have ordered. *Suspected, not observed.*
- **Kiosk auto-logout fires only from the thank-you page**, about 10 seconds after a completed order. If anyone presses Home before that, the logout never happens and the session, cart included, carries over to the next customer. The post-order Home button does not clear the cart.
- **The kiosk app's idle timeout is the only other logout** (`18_ADMIN_NAVIGATION.md` § Pixfizz Kiosk App).
- **Recovering an unfinished or guest order:** every cart is saved immediately under **Orders → Projects**, guest or registered, so the customer's photos and design can be retrieved even when no order was placed. Abandoned Carts shows the same thing about an hour later. A guest record and a registered record with the same email can coexist and can be merged manually from the customer record; automatic merging is not on every site yet.
- **Kiosk card payment can be switched off per site** while keeping the payment tile, which then shows a custom *please pay at the counter* message. Use this when card entry on a shared kiosk is a problem.
- **Card details on a kiosk are entered in the payment provider's own hosted window**; Pixfizz never stores card numbers. A card appearing prefilled for the next customer is browser or payment-provider autofill, not Pixfizz storage. *Confirmed by Pixfizz as his understanding; not verified.*

*Stated and demonstrated live on a client call, 2026-09-24, except where marked.*

## Pay in Store maximum cart total (`max-cart-total-pay-in-store`)

Template-level (Shopper 24, `pages/checkout`). The standard checkout gained a Pay in Store limit between 2026-09-28 and 2026-09-30 (*verified by comparing the live parent page by content hash, 2026-09-30*). It replaces an older forked checkout page that hard-coded the limit and that should be retired wherever it survives.

As designed and pasted (*verified by reading source; live behavior above and below the limit, in normal and kiosk mode, not yet verified*):

- `admin/checklist/max-cart-total-pay-in-store` holds a **number only**. It is coerced with `| plus: 0`; anything that coerces to `0` (a currency symbol, a label) leaves the gate off rather than hiding Pay in Store on every cart.
- **Inclusive boundary.** With `15.0`, Pay in Store shows at a total of exactly 15.00 and hides at 15.01.
- **Blank or missing disables the limit**, so sites that never set it see no change.
- It compares `cart.total`, which on a Pay in Store cart (public address, so no shipping) is what the customer hands over: extra fees, rush, tax and discounts included.

```liquid
if enable_pay_in_store and pay_in_store_threshold != blank
    assign pay_in_store_max = pay_in_store_threshold | plus: 0
    assign pay_in_store_cart_total = cart.total | round: 2
    if pay_in_store_max > 0 and pay_in_store_cart_total > pay_in_store_max
        assign enable_pay_in_store = false
    endif
endif
```

**Rule: payment availability is decided once, in the `{% liquid %}` resolution block, never in the render.** The checkout builds `available_payment_methods` from the `enable_*` flags and clears `selected_payment_method` when the requested method is not in the list, so gating `enable_pay_in_store` there cascades to the method count, the selector, the default selection, the `?payment-method=` URL parameter and the Confirm Order button, in kiosk and normal mode alike. The old fork gated only the radio label inside `{% if payment_method_count > 1 %}`, so with Pay in Store as the only method (the usual kiosk set-up) the limit did nothing, and with two or more methods the URL parameter still selected it.

**Rush field differs between the two pages.** In special-rush mode the standard checkout writes `cart[custom][rush_option]` with `none` / `standard` / `sameday`; the old fork wrote `cart[custom][rush_sameday]`. Check fulfillment, reports and OrderHub views that read the old field before moving a site off the fork. *Verified by reading source, 2026-09-10.*

**Three-way rush and its labels.** With `checkout-rush` and `checkout-rush-special` both `TRUE`, the choice writes `rush_option` = `none` | `standard` | `sameday`, labelled by `checkout/no-rush-button`, `checkout/rush-button` and `checkout/rush-button2`; `checkout/rush-disclaimer` shows only for `sameday`. Charge each speed with its own Extra Fee (`30_PRICING_ENGINE.md` § Extra Fees).

**Radio-style rush loses the choice after re-render.** With `checkout-rush-style` blank (radio style), the `standard` and `sameday` radios carry `selected` instead of `checked`, so after the autosubmit re-render no option looks chosen. Use `checkout-rush-style` = `DROPDOWN`, which renders a select and keeps the choice. `pages/confirm` still renders the old single `cart[custom][rush]` checkbox, which no `rush_option` fee reads. Template-level (Shopper 24). *Verified by reading source, 2026-10-10.*

**`checkout/rush-button2` always renders.** The checkout renders the second rush choice (button or dropdown option) even when the snippet is empty, so there is no way to offer only one rush choice. *Verified by reading source (`pages/checkout`), 2026-09-30.*

## Payment Gateway Notes

- **Where the gateway is set.** The gateway a site uses is set in Super Admin, website form, "Payment Gateway > Gateway" (`/site/<site>/superadmin/websites/website_form/<website id>`, select `website[gateway]`). There is no payment screen in the normal site admin. Options on 2026-11-17: authorizedotnet, authorizedotnet_accept, braintree, bridgepay, cardpointe, clover, doku, gaatee, generic, gopay, gpwebpay, hit_pay, ipay88, klarna, multisafepay, ogone, paybycash, payfast, paypal, paytabs, paytrail, payu, payu_latam, payu_money, payway, sagepay, sbm, square, square_sandbox, stripe, telerom, vcs, veritrans, wompi, worldpay. A merchant whose bank or gateway is not in the list needs a new platform integration. Platform-level. *Verified by reading the admin page, 2026-11-17.*
- **`admin/checklist/payment-gateway` must be lowercase.** It has on-page forms for `stripe`, `square`, `authorizedotnet`, `braintree`, `bridgepay` and `paypal`; anything else is `other` and goes through the platform `cart_payment` redirect (in use for payu_latam and hit_pay on client sites). Any non-blank value turns on the credit card method, but the form is chosen with `payment_gateway == 'stripe'` (case-sensitive, no strip or downcase), so `Stripe` gives a checkout with the card method selected and no card form at all ("no payment method showing"). Template-level (Shopper 24). *Verified by reading source (`pages/checkout`, shopper24 backup 2026-11-02) and on a client site, 2026-11-19.* Whether every redirect gateway works through `other` is not verified.
- **Old Stripe child overrides break card checkout.** Children cloned from an old Shopper template can still carry overrides of `checkout/stripe-checkout` and `checkout/stripe-checkout-new` (old Card Element flow: `createPaymentMethod` + `confirmCardPayment` + `POST /cart/payment`). They override the current parent version (Payment Element + `confirmPayment`) and the card checkout does not complete. Fix: delete the child overrides so the parent applies. Launch or support check for any Shopper 24 child with card payments: list child overrides under `checkout/` and read `payment-gateway`; any `checkout/*-checkout` override older than the parent is suspect. Stripe success and cancel URLs (Super Admin website form) should use the live custom domain, not the `<sub>.pixfizz.com` host. Template-level. *Verified on a client site, 2026-11-19.*
- **Missing payment button with a working gateway: check shipping first.** A child with a filled off-site gateway showed Delivery and the shipping address but no shipping choice and no Proceed to Payment, because Shipping Services and Addresses were both empty. See § A Bare Child Site Shows No Delivery or Payment Until Four Things Hold. *Verified by reading the admin, 2026-11-19;* the payment step appearing after a service is added is not verified.
- **PayFast sends a signature (from 2026-11-18).** Until then the platform sent no signature in the PayFast payment request, so a merchant who turned on PayFast's "Require signature" setting got "Bad request, signature required" (or a 404) on Pay now and could not take payment. The platform now signs each request. A PayFast merchant who disabled the setting as a workaround can turn it back on. Platform-level. *Confirmed by Pixfizz on support ticket #1337, 2026-11-18.*
- **BridgePay:** the TokenPay.js widget's ZIP field (used for AVS) is now enabled for all Shopper 24 sites. *Confirmed by Pixfizz, 2026-09-21.*
- **Stripe on dark sites:** `checkout/stripe-checkout` mounts the Stripe Payment Element with no `appearance`, so Stripe draws its light default (dark labels) inside its own iframe, and site CSS cannot reach it. Template-level (Shopper 24). *Verified by reading source (shopper24 backup), 2026-10-02.* Per-site fix with no parent change: override `checkout/extra-checkout-code` with a script that calls `stripeElements.update({ appearance: { theme: 'night', variables: { ... } } })` on the `px-stripe-form` element. Site-specific. *Live on a dark child site, confirmed by Pixfizz, 2026-10-22.* Every dark-themed Shopper site needs it. Candidate parent change (not made): let `checkout/stripe-checkout` read an appearance from a snippet.
- **Authorize.net and AVS:** Pixfizz passes the order address to Authorize.net, which uses it for the address verification (AVS) check. Platform-level. *Confirmed by Pixfizz, 2026-10-22.* Whether that is the shipping or the billing address, and so whether AVS can reject a card because the order ships to an address other than the cardholder's, is not confirmed (support's explanation, not the developer's).
- **PayU:** the success and failure webhook URLs are set in PayU admin → Developers → Webhooks and must be repointed by hand after any domain change, or order confirmations fail silently. *Stated on a client call, 2026-09-22.*
- **PayU keys set in Super Admin but ignored at checkout (child store).** Set the payment gateway to `other` in the site's Storefront Settings (`/site/setup/storefront`, admin only), so the checkout uses the platform redirect described above. *Stated in a support answer, 2026-12-14; not verified by query.*

## New checkout UI on dark sites (`checkout/ncu-assets`)

Template-level (Shopper 24, `checkout/ncu-assets` 1.0.1). *Observed live on a dark client site, 2026-11-03.*

- The new checkout UI hard-codes light colors outside its own variables: `.pxn-store.pxn-on` background `#fff`, `.pxn-store:hover` `#f8f9fa`, `.pxn-pill` background `#fff`, and `--pxn-line` `#dee2e6`. On a dark site that gives a white store row holding dark site inputs, white shipping speed pills with near-invisible text, and an invisible "Shipping speed" heading and unselected store name (they inherit the light `--pxn-fg` `#212529`).
- **Site fix:** in the site's `style/custom.css`, remap the `.pxn` variables plus those four rules, scoped `html body .pxn...`, which beats the parent's single-class selectors. Walk the whole checkout after the change (`50_SHOPPER_TEMPLATE_REFERENCE.md` § 18.2).
- Candidate parent change for the next version (not made): put every color behind a `--pxn-*` variable (store-on background, hover, pill background), so a dark site only overrides variables.

## A Bare Child Site Shows No Delivery or Payment Until Four Things Hold

Template-level (Shopper 24). Read from `pages/checkout` in the parent backup and proved on a test child site, 2026-09-25. After the address step the checkout shows **nothing**, with no delivery options, no payment section and no error, until all four hold:

1. A shipping service exists (Admin → Shipping → Shipping Services).
2. **Its Price Formula is not empty.** With an empty formula the service is not offered to the cart; `0` makes it a free option. *Verified live: empty gives no radio, `0` gives a radio.*
3. `admin/checklist/display-shipping-options` = `TRUE` for ship-to-address carts. The parent ships it empty, so the shipping radios never render and `can_check_out` stays false while `cart.shipping_option` is nil. Alternative: `pickup-in-store` = `TRUE` plus a public pickup address, which takes the pickup branch instead.
4. A payment method. For a test order with no card, `pay-in-store` or `cash-on-delivery` = `TRUE`. The payment section sits inside `{% if can_check_out %}`.

On a child site, set the checklist keys with **Override Snippet** on the parent's key ("Add Snippet" opens the Override Snippet picker). The new override starts with an empty body.

## Changelog
- 2026-02-26: Initial checkout policy content.
- 2026-04-23: Added tax model note (US-style vs European VAT, postal code CSV, automatic discount workaround). Added guest checkout configurable fields note.
- 2026-06-01: Added tax CSV format and matching specificity.
- 2026-06-26: Added payment method selection (URL param priority, then first entry in checkout/available-payment-methods; radio only renders for 2+ methods) and label renaming via Translations.
- 2026-09-09: Added the extra-fee VAT tax base defect — `pages/checkout` sums every extra fee into `taxable_total` with no reference to the per-fee Taxable checkbox, and the template is only given `fee.name`, `fee.amount` and `fee.code` so there is no `fee.taxable` to test; contained fix is exclusion by fee code, the block is inside the `vat-active == 'TRUE'` branch so US sales-tax sites are unaffected, and whether the checkbox reaches `cart.tax` server-side on a US site is still open.
- 2026-09-24: Added Kiosk Sessions (one-page checkout, Confirm Order is the only conversion, thank-you-page logout, guest recovery from Orders → Projects, per-site kiosk card payment switch-off) and Payment Gateway Notes (BridgePay ZIP field, PayU webhooks after a domain change).
- 2026-09-29: Added the four conditions a bare child site needs before checkout shows delivery and payment.
- 2026-10-06: Kiosk mode: carts are per domain. Added Kiosk associate tip (gates, fields, fee precedence, stale-mode fix, dead CSS selector fix, Order definitions as an install step). Added Pay in Store maximum cart total (number only, inclusive, blank disables, decided in the resolution block), the `rush_option` vs `rush_sameday` field difference, and `checkout/rush-button2` always rendering.
- 2026-10-17: New Pickup contact phone section (pre-filled is not saved, `pickup-phone-not-required` vs `dont-require-pickup-contact-details` vs `autofill-pickup-phone`, `required` gap, `/site/setup/storefront`). Rush: three-way labels and disclaimer, radio style loses the choice (use `checkout-rush-style` = `DROPDOWN`), `pages/confirm` old rush checkbox. Payment: empty method list after a page save (CRLF, fixed 2026-10-13), Invoice offered only to `invoice` users.
- 2026-10-22: Guest checkout: contact fields are browser-side only (server acceptance stated, not verified), no guest checkout for film orders. New sections: Restricting checkout to approved users on a child site (`disable-user-registration` only hides the New Customer column, gate via `checkout/extra-checkout-code` and `user.category`, where Category is set) and Multi-store pickup (checkout posts the first public address, re-point `cart[location_id]`, no time locks). Payment Gateway Notes: Stripe Payment Element on dark sites. Payment Gateway Notes: Authorize.net receives the order address for AVS (which address not confirmed).
- 2026-10-29: New section: switching between pickup and delivery (label click submits the cart PUT form, 3 to 4 s server round trip, live reload morphs in place, `checkout/extra-checkout-code` hook).
- 2026-11-09: Kiosk mode: the kiosk reset leaves the prints page `sessionStorage` state behind (fix pending); Kiosk UI checkout (hidden `cart[location_id]`, single pickup option, late `kiosk-ui` class, wrong signed-out summary copy). Switching between pickup and delivery: CORRECTED reload detection (only a script-only marker is a reliable signal); `checkout/extra-checkout-code` renders once and hosts checkout engine scripts; one shipping method shows no picker. New section: New checkout UI on dark sites (`checkout/ncu-assets` hard-coded light colors, scoped override, parent follow-up).
- 2026-11-20: Tax rates take up to 6 decimals (was rounded to 2). Payment gateway notes: PayFast now sends a signature.
- 2026-11-21: Kiosk mode: new Walk-in kiosk checkout subsection (gates, kiosk host equals main domain, `ncu-on` on kiosk hosts, reCAPTCHA and `kiosk-remove-captcha` server check, `kiosk-pay-in-store-only` on non-kiosk hosts, walk-in order shape). Shipping unavailable: missing Product definition stores `"false"` as a blocking string. Payment Gateway Notes: gateway set in Super Admin with the full list, `payment-gateway` key lowercase and `other` redirect, old Stripe child overrides, missing payment button means check shipping first.
- 2026-11-27: New section Captcha on registration and guest checkout (required; reCAPTCHA keys must list every live domain, hCaptcha fallback, domain switch). Payment method selection: a method in `checkout/available-payment-methods` is only a candidate, bank transfer for everyone through the cash on delivery form, payment rows come from `request.params` (no server-side method from Liquid), weight-based delivery reads the template `<weight>`. Tax CSV: Taxes screen route. `checkout/extra-checkout-code`: conflicting observation on where it renders (pending confirmation).
- 2026-12-11: Tax model: new § There are no tax-exempt products (gift certificates taxed twice, the automatic-discount hack, not built and not scheduled, `tax_exempt` pending confirmation). New § Test checkout as a stranger, not as yourself (a stored admin address masks a required shipping field).
- 2026-12-21: Pickup contact: names fall back to the signed-in user after a re-render (known gap). Payment Gateway Notes: PayU keys ignored on a child store, set the gateway to `other` in Storefront Settings.
