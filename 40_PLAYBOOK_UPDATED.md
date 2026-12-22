# 40 --- Playbook

**Authority Scope:** Operational reasoning and troubleshooting guidance.

*Last updated: 2026-12-21*

------------------------------------------------------------------------

# Pixfizz CMS + Shopper Playbook

## Guest Checkout UX Pitfall

Customers frequently assume guest checkout creates a login account.

Important truths:

-   Guest checkout creates a **guest user record**
-   Guest users **cannot login**
-   Guest users **cannot reset passwords**
-   Admins must **merge the guest user into a registered user** if login
    access is required

Recommended UX pattern:

Explain clearly:

> Placed an order as a guest?\
> Guest checkout does not create a login account.\
> You can create one using the same email address.

**Closing self-registration has two forms to close.** A site that switched to "request an account" still received an order from a self-created account: the login page was closed but a second create-account form at checkout was still open. When a site stops self-registration, test as a new customer on both the login page and checkout. *From support ticket #1327, 2026-11-17.*

------------------------------------------------------------------------

## Rendering Project Images in Email

Email templates run **outside the storefront session**.

Because of this, project previews must use the **share code**.

Correct pattern:

``` liquid
https://{{ website.hostname }}{{ orderline.project | preview_url: height: 300, share: orderline.project.share_code }}
```

Without the `share:` parameter the preview may fail to load.

------------------------------------------------------------------------

## Orderline Image Fallback Pattern

Email order summaries should use this pattern:

``` liquid
{% if orderline.project %}
project preview
{% else %}
product image
{% endif %}
```

Reason:

-   Design products → project preview
-   Static products → product image

This ensures all cart items render correctly in email notifications.

------------------------------------------------------------------------

## Debug Output on the Live Checkout Shows Only for Debug Accounts

Lines such as "do not require details: FALSE custom logic:" above Shipping Service, and a peach box listing `address` / `shipping_option` / `telephone` / `can_check_out`, appear only for user accounts tagged `debug` (often left on an admin's own login after troubleshooting). Customers do not see them. Before treating it as a template fault, load the checkout signed in as a regular account. *From support ticket #1313, 2026-11-17.*

## Debugging Principle

When troubleshooting Pixfizz storefront issues:

1.  Determine if the behavior is **CMS**, **Shopper**, or
    **site-specific**.
2.  Verify object truth (cart, orderlines, variants).
3.  Check snippet rendering logic.
4.  Only then debug JS behavior.

This prevents chasing UI bugs caused by data-layer misunderstandings.

------------------------------------------------------------------------

## `style onload` Pitfall — Placement Outside `<script>` is Mandatory

When using the `{% capture %}` + `<style onload>` pattern, the blocks
**must sit outside any `<script>` tag**.

Placing a `{% capture %}` block or a `<style>` tag inside a `<script>`
block causes a JS syntax error and silently breaks all JavaScript on the
page — including unrelated logic like country switching, postcode lookup,
and unit number validation.

Symptom: everything JS-dependent on the page stops working at once.

Correct structure:

``` liquid
{% comment %} OUTSIDE the script tag: {% endcomment %}
{% capture my_init %}
(function() { ... })();
{% endcapture %}
<style onload="{{ my_init | escape }}"></style>

<script>
document.addEventListener('DOMContentLoaded', function() {	
{% comment %} Other once-only logic here {% endcomment %}
});
</script>
```

------------------------------------------------------------------------

## JS Not Re-Running After Delivery Option Switch

Symptom: a snippet renders correctly on first load but stops working
(dropdowns not populated, fields not shown/hidden) after the user
switches between pickup and delivery options, without a manual browser
refresh.

Cause: the checkout page uses `async: true` with a selector that
re-injects a section of the DOM. `<script>` tags inside re-injected
HTML do not re-execute.

Fix: use the `style onload` pattern (see `01_CODE_GOVERNANCE`) with a
direct init call at the end of the IIFE. Do not rely on
`DOMContentLoaded` or `px.fragmentsReloaded` event listeners alone —
they are insufficient for this case.

## Page Shows Only Header and Footer: An Inline Script Closed With `<\/script>`

**Symptom:** After adding an inline script to a snippet or a Pages entry (often the homepage), the page shows the header and footer and nothing in between. The console shows "Uncaught SyntaxError: Unexpected token '<'". A check that fetches the HTML and looks for the content still passes.

**Cause:** The script was saved ending in `<\/script>` instead of `</script>`. Snippet and page content is HTML, and `<\/script>` is the JavaScript-string escape: it does not close a script element in HTML, so the browser reads everything up to the next real `</script>` as script text and the page sections end up inside one script element. It usually comes from content built as a JavaScript or JSON string and pasted into admin without unescaping. Platform-level. *Verified on live pages, 2026-11-25.*

**Rule:**
- `<\/script>` is only valid inside a JavaScript string that is itself inside a script block. Never use it to close an inline script in Liquid or HTML.
- Before saving a snippet that contains inline script, search it for `<\/script>`. (When the admin edit page shows `<\/script>` inside its `const content = "..."` source, that is the page's own escaping: see `61_PIXFIZZ_API.md`.)
- After the save, load the live page and assert in the rendered DOM (not the HTML string) that the expected content exists, for example the H1 and `document.querySelectorAll('<section selector>').length`.

---

## `style onload` Firing Once Then Stopping — `onload = null` Anti-Pattern

Symptom: a snippet works correctly on first page load but stops responding after delivery option switches or AJAX re-injection — identical to the missing `style onload` problem.

Cause: the `style onload` wrapper was written as:
```liquid
{% capture init_script %}
(styleElement => {
	styleElement.onload = null;
	// ... logic ...
})(this);
{% endcapture %}
<style onload="{{ init_script | escape }}"></style>
```

Setting `styleElement.onload = null` inside the handler cancels all future firings after the first. The browser treats it as a one-shot event.

Fix: remove the arrow function wrapper and `onload = null` entirely. Use a plain IIFE instead:
```liquid
{% capture init_script %}
(function() {
	// ... logic ...
})();
{% endcapture %}
<style onload="{{ init_script | escape }}"></style>
```

**The opposite case: an auto-submit can fire twice.** A hidden `cart_update` form auto-clicked from `<style onload>` inside `section.checkout-page` fired twice for one change, because the section re-renders more than once. Any auto-submit there needs a per-cart attempt cap (for example a `sessionStorage` key per cart id), never an unguarded click. *Verified by query, 2026-10-13.*

## Nested Forms Pitfall — Checkout Page

The Shopper checkout page wraps everything in an outer `cart_update` form. Any `address_create` or `address_update` form nested inside it is silently dropped by the browser — the browser only processes the outermost form on submit, so Save buttons inside nested address forms are unresponsive with no visible error.

Symptom: an address form Save button does nothing; no network request fires.

Fix: replace inline address forms with redirect links to standalone address pages (`account-address-new`, `account-address-edit`, or a Custom Type instance such as `checkout-address-edit`). Do not attempt to embed address forms inside the checkout page.

------------------------------------------------------------------------

## Editor Iframe — CSS Isolation

The editor runs inside an iframe. Storefront CSS delivered via the
`style/custom.css` page does NOT reach inside it, so targeting `.px-header`,
`.px-cart-button`, or other `px-*` classes from storefront CSS has no effect.

Editor styling IS possible, just not from storefront CSS. Use one of:
- the Custom CSS field in the Design Tool Configuration, or
- the `editor.css` page (Full Pixfizz / Shopper), or
- the `shopify/custom-styles` snippet (Shopify integration).

See `17_DESIGN_TOOL.md` "Editor CSS Customization" for techniques. Note that
JS-driven label/content changes inside the editor still cannot be overridden with
CSS alone.

------------------------------------------------------------------------

### Identifying if a Site Uses the Shopper Template

Child sites that inherit from Shopper do not expose the CMS pages list — you cannot identify Shopper by looking for wildcard pages.

The correct method: click the ellipsis icon (`···`) at the bottom of the Pixfizz admin sidebar. In the modal that appears, check the "Source Websites" section. If it lists `shopper24.pixfizz.com` with label `cms`, the site is a Shopper child site.
---

## CSS Snippet Logs — First Diagnostic Step for Styling Regressions

CSS snippet change logs are available in the admin and record every change made to a snippet. When a client reports an unexpected styling regression (fonts changed, layout broken, colours wrong), reviewing the CSS snippet log is the correct first diagnostic step — not guessing or inspecting code.

Minor CSS errors (a misplaced `{`, a missing `;`) can cause all subsequent rules in the stylesheet to be silently ignored, producing site-wide styling failures that appear unrelated to the actual error location.

---

## Password Reset: Deprecated Liquid Templates Cause Broken Flow

Password reset pages and email notification templates rely on Liquid templates. These can silently break when Liquid tags or syntax become deprecated.

Failure mode: the user receives a password reset email and clicks the link, but gets stuck — nothing happens, or they land on an error page.

Three things to verify and update when debugging a broken password reset:
1. **Form targets** — the form action must point to the correct endpoint
2. **URL redirections** — the redirect-after-reset path must resolve to a real page
3. **Token validation conditions** — the Liquid condition checking the reset token must use current syntax

The same deprecation issue can affect email notification templates (order confirmed, password reset, etc.) — any template written against an older Liquid version may contain deprecated tags that need replacing with equivalent current syntax.

---

## Fulfillment Template Failure: Missing DPI Values

A fulfillment template can fail silently if products do not have DPI values set. The artwork generation step requires DPI to calculate output dimensions.

When diagnosing unexplained fulfillment failures or blank/missing production files:
1. Check that the product template has DPI configured
2. If the template was recently edited and failures began immediately after, restore to the last known-good version as a first step

---

## URL Reserved Parameter Word Conflicts — 404 on Collection Pages

Reserved URL parameter words in Pixfizz can conflict with product filtering logic and cause 404 errors on collection or category pages.

Symptom: a product listing page returns 404 for some URL parameters that appear in filters or sort controls, even when the page itself exists and the products are published.

Diagnosis: check whether any URL parameters generated by the filtering or sorting UI use words that are reserved by the platform. Rename or avoid those parameter values. raise with Pixfizz support to confirm the specific reserved word list.

---

## Stripe: Payment Form Locking After Failed Transaction

The Stripe payment form can become locked or unresponsive after a failed card attempt. The customer is unable to retry payment or submit the form again without refreshing the page.

This is a separate issue from the "pending without payment confirmation" problem below. The form locking is a front-end behavior — the payment UI freezes after the first failed attempt.

When encountered:
- Ask the customer to hard-refresh the page and retry
- Check browser console for JS errors from the Stripe integration
- raise with Pixfizz support for investigation if reproducible

Root cause unconfirmed. Observed on a client site (April 2026) and discussed in the April 27 standup call.

---

## Stripe: Orders Reaching Pending Without Payment Confirmation

Stripe payment integration has a known fragility: orders can occasionally reach `pending` status without a corresponding payment confirmation arriving.

This is an intermittent issue — root cause unconfirmed. When encountered:
- Check Stripe dashboard for the payment event timeline
- Confirm whether the webhook fired and reached Pixfizz
- Raise with Pixfizz support for investigation

Do not manually confirm orders without verifying payment status in Stripe first.

---

## Stripe: Payment Form Unreadable on a Dark Site

**Symptom.** On a dark-themed Shopper site the card form at checkout shows dark labels and text on a dark background, or looks like a light box pasted onto the page.

**Cause.** `checkout/stripe-checkout` mounts the Stripe Payment Element with no `appearance`, so Stripe draws its light default inside its own iframe. Site CSS cannot reach into that iframe. Template-level (Shopper 24). *Verified by reading source (shopper24 backup), 2026-10-02.*

**Fix, per site, no parent change.** Override `checkout/extra-checkout-code` (empty on the parent, rendered at the top of `pages/checkout`) with a script that calls `px-stripe-form.stripeElements.update({ appearance: { theme: 'night', variables: {...} } })` on the page's `px-stripe-form` element. Site-specific. *Live on a dark child site, confirmed 2026-10-22.* Every dark-themed Shopper site needs this until the parent lets `stripe-checkout` read an appearance from a snippet (candidate parent change, not made). Snippet and checkout details: `50_SHOPPER_TEMPLATE_REFERENCE.md` (checkout).

---

## FTP Original Files Not Appearing After Fulfillment

Original design files may intermittently fail to appear in the FTP "Original Files" folder after order fulfillment. The production files (rendered artwork) may deliver correctly while the originals are missing.

Root cause unconfirmed — raise with Pixfizz support when encountered. Do not assume the order failed; check the production files folder separately.

---

## Production File Regeneration

To request a new production file for a project, any existing generated file must be **deleted first**. The platform does not allow requesting a new production file while a previous one still exists on the project. Delete the existing file, then request regeneration.

This applies to both admin-initiated regeneration and API-triggered regeneration.

**A production file can be rendered without an order.** Admin → Projects → the project page (`/site/<site>/admin/print_books/<id>`) → request a production file; it appears under Production Files as `book_<id>_<output-name>_1.pdf`. Use it to check a template's or a custom tool's output before placing any test order. *Verified on a demo site project, 2026-10-14.*

---

## Font Stability: Transfonter Preprocessing

If font rendering issues appear after a platform PDF library update (symptoms: rectangles/"tofu" characters in the editor, "Impossible to extract embedded font" errors in generated PDFs), re-processing the font files through [Transfonter](https://transfonter.org/) can resolve the issue. Transfonter normalizes Unicode encoding and fixes vertical metrics, producing more stable font files for the PDF generation engine.

After re-processing, re-upload the fonts via the admin font management interface. Any PDFs generated during a bug window will need to be individually regenerated — the platform does not auto-regenerate historical PDFs.

---

## Gallery ZIP Download Fails Silently on Large Galleries

**Symptom:** Customer clicks the gallery download button and nothing happens. No error, no progress overlay, no file download.

**Cause:** The ZIP download is built entirely in browser memory using `zip.js`. For large galleries (300+ images, ~333MB+), the browser needs to hold all fetched image data plus the finished zip blob simultaneously — easily 600MB+ of RAM. Most browsers silently kill the operation or stall. Additionally, `Promise.all` fires all HTTP fetches at once, overwhelming the browser's 6-connection limit.

**Fix applied (client-side):**
- Batch fetches in groups of 6 using sequential `Promise.allSettled`
- `try/catch` around the entire flow so failures surface as an `alert()` rather than a dead button
- Skipped images are logged to console but don't fail the whole ZIP
- Progress overlay renders correctly because batching allows incremental updates

**Remaining limitation:** This fix handles medium-large galleries reliably on desktop browsers. For extremely large galleries (500+ images), the browser memory limit is still a ceiling. The robust long-term solution is a server-side ZIP endpoint (needs Pixfizz).

---

## Bootstrap 4.6 Utility Class Override Requires `!important`

Bootstrap 4.6 utility classes (`.flex-wrap`, `.d-flex`, `.text-center`, etc.) are declared with `!important` in the Bootstrap source. This means any CSS override in `style/custom.css` that targets the same property will lose the specificity battle regardless of selector depth — unless it also uses `!important`.

**Example:** To override `.flex-wrap` (which sets `flex-wrap: wrap !important`) on a specific element:

```css
/* This does NOT work — Bootstrap's !important wins */
.my-container .d-flex {
	flex-wrap: nowrap;
}

/* This works */
.my-container .d-flex {
	flex-wrap: nowrap !important;
}
```

This applies to **all** Bootstrap 4.6 utility classes. When debugging a CSS override that should work based on selector specificity but doesn't, check whether the target property is set by a Bootstrap utility — if so, `!important` is required.

---

## iOS: Nothing Happens After Picking Many Photos

*Replaces the earlier entry "iOS Older iPad: HEIC Upload Appears Frozen" (2026-11-27).*

**Symptom:** On iPhone and iPad, after the customer picks many photos (for example 200 to 300) and taps Add, nothing happens on screen for seconds to minutes. Customers think the site froze and tap Back. Seen on current iPhones as well as older iPads, not only with HEIC files.

**Cause:** iOS prepares the picked photos (iCloud download, HEIC to JPEG) inside the system photo picker and hands nothing to the page until it is done. No page event fires during that wait, so the page cannot draw a loader. There is no known workaround for the wait itself (confirmed by Pixfizz, 2026-10-07).

**What exists:**
- `px-upload-dialog` shows a notice before the iOS picker opens. Its text and button are set by `ios-picker-notice-title`, `ios-picker-notice-text`, `ios-picker-notice-button-text` and `ios-picker-notice-button-class` (see `26_CUSTOM_DESIGN_TOOLS.md`). Translations live in the editor namespace.
- Once iOS hands over the files, the dialog shows "Uploading n of m".
- Studios built on the shared photo pick show local previews at once.
- Nothing the page draws during the wait is visible: the picker sheet stays on top until the files are ready. `px-upload-dialog` also leaves the notice screen (`ios-picker-notice`) for `sources` the moment Choose photos is tapped, so anything placed inside the notice is gone before the picker opens. The notice shows once per page load, only when `show_ios_picker_notice` is on, `multiple` is set and the device is iOS. *Confirmed by Pixfizz (tested on an iPhone), 2026-11-30.*
- **Do not build or promise a "Preparing your photos" spinner on iPhone.** The only lever is the text shown before the picker opens: tell the customer the picker may look frozen and closes by itself.

**Advice for labs:** set the notice text in the store's language, suggest smaller batches, and offer My Galleries or the phone QR upload for very large sets. Local previews and background upload on the photo prints page are not shipped yet; they would shorten the wait after the hand-over, not the picker wait.

*Not verified:* whether the notice shows in a Shopify + Pixfizz photo prints flow.

---

## Kiosk iPad: Browser Autofill Causes Login Confusion

**Symptom:** On a shared kiosk iPad, customers get confused at the sign-in step. The browser autofills a previous customer's saved email/password, so people either sign into the wrong account or cannot tell whose details are showing.

**Context:** Kiosk mode supports a skip-sign-in flow for faster gallery access and checkout. Browser-level credential autofill works against this on a shared device.

**Fix:** Turn off browser autofill / saved passwords on the kiosk iPad's browser. This is a device setting, not a Pixfizz setting. Recommend it as part of kiosk device setup.

---

## CMS Tar Import — Checklist Flags Not Reliably Applied

When importing a CMS backup (`.tar`), the `admin/checklist/*` flag values inside the tar are **not reliably applied** on import. A flag can be set correctly in the tar and still land as its default (or previous) value on the imported site.

Observed case: a `custom-home-page` flag that was `TRUE` in the tar imported as unset, so the custom homepage snippet did not render until the flag was ticked manually in the admin.

Fix / practice: after **any** CMS tar import, verify the relevant `admin/checklist/*` flags in the admin UI (Custom Admin → the relevant settings card) rather than assuming the imported values took effect. This is separate from the snippet-import behaviour (syntax-error snippets are silently skipped) — here the snippet may import fine but the flag that switches it on does not.

Related: child sites can only override checklist snippets that already exist on the parent, and account-v2 style flags gate whole snippet families — so a missing flag can make a correctly-imported snippet appear to "do nothing."

---

## Shopper v2 Account — `date_format` Capture Missing `| strip`

**Symptom:** In the Shopper v2 account area, dates on the Orders list and the Dashboard
render in a different format from the Order Details page, even though all three read the
same `date_format` value.

**Cause:** `account/v2/orders` and `account/v2/dashboard` capture the `date_format`
checklist value **without** a trailing `| strip`, while `account/v2/order-details` strips
it. The unstripped capture carries whitespace, so the format string does not match and the
date renders inconsistently.

**Fix:** Add `| strip` to the `date_format` capture in `account/v2/orders` and
`account/v2/dashboard` so all three v2 account snippets agree. This is the same
capture-comparison rule that applies to all checklist snippet values: always `| strip`
after `{% capture %}` before comparing or using the value.

---

## Collection Filter Drilldown — Blank PDP After Changing a Filter

**Symptom:** on a filtered product detail page, changing one filter (for example
Width) leaves the page showing only the collection shell — description,
production time, feature list — with no product title, price, gallery or
add-to-cart. One of the other filters usually disappears from the sidebar at the
same time.

**Cause:** the filters are configured as flat, independent lists with no
dependency logic between them. When the parent filter changes, the stale value
of the dependent filter survives in the URL. If no product exists at that
intersection the drilldown bails out, the product is never assigned, and the
page renders the shell only.

The same failure occurs with **no stale parameter at all** when the dependent
filter's configured default is invalid for the newly selected parent value. The
renderer falls back to that default, hits another empty intersection, and bails
identically. This form is usually latent from day one and only surfaces when a
second batch of products introduces sizes the original default does not cover.

**Cause in the template:** both `product/product-details-filter` and
`product/details-filter-dual-mode` used a two-tier selection guard — URL
parameter if valid, otherwise the configured default — with no final fallback.
When both tiers fail the selected option is nil and the drilldown breaks.

**Fix:** make the guard a three-tier cascade.

1.  URL parameter, if valid for the current selection
2.  Configured default, if valid for the current selection
3.  Otherwise the first entry of the currently available options

Tier 3 guarantees a valid selection for every reachable combination, so the page
always resolves to a real product.

**Diagnosis:** build the full product matrix from a collection export before
touching the template. The reported path is rarely the only broken one — a
single invalid default typically produces several empty intersections at once.

**Blast radius:** `product/product-details-filter` is the parent snippet used by
many child sites. Prove the fix as a site-level override first, then promote it
to the parent.

### Removing a product breaks every page whose default filter value points at it

A collection page's `default_value` names a filter value that must exist on at least one product in the collection. Delete or move that product and the page breaks. Stated on a client call, 2026-09-29, and seen live the same day on a custom filter-static drilldown page.

**The crash form (custom filter-static snippets).** A site-level filter-static snippet, since copied between sites, seeded the product variable with the paginated list: `{% assign product = static_products %}`. It is replaced with a real product only when every filter resolves. When the default (or the URL parameter) matches no product, the drilldown stops, `product` is still the Paginate object, `{% if product %}` is truthy, and `product.id` raises **`undefined method 'id' for CMS::Objects::Paginate`**: an application error page, not a blank PDP. *Verified by reading source; the live error was seen, the fix is not yet verified live, 2026-09-29.*

**Fix:**

1. Seed with `{% assign product = nil %}`. An unresolved drilldown then renders without price or Add to Cart instead of crashing.
2. Set `default_value` to a filter value that exists on a product in the collection, byte-exact.

**Rule:** before removing a product from a filter collection, check every page that uses one of its filter values as a `default_value`.

## Two rules for diagnosing platform problems

### A matching symptom is not a confirmed cause

When the documented cause predicts the observed symptom *exactly*, that is when to be most
careful, not least. A perfect match is what stops people looking further.

**Find a working instance and diff it before acting.** Export the product, site or
configuration that works, diff it field by field against the one that does not, and act on
the difference. If the working one carries the supposedly-fatal setting, the documentation
is wrong.

This has now resolved two multi-round misdiagnoses on this platform, both of which had
survived several confident, internally consistent explanations.

### A measurement is only evidence if the path it travelled is known not to alter it

Chat attachments, messaging apps and some file-sharing tools silently re-encode files —
commonly capping the long edge and converting to JPEG, which destroys transparency.

- Measure on the machine holding the file, or transfer by a path known to preserve bytes,
  and **confirm the byte count and checksum match the source**.
- Read the file's own header rather than a viewer's info panel. A macOS info panel reports
  "RGB" for an RGBA PNG and "72 dpi" for a file with no DPI at all — both readings have
  caused wrong diagnoses.
- **If measurements cluster on a suspiciously round number, that number is far more likely
  to be a limit in the measurement path than a threshold in the system being studied.**

------------------------------------------------------------------------

## Customer-Supplied Strings Rendered in Admin Must Be Escaped

Any shopper-controlled value that an admin page renders — address lines, order
notes, company names, personalisation text, uploaded filenames — is untrusted
input on a page viewed by a privileged user. Unescaped, it is a stored
cross-site-scripting vector aimed directly at admin sessions, and the shopper
never needs an account to plant it: placing an order is enough.

The rule for any custom admin or job-ticket rendering:

- Pass every shopper-supplied value through `escape` (or `escape_json` in JSON
  fulfillment templates) before it reaches the page. `31_FULFILLMENT_ENGINE.md`
  already applies `escape_json` throughout its payload examples for this reason.
- Treat the admin surface as the higher-value target, not the lower one. A
  storefront XSS reaches one shopper's session; an admin XSS reaches the account
  that can read every order on the site.
- Do not rely on field-level validation at the point of entry. Address and note
  fields legitimately accept punctuation, and the checkout form is not the only
  writer — the API and imports write the same fields.

### If admin credential compromise is suspected

Order of operations, because doing these in the wrong order leaves the window
open:

1. Fix the injection point first. Rotating credentials while the payload is
   still rendering just re-harvests the new ones.
2. Force a logout of all admin sessions site-wide, so any session already
   hijacked is invalidated.
3. Reset affected admin passwords and issue temporary credentials.
4. Review the login log for unexpected source geographies before assuming the
   attempt failed.

Note that a bulk password reset across an account holding **many sites** has
been observed to time out where a single-site reset succeeds — if the reset
appears to fail on a large multi-site account, that is the likely cause rather
than a wrong credential. Escalate rather than retrying blindly.

Incident-specific detail (affected sites, indicators of compromise, the
superadmin reset path) is deliberately **not** in this public reference — it
lives in the private internal repo.

------------------------------------------------------------------------

## Editing a Confirmed Order Does Not Regenerate Its Production Files

Changing anything on an order that has already produced artwork — editing the
project in the design tool, correcting a calendar element, swapping an image —
leaves the previously generated production files untouched. The order in admin
shows the edit; the lab still receives the pre-edit artwork, with nothing to
signal the discrepancy.

After any edit to a confirmed order, **force a refulfill from the admin order
detail page**. Because the platform will not issue a new production file while
an old one exists on the project, the existing generated file must be deleted
first (see Production File Regeneration above).

This is the failure mode behind "we corrected it and the wrong version still
printed". Treat the refulfill as part of the edit, not as an optional follow-up.

------------------------------------------------------------------------

## Wrapped-Canvas Products: Mirrored Edges Are a Template Fault, Not a Render Fault

Symptom: a gallery-wrap canvas comes off the press with the wrapped edges
mirrored — the image reflected around the wrap rather than continuing across it.

This presents as a rendering or production bug and is almost always neither. The
two things to check, in order:

1. **The product template definition** — the page/wrap geometry declared in the
   XML for that product.
2. **The bleed value** — a bleed that does not match the physical wrap depth
   makes the wrap region fall in the wrong place, and mirroring is the visible
   result.

Correcting the template and the bleed size resolves it. Do not start by
re-rendering the order or re-uploading the customer's image; neither addresses
the cause, and both cost a print.

------------------------------------------------------------------------

## Optimising 360-Degree Product Spin GIFs

Spin GIFs are the heaviest asset class on a photo or print storefront and are easy
to miss, because each file looks like "just a product thumbnail". One measured
sample was **3,131 KB for a 300x300 image** — 72 frames at 0.10 s. A collection page
loading ten of them at 600x600 pays twice: bytes over the wire, and CPU, because ten
simultaneously animating GIFs keep the compositor busy the whole time the grid is on
screen.

Measured on that sample:

| Approach | Result | Saving | Notes |
|---|---|---|---|
| `gifsicle -O3` lossless | 3,126 KB | 0% | Already structurally optimal |
| `-O3 --lossy=80 --colors 128` | 816 KB | 74% | Safe: all 72 frames kept |
| every 2nd frame + lossy | 408 KB | 87% | 36 frames / 10-degree steps, still smooth |
| every 3rd frame + lossy | 261 KB | 92% | 24 frames / 15-degree steps |
| animated WebP (72f) | 280 KB | 91% | Format change |
| animated WebP (36f) | 176 KB | 94% | Format change |
| static first frame (WebP) | 4 KB | 99.8% | No animation |

Quality was checked by extracting frame 0 from each and comparing at 3x zoom on a
smooth background gradient, the usual place lossy GIF banding appears. No visible
banding even at 92% reduction.

**The trap: dropping frames speeds up the spin.** Frame count and delay are
independent. Halving the frames without doubling the per-frame delay makes the
product rotate twice as fast, which reads as a different, cheaper product video.
Always recompute `new_delay = original_delay x frames_dropped_factor` and verify
with `gifsicle --info` or PIL that total rotation time matches the original. Note
`gifsicle -d` does **not** apply when placed alongside frame-selection arguments (it
warns "useless delay-related frame option") — set the delay in a second pass,
`gifsicle -b -d20 out.gif`.

**Recommended default:** every 2nd frame plus `--lossy=80 --colors 128`, roughly 87%
smaller, still a GIF so filenames and product records are untouched.

**The bigger win: do not animate the grid.** A spin belongs on the product page, not
on a collection tile. Serving a static first frame on the grid and keeping the
animation on the PDP takes a collection page from tens of MB to a few hundred KB and
removes the CPU cost entirely. On Pixfizz this is a data-side change (grid preview
image versus product gallery), not a template one.

**UNCONFIRMED:** whether Pixfizz accepts an animated WebP as a product image, and
whether the thumbnailer preserves animation for GIF or WebP product images. Confirm
before recommending the WebP route to a client.

## Recommended Admin Security Hardening

Pattern being deployed across sites as of August 2026. Worth offering on any store
with more than one admin user.

- **Rename the admin URLs** away from the default paths.
- **Enforce 2FA** for admin users.
- **Block admin access via the main storefront domain**, so administration is only
  reachable on the separate admin host.

Recorded from a client call, **not verified against the admin UI** — confirm the
exact settings and where they live before walking a client through it.
**Update 2026-09-28:** two of these are now platform behavior rather than per-site choices. The admin sits on its own host (`admin.pixfizz.com`, since 2026-09-23; the storefront `/admin` path redirects there), and admin login has a TOTP challenge with optional passkeys (rolling out from 2026-09-28). See `18_ADMIN_NAVIGATION.md` § Admin Login: Two-Factor and Passkeys.

## Add to Cart Does Nothing and No Network Request Is Issued — It Is Form Validation

**Symptom.** The shopper clicks Add to Cart and nothing happens. No error, no message, and
**no network request is issued**. Other products on the same site add to cart normally.

**It is form validation.** Not JavaScript, not pricing, not the cart. When the browser
refuses to submit an invalid form, no request goes out — that missing request is the
diagnostic, and it points at exactly one thing.

**Go straight to the form.** In the console:

```js
form.checkValidity()
[...form.elements].filter(el => el.willValidate && !el.checkValidity())
```

Then resolve every element in that list to its enclosing `PX-OPTION`. That mapping is the
answer: it names the option the shopper cannot see and cannot satisfy.

**Console errors at that moment are usually a red herring.** In the case that established
this, an unrelated `gtag is not defined` ReferenceError threw on page load and looked like
the obvious culprit. It had nothing to do with the fault.

**Commonest cause: a required upload option on a variant branch the customer did not
select.** The upload component sets a custom validity message and does not clear it when the
option is hidden by its trigger, so every unselected branch stays permanently invalid. The
controls sit inside a `display: none` `PX-OPTION`, so the browser cannot focus them to show a
validation bubble either. See `22_OPTION_VARIANT_RENDERING.md`. Verified in-browser and
independently reproduced in admin, 2026-09-08.

**`setCustomValidity()` mutations persist for the life of the page.** A first pass that
clears a hidden option's validity poisons the next test, which then shows one invalid control
and appears to exonerate the others. **Reload before every re-test**, and run the whole
before/after comparison in a single pass.

## The Editor Returns "Not Found" on One Variant and Works on Another — Suspect a Stale Page Cache

**Symptom.** One variant launches the editor; another returns "Not Found" and the editor
opens with no book. The SKU is present and correct, so the SKU is where everyone looks.

**Look at the POST that opens the editor first.** On the failing variant it goes out with the
**product and theme ids empty**; on the working variant both are populated. Empty ids mean
the **page** was rendered stale — the values were never written into the markup. That is a
publish and cache question, not a SKU or theme-mapping question.

**Order of checks:** publish state, then cache state, then the SKU. Not the other way round.

**Underlying core bug, fixed 2026-09-08.** The CMS cache failed to refresh when a
previously-unpublished design product was published into a collection, so the page continued
to be served from before the product existed. Verified by reading the fix commits. If the
symptom appears on a site running current core, it is a new fault and worth escalating rather
than clearing caches until it goes away.

**A product attribute save does not clear every design page.** After a product attribute change, some design product pages kept serving the old HTML on their bare URL (logged in or out, any browser), while the same URL with any query string (`?v=2`) served the new page. Headers showed `cache-control: max-age=0, private` and no CDN, so this is the Pixfizz server page cache keyed on the exact URL. Test: fetch the bare URL and the URL with `?v=<n>` and compare. Fix: save each affected **design** in admin (no change needed); its bare URL then refreshes. Rule: after changing a product attribute, save every design of that product whose page was already visited, or re-check each bare URL. *Verified by query, 2026-10-14.*

## A Custom Type's Instances List in Non-Numeric Order (1, 10, 11, 2, 3) — The Sort Field Is a Text Type

**Symptom.** Instances of a Custom Type list as 1, 10, 11, 12, 13, 2, 3 — lexicographic, not
numeric — in the admin instance list and on the front end.

**Cause.** Custom Type instances sort by the **declared type of the custom field** they are
sorted on. A text field sorts as text, and "10" sorts before "2".

**Fix.** Change the sort custom field from text to **number**. The admin list corrects
immediately. **The front-end page can lag behind on cache**, so do not treat an unchanged
storefront as a failed fix — re-check admin first, then the page.

This is distinct from the separate sorting fault where *some* instances have no value in the
sort field at all, which produces unpredictable rather than lexicographic order. See
`90_FAQ.md`.

## `Error saving: Price isn't valid` Names Nothing — Bisect from a Known-Good Formula Outward

**Symptom.** Saving a price formula fails with `Error saving: Price isn't valid`. The message
names no token, no line and no reason.

**Method, and it is the whole entry: bisect.** Start from a formula that is known to save —
normally the current live one — and add **one construct at a time**, saving after each. The
first save that fails names the construct.

**Do not guess at the cause and do not rewrite the formula.** In the case that established
this, four saves located the problem, and two rounds had already been lost to a confident
wrong diagnosis that the next test disproved in seconds.

The variant price field runs its own validator, which is narrower than Ruby — the accepted
and rejected constructs are recorded in `30_PRICING_ENGINE.md`. Verified by live admin test,
2026-09-08. Note that **a save proves the validator accepts the string, not that the engine
prices it**; confirm in the cart.

**Check the first range before bisecting.** The product price formula has to evaluate at
quantity 1. A tier ladder whose first range starts above 1 (`{100..250=>0.29, ...}.find{...}.last`)
is refused with `Validation failed: Price isn't valid` even when the product's minimum quantity
is 100. Start the first range at 1 (or at 0, per `30_PRICING_ENGINE.md`). *Verified by query,
2026-10-06.*

## "Analytics Is Connected but I See Nothing" — Check the Container for GA4 Event Tags

**Symptom.** The customer can see the tag manager container loading on the site, and GA4
shows traffic, but no revenue and no ecommerce funnel.

**A container on the site is only half the chain.** The container has to carry **GA4 event
tags listening for the ecommerce events** — product view, add to cart, view cart, begin
checkout, purchase. Without them the site pushes events into a container that forwards
nothing, and every symptom points at the storefront rather than at the container.

Check this **first** on any "analytics is connected but I see nothing" report, before
touching the storefront or adding a second tag. Verified live on a customer site,
2026-09-02. For the account and tagging standard see `80_ONBOARDING.md`.

## An Unidentified Tag on an Inherited Site — Read the Live Page and Enumerate Before Creating Anything

**Symptom.** A site arrives with analytics already on it, nobody knows which property it
feeds, and the customer has shared a property that shows no data.

**Read the live page before creating anything.** Find which container the page loads and
which measurement id that container carries. A property the customer has shared and a
property the site is actually feeding are frequently two different properties, and the one
with the history is usually not the one that was shared.

**A new property created next to a working one is the expensive mistake here, not a week of
lost history.** History nobody can read is worth little; a third property, splitting data
three ways, is worth less than nothing. Enumerate first, then decide whether to take over the
live property or repoint the container at the new one.

The same rule generalises: on any inherited configuration, enumerate what is already attached
before adding to it.

## A Product Nobody Can Find Is Still Taking Orders

**Symptom.** A product has been removed from every collection and the customer is still
receiving orders for it.

**Removing a product from every collection does not make it unreachable.** A previously
published and crawled product URL **stays live and orderable**. There is no automatic 404, no
redirect and no "unavailable" state.

**The feed self-heals and the page does not.** The product does drop out of the site's
product feed, so feed-driven surfaces stop showing it — which is exactly why the problem
looks solved from the outside while direct traffic, bookmarks and search results keep
converting.

**Suppression options that exist today:**

1. **Enable inventory tracking and let stock reach zero.** Preferred route. See
   `18_ADMIN_NAVIGATION.md`.
2. **Set the product-level `sold_out` custom field.**

A flag or redirect behaviour for this is **not built** — do not document or promise it.
Stated on a client call and corroborated by an independent report; not verified by reading
source.

**Finding every hidden product on a site in one pass.** A product that exists but is not public still answers `/v1/products/<id>.json` with 200 while it is missing from `/v1/products.json`. Diff the full id list against the public list to find every hidden product; this found several dozen leftover hidden products after a double import on a child site. *Verified by query, 2026-09-25.*

## If It Sometimes Works and Sometimes Does Not, It Is a Bug — Not a Missing Link or a Missing SKU

A configuration fault is deterministic. **A missing link, a missing SKU, an unpublished
product or a wrong mapping would never work — not once, not for one shopper, not on one
attempt.**

So intermittency is a decision rule, and a cheap one: the moment the same action succeeds
sometimes and fails sometimes with the same inputs, **stop checking configuration**. Capture
the failing request, record what differs between a success and a failure, and escalate it as
a bug. Rechecking the SKU for a fourth time is time spent proving something the intermittency
already disproved.

## Method: Copy Mail to an Ingestion Endpoint with a Transport Rule, Not Mailbox Forwarding

When mail has to reach an ingestion endpoint as well as the mailbox, **use a mail transport
rule with a Bcc, not mailbox forwarding**.

- The tenant's **outbound spam policy governs automatic forwarding** to external domains. An
  ingestion subdomain is not an accepted domain, so mailbox forwarding to it can be **silently
  dropped** — no bounce, no log the operator will look at, and an ingestion pipeline that
  simply never receives anything.
- **A transport rule is not subject to that control**, and a Bcc leaves normal delivery
  intact, so the mailbox keeps everything and rollback is one switch.

Verified by reading source (tenant mail-flow configuration and the endpoint's own tests,
2026-09-09). The general form: prefer the mechanism that adds a copy over the mechanism that
redirects, and check which policy engine governs each before choosing.

## Method: When the Output Is Large and the Inputs Already Exist, Ship the Generator

When the inputs already exist on the far side of a slow or lossy channel, **send the
generator across rather than the output**. A small self-contained script travels reliably; a
large generated artifact does not.

1. Send the script.
2. Run it against the folder in place, on the machine that already holds the inputs.
3. **Hash-compare both builds** to prove the two sides produced the same thing.

Step 3 is what makes it a method rather than a shortcut. Without it there is no evidence the
remote run matched the local one.

## Method: Verify a Parent Asset's Live Version by Absence of the New Symbol, Not by a Delivery Record

To establish which version of a shared asset is actually live on a parent site:

1. Read the asset's **own version declaration in the CMS backup**, not a delivery note or a
   chat message.
2. **Hash-compare** it against the corresponding file in the build kit.
3. **Confirm by the absence of a symbol that only the newer version introduces** — a new key,
   a new function name — rather than by the version string.

The version string can be stale, hand-edited, or correct in a file nobody pasted. An absent
symbol cannot be faked by a wrong constant. **Do not trust a delivery record**: a version
recorded as delivered was found absent from the parent, still carrying a known data-loss bug
two weeks after it was recorded as shipped. Verified by reading source, 2026-09-09.

## An AI-Generated Template Crashes the Importer: Check Embedded Image Resolution First

**Symptom.** A template produced by an AI generation tool, including the Pixfizz AI template
generator, fails to import. The importer stops without a message that names a cause.

**Cause seen.** An embedded image at an absurd resolution. The observed case was a 305
megapixel asset sitting directly in the template file.

**Pre-import check.** Before importing any generated template, list its embedded assets and
read their pixel dimensions from the file headers (`exiftool`, `identify`, or an editor's info
panel). Treat anything much above roughly 50 MP, or a single asset in the hundreds of
megabytes, as the first suspect. Read the header rather than a viewer's info panel: a macOS
info panel misreports both color mode and DPI, and has caused wrong diagnoses before.

**Fix.** Downsample or replace the asset and re-import. For full-page background artwork, WebP
at quality 90 is the working default. It holds up visually and lands well under a megabyte
where the PNG equivalent is 2 to 3 MB.

**Shrinking a heavy template archive without changing its look.** Large RGBA overlay PNGs
(texture grids, shadows) quantized to a 256-color palette at full resolution (PIL
`quantize(method=FASTOCTREE)`) took one canvas template archive from 13 MB to 2.3 MB and were
visually identical once composited. Repack replacing only those members so
`__print_product.yml` is untouched, and check one preview in admin (design page → Pages)
before a bulk import. *Verified live on a client range, 2026-09-22.*

*Stated, week of 2026-09-12. Not independently verified.*

---

## Slow Previews: Heavy Images in Options or Uploads

**Symptom.** Product page previews are slow to appear or update.

**Cause seen.** Images placed through options or uploads stored as large PNGs, over 2 MB even at 900 px. Every preview render fetches them.

**Fix.** Convert to JPEG or WebP before upload. On the build where this was seen, the switch made image generation and previews much faster.

Platform-level. *Confirmed by Pixfizz, 2025-05; the speed-up reported by the site builder.*

---

## Template Output Set to JPEG: Text No Longer Prints as 1-Color Black

Switching a template's output format from vector to JPEG rasterizes the whole page, text included, so text can no longer print as 1-color (1c) black. Keep vector output wherever text must print 1c black.

If production files fail preflight with "Compressed image data corrupt", regenerate the files from the order's print book in admin before changing the output format. In the one case seen, regenerated files were clean and the site went back to vector output.

Platform-level (template output setting). *Observed 2025-07; not re-tested.*

---

## A Customer's Old Project Shows Broken Images: The Assets Have Aged Out

**Symptom.** A customer opens a saved project or an old order and the images are missing, or a
reorder from an old project produces nothing usable.

**Cause.** Images are deleted on a schedule. This is policy, not a fault, and it is not a bug
report. The two figures that answer almost every case:

- **Ordered cut print projects lose their images 6 months after the order.**
- **Every other ordered project type loses them 3 years after the order.**

So a 2022 photo book reaching a customer as broken images in 2026 is the policy working as
written.

**Two other routes to the same symptom.** A user who has not logged in for **4 years** is
treated as inactive and has **all** their galleries and saved projects deleted, guest users
included. And a saved cut print project is deleted after **6 months** whether or not it was
ordered.

**Support response.** Get the order date and the product type, then read the figure off the
table in `61_PIXFIZZ_API.md` § Data retention. If the window has passed, tell the customer the
images are gone and they will need to re-upload to place a new order. Do not offer to recover
them and do not tell a customer that an ordered project is kept indefinitely, which an earlier
version of that section wrongly said.

*Verified by reading source: Pixfizz Wiki → Legal & Compliance → Deletion Policies,
last edited 2025-08-13.*

## Edits to a Page Do Nothing: The Layout Has No `page.content`

**Symptom.** A page is edited and saved, but the live page keeps showing older copy. Nothing errors.

**Cause.** The page's layout (here the default layout, `layouts/main`, renderer type 1) is itself a complete HTML document and never outputs `{{ page.content }}`. The page body is then never rendered; the live site shows the layout's copy only. On the one site seen, the home page held a newer full document and none of its content appeared. *Verified by reading the site backup and by a live fetch the same day, 2026-10-20.* Platform-level (Pixfizz CMS pages and layouts); the rendering rule is **inferred** from that site, not tested on baseline.

**Rule.** For a site built as one self-contained HTML page, either keep the whole document in the layout and leave the page empty, or make the layout a shell that outputs `{{ page.content }}`. Never keep two full copies: the copy that is not rendered goes stale silently.

**Audit check.** Open each layout a live page uses. If it has no `page.content`, edits to its pages do nothing.

---

## A Component Looks Wrong on One Site Only: The Site's Own CSS Is Leaking In

A homepage section, landing page or tool that looks right on the demo site can look wrong on a lab site because the lab's global `style/custom.css` (or the demo site's own) styles bare elements and generic class names, and those rules reach into anything embedded on the page. Site-specific causes, template-level lesson (any Shopper child with its own `custom.css`). Three patterns seen:

| Symptom | Cause seen | Fix in the component |
|---|---|---|
| Dark headings on a dark band; photos rounded where none were designed | The site sets `h1..h6 { color: <dark> }` and styles a generic class (`.ph` with radius, gradient and flex). *Verified by query, 2026-10-19.* | Set heading colors explicitly inside every dark band, and reset any generic class the component reuses (`.ph`, `.card`, `.close`, `.btn`) under its own wrapper. |
| A button's text disappears (white on white) | A dark-theme child sets link color with high specificity, `html body a:not(.btn):not([class*="x-"])...` (0,3,3), beating the component's `.wrap .btn` (0,2,0). *Verified by query, 2026-10-22.* | Scope button and link colors under an id (`html body #<component-id> a.<btn-class>`). |
| "It zooms when I hover" on a product preview | The site has `img:hover { transform: scale(1.02); }` (and a stronger `.gallery img:hover`), so every image inside the preview scales. *Verified live by computed style, 2026-10-22.* | The preview resets `transform` on its own images (`.stage.stage img, .stage.stage img:hover { transform: none }`). Inline transforms still win. |

**Before delivery:** list the site `custom.css` rules that match the component's elements (walk the CSSOM in the browser) and override each one that changes the look; read the computed color **and** background of every button and link on the live page and fail on contrast below 4.5:1. **On a hover-zoom report,** list the site's `:hover` rules that set `transform` before touching any tool motion code. Tool-side rules: `26_CUSTOM_DESIGN_TOOLS.md`.

**Confirm a delivered fix actually went live** (compare the live asset bytes with the package) before building the next one. See also *Verify a Parent Asset's Live Version* above.

---

## Phones Show the Tablet Layout: a `:has()` Rule Outweighs the Later Phone Rule

`:has(...)` adds the specificity of its argument to the selector. A tablet column rule written as `.grid-wrap .grid.grid:has(>:nth-child(2))` beat a later phone rule `.grid-wrap .grid.grid` inside a narrower media query, so phones showed two columns instead of one: source order only decides between equal weights. Template-level (any Shopper page CSS). *Verified live on a client site at 375 px, 2026-10-29.*

**Fix:** give the phone rule at least the same weight (for example `.grid-wrap .grid.grid.grid:has(>*)`) and keep it last. **Check:** after any column rule that uses `:has()`, measure the card widths at 375 px on the live page. Related: *A Component Looks Wrong on One Site Only* above.

---

## A Product Is Missing From Storefront Search: Check the Website Crawl

The storefront search was reimplemented in November 2026 for performance and now reads the product feed that the **daily website crawl** generates (Admin → website crawls, `admin/website_crawls`). A product the crawler did not reach is missing from search, and a new product appears in search only after the next daily crawl. A cause found: product links whose `href` started with whitespace were marked invalid and not crawled, although browsers ignore the whitespace; the crawler now ignores it too (fixed 2026-11-04). Platform-level. *Confirmed by Pixfizz, 2026-11-04.*

**Check:** open the latest website crawl and look for the product's URL. Not there → find why the crawler cannot reach it (no link to it from a crawled page, an invalid link) before touching search settings. Just published → wait for the next daily crawl. Admin location: `18_ADMIN_NAVIGATION.md`.

---

## Before Any Test Order on a Live Site, Check Whether Orders Auto-Confirm

When the website setting `auto_confirm_orders` is on, an order is confirmed at creation and fulfillment is queued at once, so an API fulfillment can send the job to the print partner within seconds. There is no Pending window in which to cancel. Behavior: `32_ORDER_LIFECYCLE.md` § Order Lifecycle Statuses / `auto_confirm_orders`. *Verified by reading an order history on a live site, 2026-10-20* (a test order reached the partner's live production system and had to be cancelled by the partner).

**Checklist line:** before placing a test order on a live site, read the status of the latest orders or the auto-confirm setting. If orders auto-confirm, do not place it: switch fulfillment to a test destination, or turn auto-confirm off for the test window, first.

---

## Add to Cart in a Design Tool Lands on Another Page: Check the Redirects

A Website Redirect rule that matches `/cart/...` sends the tool's Add to Cart post somewhere else. See `50_LIQUID_REFERENCE.md` § Website Redirects (never let a rule catch a platform route).

## Images Are Blank on a New Page: Check the Assets Exist

`asset_url` on an asset that was never uploaded renders `src=""` with no error (`50_LIQUID_REFERENCE.md` § Two Silent Liquid Failures).

## Every Add to Cart Shows an Error: Check the Shipping Formula

A Liquid syntax error in a shipping service formula breaks the cart page (`30_PRICING_ENGINE.md`).

## A Product Page's First Slide Looks Empty: Check the Preview Size

The design preview may be slow, not broken (`17_DESIGN_TOOL.md` § px-design-preview Notes).

## The Uploaded Photo Disappears When the Customer Changes Size

A collection-filter size swap blanks `px-image-upload` (`50_SHOPPER_TEMPLATE_REFERENCE.md` § 26).

## Products Vanish When a Customer Ticks a Collection Filter: Check the Field Has a Value

A product (or design, for a `design.custom` filter) with no value for the filtered field drops out as soon as any value is ticked, and its values never show as choices. Imported products can carry values for a field the site never defined; new values need the definition, so filter on a defined field. Before launch, check every product in the collection has a value and the field is defined (`50_SHOPPER_TEMPLATE_REFERENCE.md` § 21.1). Platform-level. *Verified by query, 2026-11-17.*

## A Link Crawl Logs Itself Out: Skip Logout Links

A script that fetches every same-origin `a[href]` on a storefront must skip `/site?logout=t` and any logout or delete link: fetching it logs the browser session out, and every later check runs as a guest. *Verified on a customer site, 2026-11-24.*

## Links to an Empty Filter After Unpublishing a Product Family

After unpublishing a product family (for example coasters inside a Gifts collection), links such as `/site/shop/gifts?type=Coaster` still answer 200 with 0 products, while the landing page and homepage cards still link to and name them. A link crawl sees 200 and passes. After unpublishing design rows or products, search the Pages content, `website/homepage` and the navigation snippets for the collection path with `?type=<value>` and for the family name, and fix those links in the same change. Unpublishing a design row is reversible (`16_PRODUCT_HIERARCHY.md` § Unpublishing). Template-level (Shopper landing pages). *Seen on a customer site, 2026-11-23.*

## Nobody Can Register or Check Out as a Guest After a Domain Change: Check the reCAPTCHA Domains

Since the store moved to its own domain, registration and guest checkout fail at the robot check; signed-in customers can still order. Cause: the site's reCAPTCHA key in Google lists only the old domain. Fix: add every live domain to the key in the lab's Google reCAPTCHA console. Quick workaround: Pixfizz support clears the site's reCAPTCHA keys (labs cannot set or clear them) so the site falls back to hCaptcha, then restore reCAPTCHA once the domains are added. The captcha itself cannot be removed (`21_SHOPPER_CHECKOUT_POLICY.md`). A customer who still sees the error right after the fix may have the old page cached: ask them to reload or try a private window. *Confirmed by Pixfizz, 2026-11-27.*

## An Order Fails Production With "Unsupported Characters": Look for Hidden Emoji or Stacked Hairline Images

The render reports "Detected text with unsupported characters on pages: ...". Besides a character missing from the font (`19_XML_TEMPLATE_REFERENCE.md`), two causes seen in customer projects: an emoji or other invisible character pasted into a text element (it shows as nothing in the editor), and the same image placed several times on top of itself at near-zero width. Fix: open the project, clear and retype the affected text, delete the stacked hairline images, save, then refulfill the order. *Confirmed by Pixfizz, 2026-11-24.*


## A Lab Cannot Edit a Shared Template: It Needs Its Own Copy

A lab asks to change something on a template it sells — the output format, the artwork, a setting —
and reports that the template does not appear in its own Templates list at all. That is the symptom
of a **shared template owned elsewhere** (an MSP set, or any template provided by a parent or by
Pixfizz). A consumer site sells it but cannot edit it, and editing the shared original would change
it for every other lab selling it.

Fix: **copy the templates to the lab, unpublish the shared originals, then publish the copies.** The
lab then owns editable templates and the change is theirs alone. Ask first whether the lab wants to
keep inheriting future updates to the shared set, because a copy stops receiving them.

Related gotcha on the same shape: an MSP set and a lab's own set of the same product are separate
templates, and **each size and orientation needs its own template with a product linked to it**, so
the same card type can show up as many separate products in OrderHub (one lab saw 12 for 5x7 and 7x5
across flat one-sided, flat two-sided and folded, in both the regular and the MSP set). Merging an MSP
design set into a lab's own set is possible but is not a setting; it is work. Whether `is_group` can
collapse them for the lab's view is **pending confirmation** — it was asked and not answered.

*Reported by a lab and answered, 9 to 10 Dec 2026.*

## One Print Size Says "Could Not Be Added to the Cart": Check the Product's Template Exists

**Symptom:** on the multi-size prints page one size shows "Your prints could not be added to the cart. Please try again." while the others work; `POST /v1/books.json` returns 500 `{"error":"Application error"}`.

**Cause found:** the Product Attribute's Template (`print_product_id`) pointed to a template that still appears in the dropdown but returns 404 on the site's admin; the real template with the same code had no product linked.

**Check:** read the product's `print_product_id` and open `admin/print_theme/product/<id>`; compare with a working size. **Fix:** relink the product to the right template on its admin page and re-test the add to cart. Changing the template's maximum cut print quantity does nothing. *Verified on a client site, 2026-11-30.*

## Edit in the Cart Opens the Wrong View: Check `cart_edit_url`

A saved design-tool project reopens in the options form, or an options product opens the design tool. The product's Design custom field `cart_edit_url` decides where Edit goes (`project-edit` or `editor`); the field definition is not on Shopper 24 children by default (`51_CUSTOM_FIELDS_REFERENCE.md`).

## A Customer Received Identical Items Several Times: Check `book_id` on Each Line

Several order lines can point at the same project. Read `book_id` on every line before reprinting or refunding (`32_ORDER_LIFECYCLE.md`).

## A Lab Reads a "0" Line on the Admin Order Page as Ordered

The admin order page prints every variant, including 0-quantity and hidden ones; the order emails do not (`22_OPTION_VARIANT_RENDERING.md`).

## A Custom Field Write Answers 200 but Nothing Is Saved

Check, in order: the key is not a declared public custom field (shoppers can only write public fields; an admin account is exempt, so test as a guest), the admin API body is missing its wrapper, or a multitext field was sent a plain string (`61_PIXFIZZ_API.md`).

## Quantity Stays at 1 on a Cut Print Product

A product whose template has Cut Print ticked cannot take a quantity above 1 (December 2026 behavior; `20_SHOPPER_CART_RULES.md`, `61_PIXFIZZ_API.md` § 4).

## A Product Description Change Through the AI Connector Did Not Save

The connector does not write descriptions; edit in the admin (`75_AI_ASSISTANT_SETUP.md`).

## The Template's Sample Photo Printed

The sample image frame has no `placeholder="true"`, so the sample counts as real content (`19_XML_TEMPLATE_REFERENCE.md`).

## A Long Name Prints on Two Lines but Fits on Screen

Text with `shrink="true"` wraps at spaces before it shrinks (`19_XML_TEMPLATE_REFERENCE.md`, `26_CUSTOM_DESIGN_TOOLS.md`).

## Only the First Page of an Uploaded PDF Was Used

A multi-page PDF in a photo upload uses page 1 only, with no warning. Ask for one PDF per side (`26_CUSTOM_DESIGN_TOOLS.md`).

## The White Border Chosen by the Customer Is Missing From the Production File

Pixfizz does not add white borders by itself; a border option needs an element substitution or a shrunken image frame (`31_FULFILLMENT_ENGINE.md`).

## Changelog
- 2026-03-21: Initial content from platform documentation export.
- 2026-04-23: Added CSS snippet logs diagnostic note, password reset Liquid deprecation pattern, fulfillment template DPI failure, URL reserved parameter 404 gotcha, Stripe pending-without-payment issue, FTP original files intermittent failure.
- 2026-04-27: Added Stripe payment form locking after failed transaction.
- 2026-04-29: Added production file regeneration constraint (delete existing file before requesting new one). Added font stability / Transfonter preprocessing workaround.
- 2026-05-19: Added gallery ZIP download silent failure on large galleries (memory limit + batched fetch fix). Added Bootstrap 4.6 utility class `!important` override requirement.
- 2026-06-01: Corrected Editor Iframe CSS Isolation note; added iOS HEIC upload feedback gotcha.
- 2026-06-26: Added kiosk iPad browser-autofill login-confusion gotcha (disable autofill on shared kiosk devices).
- 2026-07-11: Added CMS tar import gotcha — `admin/checklist/*` flags are not reliably applied on import (observed: custom-home-page TRUE in tar but unset after import); verify checklist flags in the admin UI after any import.
- 2026-07-20: Added Shopper v2 account `date_format` gotcha — `account/v2/orders` and `account/v2/dashboard` miss `| strip` on the date_format capture, causing a format mismatch with order-details.
- 2026-08-14: Added the rule that shopper-supplied strings rendered on admin pages must be escaped, with the ordered response steps for suspected admin credential compromise (fix injection point, force site-wide logout, then rotate) and the multi-site bulk-password-reset timeout note. Added the rule that editing a confirmed order does not regenerate its production files — force refulfill, deleting the existing generated file first. Added wrapped-canvas mirrored-edge diagnosis (template definition and bleed value, not the renderer).
- 2026-09-09: Added symptom-first diagnostics — Add to Cart doing nothing with no network request is form validation (with the `checkValidity()` enumeration, the required-upload-behind-a-trigger cause and the `setCustomValidity()` persistence trap); an editor "Not Found" on one variant being a stale page cache, identified by empty product and theme ids in the POST, with the underlying core bug fixed 2026-09-08; Custom Type instances listing lexicographically because the sort custom field is a text type; bisecting from a known-good formula when `Error saving: Price isn't valid` names nothing; checking the container for GA4 event tags on "analytics is connected but I see nothing"; enumerating a live page before creating a second analytics property; a de-collectioned product staying live and orderable while the feed self-heals, with inventory tracking or `sold_out` as the only suppression routes; and the rule that intermittent failure is a bug rather than a missing link or SKU. Added three methods: transport rule rather than mailbox forwarding when copying mail to an ingestion endpoint, shipping the generator rather than the output with a hash comparison, and verifying a parent asset's live version by the absence of the new symbol rather than by a delivery record.
- 2026-07-28: Added Collection Filter Drilldown blank-PDP entry — stale or invalid dependent filter values break the drilldown; fix is a three-tier selection cascade in `product/product-details-filter` and `product/details-filter-dual-mode`.
- 2026-08-29: Added Optimising 360-degree product spin GIFs — measured savings table (lossless gains nothing; lossy plus every-2nd-frame is roughly 87% smaller), the frame-dropping trap that silently speeds up the rotation and how to recompute the delay, and the larger win of serving a static first frame on collection grids. Added Recommended Admin Security Hardening (rename admin URLs, enforce 2FA, block admin via the main domain), flagged as unverified against the admin UI.
- 2026-09-19: Added two entries. An AI-generated template that crashes the importer with no useful error, with the embedded-image resolution check (observed: a 305 MP asset) and WebP quality 90 as the replacement default. A customer's old project showing broken images because the images have been deleted on schedule (6 months after an ordered cut print, 3 years after any other ordered project), with the inactive-user and saved-cut-print routes to the same symptom.
- 2026-09-29: Security hardening: separate admin host and 2FA are now platform behavior. Removing a product breaks pages whose default filter value names it; the Paginate NoMethodError form and its fix. Hidden-product detection by diffing /v1/products.json against per-id reads.
- 2026-10-06: `Price isn't valid`: a product price formula must evaluate at quantity 1, so a tier ladder must start at 1 (or 0). AI-generated template entry: shrinking a heavy archive by palette-quantizing overlay PNGs.
- 2026-10-06 (later): Added Slow Previews (heavy PNGs in options or uploads, convert to JPEG or WebP) and Template Output Set to JPEG (text cannot print 1c black; regenerate first on a corrupt-image preflight error).
- 2026-10-17: `style onload`: an auto-submit inside `section.checkout-page` can fire twice; cap attempts per cart. Production File Regeneration: a production file can be rendered from the admin project page without an order. Stale page cache: a product attribute save does not clear every design page's bare URL; save the design to refresh.
- 2026-10-22: Added Stripe: Payment Form Unreadable on a Dark Site (no `appearance` on the Payment Element, per-site fix through `checkout/extra-checkout-code`). Added Edits to a Page Do Nothing (a layout with no `page.content`; rendering rule inferred; audit check). Added A Component Looks Wrong on One Site Only (site `custom.css` leaking into embeds: heading colors and generic classes, high-specificity link colors, `img:hover` transforms; delivery checks). Added the check for `auto_confirm_orders` before any test order on a live site.
- 2026-11-09: Added Phones Show the Tablet Layout (`:has()` adds its argument's specificity). Added A Product Is Missing From Storefront Search (search reads the daily crawl's product feed; leading-whitespace links fixed 2026-11-04).
- 2026-11-13: Five symptom pointers: design tool Add to Cart redirected, blank images from missing assets, cart error from a shipping formula, slow first preview slide, uploaded photo lost on a size swap.
- 2026-11-20: Guest Checkout: closing self-registration means closing the checkout create-account form too. New section: debug output on the live checkout shows only for debug-tagged accounts.
- 2026-11-21: Symptom pointer: products vanish when a collection filter is ticked (field empty or undefined).
- 2026-11-27: REPLACED the iOS HEIC entry with "iOS: Nothing Happens After Picking Many Photos" (picker wait on every iPhone and iPad, upload dialog notice, advice). New: page shows only header and footer from an inline script closed with `<\/script>`; a link crawl logs itself out; empty filter links after unpublishing a product family; registration and guest checkout broken after a domain change (reCAPTCHA domains); "unsupported characters" from hidden emoji or stacked hairline images.
- 2026-11-30: iOS picker wait: nothing drawn by the page is visible, the notice screen is left on tap, when the notice shows; no spinner on iPhone.
- 2026-12-11: New § A Lab Cannot Edit a Shared Template: It Needs Its Own Copy (copy, unpublish the shared originals, republish; a copy stops inheriting updates; MSP and own sets are separate templates per size and orientation; `is_group` pending).
- 2026-12-11: New § one print size cannot be added to the cart: product linked to a missing template.
- 2026-12-21: Ten symptom pointers: cart Edit opens the wrong view (`cart_edit_url`), identical items on one order (`book_id`), 0 lines on the admin order page, custom field write saves nothing, cut print quantity stuck at 1, connector does not save descriptions, template sample photo printed, long name wraps in print, multi-page PDF uses page 1, white border missing in production.
