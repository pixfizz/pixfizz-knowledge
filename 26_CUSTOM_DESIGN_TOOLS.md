# 26 — Custom Design Tools

**Authority Scope:** custom design tools as a class — what they are, the estate that
exists, how one is configured, mounted, installed and verified. Per-tool behaviour
and current status.

**Not in scope:** the standard Design Tool (the platform editor) — that is
`17_DESIGN_TOOL.md`. The browser-side engineering rules shared by every tool stay in
`17_DESIGN_TOOL.md` § Custom Design Tools — Browser-Side Rules; this file points at
them rather than repeating them.

_Last updated: 2026-12-21_

---

## 1. What a custom design tool is

A **custom design tool** is a browser-based tool that mounts on a Shopper product
page, takes a customer's own artwork or specification, checks it, prices it where the
platform cannot, and writes files and values onto the orderline. It replaces the
standard editor for products the editor was never meant to serve: a print-ready PDF
supplied by a designer, a contour-cut sticker, a gang sheet packed from many small
images, a document copied at a copy-shop rate card.

It is **not** a Design Tool Configuration, and it is not a theme. A product runs
either the standard editor or a custom tool, never both.

### When a custom tool is the right answer

Reach for one only when all of the following are true. Anything less is a template
with options and variants, which is cheaper to build and cheaper to install.

- The customer supplies a finished file, or specifies rather than designs.
- Something must be **checked in the browser** before the order is taken — page
  count, trim size, bleed, resolution, cut geometry.
- The price or the production file cannot be derived by the platform from variant
  selections alone.

The pricing point is the common one and it is worth stating plainly: **a Pixfizz
pricing formula sees `value`, `quantity`, `units`, the `pages` family and Price
Variables, and is blind to option and variant selections.** A rate card that depends
on paper × colour × sides × binding cannot be expressed as a formula. A tool resolves
it in the browser and writes one number to a single number variant whose formula is
`value`. See `30_PRICING_ENGINE.md`.

### Price ladders read the platform price

Where the platform *can* price the product (variants and a product formula), a tool that
shows a quantity ladder reads the platform's price and never computes one. Platform-level.
*Verified by query on a client's live products, 3 Oct 2026.*

- Endpoint, the same one `px-product-price` uses:
  `GET /v1/products/<product id>/price_forecast.json?print_theme_id=<design id>&variants[<CODE>]=<value>&...&quantity=<n>`
- Response: `{ parameters, price, variants_applied: { <CODE>: amount }, template_options_applied }`.
  `price` is the **unit** price; `px-product-price` displays `price * quantity` unless
  `unit-price="true"`.
- Build the query with the element's own `priceQueryParameters()` (it skips invalid and
  non-pricing options and hidden triggered children), then override `quantity`. Fallback:
  checked, enabled `variants[...]` radios plus `print_theme_id`. The endpoint accepts
  `template_options[code]` parameters exactly like `variants[code]`, and
  `priceQueryParameters()` already includes them (see § 4, stores that price with template
  options).
- Variant amounts are additive to the base unit price. Amounts with `/quantity` in their
  formula (setups, lamination) change per quantity; the rest do not.
- About 160 ms per call; ten quantities in parallel are fine. Cache per variant set.
  Same-origin only; a collection custom field page can call it too.
- A ladder that shows `round(price * qty, 2)` matches the cart, because the cart line total
  rounds the product, not the unit. See `30_PRICING_ENGINE.md`.
- **Books counted in spreads take system pages.** On a book product with the product custom
  field `spreads_as_pages` on, `product/design-now` shows printed pages but submits system
  pages: the `book[pages]` option value is the count and its label is `(count - 1) * 2`
  (label 16 = value 9). The pricing formula and `price_forecast.json?pages=N` both work in
  system pages. A tool that prices a book by page count reads `custom.spreads_as_pages` from
  `/v1/products/<id>.json` and converts: system = printed / 2 + 1. `pages` alone is enough for
  a product priced by formula with no paper option. Template-level (`spreads_as_pages`) and
  platform-level (`pages`). *Verified by reading a live page and by query, 2026-10-21.*

### When the tool computes the price

Where the tool computes the price from a rate card (the uploaders), the tool writes one figure
to a number variant whose formula is `value`. **The rate card lives in the product custom field
`px_rates`** (Corrected 2026-10-13: it previously rode in the mount), because OrderHub and the
point of sale read product custom fields but not template options, and must price from the same
numbers as the website. Decided by Pixfizz, 2026-10-13.

- `px_rates` is a **snippet-type** product custom field (text fields cap at 256 characters,
  `51_CUSTOM_FIELDS_REFERENCE.md`). One fixed name on every site and every tool; the card's
  `mode` key names the pricing engine. Description: "Price card (JSON) for the custom design
  tool on this product. Read by the tool and by OrderHub. Leave empty on products without a
  tool."
- The definition must exist on each site (Product object) before a value can be stored; it
  belongs in the shopper24 custom fields kit. The mount stays: it switches the tool on and holds
  display configuration only.
- The tool cannot read `product` inside its mount, so the parent snippet `product/design-now`
  prints the field as `<script type="application/json" data-px-rates data-px-source="product">`
  when it is not blank. Tools read that tag first and fall back to a card in the mount. A
  `px_rates` value that is not valid JSON disables pricing; the tool never falls back to the
  mount card in that case.
- A snippet-type field prints byte-identical through `{{ product.custom.px_rates }}`.
  *Verified by query, 2026-10-13.*
- **Mode `area`** prices anything sold by size: graduated or whole tiers per stock, a minimum
  per item, and extras priced each, per area, per linear foot or per grommet, in `sq_in` or
  `sq_ft`. Its engine file is `pricing-area.js` (version 1). The tool writes the size and
  choices to generic variants without a tool prefix (`px_width_in`, `px_height_in`,
  `px_stock`, `px_price`, plus `px_hanging`, `px_depth`, `px_edge`, `px_edgecolor`,
  `px_grommets`), and OrderHub reprices an order line from those values. A counter-only
  product (not published) can carry the same card so staff price a custom size in OrderHub
  from width and height. This replaces per-stock area Number variants with range-hash Ruby
  formulas, which OrderHub cannot evaluate. The three pricing types side by side are in
  `30_PRICING_ENGINE.md`. Shopper standard. *Stated in the tool build, 2026-10-22; OrderHub
  repricing not verified here.*
  **Engine version 2 (metric cards).** From `pricing-area.js` version 2 (Custom Sized Prints
  0.5.0) an `area` card can use `sq_cm` or `sq_m`, but only with `"engine": 2`; a version 1
  copy of the engine (OrderHub, POS) then refuses the card (reason `engine`) instead of reading
  square-meter rates as square inches, and a metric unit on a card without `"engine": 2` is
  refused as `bad-engine`. Metric area is measured in mm rounded to the micron, so the website
  and an order line read back in mm land in the same band. New extra part `lin_m` (per linear
  meter). Order lines may carry `px_width_mm` / `px_height_mm` instead of `px_width_in` /
  `px_height_in` (inches win when both are present). An inch card prices exactly as in
  version 1 (16 cards, 11,600 random selections, 0 differences between the two engine files).
  The tool side is `cp_size_unit: 'mm'` (28 § Custom Sized Prints). Tool-level. *Not verified
  (stated in the tool build, 2026-11-03; engine comparison run in the build, not on a live
  site).*

**One price engine for the tool, OrderHub and the POS: `pricing.js`** (standard agreed with
OrderHub 2026-10-13 and 2026-10-14; not verified, the first tool on it is still a prototype).
- The engine is its own file, plain JS with no dependencies and no DOM, running in the browser
  and in Node. Entry point `PxPricing.price(card, selections)` returns
  `{ unit, total, qty, breakdown }`; `card` is the `px_rates` JSON. The tool bundles the file
  unchanged; OrderHub and the POS load the same file.
- `PxPricing.version` is a whole number starting at 1. Bump it only when a change could change a
  price for the same card and choices; a rate change is a `px_rates` edit, never a version bump.
  Every version is kept, so an order reprices on the version that sold it.
- The card declares the minimum engine version it needs (`"engine": n`, missing = 1). A tool or
  OrderHub holding a lower version refuses to price rather than guess.
- OrderHub and the POS price from variants (custom and POS orders carry variants only), so the
  tool writes the computed price to `px_price`
  (number variant, formula `value`) and the choices as text variants (`px_size`, `px_paper`,
  `px_sides`, ...), with `pos_hidden` on anything the POS should not show. Because variant
  values are customer-facing labels, `pricing.js` owns both directions: it writes the variant
  values and reads them back to reprice, so the tool and OrderHub cannot drift.

When a lab supplies its own Ruby pricing formulas for such a product, keep its
tables unchanged in the rate card and run the formulas as an **acceptance oracle**: every
selection must match to the cent. Tool-level. *Verified by test, 5 Oct 2026.*

- Compute each term in the same order as the formula (`run * sheets * rate / units`), sum,
  then round in two steps: `Math.round(Number(sum.toFixed(9)) * 100)` in JS,
  `(sum.round(9) * 100).round` on the Ruby side.
- Why: Ruby `Array#sum` uses compensated (Kahan-Babuska) summation and JS `+` does not. Without
  the 9-decimal step, 218 of 97,200 booklet cases differed by one cent on half-cent sums such
  as 12.495.
- **A tool's price call sends every variant the tool sets on the project, and caches by all of them.** `price_forecast` prices a left-out variant at its default value (`30_PRICING_ENGINE.md`), so a tool that sets a placement variant but sends only size and sides shows the default placement price while the cart charges the chosen one: invisible on a site where placement is unpriced, wrong where it is priced. When sizes carry different prices (2XL, 3XL), total per size, never from the first size of a group. Platform-level. *Verified by query, 2026-11-23.*
- How the platform itself rounds a Ruby pricing field is **not verified**.

---

## 2. The estate — registry

Every tool currently in existence. **Status was recorded by Pixfizz on 19 September 2026
and brought up to date on 6 October 2026** from the tool build documents, the 29 September
install sweep (below) and live queries on shopper24 and experience.pixfizz.com between 3 and
6 October. Versions marked "on shopper24" were read from the parent asset (verified by query);
the rest are from the asset source or the build document. A tool absent from this table does
not exist.

| Tool | Asset | Version | Prefix | Mount option | Status |
|---|---|---|---|---|---|
| Sticker Designer | `sticker-designer.js` | 5.30.0 on shopper24 (banner `2026.09.15-1`, 6 Oct) | `sticker_` / `stk_` args | `sticker_artwork` | **Live** on several client sites and on experience.pixfizz.com. Needs updates (§7). |
| Gang Up (DTF gang sheet) | `gang-up.js` | 1.2.0 on shopper24 (5 Oct) | `gangup_` / `gu_` args | `gangup_artwork` | **Live.** Auto-trim on every site; cut path built, off unless a site's mount turns it on. |
| Business Cards | `business-card.js` | 1.0.1 on shopper24 (`@version 2026.09.15-2`, 6 Oct); 2.0.0 built for the recall | `bc_` | `bc_artwork_front` (live installs); `bc_mount` from 2.0.0 | **Live** on 16 templates across 12 client sites, plus experience.pixfizz.com. In-place recall to the variant standard prepared 29 Sep. |
| Cover Studio | `cover-studio.js` | `1.8.0` | `cvs_` | template option per install (`cvs_mount` planned) | **In test.** Installed on two client album and layflat ranges. |
| Publication Upload | `publication-upload.js` | 1.13.2 | `pu_` | `pu_text` (`pu_mount` planned) | Built. Installed on two client sites (publication programs). Production status not restated since 19 Sep. |
| Document Uploader | `document-uploader.js` | 1.3.2 on shopper24 (6 Oct) | `du_` | `du_mount` | **Live** on two client sites (go-live 27 Sep; a third site reported, not verified) and on experience.pixfizz.com, test order placed 6 Oct. To be replaced by Uploader 2.0. |
| Booklet Uploader | `booklet-uploader.js` | 1.5.1 on shopper24 (6 Oct) | `bu_` | `bu_mount` | **Live** on one client site and on experience.pixfizz.com, test order placed 6 Oct. Fork of Document Uploader; to be merged into Uploader 2.0. |
| Uploader 2.0 (documents, booklets, forms) | one asset replacing the two uploaders | prototype (5 to 6 Oct) | `px_` codes, `tool=uploader` in `px_spec` | reads `du_mount` and `bu_mount` | **Prototype.** Modes `flat`, `booklet`, `forms`. Nothing built on the platform. |
| Flyer / Brochure (flyer-fold) | `flyer-fold.js` | 0.5.2 on shopper24 (3 Oct); 0.6.0 in progress | `flyer_` / `fld_` args | one mount per template | **Live on one client site** (hidden pages). Not yet proven on a second site (§7). Demo template on experience.pixfizz.com. Successor Flyer / Brochure 1.0.x (`product/flyer-brochure`, `ff_` args, `px_mount`) is documented in 28 § Flyer / Brochure, including the 1.0.x limits (no child variant trees, file carriers not hidden). *Verified by reading source, 2026-11-02.* |
| Fan Face | `face-fan-designer.js` | delivered 30 Jul 2026 | `facefan_` | `facefan_artwork` | **Not ready.** Head cut needs real AI segmentation to be sellable. Installed on two client sites (29 Sep sweep). |
| Design Brief (Design Service) | `design-brief.js` | `1.0.0` | `dsn_` | `dsn_mount` | **Unfinished.** Demo install on experience.pixfizz.com. |
| Film Order Builder | `film-builder.js` | prototype, no version | `pxfb_` | host element `#pxfb` | **In progress** (status of 19 Sep). Rate card in the asset is demo data. |
| Custom Framing | not recorded | - | - | - | Demo install on experience.pixfizz.com only (29 Sep sweep). |
| Upsell Studio (platform extension) | `upsell-studio.js` | `0.1.0` (unreleased) | `us-` / `us_` args | `upsell-studio/mount` (cart and offer pages) | **Live on one client site** (18 Nov 2026); not on experience.pixfizz.com yet. Rules: § 7. |
| Greeting Card Studio | parent asset on shopper24 | 0.5.x (October 2026) | `gcs_` | Pages page `page_content` block | **Live** on several client sites and experience.pixfizz.com (§7). |
| Photo Book Studio | parent asset on shopper24 | 3.4.4 (24 Oct); 4.0.1 by 3 Nov (3D hero from the parent mount) | `pbs-` (`pbs-config`) | not recorded | **Live** on several client sites and experience.pixfizz.com (§7). |
| Wall Design Studio | `wall-design-studio.js` | 0.8.6 on shopper24 (27 Oct) | `wds_` | not recorded | Engine live for a print-on-demand wall tile range (§7). |
| Wall Designer | not built | prototypes 0.2.1 (metal and acrylic) and 0.3.0 (magnetic wall tiles) | - | - | **Prototype**, 6 Oct. Baseline test template built 26 Sep. Nothing installed. |
| Board Engraver | not built (`board-engraver`) | prototype 0.0.1 (27 Sep) | `be_` | `be_mount` (proposed) | **Prototype.** Awaiting review. |
| Custom Sized Prints | not recorded | 0.2.1 stated as shipped (22 Oct); 0.3.0 room scenes in local render | `cp-` classes; generic `px_` codes | not recorded | **In build.** Priced by `px_rates` mode `area` (§ 1). Where it is installed is not stated in the sources (22 Oct). |
| Restoration Estimator | not built | - | `rst_` | `rst_original` | **Specified 4 Aug 2026, never started.** Needs revisiting. |
| Acrylic Statue Designer | not built | - | `astat_` | `astat_artwork` | **Specified 21 Aug 2026, never started.** Needs revisiting. |
| Collage Wall | not built | - | - | - | **Unfinished.** Its template emitter is the reference shape for the Wall Designer baseline test. |

Rows for Greeting Card Studio, Photo Book Studio and Wall Design Studio were added 2026-10-29 from working notes, not from a new sweep; Calendar Studio and other studio tools are not yet recorded here.

**Version banners are not reliable on every tool.** Three cases found on 19 Sep:
Sticker Designer's header banner still read `2026.08.26-11` while the asset was
v5.30; Cover Studio's file is named `cover-studio-v1.7.js` and its `VERSION`
constant reads `1.8.0`; Business Cards and Gang Up carried a `@version` banner but no
`VERSION` constant, so the deployed build could not be confirmed from the console.
Since then Gang Up 1.2.0 exposes `VERSION` as `window.GangUp.version` (verified by query,
5 Oct; 1.1.0 had bumped the constant and left `window.GangUp.version` at a date build, so
grep the asset for every exported version string when bumping), and Business Cards 2.0.0
carries a semver `VERSION` constant, but the live parent still runs 1.0.1 without one.
**Every tool should expose a `VERSION` constant and log it at init**, because an
asset is aggressively browser-cached and "did my change deploy" is otherwise
unanswerable. Document Uploader, Booklet Uploader, Publication Upload, Cover Studio
and Design Brief do this correctly.

**Checking which version a live site runs.** Read the console `[<tool>] ready <version>` line
in a browser; a curl of the page HTML is not enough, because most tools load their asset
dynamically (fetching the hashed CDN asset and searching it for `VERSION` also works). Console
messages accumulate across navigations in one browser tab, so a ready line can belong to the
previous page: check the page HTML for the asset as well. Wall Design Studio and TilePix Wall
Studio both log under `[wall-designer]`; tell them apart by version (0.8.x against 0.6.x) and
the log keys (materials and layouts against pieces). Film Roll Builder, Prints Review, Custom
Framing, Upsell Studio and Creative Studio log no version yet; match them by their DOM classes
(for example `frb-*`) until they do. Template-level. *Verified in a live client site audit,
2026-11-18.*

### How the install list is found

On 29 Sep 2026 every Shopper site was swept from the super admin (verified by query): of 1,857
websites, 912 have products and 182 are Shopper sites (their `cms_snippets` list
`admin/checklist/*` or `shopper/*`). Every product and template on those 182 sites was read,
and the template export of every template whose product name or code matches a tool keyword,
and of every template id from 46000 up, was searched for `snippet 'product/<tool>'` inside
`custom_script`. **Limit:** a tool mounted on an older template whose product name matches no
keyword would be missed; none is known. Several subdomains can share one product list; each
such group is one install. Demo and test sites (experience, baseline, training and backups)
are not counted as installs.

### Related, but not custom design tools

- **Product Previews: Live Finish and 3D Preview** (`live-finish.js`, `preview-3d.js`; mounts
  `lf_mount`, `p3d_mount`) show the finished product beside the editor and write nothing to the
  orderline. Their own category, mounted and configured like a tool but not a tool. See
  `27_LIVE_FINISH_AND_3D_PREVIEWS.md`.
- **Photo Prints review modal (`prints-review.js`, prefix `prv-`)**: a parent asset
  that adds a review step to the platform's own photo prints flow. It mounts from
  `product/prints-review` and is gated on `admin/checklist/prv-enabled`, not on a
  `custom_script` template option.
- **1 Hour Frame (framing)**: shipped as eight templates and products with baked-in
  custom fields, not as a browser tool. The `framing_*` product fields in
  `51_CUSTOM_FIELDS_REFERENCE.md` are from the earlier framing-tool spec.

---

## 3. Anatomy of a tool

Five parts, and **all five live on the shopper24 parent**. A child site can only
override a snippet the parent already has; it cannot create one. A lab admin cannot
install any of this, and an instruction telling them to would fail with a blank
render rather than an error.

| Part | Where | Note |
|---|---|---|
| `<tool>.js` | Site asset on the parent | The whole tool. |
| `product/<tool>` | Parent snippet | Markup, config resolution, the script tag. |
| `style/<tool>` | Parent snippet | Scoped CSS. |
| The mount | `custom_script` custom field on one template option | Per template. **Travels with a template export.** |
| Template options | Per template | The tool's contract: what it writes to the orderline. |

The shared foundation is installed **once** and consumed by every tool: `px-notify.js`,
`style/px-notify`, `product/px-notify-boot`. It is not part of a tool's delivery. A
tool must fall back to a plain banner and log `[<tool>] px-notify.js did not load`
rather than aborting, and must **never load the shared asset from inside its own boot
block** — one parse error there takes down the shared layer and points the symptom at
the wrong file. A `px-notify` toast that carries an action ignores `ttl`: it stays until closed, so
give action toasts a close path and do not rely on `ttl` to clear them. *Seen in a tool build on a
client site, 2026-11-03; not verified by query.*

`product/px-artwork-place-boot` and the shared px-artwork-place engine are the same
shape: shared, loaded separately, and every call into them fails open.

**Tool assets: one fixed-name asset per tool, replaced in place.** The asset edit screen
(`admin/assets/<id>/edit`) has an Upload field that replaces the file in place, keeps the name
and gives no warning when the new file is a different tool (`61_PIXFIZZ_API.md` § 13c
*Assets*). A wrong pick there once replaced one live tool's asset with another tool's file, and
the product page rendered an empty root with no console error. *Incident verified by query,
2026-10-14; rules set after it.* *Corrected 2026-11-09: the rule set after that incident was a
versioned asset name per release (`<tool>-<major>-<minor>-<patch>.js`) and a new asset for
every version; Pixfizz decided on 2 Nov 2026 to use one fixed-name asset per tool, replaced in
place, with the checks below kept.* (Matches `17_DESIGN_TOOL.md` on asset replacement.)
- Every tool has **one** JavaScript asset with a fixed name (`<tool>.js`). A new release
  replaces that asset in place (Assets, the tool's asset, Upload). No versioned file names and
  no snippet change to point at a new file. *Decided by Pixfizz, 2026-11-02.*
- The version lives inside the file (header comment and the tool's version property) and in
  the changelog; that is how a live check confirms what is running.
- Two tools never share a name stem.
- Install steps give the exact asset edit link (`admin/assets/<id>/edit`) read from the admin,
  plus the asset name, so the right row is replaced.
- After any asset upload on the parent, fetch the served file and confirm its first line names
  the right tool and version, then load every page that uses it and check that the tool root
  has children (an HTTP 200 is not proof).
- **Upload the new asset before a snippet change that drops an element.** When a release removes
  an element from the tool's snippet (for example a hidden file input), upload the new asset
  first: the new asset ignores the missing element, while the old asset breaks on the new
  snippet. Template-level. *Seen on a tool release, 2026-11-04; not verified by query.*
- **A designs file format change installs the tool first.** When a new designs (data) file
  format moves something out of a layer the old tool already draws (a side's fill and
  background photo moved from `art` to `bg`), the old tool shows the side without it (white
  text on white). Replace the tool JS first (it reads both formats), then the data file, never
  the other way round. Check backward compatibility by rendering the new JS with the old data
  file: it must match the old JS pixel for pixel. Template-level. *Verified by local render on
  a tool release, 2026-11-03.*
- Before a demo or webinar, run the link check after the last change, not before it.

### Open the platform upload dialog standalone

**Every custom tool that takes a customer file (photo, artwork, logo) must open the platform
dialog.** Never a tool-built file input, gallery picker or QR flow, so the shopper always gets the
same sources as the store's own upload buttons (This Device, My Galleries, phone by QR, and
whatever else the site enables). (Corrected 2026-10-22: previously "should open".) A plain
`<input type=file>` is only the fallback when `customElements.get('px-upload-dialog')` is
undefined on the page (a test harness), and it logs a `console.error`. Dropping a file on the
tool is a shortcut beside the dialog, not a replacement. Sources `local galleries qr`: pass `qr` always. `px-upload-dialog` drops `qr` itself only on
phones (when `(max-device-width: 599px), (max-device-height: 599px)` matches); it does not look
at the pointer. A tool-side `pointer:fine` gate hid the phone QR on store kiosks (touch screens,
`pointer:coarse`), exactly where a customer with photos on a phone needs it; tools that still
carry that gate should drop it. *Verified by reading the platform bundle and live on a kiosk
host, 2026-11-23.* `multiple` for several files;
`login-modal-enabled`. A local file is read from the capture-phase `change` and used at once;
a gallery or phone pick is fetched from `result.url` on `upload-success`, never from
`preview`. *Decided by Pixfizz, 2026-10-04, restated 2026-10-19 after two tools shipped their
own pickers.* Platform-level component; button classes and wording are template-level
(Shopper 24). *Verified by query, 2026-10-04, bundle 20261002143509, and on
experience.pixfizz.com, 2026-10-19; Google Photos behavior not verified.*

**A tool opens calm:** at most one sample on load, and only the first step open before the
customer's first file. *Decided by Pixfizz, 2026-10-19.*
- **Calm does not hide what the product is.** Before the first upload, step 1 shows one
  plain-text line naming the key choice that follows, with its range and from-price, read from
  the site's own products and `price_forecast` and never hard-coded (for example "Sizes 8 x 10
  to 24 x 36 in, from <price>. You choose yours after you upload."). No controls; hide the line
  once the customer's files are in. A sample preview says what it shows ("This is a sample at
  16 x 20 in"). Template-level. *Decided by Pixfizz on a studio review, 2026-11-02.*
- **A photo studio never requires more than one photo to order.** One photo plus text is a
  valid product; forcing a second photo sends the customer out of the studio. Layout families
  that need more photos keep their own minimums, but at least one layout accepts a single
  photo. Hint copy: "Up to N photos", never "2 to N photos". *Decided by Pixfizz on a studio
  review, 2026-11-02.*
- **Every studio ships the designed loader from day one**, at boot (in the server-rendered
  snippet markup, so it shows before the JS arrives) and on the stage: a product illustration
  that assembles, a title line, rotating uppercase status lines on a 10 s cycle, and a still
  frame under reduced motion. Keep the stage loader up at least 1.5 s from page start so it
  never flashes. Loader class names take the tool's own namespace (the B2B shell already uses
  `.ff-ld`). *Decided by Pixfizz on a studio review, 2026-11-02.*

- How: `const d = document.createElement('px-upload-dialog'); d.setAttribute('multiple',''); d.setAttribute('sources','local galleries qr'); d.setAttribute('gallery-id', gid); /* button classes and text attributes, below */ document.body.appendChild(d);`
  Listen for `upload-success`, `close` and `cancel`, and remove the element when done.
  **Without `sources` the dialog shows This Device only** (verified live, 2026-10-19). The
  platform's own `px-image-upload` builds the dialog the same way and copies `sources`,
  `max-size`, `gallery-id`, `dropbox-app-key`, `google-client-id` and every `upload-dialog-*`
  attribute onto it (verified by reading the live component source).
  It mounts and opens itself as a native modal dialog in the top layer (see the z-index
  gotcha in `50_SHOPPER_TEMPLATE_REFERENCE.md` § 17). Its markup is light DOM
  (`dialog.px-upload-dialog`, `.px-ud-*`), so a class on the element plus scoped CSS styles it.
- Attributes: `multiple`, `sources` (space-separated: `local`, `galleries`, `url`, `camera`,
  `qr`, `dropbox`, `google_photos`), `max-size`, `max-files`, `gallery-id`, the four
  `login-modal-*` attributes (`17_DESIGN_TOOL.md` § Login inside the upload dialog),
  `dropbox-app-key`, `google-client-id`, the text labels, and the button classes.
- **Pass the button classes, or the dialog looks unstyled.** Without them every source button
  renders as `class=""`, a browser-default grey button. The standard Shopper upload passes them
  through `px-image-upload` as `upload-dialog-*` attributes, copied onto the dialog with the
  prefix stripped. To match Shopper 24 set directly: `button-class="btn btn-xs"`,
  `source-button-class="btn-outline-secondary"`, `local-source-button-class="btn-primary"`,
  `confirm-button-class="btn-secondary"`,
  `picker-load-more-button-class="btn-xxs btn-outline-secondary"`,
  `google-photos-picker-link-button-class="btn-primary"`, plus the text attributes
  `main-panel-title`, `upload-info-text`, `source-button-local-text`, `galleries-picker-title`,
  `close-button-title`, `back-button-title` and `qr-picker-info-text`. All class attributes the
  dialog reads: `button-class`, `source-button-class`, `local-` / `galleries-` / `url-` /
  `camera-source-button-class`, `picker-load-more-button-class`, `confirm-button-class`,
  `select-all-button-class`, `ios-picker-notice-button-class`, `login-link-button-class`,
  `login-button-class`, `google-photos-picker-link-button-class`. *Verified by reading source
  (cms_bundle.js) and live, 2026-10-14.*
- **The dialog has no button look of its own.** `cms_bundle.css` gives `.px-upload-dialog`
  layout only; the source, close and footer buttons get their look only from the class
  attributes the caller passes, read into `data.button_classes`. Without them they are
  browser-default grey square buttons on every theme. A site whose `style/custom.css` styles
  `px-upload-dialog dialog button[class=""]` hides the gap on that site only. *Verified by
  reading cms_bundle 20261021074014 and by query on two live sites, 2026-10-21 and
  2026-10-22.*
- **The classes are read once, when the element connects.** Setting the attributes after
  `appendChild`, or patching the class prototype's `connectedCallback`, changes nothing
  (custom element callbacks are captured at define time). Set every attribute before
  `appendChild`; after the fact only a fix on the rendered light-DOM buttons works.
  Platform-level. *Verified by query, bundle 20261021152157, 2026-10-22.*
- **The canonical class set is the standard Shopper upload's** (`product/px-option`): the
  `btn btn-xs` / `btn-outline-secondary` / `btn-primary` / `btn-secondary` /
  `btn-xxs btn-outline-secondary` / `btn-primary` set above. On a dark child site these
  render correctly through the site's own `.btn` rules. Template-level (Shopper 24).
  *Verified by reading source and on a dark child site, 2026-10-22.* Every tool sets the full
  set, or styles its own scoped dialog class (`px-upload-dialog.<prefix>-pud`) completely.
  A repo check catches the miss: any source file containing `px-upload-dialog` must also
  contain `local-source-button-class`. Proposed for the parent and not built: a
  `helpers/px-upload-dialog-defaults` snippet, included in `layouts/index` before
  `integrations/custom-body-scripts`, whose MutationObserver gives any unclassed dialog button
  the Shopper classes and logs a console warning (a safety net only; tested by injection on
  one child site, 2026-10-22).
- **Contrast in the window is fixed on the site's button tokens.** "This Device" carries
  `btn-primary`, whose colors are the site snippets `style/color-button-bkg` (background) and
  `style/color-button-label` (text); hover uses `style/color-button-bkg-hover` and
  `style/color-button-label-hover`, the border `style/color-button-outline`. A tool must not
  restyle the window, so a contrast problem there is fixed on these tokens, per site (a child
  override). Check per site: label on background at least 4.5:1, and hover label on hover
  background too. A stock white label fails on light brand colors (an orange at 2.05:1 and a
  green at 3.6:1, with its light hover at 1.7:1, were fixed by a dark label or a darker
  background). `style/color-primary` drives the pressed state (`.active`) with white text and
  is not covered by this fix. When bringing a tool onto the upload standard, grep the site's
  Pages page content for old skins (`gcs-pud`, `cs-pud`, `.px-ud-`) and remove them.
  Template-level (Shopper 24). *Verified by query on three lab sites, 2026-11-04.*
- **File types: This Device accepts a fixed list, `SUPPORTED_FILE_TYPES`:** `image/png`,
  `image/jpeg`, `image/webp`, `image/heic`, `image/heif`, `image/tiff`, `application/pdf`
  (`.png .jpg .jpeg .webp .heic .tif .tiff .pdf`). The dialog writes it straight into its file
  input; **`px-upload-dialog` has no `accept` attribute** (`accept` belongs to
  `px-image-upload` and `px-file-upload`). The phone QR page (`/upload/qr_uploader`) and
  Dropbox use the same list. A 2-page PDF uploaded through the dialog gave an id, page 1's
  size at 300 dpi as `width` / `height`, the original PDF as `url` and WebP thumbnails. In
  `px-image-upload` a one-page PDF works end to end (an image at 300 dpi, crops, reaches the
  project and the production PDF); a multi-page PDF uses page 1 only, with no warning to the
  customer, so a two-sided file needs one PDF per side. *Verified live, 2026-12-17.*
  Platform-level. *Verified by reading source and by query on a Pixfizz test site, bundle
  20261019115227, 2026-10-19; a PDF sent from a real phone through the QR code, and how an
  uploaded PDF shows in My Galleries, not verified.*
- **The default wording says photos.** `main-panel-title` "Upload Photos",
  `qr-picker-info-text` "Scan QR code to upload images from your phone:",
  `ios-picker-notice-title`, `ios-picker-notice-text` and `ios-picker-notice-button-text`
  ("Choose photos"). The dialog has no drop zone and no hint text; the local source is a
  button (`source-button-local-text`, default "This Device"). **A print-artwork tool sets all
  five text attributes in print wording** and leads with PDF: title "Upload your artwork",
  local choice "Choose your PDF", and "PDF recommended. PNG or JPG also accepted." on its own
  upload card and header hint, with no photo wording anywhere. Because the dialog lets every
  listed type through, the tool turns away in its own code the types the product cannot print
  (HEIC and TIFF for print artwork) with a message that names PDF first. *Decided by Pixfizz,
  2026-10-19.* Proposed to the platform, not built: an `accept` attribute on
  `px-upload-dialog` falling back to `SUPPORTED_FILE_TYPES`, and a hint label under the local
  source button.
- Events on the element: `upload-start`, `upload-progress`, `upload-success` (once per file;
  `detail.changedFile.result` = `{id,width,height,filename,preview,url,thumbnails}`),
  `upload-error`, `close`, `cancel`. The dialog closes itself when done. On `upload-success` the
  platform's own upload displays the last entry of `thumbnails[]` and stores `db:<id>` as the
  option value.
- `upload-progress` detail is `{files, changedFile}` with no percentage field: show an
  indeterminate state. (`changedFile.progress` as `{loaded,total}` was read from source and not
  tested.)
- **Matching an upload result to a file.** Every event's detail is `{files, changedFile}`; each
  entry is `{progress, error, result}`, with no index, no original File and no source name.
  `files[]` keeps the order the files were added but is rebuilt for every event, and
  `changedFile` is a copy, so neither identity nor a file name tells which entry changed (names
  repeat). Keep your own list in the same order and, on each event, take the entry whose
  `result` or `error` is new since the last event (compare `result.id`). This Device files are
  added in input order before any event fires; gallery and phone photos arrive with `result`
  already set. Two uploads run at once, so results arrive out of order. *Verified by reading
  source, bundle of 2026-12-11.*
- **Closing the window.** Uploads already sent still finish and still emit `upload-success` to
  listeners on the element; nothing new starts. With two at a time taken in list order, at most
  the two oldest unfinished files are in flight and the rest never upload. A retry outside the
  window is `POST /upload/image` (FormData field `data`) from the same origin, the call the
  window makes. *Verified by reading source, 2026-12-16; the retry not yet run on a live store.*
- **Closing the inner `<dialog>` right after the pick does not stop the upload:**
  `upload-progress` and `upload-success` still fire, then the element emits `close` and removes
  itself. A tool can show the photo at once from the File (capture-phase `change`, below) and let
  the upload finish in the background. *Verified by query, 2026-10-14.*
- **The dialog re-opens itself after a This Device pick.** A tool that closes the window on the
  capture-phase `change` sees it re-open within about 200 ms: the component calls its own
  `showModal` to show "Uploading n of m" and closes when the uploads finish (barely visible
  with one small photo, up until done with several). Do not fight it by closing it again: show
  the photos at once behind it and **keep the `px-upload-dialog` element in the DOM until every
  upload has settled**, because the upload continues in that element. With `qr` in `sources`
  the window also POSTs `/upload/qr_code.json?max_file_size=...` when it opens; count only
  `/upload/image` requests when testing "one upload per photo". Platform-level. *Verified by
  query on the headline demo site, cms bundle 20261104082732, 2026-11-04.*
- **`result.preview` is a 250 px thumbnail** (`.../thumbnail/250/~/<file>`, 250 px on the **long
  edge**); `thumbnails` lists 150, 250, 600, 900 and 1200. Any size works by rewriting the number
  (`/thumbnail/2400/` gave 2400x600 from a 6000x1500 upload). A tool that draws the photo large
  on screen (wall previews, Live Finish, close-ups) must not draw from `preview`: use a working
  copy at long edge min(2400, photo long edge). Print files use `url`. *Verified by query,
  2026-10-14.* `url` and `preview` are on the site's own host (`https://<site>/fz/.../~/<name>`),
  so the full image draws to a canvas without tainting it and can be fetched same-origin: a
  tool can cut print files from `url` in the browser. A generated file (a print file) is
  uploaded without the dialog by POSTing FormData `data` to `/upload/image` with the CSRF
  token; the response carries the same fields. *Verified by query on experience.pixfizz.com,
  2026-10-19.* The multipart field `Filedata` (plus `name`) is also accepted, including with
  `?gallery_id=<project gallery id>` to put a canvas-rendered image straight into a project's
  gallery (pixel size kept); the field names `file`, `image` and `upload` answer 400 "failed
  to parse file from the request", and url-encoded `url` and `name` copy an existing upload
  by URL. *Verified by query on experience.pixfizz.com, 2026-10-26* (`61_PIXFIZZ_API.md`
  has the endpoint). A guest with no `gallery_id` also gets a stored image (default gallery).
  A PDF posted to `/upload/image` comes back as a 300 dpi raster of the page with bleed,
  while the original PDF stays downloadable at the returned `url`. *Verified by query,
  2026-10-24.*
- `gallery-id` routes uploads into that gallery; without it, uploads go to a hidden uploads
  area. **`gallery-id` is read only when the element connects**, like every other attribute:
  the component has no `observedAttributes`, so a `gallery-id` set after the window opens is
  ignored and those uploads land in the shopper's own uploads. Set it before the element is
  created, or create the project first. *Verified by reading source (cms bundle
  20261104175503) and by test, 2026-11-05.* **Create the project before the first upload**
  (at design pick), not in parallel with it: a project made while a guest's first uploads are
  still running ended up under a different guest once in five runs, and
  `GET /v1/galleries/<gid>/images.json` then answered 403. Platform-level. *Seen in a studio
  test build, 2026-11-05; not reproduced on demand.* Picks from My Galleries return the existing image id and are **not** copied into
  `gallery-id`: copy them server-side (`61_PIXFIZZ_API.md`, `POST /upload/image?gallery_id=`).
- To read EXIF or other local file data, add a capture-phase `change` listener on the dialog
  element; it receives the real File objects.
- Google Photos did not show with `google_photos` in `sources` and no `google-client-id` (not
  verified why).
- **Sign-in inside the dialog** (`login-modal-enabled`, verified by reading source): the form
  under My Galleries shows ONLY when `/v1/galleries/_mine.json` is empty and
  `/v1/users/me.json` says anonymous, so a guest who already owns a gallery sees it and gets no
  sign-in form. The form posts `/v1/session.json` `{email,password}` as JSON, then polls
  `/v1/users/me.json` every second until signed in, then loads galleries, with no page reload.
  Forgotten-password and registration links open in a new tab, and the poll notices a sign-in
  done there. With `login-modal-external-url` set it shows a link to that URL instead of the
  form. A guest who signs in keeps projects and cart lines (`20_SHOPPER_CART_RULES.md`). For
  sign-in outside the dialog see `50_SHOPPER_TEMPLATE_REFERENCE.md` § 1 (`#modalLoginCheckout`).
- **Feeding files to the dialog in a test:** set `files` on the open dialog's
  `input[type=file]` from a `DataTransfer` and dispatch `change`; the files upload exactly
  like a user pick (12 to 14 canvas-generated JPEGs in one run). Useful for hand-off tests
  without real photos. Platform-level. *Verified by query, 2026-10-19.*

**Upload size limits.** The server accepts up to 150 MB per file on `file_upload` and
`image_upload` options, and image uploads also stop at 300 megapixels. In the browser
`px-image-upload` defaults to 50 MB; raise it with `max-size="150mb"`. `px-file-upload`
defaults to `150m` (`DEFAULT_MAX_SIZE`). *Verified by reading source, 2026-11-04.* On a
standalone `px-upload-dialog`, `max-size` was read in bytes (`52428800` = 50 MB):
`max-size="50"` rejected every file with "File is too large. Maximum allowed size is 50".
*Verified on a live tool test, 2026-11-01.* The same byte value is passed to the
phone QR upload (`/upload/qr_code.json?max_file_size=`): write it as bytes
(`String(25 * 1024 * 1024)`), and give any tool that opens its own `px-upload-dialog` a flow
test that asserts `max-size` is at least 10 MB. *Verified live, 2026-11-24.* Whether the dialog also accepts a unit suffix
(`150mb`), as `px-image-upload` passes it on, is pending confirmation. A tool's own size
setting only governs its storefront check, so it must not exceed the 150 MB server limit, or a
file passes the tool and then fails the upload. The admin upload is a separate ceiling of
50 MB (`61_PIXFIZZ_API.md` § 13c) that no tool, option or custom field can raise. It is a
browser-side check in the admin bundle that allows 150 MB when the site's admin config carries
`large_format`; no admin screen sets that flag. *Verified by reading source (admin bundle
build 20261029164200), 2026-11-02.* The core developer agreed to raise the admin limit (not
live, no date; *confirmed by Pixfizz on a call, 2026-11-02*). Platform-level.
*From Pixfizz (6 Aug 2026 for the server limits, 16 May 2024 for
`max-size`); not re-tested by query.*

**Uploads are slow on storefront hosts.** Measured 2026-10-27 (a 4 MB POST from Europe): two
Shopper 24 child storefronts took 1.4 to 12 Mbit/s, admin.pixfizz.com 34, a CDN reference 35 to
82; a 1.2 MB photo to `/upload/image` took 27.8 s to send and 1.8 s to process. The dialog sends
originals two at a time, so a batch from a phone can take minutes. Why storefront hosts ingest
slower is pending confirmation with the core developer. Tool-side waits worth removing in every
studio: create the upload project on intent (hover, focus or touch of the add-photos control),
and close the dialog under 1 s after the last `upload-success` (the next `upload-start` fires
in the same tick). To measure a site: time a `no-cors` `fetch` POST of 4 MB from the page
console to the storefront host and to a CDN speed endpoint. Platform-level (hosting).

**Show local previews at once, decoded off the main thread.** Every tool shows the picked
photos from the local Files at once and lets the platform window upload in the background;
only the hand-off waits for the uploads. Measured on the headline demo site with 12 MP JPEGs
in headless Chromium, 2026-11-04:
- Decoding every photo at full size on the page at once (`new Image` plus a canvas per photo,
  all in parallel) took 12.3 s to show 60 photos, and slowed the window's own uploads to
  18.5 s, because the main thread was busy.
- `createImageBitmap` (off the main thread), three to six at a time, then a 1600 px JPEG
  preview: 60 photos showed in 6.6 s and finished uploading in 9.3 s.
- Waiting for every upload before showing photos ties the tool to the shopper's upload speed:
  on a 10 Mbit/s upload, 30 photos took 66 to 71 s to appear, against 2.8 s shown from the
  File at once.
- Never make the upload window wait for a project to be created (1.8 to 2.4 s of "Getting
  ready" in one studio).

Template-level (tool code; the shared photo-pick block's `previews()` implements it).
*Verified by benchmark, 2026-11-04.*

**Upload dialog check before a studio install is done** (decided by Pixfizz, 2026-10-22):
This Device, My Galleries and the phone QR all show; the buttons carry `btn` classes with
readable contrast; the layout is right at 375 and 1280 px, on a light and a dark theme; and
upload progress is visible near the dialog or the tool.

### Attaching a file to an option: `file-url` is content addressed

Uploading the same bytes twice through a `px-file-upload` sets the **same** `file-url` both
times (`/fz/<hash>/0/<token>/~/<name>`); the attribute does not change on the second upload.
Platform-level. *Verified by query on experience.pixfizz.com, 2026-10-22.*

- So a tool that detects "upload done" by waiting for `file-url` to differ from its value
  before the upload **hangs** when the customer re-uploads an identical file, or when the tool
  rebuilds a byte-identical print file. One uploader waited out two 300 s timeouts and read as
  "froze in review".
- Fix: remove the host's `file-url` attribute before injecting the file, then wait for it to
  become non-empty. Proven red and green against a content-hash stub (30 s timeout before the
  fix, about 1 s after). Every tool with its own file injection needs the same check.
- **Scope every part of a selector list to the option.**
  `document.querySelector('px-option[code="X"] ' + 'px-file-upload, px-image-upload')` is a
  selector list: only the first part gets the option prefix, and `px-image-upload` alone
  matches the first one anywhere on the page. A tool that showed its own photo slot (a
  `px-image-upload` above the file options) pushed the print file into that slot, failed with
  `inject-failed`, and no photo design could be added to the cart. Build the selector per part:
  `sel.split(',').map(s => 'px-option[code="' + code + '"] ' + s.trim()).join(', ')`. Any tool
  that shares the page with a `px-image-upload`, a photo slot or another tool's uploader needs
  this. Also change the `finish()` step label at every stage, or the error reference names the
  wrong step. Tool code. *Verified in Chromium on a live lab page, 2026-11-03.*
- **Edit from cart** (project-edit, § 6): restore from the original file's `file-url` and the
  `px_spec` / notes input values before the first write, then submit with
  `.save-to-cart-button`. *Confirmed in a tool build, 2026-10-22; not verified on a live
  order.*

**Reference images that must travel as file options.** `px-multi-image-upload` groups
`px-image-upload` (image_upload) options only. When the images must travel as file_upload
options (so fulfillment sends them, like a print file), open the platform window through the
shared photo pick and put each photo on its file option with `POST /upload/file` and
`url=<upload url>` (a server-side copy); the value posts as `db:<id>` and lands on the cart
line. The tool shows its own thumbnail row. Decide the option type before prototyping.
Template-level (Shopper 24). *Verified by query, 2026-11-26.*

### Using the platform crop tool standalone

The photo prints crop is the platform custom element `<px-image-adjust-tool>` in
`cms_bundle.js` (not Cropper.js; the editor bundle has its own crop and does not include it). A
tool can open it itself, following `px-image-upload`. Platform-level (CMS bundle). *Verified by
reading source, cms_bundle 20261007100426.*
- Create the element with `value`, `img-src`, optional `img-width` / `img-height`,
  `crop-aspect-ratio` (for example `8in/10in`; without it no crop box shows), `minimum-dpi`,
  `shrink-to-fit`, `image-filters` and text overrides. Put it in a
  `div.px-image-upload-crop-modal-overlay` prepended to `body`. Listen for `confirm` (read
  `el.value`) and `cancel`.
- The output is a string, not a box: `db:<imageId>@{l:..,t:..,z:..,r:..,crop:0,...}`, zero
  values omitted. It needs the platform image id (`db:`), not a URL.
- The bundle is minified and unversioned: check the element is defined, wrap the call, and fall
  back to the tool's own UI.
- Attributes: `22_OPTION_VARIANT_RENDERING.md` § 5.1. Not verified: that the prints flow's
  `l` / `t` / `zoom` values equal the editor's units on a book image.
- **The `px-image-upload` thumbnail is the whole uncropped photo** at its own aspect ratio (the
  `thumbnail` attribute that the shared `px-photo-slot` sets); it does not show the crop. Never
  restyle it into a shape (`border-radius: 50%`, fixed width and height): a landscape photo
  becomes a squashed oval. For a shaped product (round sticker, ornament, tag) mount
  `px-photo-slot` with `{thumbnail: null}` and draw the tool's own preview from the crop
  (`PxPhotoSlot.draw`), the same drawing the print file uses. Store themes style buttons
  (uppercase, letter spacing, condensed fonts), so a tool panel resets `text-transform`,
  `letter-spacing` and `font-family` on its own buttons and inputs. Platform-level
  (`px-image-upload`), tool-level (`px-photo-slot`). *Verified by reading source and a
  screenshot of a live tool, 2026-11-18.*
- **The crop works on an image that was never uploaded.** `<px-image-upload>` Adjust (the
  Shopper crop modal) reads only `value` (for the crop keys), `img-src`, `img-width` and
  `img-height`. It opens on a local image: a blob URL with value `db:pxu-p1` opens the modal,
  and Submit writes `db:pxu-p1@{l,t,z}` with no network request. Platform-level. *Verified by
  reading the bundle source and in Chromium, 2026-11-26.*
- `PxPhotoSlot.set()` with the crop in the value restores a crop; `setResult()` always writes a
  bare `db:<id>` and loses it, so never use it to restore. *Verified by reading source,
  2026-11-26.*
- **Choosing which part of a PDF page goes on the piece** (whole artwork, "Crop to fill"):
  render the page to a bitmap, give it one `<px-image-upload>` with `crop-aspect-ratio` = the
  print area (bleed size on full bleed, trim minus border on a bordered piece) and open it with
  `adjust()`. The print file places the vector page with the affine matrix of the same draw
  transform, clipped to the print area. Print file and preview matched within about 1 to 1.4
  of 255 mean difference, including a quarter turn. Template-level (uploader). *Verified by
  render comparison, 2026-11-24 and 2026-11-26.*
- `product/uploader` does not load `product/px-photo-slot-boot`. A tool that needs the crop
  loads it itself and hides the crop control until `window.PxPhotoSlot` exists. Template-level
  (Shopper 24). *Verified by reading source, 2026-11-26.*
- **The upload words are English by default.** `px-photo-slot`'s standard attributes (Upload
  Photos, This Device, Rotate, Reset, Submit, Cancel) are English. On a non-English site pass
  the translated words in the mount's `attrs` (or merge them into the attribute object). When
  building `<px-image-upload ...>` as an HTML string, never append the translated attributes
  after the defaults: in HTML the **first** copy of a repeated attribute wins, so the English
  stays. Tool-level. *Seen 2026-11-24.*

### The fulfillment contract: one set of `px_` codes (decided 4 Oct 2026)

Every custom design tool hands its production files to fulfillment the same way, so an order
that mixes a sticker, a brochure and business cards goes out correctly on any site, whatever
its fulfillment route. Every tool writes the **same generic codes**, so a new tool never
needs a change to any site's fulfillment files. Decided by Pixfizz, 3 and 4 Oct 2026. Live Finish
and preview-only extensions are out of scope: they make no production file.

| What | Where the tool writes it | Code |
|---|---|---|
| Production file (what gets printed) | template option, type file upload | `px_print_file` |
| Second production file on the same line | template option, type file upload | `px_print_<part>`, for example `px_print_cut`, `px_print_cover` |
| Cart thumbnail | template option, type file upload | `px_preview` |
| Customer's original upload, if kept | template option, type file upload | any other code (the tool's own, for example `sticker_original`) |
| Job record | template option, type text | `px_spec`, starting `tool=<prefix>; v=<version>;` |

1. **The production file always goes into `px_print_file`**, including a pass-through tool
   that prints the customer's PDF unchanged. The `_print_` token decides the routing.
2. A second production file uses `px_print_<part>`; the site files add the part to the file
   name, so the files never collide.
3. Which tool made a line is read from `px_spec` (`tool=`) or the product code, never from the
   option code.
4. The same code on many templates is fine: option codes are per template, so a site-wide
   clash cannot happen (verified by query on baseline: `du_file` sits on four templates).
5. Every set in the template XML carries `fulfillment="false"`; the `px_print_` option is the
   only production source (see `31_FULFILLMENT_ENGINE.md` § Where No Production File Is
   Rendered At All).
6. `px_spec` uses one format in every tool: `key=value; key=value`, keys `tool`, `v`, `size`,
   `fold`, `paper`, `finish`, `sides`, `pages`, `qty`, `approved` (plus tool-specific keys such
   as `mode`, `fit`, `cover_mode`).
7. No tool adds a custom field for fulfillment. Everything travels on template options in the
   template export.
8. **Read the product form before choosing the carrier.** A design product's page posts
   `form#project_create` to `/v1/books` (hidden `product_id`, `theme_id`, `_cms_form`), so the
   order is a project of that design and production gets the design render. *Verified by query
   on a lab site, 2026-11-01.* On a design product, a tool that writes `px_print_file` still
   creates the project, so the order would also send the design render with an empty photo
   slot next to the print file, and it needs new file options per template plus a
   fulfillment template change. The route that keeps production unchanged is the project
   route used by Pet Studio and Photo Book Studio: create the project on the chosen product's
   own form (fetched from its product page), upload the photo to the project gallery
   (`/upload/image?gallery_id=`), place it in the design's photo element in a hidden editor,
   save (`PUT book[saved]=true`) and `POST /cart/add_print_product`. `px_print_file` stays the
   route for static products and flat-file tools (Gang Up, Custom Sized Prints, Uploader 2.0).
   Template-level. *Not verified (decision proposed 2026-11-01, awaiting confirmation).*

**Old codes.** New installs use the `px_` codes from each tool's next release. Sites already
live keep their old codes (`du_file`, `bu_file`, `sticker_artwork`, `sticker_cutfile`,
`gangup_artwork`, `pu_text`, `flyer_file`, ...) until that site's templates are updated with
the bulk updater, and the site's fulfillment files list them meanwhile. **Never rename live
codes across sites in one pass:** an option code is platform data outside the tar. Where an
old code also carries the mount (`sticker_artwork`, `gangup_artwork`, `pu_text`), the rename
moves the mount and waits for a planned per-site update. The site side (FTP, OrderHub Desktop,
HTTP push files, and the legacy list) is in `31_FULFILLMENT_ENGINE.md` § Custom Tool
Fulfillment Standard.

### The shared look: `style/px-tool-theme`

Tools take the site's look through one shared contract, `style/px-tool-theme`, with `--pxt-*`
tokens declared in `:where(.pxt)`, and a per-site retoken through `.pxt-<tool>` in the site's
`style/custom.css` override. A tool ships no palette and no fonts of its own (body text uses
`--pxt-font-body`). Template-level (Shopper).

**Dark-theme sites break contrast.** `--pxt-ink` maps from `style/color-font` and
`--pxt-ink-muted` from `style/color-font-secondary`, while `--pxt-surface` is tool-owned
`#ffffff`. On a dark-theme site the font color is light, so tool text and pressed chips come
out light on white and are unreadable. *Verified by query on a dark-theme child site,
30 Sep 2026.* Check `style/color-font` before installing any `pxt` tool on a dark site.

**Two contract class names are taken.** `style/px-tool-theme` defines `.pxt-step` (an 18 px
numbered circle) and `.pxt-shell` (the modal shell, with radius and shadow) on `:where(.pxt)`.
A tool that uses either name for its own layout inherits those rules and its panel collapses.
Use the tool prefix for layout classes (`fan-step`, `fan-shell`); use `.pxt-*` only for the
contract components as the contract defines them. A local harness must load the real
`style/px-tool-theme`, not a stub. *Found 2026-10-06 and 2026-10-08.* Seen again 2026-11-24: a
studio that used `.pxt-step` for its panel sections had every section squashed into an 18 px
circle; reset it under the studio root or use the tool prefix. The other DOM rules a
mounted tool lives under are in `17_DESIGN_TOOL.md` § A tool mounted by `custom_script` lives
inside the variant selector.

**Retoken every `.pxt` element, not the tool root.** A tool can put `.pxt` on several separate
elements, and each re-declares the tokens through `:where(.pxt)`, so an override on one never
inherits into another. Target them with a descendant selector. The site fix used for a
gallery-mounted tool:

```css
/* ===== START: Live Finish ink on dark theme ===== */
.px-product-gallery .pxt {
	--pxt-ink: #191c1d;
	--pxt-ink-muted: #667085;
}
/* ===== END: Live Finish ink on dark theme ===== */
```

When verifying computed colors, controls that transition `color` and `background` do not
progress in a hidden or background browser pane, so `getComputedStyle` keeps the old value:
inject `transition: none !important` before reading. A parent-level fix (stop mapping ink from
the page font colors, or only on light sites) is a candidate and not done.

**Muted text can also fail on light sites.** `--pxt-ink-muted` maps from the site's second font
color (`pxt_font_colour_2`), which some sites set to a light grey meant for text on dark bands
(`#d6d6d6` read 1.3 to 1.5:1 on white). Site fix: retoken `.pxt { --pxt-ink-muted: <dark grey> }`
and darken `--pxt-primary` until white button text reaches 4.5:1. Parent fix to do: guard the
mapping (fall back to `#667085` when the site color is too light for text on white). Every tool
install gets a contrast sweep: all text inside `.pxt` at 4.5:1 or better. Template-level.
*Verified by query on a child site, 2026-10-27.*

**Text a tool draws outside its own surfaces sits on the page background.** A tool header
(studio label, moved H1, intro line) rendered on the page rather than on a tool card keeps the
tool ink and becomes invisible on a dark site (contrast about 1.0). Either give that text the
store text color or make the whole tool dark. **Full dark mode is one site block of tokens:**
override `--pxt-ink`, `--pxt-ink-muted`, `--pxt-ink-faint`, `--pxt-surface`, `--pxt-canvas`,
`--pxt-stage`, `--pxt-line`, `--pxt-line-strong`, `--pxt-secondary`, `--pxt-on-secondary`,
`--pxt-accent-soft` and the state background/ink pairs, on a selector that also matches dialogs
the tool reparents to `body` (for example `html body .pxt[class*="<tool prefix>-"]`). Then run a
contrast scan: primary-colored text on `--pxt-primary-tint` was the one pair that failed and
needs a lighter tint of the brand color. *Verified by query (computed style and contrast scan),
2026-10-15.*

**Write a tool's element resets with `:where()`.** `.<tool> button { font: inherit }` has
specificity 0,1,1 and beats the tool's own class rules (0,1,0), so every button renders at the
body size. Write it as `.<tool> :where(button, input) { font: inherit; }` (0,1,0), placed above
the class rules, so later class rules win while a theme's bare `button {}` (0,0,1) still loses.
*Verified by test (computed font size), 2026-10-14.*

**Defend against the site's `style/custom.css`.** A child site's own stylesheet reaches every
component on its pages: tools, previews, landing pages and homepage embeds. Three cases seen
on live child sites, October 2026 (verified by query and computed style):
- A global link rule with high specificity, for example
  `html body a:not(.btn):not([class*="..."]) { color: ... }` (0,3,3) on a dark site, beat a
  tool's light pill button `.<tool> .<tool>-btn` (0,2,0): white text on a white button.
  Scope button and link colors under an id (`html body #<tool root> a.<tool>-btn`).
- Bare-element and generic-class rules (`h1..h6 { color: <dark> }`, `.ph { border-radius;
  background; display: flex }`) give dark headings on dark bands and rounded photos where none
  were designed. Set heading colors explicitly inside every dark band, and reset any generic
  class the component reuses (`.ph`, `.card`, `.close`, `.btn`) under its own wrapper.
- `img:hover { transform: scale(1.02) }` (and `.gallery img:hover` at 1.05) zooms every image
  inside a product preview while the mouse is over it. The fix belongs in the tool: its stage
  resets `transform` on its own images (`.<stage>.<stage> img, .<stage>.<stage> img:hover
  { transform: none }`; inline transforms still win). On any "it zooms when I hover" report,
  list the site's `:hover` rules that set `transform` before touching motion code.

Before delivery, list the site `custom.css` rules that match the component's elements (a CSSOM
walk in the browser) and override each one that changes the look; then read the computed
color **and** background of every button and link on the live page and fail any pair below
4.5:1 contrast. Template-level lesson from site-specific findings.

**Wording and stage standards** (decided by Pixfizz, 2026-10-14):
- It is the "design tool", never the "design editor", in customer copy and docs.
- No "Live preview" label on the stage.
- Drag to turn follows the hand: dragging left turns the object left. With an orbiting camera
  at `eye.x = D*sin(yaw)`, that means `yaw = startYaw - dx * k`. A product with a visible back
  turns all the way round and offers a "See the back" button.
- **A round product turns like a turntable.** A round product preview (a ball) turns only about
  the vertical axis: horizontal drag maps to yaw only and the tilt stays fixed. Keep the
  orientation as one yaw number (Euler pitch and yaw, order `YXZ`) and animate that number,
  never a free quaternion rotation. See 27 § 3.6. *Decided by Pixfizz, 2026-11-03.*
- Photo designs always use `px-upload-dialog` (§ Open the platform upload dialog standalone) and
  a real crop with zoom, pan and pinch. A local `<input type=file>` with a single position
  slider is off standard.
- **Show resolution only when it is a problem.** A red chip "N dpi, will look blurry" on the
  file card, and one Resolution row in the check-and-approve step, only when the artwork is
  under 100 dpi at the chosen print size. At 100 dpi and above say nothing about resolution
  ("333 dpi" or "300 dpi or better" chips are noise). The dpi still goes into `px_spec` for
  production. *Decided by Pixfizz, 2026-10-19.*
- **Quiet drags.** During a drag (a resize handle, a slider) only numbers move: fields, ruler,
  price. Messages, suggestions and notes update on release; updating them on every step makes
  them flash. *Decided by Pixfizz, 2026-10-22.*
- **A panel does not jump after a tap.** A panel re-rendered with `innerHTML` that restores
  its old `scrollTop` before reordering or inserting sections lands on the wrong layout, and
  the browser clamps it: the panel jumps back to the top. Restore scroll only after every DOM
  change in that render (reorders, inserted sections, text fitting). Better, anchor on the
  tapped control: record its selector and `getBoundingClientRect().top` in a window
  capture-phase `click` listener, find it again after the render and scroll the panel
  (desktop) or the page (phone) by the difference; repeat once in `requestAnimationFrame`.
  Tool-level. *Seen in a studio prototype on a client call, 2026-10-21.*
- **Prices that disappear while a new combination loads make the panel jump.** A tool that
  caches `price_forecast` per combination blanks its price texts while the new answer loads; a
  "+$5.00" line that vanishes changes the panel height, and the panel jumps twice per click.
  Keep showing the last known price for the same combination without the option that changed
  until the new answer arrives, and reserve height for chips that come and go. Test with
  prices delayed (for example 400 ms). Tool-level. *Found and fixed, 2026-11-23.*
- **Use the Pixfizz admin terms** in every tool interface a lab or staff member sees, including
  myPixfizz tools: product, variant, variant value, child variant, template option. Never
  rename them for "friendlier" words ("Choice prices" for "Variant prices" was rejected).
  **Variant trees are collapsed by default at every level** (product, variant, child variant);
  each variant is its own labelled card (a VARIANT chip, name, value count, price range);
  child variants sit indented under the value that triggers them, with a connector line, a
  different tint and a "Shown when <variant> is <value>" line. Never show a whole product's
  variants as one flat list. *Decided by Pixfizz, 2026-10-18.*

- **Two theme pairs can collide.** On some sites the theme contract resolves
  `--pxt-on-primary` to the same color as `--pxt-primary-strong`, and `--pxt-secondary` to the
  same color as `--pxt-on-secondary`. A rule that pairs background `primary-strong` with color
  `on-primary` (a hover), or background `secondary` with color `on-secondary`, is then dark on
  dark. Never pair `primary-strong` with `on-primary`; a hover sets its own text color
  (`--pxt-surface`), and a filled secondary surface needs a site brand override. *Verified by
  query on a customer site, 2026-11-23.*

### Page layout: an inline tool owns its page

Standing rules for every tool, confirmed by Pixfizz, 3 and 6 Oct 2026.

- **Inline, not a modal**, for almost every tool. A modal feels like a separate application.
- **The tool is the main feature of its product page.** Nothing above it except the site
  header and the breadcrumb: no category line, separate product title, description or tabs.
  The page H1 stays (SEO) and becomes the tool's own heading. **The product description and
  the delivery box stay in the tool's right column, under the controls** (Corrected
  2026-10-14 after a hands-on test: dropping them to full width below the tool is wrong). Move
  the non-form children of `.product-details` (`.product-description`, `.dbx-wrap`) into a slot
  at the end of the tool panel, skipping `h6.product-category`, the empty `.d-flex`,
  `.product-footer`, scripts and styles. Other tabs, the quote link and the product footer go
  below the tool, if kept. Live structure verified by query, 2026-10-14: `.product-details`
  children are `.product-category`, `.d-flex`, `.product-description`, `.product-form`,
  scripts, style, `.dbx-wrap`, `.product-footer`.
  Why the move is needed: Shopper puts `.product-description` (id `pricing-scroll`, the
  description tab) as a sibling **before** `.product-form`. Left there on a tool page it pushes
  the tool down: on a live uploader page at 1440 x 900 the drop zone center sat at 907 px and
  its first-load animation ran below the fold. Move the node once at init to the end of the
  same column (before `.product-footer`). Template-level. *Verified live, 2026-11-24.*
  The gallery column is hidden and the tool runs full width. Reference implementation:
  flyer-fold 0.5.1 (`ff-owns-page`): the JS moves `h1.product-name` into the tool head; the
  CSS sets `.product-details.sticky` to `display:flex;flex-direction:column`, `.product-form`
  order 1, `.product-description` order 2, everything else order 3, and hides
  `.product-category`. The uploaders do the same with `du-owns-page` / `bu-owns-page`. A
  shared `.pxt-owns-page` contract is a candidate for the parent.
- **No flash of the plain product page.** When the takeover classes (`<prefix>-owns-page`) are
  added by the asset after it loads (async), the plain page (gallery, H1, price, variant
  controls) shows first and then jumps. Standard for every inline tool: the `product/<tool>`
  snippet's light-DOM style block also does the takeover in CSS alone with
  `.product-single:has(#<tool root id>) ...` (hide the `.col-md-7` gallery, make `.col-md-5`
  full width, hide `h1.product-name` and the mirrored variant `px-option`s, clip
  `.product-price` and `.add-to-cart-button`). It applies as soon as the style block is
  parsed. Template-level (Shopper). *Decided by Pixfizz and first shipped in a tool,
  2026-10-22.*
- **Measure the first heading inside the tool for the frame check**, not the tool root. A
  shell that draws a tinted card with inner side padding (14 px phone, 20 px desktop on the
  B2B family shell `style/flyer-fold`) has its outer edge on the page frame while the tool
  heading and stage sit 14 to 20 px inside it, so the frame check (logo, first heading, first
  footer link within 2 px) fails. Fix used: zero the shell's side padding and background in
  the tool's own style snippet (`.pxt-<tool>.ff-root { padding-left: 0; padding-right: 0;
  background: transparent }`); after it heading, stage and footer matched at 375, 768, 1200,
  1600 and 2560 px on two sites. Other tools on the same shell were not re-measured.
  Template-level. *Verified by query, 2026-10-20.* A child theme may use `.container-fluid`
  for header and footer: frame code that measures only `.container` falls back to an invented
  width. Measure the footer `.container` / `.container-fluid`, then the container holding
  `.navbar-brand`. Header and page body can also carry different side padding (a nav with its
  own padding around the container, 0 padding below 992 px), so a tool that owns the page
  copies the header frame, not the body's. *Seen on two child sites, 2026-10-26 and 27.*
- **Sticky breaks under `overflow-x: hidden`.** A common site guard `html, body { overflow-x:
  hidden }` makes body a scroll container that never scrolls, and every `position: sticky`
  inside it (stage, price and action bar) stops sticking. `overflow-x: clip` on `html` and
  `body` stops sideways scroll without creating a scroll container. Belongs in
  `style/px-tool-theme`, which renders only on tool pages; tools that do not load it carry the
  same lines in their own style snippet. Browser behavior, template-level fix. *Verified by
  query at 1440 and 375 px, 2026-10-23.*
- **The Shopper cart status bar covers a tool action bar.** `#kiosk-sticky-bar` is fixed,
  60 px, z-index 150 at the bottom of the page; hide it on tool pages as on photo prints.
  Template-level. *Verified by query, 2026-10-23.*
- **Takeover flag standard** (decided by Pixfizz, 2026-10-23, adopted per tool at its next
  version): the tool root carries `data-pxt-takeover` in the server HTML and the JS sets
  `data-pxt-ready` on boot; one rule in `style/px-tool-theme` hides
  `.product-single:has([data-pxt-takeover]:not([data-pxt-ready]))` with a 4 s `visibility`
  fail-open. Never hide a page whose tool does not set the ready flag. Server response time
  (about 1.8 s on one studio page) still shows the previous page meanwhile; CSS cannot fix that.
- **Own the page from the first paint: a booting class in the server HTML** (template-level
  plus tool-level; built and tested, live rollout pending). CSS in a tool's own inline
  `<style>` sits after the gallery in the body and cannot stop the stock layout's first paint
  while the tool downloads. Pattern: the product snippet renders the tool root with a booting
  class (for example `ff-booting`) and the designed loader as its first child; a block at the
  end of the parent's head-loaded `custom.css` hides the stock product parts with `:has()`
  while that class is present; the tool (or the snippet's loader script) removes the class
  once the first proof is drawn; a CSS animation fallback reveals the tool markup after 10 s if
  no script runs. Hiding rules for stock product parts need `!important`, because Bootstrap
  utilities such as `.d-flex` carry it. Load a tool's helper libraries in parallel with the
  tool script and init when both are in, not one after the other. *Verified in a test harness
  on a live lab product page, 2026-11-02; not yet rolled out.* Complements the `:has` rule in
  the tool's own style block and the takeover flag standard above.
- **Show the page's own size first.** A range tool on a product page already has that size's
  form (`#project_create`); its XML (`/v1/themes/<id>.json`) and price
  (`/v1/products/<id>/price_forecast.json`) need no collection walk. Walking the range first
  (`/v1/theme_categories.json` took 2.8 s on one site, each sibling product page about 2 s)
  cost about 4 s. Read the siblings in the background and show them as waiting tiles (name and
  outline from the config) so the panel keeps its height. Template-level. *Verified by query
  and live timing, 2026-11-02: ready 1.7 s after navigation, was 5.7 s.*
- **Back and Forward repaint the page.** The platform's `cms_bundle.js` (live-fragment filters)
  listens to `popstate`: when the path is unchanged and the query string differs from the one it
  stored at load (or at its own last filter push), it fetches the current URL and morphs the
  page (`document.body`, or the `[data-px-live-fragment]` elements if any), then fires the
  window event `px.fragmentsReloaded`. Scripts are not re-run, so a tool that `pushState`s a
  query change on its own page is repainted to server HTML on Back. Opt-out:
  `data-px-no-rerender="true"` on an element (the morph skips it), `"children"` keeps only its
  children; body attributes are still replaced, so restore body classes on
  `px.fragmentsReloaded`. A capture-phase `popstate` listener with `stopImmediatePropagation`
  did not stop the morph. Rule: prefer no history writes (`17_DESIGN_TOOL.md` § A tool mounted
  by `custom_script`); a tool that must own URL state sets `data-px-no-rerender` on its root,
  its dialogs and any iframes it appends to `body`. Platform-level. *Verified by reading
  `cms_bundle.js` and by query on a live child site, 2026-10-24.*
- **Two console errors on tool pages that are not tool errors.** When a tool hides the stock
  gallery, the page's own gallery script throws "Cannot read properties of null (reading
  'matches')" in `scrollIntoView` (`offsetParent` is null). Some product pages also throw
  "storeOptionSelectionIntoURL is not defined" on a variant change, with or without the tool.
  Template-level. *Verified by reading the page source and by test on a live lab page,
  2026-11-02.*
- **Where to start is never in doubt.** The first call to action (upload, choose a photo,
  start designing) sits right under the tool heading as the primary button, with one line
  saying exactly what to supply, and is repeated inside the main preview as a card that is
  also the drop target while the sample is shown. Same label and action everywhere it
  appears (top button, preview card, step panel, phone sticky bar). After the first step the
  top button turns secondary ("Replace your PDF" + file name) and the preview card goes.
  Dragging a file anywhere over the tool highlights the preview as the drop zone. Reference
  implementation: flyer-fold 0.5.2.
- **One set of controls.** When a tool runs inline, the page's own quantity, Add to cart and
  price header, and any page control the tool already offers, are duplicates. The tool still
  writes to and clicks the page's controls, so hide them, never remove them. *Done with site
  CSS on experience.pixfizz.com, 6 Oct; belongs on the parent at the next tool release.*

### The product form refuses silently

A tool mounts inside `form#project_create`, so browser form validation and the platform's
option validation both apply to everything it renders or leaves behind there.

- **A stepped number input blocks Add to cart.** A tool field `type=number step=0.25` holding
  1.68 made the browser refuse the submit: no request, no visible message, the tool stuck on
  "Adding to cart...". Any number input a tool renders inside the product form uses
  `step="any"` (or sits outside the form, or carries `form=""`), unless every value it can
  hold is on the step grid. Before submitting, check `form.checkValidity()`; on false,
  `console.error` each invalid field with its `validationMessage` and tell the customer, never
  hang. Browser behavior plus Shopper 24 structure. *Verified by query on
  experience.pixfizz.com, 2026-10-19.* For the general Add to Cart diagnostic see
  `20_SHOPPER_CART_RULES.md`.
- **A tool draws no `<form>` of its own.** The mount sits inside `form#project_create`, so a
  `<form>` written with `innerHTML` is a nested form: the HTML parser drops the tag,
  `host.querySelector('form')` returns null and the code throws, and a submit button there
  would submit the product form (add to cart). Use a `div` with `role="form"`, buttons with
  `type="button"`, and handle Enter on the inputs with `preventDefault()` and
  `stopPropagation()`. Browser behavior plus Shopper 24 placement. *Verified by test with the
  tool mounted inside the product form, 2026-11-23.*
- **A retired multiple choice option that posts empty is rejected.** When a tool version
  stops writing an option that is still published on the template (hidden, read only,
  multiple choice), it posts empty and `/v1/books` answers with the plain text "Template
  Option '<code>' trying to be set with invalid value": the platform rejects an empty value for
  a multiple choice option. Platform-level. *Verified by query, 2026-10-19.* When a tool
  version retires an option, **unpublish it on every template in the same step as the
  import**; never delete it (old orders keep their values). A test page includes the retired
  options.
- **Custom flags can arrive as the string `"false"`.** A field with no definition on the site
  (an imported value only) or a field typed as text comes through as a string; a field with a
  real boolean definition is safe. A product's `spreads_as_pages`, declared boolean, read back as
  `"false"` on one site whose definition was not checked (pending confirmation). When the
  definition cannot be guaranteed, tool code tests `=== true || === 'true'`, never truthiness.
  *Seen on experience.pixfizz.com, 2026-10-21.* Details: `22_OPTION_VARIANT_RENDERING.md` §
  Unset Booleans Export as the String `'false'`.

### Tools that show a design gallery

- **`/v1/themes/<id>/preview.webp` is not a usable design tile.** It returns a 150 x 150 image
  of the design with empty placeholders, so a photo-led cover is almost blank white (with and
  without `hide_placeholders=false`). A design-picker tool needs its own tile per design: the
  collection image, or a per-design image map in the mount. Platform-level (storefront API).
  *Verified by query on 12 designs on a client site, 2026-10-21.* On a design that is not
  photo-led (an ornament or a mug product),
  `/v1/themes/<design id>/preview.webp?product_id=<product id>&height=600` returned a rendered
  preview usable as a landing card image; the blank tile comes from the default 150 px size
  plus empty photo placeholders. *Verified by query, 2026-11-06.*
- **`/v1/themes/<id>/layouts.json`** returns the design's layouts with the page XML in `data`
  (count `<image` elements for frames) and tags such as "1 Photo" to "6+ Photo". A tool that
  auto-fills a design depends on these; a design with 0 layouts cannot be auto-filled.
  *Verified by query, 2026-10-21.*
- **`template` is nil in the mount scope, like `product`** (§ 4). A mount that passes
  `template.width`, `template.height` or `template.minimum_dpi` renders all three empty, so the
  XML size and dpi cannot reach a tool through its mount. The tool falls back to mount values
  (trim, bleed, minimum dpi), which must match the XML definition by hand. Platform-level.
  *Verified by query on a live product page, 2026-10-20.*

### Drawing a design in the browser

- **An SVG drawn to a canvas cannot use the page's web fonts.** Through an `Image` (`data:` or
  `blob:` URL) its text falls back to a system face with no error. Draw the artwork as SVG
  without text, then each text line with canvas `fillText` after `document.fonts.load()` for
  every family and weight used. Baseline used: `y + size * ((lineHeight - 1) / 2 + 0.8 + line
  * lineHeight)`. Measure each line with `measureText` to flag text that runs past its box or
  the safe area. Browser behavior. *Found building a prototype, 2026-10-19.*
- **A studio preview can be drawn straight from the page XML** the template uses, so the
  preview is the template, not a CSS copy: positions as a percentage of trim (subtract bleed
  first), font sizes in `cqw` (font size / trim width x 100) on a `container-type:
  inline-size` page. Shrink-to-fit text (`shrink="true"`) needs a pass after the HTML is in
  the document: measure `scrollWidth` against the box and scale the font size down. Give
  rendered pages a namespaced class (a short class collided with an existing studio rule and
  squashed every page). Tool-level. *Verified against production PNGs, 2026-10-19.* Calendar
  page rules are in `23_XML_CALENDAR_REFERENCE.md`.
- **Overlays count as overflow in a shrink-to-fit loop.** `while (el.scrollWidth >
  el.clientWidth || el.scrollHeight > el.clientHeight) shrink()` also counts absolutely
  positioned children and positioned `::before` / `::after` that reach outside the box (when
  the element is their containing block). An edit pencil or a widened tap area on the text then
  reads as overflow and the loop shrinks the words to its floor although they fit (Greeting Card
  Studio 0.7.0 to 0.7.1: a family name drew at 9.85 px on load and 4.3 px after A+). Hide such
  controls while measuring (px-stage-controls 0.1.3: add `pxsc-fit`, or call
  `PxStageControls.fitting(el, true)`), or measure an inner span against the box (Calendar
  Studio's fit does this and is not affected). Test any tool that puts controls over its text
  with a text-size check, not only a click-through. Tool-level. *Fixed in Greeting Card Studio
  0.7.3, 2026-11-20.*
- **Site fonts come from the products parent.** On a Shopper child, `/v1/fonts.json` lists the
  fonts of the **products parent**, not the website parent, so a tool's fonts must be installed
  on the products parent (`61_PIXFIZZ_API.md` § 12). *Verified by query, 2026-11-06.*
- **Load fonts by name, per site.** `/v1/fonts.json` on the storefront host returns `[{id,
  name, preview, url}]`, and the list differs per site (from 17 to 413 fonts on the sites read,
  some with duplicate names); the same family can carry different names (`Playfair` on one
  site, `Playfair Display` on another). A tool that draws text in the browser loads its fonts by
  name from that list with `FontFace` (a family name of its own per font id), takes the names as
  mount arguments per site, never as a constant in the asset, and drops a name that is not on
  the list with a console error. Platform-level (the list), tool-level (the rule). *Verified by
  query (lists) and locally (`FontFace` from the url), 2026-11-18; not yet verified live in a
  tool.*
- **A definition with no `unit` attribute is in mm.** A tool that assumes inches misreads such
  templates by 25.4x. Treat a missing `unit` as mm (`19_XML_TEMPLATE_REFERENCE.md` §
  `<definition>` Attributes), and read the print size from the first `<set>` that is not
  `preview="true"` (many lab templates start with a preview set). *Verified by reading live
  template JSON, 2026-11-03, and site exports, 2026-11-01.*
- **Design XML can carry `cmyk(c,m,y,k)` colors and placeholder cover photo frames.** A tool
  that renders design XML converts CMYK and does not assume the cover photo is a
  non-placeholder image. *Seen on a client site's designs, 2026-10-21.*
- **`ctx.filter` does nothing in Safari.** `CanvasRenderingContext2D.filter` (for example
  `ctx.filter = 'grayscale(100%)'` or `'blur(...)'`) is not supported in Safari on Mac or
  iPhone. Code guarded with `'filter' in ctx` silently skips it: a Black & White preview stayed
  in color, and a soft contact shadow drawn with blur showed on iPhone as a hard grey slab that
  read as a stand. For grayscale or any color effect use the CSS `filter` on the canvas element
  (works in Safari) or a gray copy made pixel by pixel with `getImageData` (cache it per
  bitmap); draw soft shapes pixel by pixel or with gradients. Test in Chromium by deleting
  `CanvasRenderingContext2D.prototype.filter` in an init script before the page loads, and
  check every canvas or 3D preview on a real iPhone before calling it done. Browser behavior,
  tool-level. *Reported by a lab on a live tool and fixed in two tool releases, 2026-10-29 and
  2026-11-03.*
- **An SVG drawn into a canvas never loads an external URL.** Rasters used by SVG art must be
  fetched and inlined as `data:` URLs before drawing. One WebP sprite per design, with regions
  drawn as `<svg viewBox="sx sy sw sh"><use href="#S"/></svg>`, keeps the uploads few (27 files
  instead of about 240) and the canvas clean for `toBlob`. The same holds for `@font-face`
  URLs inside such an SVG. Raster art drawn on the canvas as its own layer instead needs
  `crossOrigin` and a CORS-enabled source, or the canvas taints and the print file export
  fails (verified by reading a tool's source, 2026-11-02). Tool-level. *Verified by test in
  Chromium, 2026-11-02; Safari not verified.* Asset URLs themselves are signed per file and per
  host, so pass a name-to-URL map resolved with `asset_url` in the snippet (`16_PRODUCT_HIERARCHY.md`,
  `27_LIVE_FINISH_AND_3D_PREVIEWS.md` § 4).
- **Set `img.crossOrigin = 'anonymous'` on every image a tool paints on a canvas**, bundled
  sample and demo images from `asset_url` included. A canvas drawn from a non-CORS image
  rendered blank in one embedded browser while the same image as an `<img>` showed; with CORS
  the canvas rendered. `cdn.pixfizz.com` sends `access-control-allow-origin: *`. *Verified by
  query, 2026-11-24; customer browsers not verified, the fix is harmless either way.*
- **Site chat widgets** (fixed, bottom right) can cover a tool's fixed phone price bar. Lift
  them while the tool is mounted (a rule scoped to the phone breakpoint). Tool-level.
- **A finished or 3D preview of a die-cut product follows the cut.** Draw shadow, edge and light
  from the cut outline, not the bounding rectangle, or the cut corners show as dark squares;
  leaf corners mirror on the back side. Tool-level. *Fixed in a tool release, 2026-11-02.*
- **pdf.js in a sandboxed page:** set `workerSrc` to a `blob:` URL that `importScripts` the CDN
  worker; a cross-origin worker URL is refused.
- **Preview customer PDFs with pdf.js 6.2.108 or later.** pdf.js 3.11, 4.10 and 5.4 log
  "FormatError: Unsupported ShadingType: 1" and paint function-based gradients (seen from
  Chrome "print to PDF" files) as a hot pink placeholder; Poppler and pdf.js 6.2.108 draw them
  correctly. Load `pdfjs-dist@6.2.108/build/pdf.min.mjs` by dynamic import with its own
  `pdf.worker.min.mjs`, keep the older site asset only as a fallback, and pass `canvas` as
  well as `canvasContext` to `page.render`. The platform raster stays the print source.
  *Verified by query, 2026-10-24.*
- **Loading pdf.js 6 from a `<style onload>` boot:** pdf.js 6 sets `window.pdfjsLib` itself
  when it loads, so a boot that returns early on `if (window.pdfjsLib)` never sets the worker,
  and a polling fallback then hands it the old 3.x worker ("could not read the pages"). Check
  the version, and never give a 6.x library the asset worker. Inside an inline `onload` handler
  the scope includes `document`: a bare `URL` is `document.URL` (a string), so write
  `window.URL` and `window.Promise`. Template-level. *Found in a tool build, 2026-10-27.*

### Design first: a prototype of an existing tool starts from the live tool

When a tool already runs live (on experience.pixfizz.com or a client site), a prototype that
extends it to more products, or puts it on another site, is **the real tool patched**, running
with that site's data, never a new standalone mock. Two standalone mocks drifted from the live
layout and were rejected on sight, 19 and 21 Oct 2026. To try it on another site without
saving anything: fetch the live parent asset in a browser tab on the target site, apply the
changes in the page, and mount the tool root in place of the page content (site header and
footer stay). Before the first prototype build, also check the preview corner standard:
scene or view switch top right, change-the-object actions (turn over, see the back) bottom
left as an icon, upload chip only where the chosen design needs a photo. Tool convention.
*Decided by Pixfizz, 2026-10-19 and 2026-10-21.*

### Testing a tool before the live check

- **A test page must load the Shopper host CSS.** A stand-in page without the theme passes
  layout checks that fail live. Host rules that broke one tool live (Shopper 24, verified by
  query, 2026-10-19): Bootstrap 4.6 `label{margin-bottom:.5rem}` (a field built on `<label>`
  sits 8 px lower than one built on `<div>`); `.product-form select{padding:.75rem 5rem .75rem
  1rem;margin:0 0 10px;appearance:auto;background-color:whitesmoke}`; and a site rule
  `input{border-radius:10px!important}` (only a `!important` radius in the tool wins). Every
  harness loads Bootstrap 4.6.2 and those rules before the tool CSS, plus the site's
  `--pxt-*` tokens, and asserts alignment by measurement (label tops equal, controls one
  height, one radius, one field style). Then verify on the live URL anyway.
- A harness submits the product form for real and counts the `submit` event, not the button
  click (see *The product form refuses silently*).
- Test a scroll jump with `element.click()` from script: a test runner's own click scrolls the
  element into view and hides the jump.
- **Photo ids from `px-upload-dialog` are strings** (`g<gallery image id>`). Code that reads an
  id back from a data attribute with `+value` gets `NaN` and silently does nothing; compare as
  strings (`String(a) === String(b)`). Prototypes with numeric ids hide this, so test swap and
  zoom on the platform build. Tool-level. *Reproduced live, 2026-10-26.*
- **Logo, artwork and photo uploads all land in the same project gallery.** Keep the ids
  uploaded as logo or artwork and never let them join the photo pool. When two features share
  one object (a card logo and an envelope logo), every field either one reads (aspect ratio,
  size) must be set by every path that creates it. Tool-level. *2026-10-26.*
- **Test photos must differ.** Studios that sort photos set near-identical images aside as
  "Similar" and place nothing, so the cart button stays disabled. Test with photos that differ
  in content and carry an EXIF date. *Verified live, 2026-11-25.*

### AI image tools in a studio

Endpoint rules: `61_PIXFIZZ_API.md` § 13j. Practical findings from studio builds:

- **Finding faces in a group photo.** A browser face detector run on the whole image misses
  small faces. Running it on overlapping tiles (the whole image, 50% tiles at 25% steps, 34%
  tiles at 17% steps, each scaled to 640 px, merged by overlap) found all four faces of a
  family photo in under 0.5 s. The same detector also found a dog's frontal face, so pets can
  go through the same picker with tap as the fallback. *Verified by query, 2026-11-23.*
- **One person from a group photo.** Send a head-and-shoulders crop around the chosen face: a
  custom prompt then draws that one person. `remove_background` on such a crop returns every
  person in it, cut out; take the neighbors away in the browser (split between the chosen face
  and each neighbor's face, keep the shape that holds the chosen face), with no second call.
  *Verified by query, 2026-11-23.*
- **Cartoon results on white:** thicken dark outlines by about 3 px and flood the background
  from the top, left and right only, or the fill can enter a white shirt.
- Ten AI calls in parallel each took 8.8 to 13.1 s, with no queueing seen. *Verified by query,
  2026-11-23.*
- **Hide the AI choice after the first refusal.** A tool cannot ask in advance whether the site
  has AI. Offer the choice only where the mount switches it on; on the first `403` or
  `404 unknown_tool` take it away, fall back to the non-AI path, and remember that per site in
  the browser.

- **Ship an AI feature off by default in a shared parent tool.** A parent asset is one file
  for every site, so a new AI feature sits behind a mount argument and stays off until a
  site's mount turns it on (for example `stk_ai_cut=on`). Deploying the asset then changes
  nothing on any site. The product snippet loads `px-ai.js` only when the mount turns AI on,
  and before the tool, so the tool finds `PxAi` at init.
- **Report the AI status in three places:** a data attribute on the tool root, the console
  ready line and the order's spec line (`ai=`). Values: `off:mount` (not switched on),
  `off:px-ai` (helper not loaded, a deploy error), `off:site` (the site answered `403` or
  `404 unknown_tool`, remembered in the browser), `on`.
- **Show an AI offer where the customer looks:** a button in the step and a marker on the
  preview, not only a toast. *Template-level. Confirmed by Pixfizz, 2026-11-30.*

### Colored substrates and text on a path

- **UV printing on a colored substrate** (leatherette, bamboo and the like): no background
  ink, the substrate is the background. On dark substrates, swap dark inks for a light ink;
  etch only where the design differs from the substrate color. Show the finished view on the
  manufacturer's or the lab's own photo of the blank, never a generated one.
- **A studio that sets text on a path cannot be edited in the platform editor.** Edit from
  cart must route back to the studio (`checkout/studio-edit-routes`). *Tool-level. Confirmed by Pixfizz, 2026-11-30.*

### Generated template art

Rules for card template art generated by Pixfizz's own template generator (the greeting card
library): layers `artwork_base` (under the photo windows) and `artwork_top` (over them).
Template-level, not platform rules. *Verified by reading source and by review, 2026-10-18.*

- **Anything that touches or crosses a photo window's bounding box goes in `artwork_top`**,
  never `artwork_base`: a frame line in the base is covered by the top PNG from the rectangle
  edge down and leaves a hairline seam that prints.
- **Never feather an `artwork_top` edge that sits on a photo window edge.** A feathered rim
  made the top semi-transparent exactly there (a faint photo-colored rectangle showed) and
  cut zero-alpha seams through lettering. Start from the original top PNG; where a top edge
  lies on the window edge, extend the top layer 16 px outward using the base art's own pixels
  (full alpha for 8 px, then fade).
- **Overlapping photos:** the photo meant to sit on top owns its frame in `artwork_top` (its
  frame with a hole for its window and a soft shadow), and so does any ornament that must sit
  over a photo.
- **Art over photo N must not cover any later photo.** The generator flattens a design as
  `artwork_base`, every photo placeholder, `artwork_top`, then text. Art that overlaps an
  earlier photo goes into `artwork_top`; if the same art also covers a later photo (a second
  tilted frame laid over the first photo), it lands above that later photo in the page XML and
  hides it in print, while the studio preview still looks right. Lay out multi-photo designs so
  nothing that overlaps photo N overlaps a photo after N (by rotated bounding box), and check
  with an XML render, not the preview. *Verified by rendering the design files, 2026-11-24.*
- **A top layer must stop at the trim.** A full-page `artwork_top` PNG with opaque pixels just
  outside the trim prints as a line at the cut, over a photo that runs into the bleed (a
  dilated photo-window mask is the usual cause). Clip the top layer's mask to the trim
  rectangle; nothing from a top layer sits in the bleed unless it is art that deliberately runs
  off the edge. A thin opaque band within about 0.02 in of the trim, transparent on both sides,
  is this defect; bands 0.1 in or more inside the trim were designed frames in every case
  checked. A copied design keeps the old image ids, so a fix by image swap must also cover
  copies. Check every card or overlay import before it goes live. *Verified in a production PDF
  and a library sweep, 2026-11-23 and 2026-11-24.*
- **Motif art is illustrated, not vector shapes:** generated images placed as image elements,
  sized for print at 320 dpi of the box they fill, then WebP. Key by subject: dark or colored
  art on pure white (unmultiply against white); light or glowing art on pure black (alpha
  from the max channel); dark art with highlights on solid magenta (color-distance key plus
  despill); satin or glossy art by flood-filling the background from the edges so highlights
  stay opaque. Generated artwork may sit in Pixfizz-made templates that reach production
  (owner decision, 2026-10-26, recorded in `83_AI_IMAGERY_PRODUCTION.md` § A5); A5 still
  covers customer-placeable asset libraries.
- **Patterns keep their physical size in landscape.** Pattern CSS in `cqw` (percent of card
  width) makes every tile 40% larger on a 7 in landscape card than in portrait: scale the
  pattern by 5/7 in landscape. Bands that need whole repeats are generated per box as an SVG
  on a strict grid.
- **Card backs are restrained.** Never place a motif on top of a pattern (a pattern is a frame,
  a band, or a texture with nothing on it). The back photo repeats the front frame shape. One
  small accent between message and sign. The sign is one line; script display fonts need 1.5x
  the size and thin display fonts a heavier weight. A weight or style change uses only a font
  already mapped in the generator and uploaded on the site. Confetti or star patterns behind
  text need a fade or a panel under the text zone.
- **QA at native resolution**, never from browser thumbnails (they add false seams): composite
  base, placeholder and top and inspect every window edge; scan every top PNG for thin
  zero-alpha lines; check decorative pieces for contact with letters and for half-hidden
  pieces under photo frames; run a shrink scan (flag text under 72% of its nominal size, or a
  last line under 42%).

The `pixfizz-internal:custom-design-tool` skill carries the skeleton and the
`check-tool.mjs` verifier. Use it to build one; use this file to know what exists.

---

## 4. Configuration — the mount argument list, and nothing else

> **The setting-by-setting reference for every tool, written for labs, is `28_TOOL_SETTINGS_REFERENCE.md`.** This section is the rule behind it.

> **A custom design tool reads its configuration from its mount argument list, and
> from nowhere else.** No product custom field, no design custom field, no site
> checklist snippet.

(`px_rates`, § 1, is a tool's price card, read by OrderHub and the POS. It is pricing data, not
configuration, and is the one product custom field a tool reads.)

Decided 11 September 2026 and **built for Business Cards the same day. This
supersedes the settings cascade** ("product custom field → site checklist → built-in
default") described in every tool spec written before that date, and the four-step
install order previously carried in this knowledge base.

### Why

**1. It travels.** A template export carries template options and their custom
fields. A custom field on a product or a design does not: its *definition* must be
created per object per site before a value can even be stored, and a missing
definition is indistinguishable from an unset value — both read as blank and the tool
falls back to a default that looks plausible. That is the single most painful part of
every install and the step most often half-done.

**2. Most of the old cascade could never fire.** `product` is nil inside a
`custom_script` mount unless the URL carries `?product=<id>`, and a Shopper
collection-style product page does not. Inside the snippet the mount calls, **both
`product` and `design` are nil** — only keyword arguments cross that boundary.
Verified live on a client child site, 10 Sep 2026. So `product.custom.*` in a tool
snippet was dead code that read like a working cascade. **`template` is nil there too:**
`template.width`, `template.height` and `template.minimum_dpi` in a mount render empty
(verified by query on a live product page, 2026-10-20), so a mount cannot hand the tool the
XML size or dpi (§ 3, *Tools that show a design gallery*).

**3. A site checklist is another object that does not travel**, and it puts product
geometry in Custom Admin, a screen nobody associates with a product.

### A tool mounted on a Pages page

A tool that runs on a Pages custom type page rather than on a product (a studio landing page)
can take a **site-level JSON block** in the instance's `page_content`:
`<script type="application/json" id="<tool>-config">` with `{{ '<name>' | asset_url }}`
values. It is a per-site switch with no custom field and no snippet change, and it travels with
the page, not with a template; it applies only where there is no template option to mount from.
`{{ '<name>' | asset_url }}` in a child site's `page_content`
resolves an asset that exists only on the shopper24 parent (five parent-only assets all
answered 200 from `cdn.pixfizz.com`). Template-level (Shopper 24). *Verified by query on
experience.pixfizz.com, 2026-10-21.*

**A tool on a Pages page borrows the product page's form.** A product page renders the project
form (`#project_create`) only when the URL carries `theme=<template id>`;
`/site/product?product=<id>` without it shows the product but no form, so a tool cannot add to
cart there. `/site/product?product=<id>&theme=<theme id>` works on a child site even when the
product is not published to any of that site's collections. A tool can therefore run on a
Pages page: the page snippet fetches the product page with `theme=`, copies the tool's mount
data and the `#project_create` form from it, and runs the tool in page mode. Pattern: shopper24
`product/tshirt-studio-page` (arguments `ts_product`, `ts_theme`, optional `ts_collection`).
Before choosing the page path, read the site's navigation snippet: the menu may already link to
a path the page should take. Platform-level (the form), template-level (the snippet).
*Verified live on a client site and on experience.pixfizz.com, 2026-11-19.*

### The one exception

`custom_script` itself — a custom field **on the template option**, which is why it
travels. Its definition still has to exist on the child site before a template
carrying a value for it can be imported. Nothing else works until it does.

### The mount gets its own hidden option (standard from 2026-09-20)

A tool's mount block no longer sits on its artwork upload option. It gets a **dedicated option**: type Text, hidden, hide from cart, code **`px_mount`** for every tool, name "`<Tool>` Mount" (Corrected 2026-10-14: the code was `<prefix>_mount`, for example `bc_mount`; tools already live keep their codes until their next planned update). Tool-specific template options and variants follow the same `px_` pattern (`px_spec`, `px_print_file`, `px_preview`, `px_price`, `px_pages`...), with no tool prefix. Snippet keyword arguments keep a tool prefix (`up_mode`, `ps_size`), because they become Liquid variables in the snippet scope and the prefix prevents collisions. *Decided by Pixfizz, 2026-10-14.* Its `custom_script` holds only the `{% snippet 'product/<tool>', … %}` mount block. Reasons: the artwork option has its own required flag and upload behavior, and a tool with no artwork option has nowhere else to mount. The "Mount option" column in § 2 lists where each tool mounts today; tools move to the dedicated option as they are rebuilt. *Decided by Pixfizz, 2026-09-20.*
**Rolling a mount onto a range that is already live:** copy the mount option from one configured template to the rest with **Admin → Advanced → Bulk Update Tools** (Template Options; super admin only). Never delete and re-import a live range to add or change a mount. The mount's `custom_script` is stored and exported with CRLF line ends, so compare mounts after folding CRLF to LF. See `18_ADMIN_NAVIGATION.md` § Bulk Update Tools. *Confirmed by Pixfizz, 2026-09-26 and 2026-09-29; CRLF verified by query, 2026-09-26.*

A mount on a template runs on every product that uses that template, so list the product lines sharing it before adding one (`16_PRODUCT_HIERARCHY.md`).


### The counter test

A custom tool is not finished until someone at the counter, with the customer's file in hand, can build the same order from the Product Attribute's variants alone, with no template, no design and no browser tool. Artwork and anything derived from it are exempt. Tools whose price is computed in the browser from a rate card and written to a number variant (the booklet and document uploaders) do not pass yet; that is open. *Decided by Pixfizz, 2026-09-20.* See `22_OPTION_VARIANT_RENDERING.md` § Pricing and POS-Relevant Choices Belong on Variants.

### Configuration is not choice

| | What it is | Where it lives |
|---|---|---|
| **Configuration** | how this product behaves — size, bleed, dpi, output mode, which controls are on | mount arguments |
| **Shopper choice** | every customer selection and every commercial value — sides, paper, finish, binding, quantity | **variants**, read live by the asset |

Sides, stock, corners and binding stay variants because they carry price, and price
is a product-level concern. The mount only says which variant *code* to read, for a
site that named one differently.

**Per-size defaults live on the variant value Default flag.** A lab's default that differs by
size (for example mounted on big sizes, print only on small ones) belongs in the variant value
Default flag on each size product, not in studio config: the design tool path and the studio
then agree, and nothing new has to travel with the template. In a studio that maps sizes to
separate products, keep a touched flag per choice: untouched, reset to the new product's
default on every size change; touched, keep the shopper's value if the new product offers it.
Without this the first size's default sticks across sizes. The Default flag is set on the
admin variant value edit page. Template-level (tool code). *Decided by Pixfizz on a client
call and fixed in a studio build, 2026-11-02 to 2026-11-03.*

### Every customer choice on a variant: the recall (29 Sep 2026)

Every product that can be sold custom, including through OrderHub and the POS, carries each
customer choice and everything price-related on **product variants**. Tools installed before
the standard are recalled, rebuilt on it and re-added. *Decided by Pixfizz, 29 Sep 2026.*

- **`pos_hidden`**, a boolean custom field on the VariantType, is the standard way to hide a
  variant in the POS (agreed by Pixfizz, 26 Sep). Every **choice** variant has `pos_hidden`
  unchecked; tool-written values (`<tl>_price`, `<tl>_pages`, `<tl>_spec`, the mount) have it
  checked.
- **Before a site can take a recalled product** it needs these custom field definitions
  (definitions do not inherit): on template options `custom_script`, `hidden` and
  `hide_from_cart`; on VariantType `pos_hidden` and `hidden`.
- **Pattern** (proven on the uploaders, 27 Sep): build the new MAJOR version on baseline with
  the mount option, choices on variants and `pos_hidden` set; the tool reads choices from
  variants and still accepts the old option codes for one release, so an unrecalled product
  keeps working. Prove it with one baseline order, the job opened in OrderHub with every choice
  present, and the POS acceptance test. Per-site go-live sets are generated from each site's
  own current export, keeping its codes, names, prices, stock values and images; prices are
  carried over, never re-priced. The parent asset and snippet go up once, before the first
  site.
- **Where the change is small, recall in place** rather than by re-import, because a re-import
  creates `-1` codes beside the old product and breaks links and anything that knows the
  product by its code (POS, OrderHub). Business Cards is recalled in place (§ 7).
- **Order:** Business Cards, Sticker Designer, Gang Up, Publication Upload, Fan Face, Cover
  Studio. The per-tool moves are in § 7.

Admin routes used by the recall (verified by query, 29 Sep): a product's variant types export
at `variant_types/export_all` returns `__variant_types.yml` **including** the `custom` flags
(`hidden`, `read_only`, `hide_from_cart`); a template's options export at
`/admin/templates/<id>/options/export_all`; a variant type import onto one product at
`/admin/products/<id>/variant_types/import`.

### Stores that price with template options

Not every store prices with product variants. Some price with template options whose values
carry the price (the product itself at 0.00, `price_forecast` returning
`template_options_applied`), and a tool that only reads `variants[code]` shows no choices
there. Tool rule (verified by query on a live client store, 5 Oct 2026):

- Read a configured choice code as `variants[code]` first, then `template_options[code]`
  (radios, `px-toggle` radios, selects). `px-toggle` radios have no wrapping label and an
  empty `label[for]`; the value name is in `aria-label`.
- Where the store already has a file upload option that its fulfillment reads, point the tool
  at it (for flyer-fold, `flyer_file_code`) rather than adding a new file option, and hide the
  store's own upload block while the tool drives the page. `px-file-upload` sets `file-url` on
  success, so the standard attach wait works.

Template options remain the wrong place for new builds: this rule is about installing on a
store that already prices that way.

### Lengths accept inches and millimeters

Any length a lab types or is asked for, in a tool, a setup page or a configuration question,
has an **Inches | Millimeters** switch. Tool-level. *Confirmed by Pixfizz, 30 Sep 2026.*

- Start in the unit the site's templates use (`<definition unit="...">`); inches when the
  definition does not say.
- Store and write the value exactly as the lab gave it, with its unit (`0.225in`, `5mm`).
  Convert only for display; no rounding trip through the other unit.
- Questions to a lab ask in the lab's unit, or in both.
- Internal defaults may stay in millimeters.

### Rules for a mount block

- **Pass every argument, every time**, even where the value is the default. A tool
  must list what the mount did not pass in `data-config-missing` and report it as a
  console error naming each one. A built-in default may exist so a missing argument
  cannot kill a live storefront, but it may never be quiet.
- **Blank is a statement, not an omission.** Where the mount genuinely cannot know a
  value — Business Cards' `bc_sides`, which differs per product on one template — it
  passes blank, the snippet names it in `data-config-missing`, and the asset resolves
  it from the variant. A probe that guesses turns "I cannot see the product" into a
  confident wrong answer.
- **Apostrophes are not escapable in Pixfizz Liquid.** Never put one in a mount
  value. See `feedback_liquid_no_escape`.
- **Emit `data-product-seen`** and a source marker beside every resolved value. A
  live tool reporting `productSeen: "false"` is working only because the fallbacks
  happen to be right.
- Numbers arrive as strings. `| plus: 0` before any comparison.
- **Never give the tool root a data attribute an action selector also matches.** A delegated
  click handler that finds the control with `e.target.closest('...[data-upload]...')` matched
  the root itself once the mount wrote `data-upload="FALSE"` on it (`closest()` includes the
  element and its ancestors), so every click in the tool that was not on another control ran
  the upload action (Business Cards 3.7.1, fixed in 3.7.2). Name mount attributes apart from
  action attributes, and in every delegated handler treat the root as no match:
  `if (!t || t === root || !root.contains(t)) return`. Tool-level. *Found in a tool release,
  2026-11-20.*
- **An asset URL cannot sit inside a quoted mount argument.** A `{% snippet %}` keyword
  argument written as a quoted string cannot contain `{{ 'file.pdf' | asset_url }}`: the inner
  quotes end the string. Capture first and pass the variable:
  `{%- capture cp_tpl -%}4 x 2 ft={{ 'banner-template-4x2ft.pdf' | asset_url }}{%- endcapture -%}`
  then `cp_templates: cp_tpl`. Template-level. *Verified by query on a live lab site,
  2026-11-02 (the tool's data attribute carried the CDN URLs).*
- **Add a per-site setting by widening an existing argument.** A parent snippet renders one
  data attribute per known argument (`data-env-flap="{{ gcs_env_flap | escape }}"`), so a
  brand-new mount argument is invisible to the asset until the shared parent snippet is
  edited, and that snippet may carry hand edits. When the new setting refines an existing one,
  widen that argument's values instead (Greeting Card Studio 0.6.14: `gcs_env_flap:
  'straight:2.25'` beside `'true'` / `'false'`), keep the old values meaning exactly what they
  did, and log a console error and fall back on anything unknown. The release is then
  asset-only and configuration still travels in the mount, with no custom field.
  Template-level. *Verified by reading source (tool build and live parent snippet),
  2026-11-03.*
- **A mount that carries a JSON script (a rate card) must be written back with a real
  `</script>`.** The admin edit page embeds an ace-editor field's value as a JS string, and
  only turns `<\/script>` back into `</script>` at runtime. Parsing that string yourself
  leaves the backslash; writing it back stores a literal `<\/script>`, the mount's JSON script
  never closes, and the tool prices from the wrong card. Replace `<\/script>` with `</script>`
  before posting. Platform-level. *Verified by query, 6 Oct 2026 (happened and fixed on
  experience.pixfizz.com).*
- **Re-read the mount's data attributes when they change, not only when the root node is replaced.** When a Shopper 24 PDP filter swaps to a sibling product whose template also carries a `custom_script` mount, the page keeps the **same root node** and rewrites its `data-*` attributes in place (`root === oldRoot` is true, the values change). A tool that re-initialises only when its root leaves the document keeps the first product's settings until a reload. Keep a signature of the root's `data-*` config attributes and re-run init when it differs. Template-level (Shopper). *Verified by query on a live child PDP, 2026-09-29.* Same mechanism as `50_SHOPPER_TEMPLATE_REFERENCE.md` § 17, *Live `selectors:` re-renders patch the DOM, they do not replace it*.
- **Filter-switched siblings can share one template, and so one mount.** A Shopper 24 product page can switch between sibling products with a collection filter (a radio such as `name="sport"`, handled by `Px.CMS.ThemeFilters.updateRadioButton`), each value being its own product, all on the same template, plain variant included. The mount runs for every one of them. Anything that must differ per sibling reads the filter field from the page (`[name="<filter>"]:checked`), not `variants[...]`, and falls back to the plain behavior when the field is absent. To see which template page a filter page uses without admin, read the preview request `/v1/themes/<id>/preview.jpg?...&template_name=<page>`. Template-level (Shopper). *Verified by query on a live child product page, 2026-10-16.*
- **A theme filter that swaps `<main>` needs a clean re-init per new root, and is easy to miss.** A collection size filter (radio `name="size"`, `Px.CMS.ThemeFilters.updateRadioButton` with selectors `['main', '#product-schema']`) swaps `<main>` by AJAX. On one lab page the first switch re-initialised a tool, the second left the new root stuck on its booting class with the new trim in its `data-*` while the tool still held the previous size. Any tool on a theme-filter page must re-init cleanly for every new root, or the size switch must live inside the tool. The filter also renders below the product block (about 5,300 px down on that page), so customers never see it: show the size at the top of the tool or on a landing page before it. Template-level. *Verified by query on a live lab page, 2026-11-02.*
- **The filter swap fades the product area; a tool can stay visible.** While a filter swap fetches, `px-live-fragment-loading` makes `main` computed `opacity: 0.5` (sites that also dim `.page-content` take it to about 25 %) for the whole fetch, 1.7 to 2.8 s measured on one site. A tool that must stay visible sets inline `opacity: 1 !important` on its own ancestors up to `main` (inline `!important` beats the class rule) and dims its siblings itself; it clears that on its next mount, because `main` is not replaced. A capture-phase `change` listener on `document` runs before the radio's inline `onchange`, so the tool can react before the fetch starts. Platform-level (CMS bundle). *Verified live on a client site, 2026-10-31.* Detail: `50_SHOPPER_TEMPLATE_REFERENCE.md` § 21.1.
- **A provider template's mount renders on every consumer.** Never hard-code store facts (address, pickup text) in it; read them from the rendering site's snippet inside the mount (`{%- capture x -%}{% snippet 'website/contact/address' %}{%- endcapture -%}`) and pass captured variables as snippet parameters. Detail: `18_ADMIN_NAVIGATION.md` § Template Provider and Template Consumers. *Verified on a provider and a consumer storefront, 2026-11-03.*
- **A size-picker swap or Back / Forward replaces the page in place and clears the photo option.** No reload: the URL is pushed, the same elements are updated (the tool root keeps its id and gets new `data-*` values), anything a tool inserted is removed, and Shopper clears the photo option. A tool that boots only once ends up dead and the page shows the plain gallery, so every tool remounts on that swap (Live Finish already does). Template-level. *Found in a tool release, 2026-10-29; verified by query on a live `pdp_layout` canvas range, 2026-11-19.* (Updated 2026-11-21: was "not verified by query".)
  - On a `pdp_layout` page, switching Size or Orientation (or Back / Forward) sets every template option back to its default: `px-image-upload` loses `value` and `img-src`, radios and color inputs return to their defaults, and Live Finish shows its sample image. Every `pdp_layout` range with an upload on the product page is affected; sites where the photo is added in the design tool after the size is picked are not.
  - Cause (verified by reading the live CMS bundle; the swap code is unchanged since at least October 2026): the swap (`Px.CMS.ThemeFilters`) morphdoms `main` and `#product-schema`, and morphdom skips an element only when its no-rerender value is `"true"`. `px-image-upload` declares `pxNoRerender = "children"`, so its children are kept but its attributes are copied from the server HTML and `value` becomes empty.
  - Fix pattern (site snippet loaded from `integrations/custom-body-scripts`, a candidate for the parent): a capture-phase `change` listener on `document`, when the target is a filter radio (its `onchange` contains `ThemeFilters`), snapshots the upload (`value`, `img-src`, `img-width`, `img-height`, crop) and every checked `template_options[...]` radio and `type=color` value, and marks the swap pending. It does not re-read while pending: a `change` fires during the swap and carries the new product's defaults. When `main` loses `px-live-fragment-loading` (or on `px.fragmentsReloaded`), wait about 150 ms, call `el.setImage({image_id, src, width, height})` and `refreshThumbnail()`, dispatch a bubbling `change`, re-click the saved radios and set the saved color inputs with `input` and `change`. Keep the crop part (`@{...}`) only when the new `crop-aspect-ratio` equals the old one; otherwise restore plain `db:<id>`. Live Finish then redraws with the photo at the new size.

---

## 5. Install order on a new site

Corrected 19 September 2026 for the mount-argument model. The old four-step order,
which ended in product custom field definitions and checklist values, is retired.

1. **Template-option custom field schema.** Export it from a site that already runs a
   tool and import it at the **template option** object. This is what creates
   `custom_script`. Definitions do not inherit from the parent. Nothing below works
   until this exists. In admin this is the "template-option custom field schema
   export" — the phrase "the `custom_script` custom field definition" matches nothing
   a person sees on screen.
   The same schema must include the **boolean** option flags, `kiosk_mode_only` above
   all: without them an imported mount option stores `"false"` as text and Shopper hides
   it. See `22_OPTION_VARIANT_RENDERING.md` § 3.1.
2. **Import the template export.** It carries the tool's template options, their
   `hidden` / `read_only` / `hide_from_cart` flags, the variants, and the mount block
   in `custom_script`.
3. **Set prices.** Bundles ship at 0.00. Ranges must cover the full quantity span
   with no gaps — a gap returns nil and breaks the product page, not just the price.
   The first range must start at quantity 1: `{100..250=>...}` is rejected with "Price isn't
   valid", even when the product only sells from 100. Set the quantity choices with the
   product's `unit_intervals` instead (a list such as `100,250,500,1000` gives exactly those
   choices). *Verified by query, 6 Oct 2026.*
4. **Verify the mount on the live URL.** Open the product page and confirm the tool
   renders, then read the console line for the resolved configuration and
   `data-config-missing`.

Steps 1 and 2 used to be steps 1 to 4. That is the whole benefit of the change.

**Check the child's TemplateOptionType definitions before importing any tool kit.** A mount
runs only when the child has a TemplateOptionType custom field `custom_script` of type
**snippet**. On one older child with no definition, the imported value was kept and shown in
admin, but `{{ option.custom.custom_script }}` printed the Liquid as raw text on the product
page. The same site also lacked `hide_from_cart`, `read_only` and `edit_from_cart`: imported
values exist without definitions and Liquid reads them as strings (`"false"` is truthy). Open
`/site/<site>/admin/custom_field_definitions?type=TemplateOptionType` and make sure
`custom_script` (snippet), `hidden`, `hide_from_cart`, `read_only` and `edit_from_cart`
(boolean) exist. experience.pixfizz.com has the full set; shopper24 has `custom_script` as
snippet. Site-specific definitions (each child has its own schema). *Verified live,
2026-10-21.*

**A site's display-only price gate does not cover a tool's own prices.** A tool that renders
its own price text (chips, the button label) is not hidden by a site gate written for
`.product-price`, `px-product-price` and similar. Before mounting a tool on a price-gated
site, add the tool's price selectors to the gate. Template-level. *Verified by query,
2026-10-20.*

**Check the child's `product/px-option` override before installing a tool.** One child site
overrode `product/px-option` with an older copy that has no `{{ option.custom.custom_script }}`
output and no `number` branch. On that site every tool mount and every `*_price` `number`
variant failed silently. Install check for any child: open Website → Snippets → product →
px-option. If it is an override, confirm it contains `custom_script` and
`option.type == 'number'`. If not, add both from the parent before importing a tool.
Template-level (Shopper 24). *Verified by reading source, 2026-10-02.*

**Strip false keys from every tool kit before packaging.** Export only the custom keys that are
true or carry a value. A key exported as `false` (for example `kiosk_mode_only: false` on the
mount option, `hide_from_cart: false` on a visible variant, `hide_label: false`) is stored as
the string `"false"` on a site without the boolean definitions and reads truthy, so the mount
option never renders or the variant is hidden in the cart. See
`22_OPTION_VARIANT_RENDERING.md` § 3.1 and `51_CUSTOM_FIELDS_REFERENCE.md` § Key Notes.
*Verified by query, 2026-10-02.*

**Re-check `hidden` and `read_only` on every template option and variant after any
import.** Variant exports write unset booleans as quoted strings, so "unset" imports
as `'false'`, which reads as true. Never set `read_only` on anything the tool writes
to: it renders a display chip plus a hidden input, and the tool finds nothing to
drive. No `number` option may ship with a default value, or Add to Cart fails with
"value is a required field". **`hidden` is not `hide_from_cart`:** a tool-written
configuration value (a spacing setting, for example) that carries `hidden` alone still prints
in the cart and in the order emails. Set `hide_from_cart` on it in every template and in the
master exports. *Seen on a supplier's tool templates, 2026-10-22.*

### Installing from another site's live template

A lab's live tool template can be copied to another site without a file on disk: export it
with its designs and products (`16_PRODUCT_HIERARCHY.md`, the `print_theme_ids[]` and
`product_ids[]` parameters; without them the export carries no products or designs), blank
the ids, rename names and codes, **strip every custom key set to `false`** (an imported
`"false"` string reads as true), and import it. If any product in the import fails
validation, the import returns 500 **after** the template and its options are already
created; read the reason in Admin > Error Query with the reference on the 500 page. Then edit
the mount on the new site for that site's card and settings. *Verified by query, 6 Oct 2026,
installing the B2B tool set on experience.pixfizz.com.*

After the import, for the shop page: give the design a preview image (the shop tile reads the
design, not the product, see `50_SHOPPER_TEMPLATE_REFERENCE.md`), set `meta_title` so the page
title does not print the name twice, set the design `url_path` for the clean product URL
(unique per site: clear it on an old design before giving it to the new one), and take the
old product out of its collection rather than deleting it.

**An upload product and a design product on one template need a twin template.** Template
options belong to the template, so a tool mount (`px_mount` `custom_script`) added to a template
that holds both an "upload your file" product and a "design online" product runs on both, and a
fulfilled design page goes to production with the upload. Build a separate, non-fulfilled
upload template instead. Platform-level. *Verified by query (both products share one
`print_product_id`), 2026-11-02.*

**Tool products from a template provider: Import Template, not Publish Products.** Publishing
from a template provider copies the basics (name, code, price, description) but no variants
or custom fields (`16_PRODUCT_HIERARCHY.md` § Publishing Another Site's Template: What the Lab Product Gets), so a tool that prices through product variants (Uploader 2.0
`px_price`, Flyer / Brochure paper and sides, Business Cards 3.x `bc_*`) arrives unpriceable
through the wizard. Install it on the consumer site by Import Template from the provider's
export. Platform-level consequence. *Not re-verified (publish behavior stated 2026-10-14).*

**Names carry no tool version.** Template and product names, codes and descriptions never
carry a tool version or generation ("Uploader 2", "1.0.3"); versions live in the asset header,
the release notes and the console ready line. Template name = product name. *Pixfizz
convention, 2026-11-02.*

### Self-install from myPixfizz (in progress)

The direction (3 and 5 Oct 2026): every Shopper tool is listed in a **Shopper tools**
catalog in myPixfizz, filterable by business type, and installs from a tool page with the
same steps for every tool: **Sizes** (formats in mm or inches), **Options** (point at the
lab's own variants from an uploaded export; no prices created), **Look** (match the store or
custom, with a live preview running the real asset), **Install** (per-format template import
file with the mount, the `.pxt-<tool>` CSS block for `style/custom.css`, shop page fields,
numbered steps). Everything that can live on shopper24 does; a lab brings only sizes, its
variants and its look. A **Fulfillment** step comes first on every tool page and is done once
per store (§ 3, and `31_FULFILLMENT_ENGINE.md` § Custom Tool Fulfillment Standard).

State: the catalog and the Flyer / Brochure setup page are built in myPixfizz and not
published; the fulfillment wizard is a prototype. Template imports are one file at a time
through admin, and template option and variant writes over the API are not available
(not verified for the latest API). A child site cannot create snippets, so every install step
on a child is an import, a template option, a variant, a collection field, or an edit of an
existing override.

---

## 6. Shared surfaces a tool must reach

A tool's output has to appear in six places. Five of them carry a **hardcoded list of
preview option codes**, which is wrong by construction: the list is out of date the
day the next tool ships.

| Surface | Snippet | Variable |
|---|---|---|
| Cart | `shopper/cart` | `flat-preview-codes` (hyphen) |
| Cart fly-out | `modals/shopping-cart` | `flat_preview_codes` (underscore) |
| Saved projects | `account/v2/projects` | `flat_preview_codes` |
| Product gallery | `product/gallery` | `flat_preview_codes` |
| Order details | `checkout/orderline-preview` | **no list** — prefer this |
| Confirmation email | order email template | must include `file_upload`, and must read `hide_from_cart` |

**Where a surface is long-lived, move it to `checkout/orderline-preview`, which
carries no list.** Where a list stays, adding the tool's preview code to it is part
of that tool's definition of done. See
`20_SHOPPER_CART_RULES.md`.

Two live defects to know about: `modals/shopping-cart` assigns the list with an
underscore and tests it with a hyphen, so the fly-out preview has never rendered for
any custom tool; and the confirmation email excluded `image_upload` and not
`file_upload`, which is what every tool artwork option actually is.

### A studio in an iframe lines up with the store and takes its brand

A studio rendered in an iframe (`srcdoc`) cannot see the store's container. Measure the
content box of the store's header container on the parent page (`header .container` /
`.container-fluid`; some sites use their own footer container class), subtract the host
element's left and right, and pass them as the studio's side padding inside the frame, with no
max-width of its own. Re-run on load and resize. Shopper headers center the logo from 1200 px,
so the logo's left edge only lines up on phones and tablets. For the brand, pass the store's
colors as `--pxt-*` tokens in the studio config and write them as `:root,.pxt{...}` inside the
frame; the kit's defaults are `:where(.pxt)` (no specificity), so the theme rule wins
regardless of order. Template-level. *Verified at 375, 768, 1200, 1600 and 2560 px on two
sites, 2026-11-24.*

### The tool chooses its own cart image

For a custom design tool line, the image on the cart, checkout order summary, account order
details and order emails is whatever file the tool writes to its preview template option:
`checkout/orderline-preview` draws any option whose code contains `_preview` and carries an
uploaded file, ahead of `static_preview` and `px-project-preview`. Template-level (Shopper).
*Verified by reading source, shopper24 backup of 24 Sep 2026.*

- So "the checkout should show the product image" is a **tool change, not a checkout
  change**: have the tool fetch the catalog image (design image, then product image, then the
  first design preview image) and write that as its preview file, behind a mount argument.
  No checkout code is touched. First applied in Publication Upload 1.13.2
  (`pu_cart_image: 'product'`).
- **A fallback must exist.** If the catalog image cannot be fetched, write the tool's own
  preview. A line with no preview file falls through to `px-project-preview`, which has
  nothing to draw for a project-less tool line.
- **Do not enable Add to cart until the preview file is attached.** A preview rendered on an
  animation frame does not render in a hidden tab, so a customer who switches tab during
  upload reaches the cart with no thumbnail (seen on the uploaders, 6 Oct).
- **A tool that rotates its art onto the template page needs its own `_preview`.** A
  project-route tool that turns a horizontal design 90 degrees onto a vertical page gets a
  sideways `px-project-preview` on cart and order pages, and the cart Edit link opens the
  editor with the art turned. Store the upright art in a hidden File Upload option
  `<prefix>_preview` as `db:<id>` (`PUT /v1/books/<id>.json`), and set `hide_edit_in_cart`
  until the tool can reopen its own line. **`PUT /v1/books/<id>.json` accepts and echoes a
  template option the design does not have** (the cart ignores it), so the PUT response cannot
  tell a tool its `_preview` option is missing: check the template's options list. *Verified
  live on a client site, 2026-11-03.* See `20_SHOPPER_CART_RULES.md`.
- Guard image properties with `!= blank`, not bare truthiness: an empty string is truthy in
  Liquid, so `{% if design.image %}` on an empty value passes a blank into `asset_url`.

### The project edit page has no price

Cart Edit opens `pages/project-edit`, and the tool's `custom_script` mount boots there too
(form and input names in `22_OPTION_VARIANT_RENDERING.md` § 5.2c). Template-level (Shopper 24).
*Verified by reading source, shopper24 backup 2026-10-07.*
- Layout: `section.project-edit > .row` with two `col-md-6` columns: `product/gallery/standard`,
  then the product link, the design name (h3) and `.product-form` holding `form#project_update`
  with `px-option`s for variants (`book[options]`) and template options
  (`book[template_options]`), and `.save-to-cart-button` ("Save and return to cart" with
  `?cart=t`, otherwise back to saved projects).
- There is **no `px-product-price` and no `product_id` input**, so a tool mounted there cannot
  read the page price or call `price_forecast.json` from the page alone. Carry what it needs in
  its own saved state, and give money formatting a fallback.
- The saved projects page (`pages/account-saved-projects`) draws `px-project-preview` from the
  template's mapped previews, not from a tool's `px_preview` file.

### A tool can reopen its own saved state on project-edit

Save the tool's full state as a JSON file in a file upload template option. On project-edit the
option renders `px-file-upload` with a `file-url` the tool can fetch, so it rebuilds from that
file and opens on its summary. Detect project-edit as: no `#project_create` and the root inside
`form#project_update`. Read the saved values before the first write, then write with exact
`book[options][<code>]` names first, suffix match second, never `custom[...]`. Custom-tool
standard. *Verified by query on a live project, 2026-10-13.*

### Hand-off through a project: details

- **Skip the definition's preview page in a hand-off.** A template whose XML definition has a
  `<page type="preview">` set exposes that preview page first in `editor.store.project.pages`,
  so a hand-off that takes "the first page with an image element" fills the preview page, not
  the print page. Pick the page whose name equals the XML page type you print (for example
  `artboard`), else any page not named `preview`, and set the image on that page's element with
  `el.update({ id, placeholder: false })`. `project.autofill()` fills the preview page's
  element too. Template-level (editor store). *Verified by query on a client site, 2026-11-02.*
  On the same kind of product, an option value priced with `extra_pages` doubles in the cart
  (`extra_pages` is 1 there): see `30_PRICING_ENGINE.md` § Never use `extra_pages` in an option
  value price on a single-page product with a preview page.

- **A calendar project keeps its start date and holidays.** A calendar project
  (`POST /v1/books.json` for a calendar product) keeps the `build_parameters.start_date` and
  holiday calendars it was created with. `PUT /v1/books/<id>.json` with
  `book[start_year]` / `[start_month]` / `[start_day]` or `book[calendars][]` answers 200 and
  changes nothing. A changed start or holiday set needs a new project. Platform-level.
  *Verified by query, 2026-11-05.*
- **Add to cart without downloading the cart page.** `fetch('/cart/add_print_product', ...)`
  follows the redirect to `/site/cart` and downloads the whole cart page for nothing. Pass
  `redirect: 'manual'` and accept `r.type === 'opaqueredirect'` as success. Tool code. *Found in
  a studio speed round, 2026-11-05; not verified by query.*
- **`/v1/books` with `editor=add-to-cart` does not add the cart line by itself.** `POST
  /v1/books` with `editor=add-to-cart` and `book[saved]=true` only creates the project and
  answers a redirect to `/site/add-to-cart?book=<id>&exit_target=...`; that page's own script
  submits a hidden `form#add-to-cart-form` (`POST /cart/add_print_product` with `print_book_id`
  and `quantity`, no `_cms_form`), which redirects to `/site/cart`. A `fetch()` of `/v1/books`
  runs no script, so it returns 200 and leaves a saved project with no cart line. A tool that
  adds lines by script reads `#add-to-cart-form` from the response and submits it. The cart page
  is `/site/cart`; `/cart` is a 404 on Shopper. A mocked test that answers `/v1/books` with 200
  hides this. Platform-level. *Verified on baseline, 2026-11-18.*

---

## 7. Per-tool reference

Each entry states what the tool does, what it writes, and what is open. Build specs
and session history live in project docs; this is what a session needs to work.
Brought up to date 6 Oct 2026. Every tool moves to the `px_` fulfillment codes (§3) on its
next release; the codes listed per tool are the ones live installs carry today.

### Sticker Designer: live, needs updates

Contour-cut sticker design in the browser: upload, background removal by flood fill,
contour trace with RDP simplification and Chaikin smoothing, chamfer dilation for the
cut offset, minimum cut radius guarantee, and a PDF assembled with the cut path as a
spot colour. Size and cut type come from the product's **variants** (codes like
`3x2`) and the artboard resizes live. Two-way: the modal drives the page control and
the page control drives the modal.

Mount arguments (`stk_*`): display mode (`modal` or `inline`), cut spot name, stroke
width, cut layer, overprint, split cut file, max MB, target dpi, price footer,
quantity tiers, type toggle, artwork check, requires design.

Writes: `sticker_artwork`, `sticker_preview`, `sticker_cutfile`, `sticker_original`,
plus read-only geometry (`sticker_cut_type`, `sticker_cut_offset`, `sticker_rotation`,
`sticker_pan_x`, `sticker_pan_y`, `sticker_bg_removed`, `sticker_bg_tolerance`).
Under the fulfillment standard: `px_print_file`, `px_print_cut`, `px_preview`.

`inline` display mode renders the designer open in the page with no launch button,
for a dedicated design page; `modal` is the default and an unknown value falls back
to it. **`inline` does not make the tool full width:** it still sits in the right-hand
`col-md-5` beside the empty gallery column, and the tool has no full-width setting. A
dedicated sticker page is full width only through that site's own CSS, which does not travel
with a template export. On a normal product page, scope site CSS by
`.product-single:has(.stk-root)` in the child `style/custom.css`: hide the gallery column,
widen the details column to 100%, unstick `.product-details`, and hide the duplicate price
header and `.product-form` (the tool still clicks it). Prefix selectors with `body` and use
`!important`, because child CSS prints before the parent's. A shared `.pxt-owns-page` parent
rule (§ 3, Page layout) would remove the need. *Verified by reading source and live DOM,
2026-10-13.* The Roll / Die-Cut toggle parks the design in IndexedDB across the
collection-filter navigation and restores it on the other side.

Already variants on live installs: `size`, `finish`, `sticker_cut_type`, `backing-style`. The
recall adds `sticker_source` (designer or print-ready upload) as a variant and a dedicated
`stk_mount`.

Known defects in 5.30.0 (verified by query on experience.pixfizz.com, 6 Oct):
- With the product's `display_each_pricing` on, the quantity ladder reads the unit price
  before it repaints, so every chip shows the first tier's unit price. With it off the tool
  divides the total and the ladder is right; use that until fixed. The ladder cache key is
  collection path + size + finish, not product.
- The last step is a review **modal** even when the tool runs inline.
- The review shows the finish **code** (for example `matte-white-vinyl`), not its name.

### Gang Up: live

Gang sheet builder for roll goods (DTF transfer rolls). Sheet **width** is fixed by
the product; **length grows** to fit what the customer adds, then snaps up to the
next available value of the length variant, which is what drives price. The lab
defines what lengths it sells by creating variant values; the asset carries no
hardcoded increment.

Mount arguments (`gu_*`): mode, sheet width and height, target dpi, margin, gap, min
and max length, max file MB, min artwork size, accepted formats, background, manual
arrange, requires design, price footer, price and Add to Cart selectors, plus `gu_trim`
and the `gu_cut*` set below.

Writes three files, each scoped to its own option: `gangup_artwork` (flattened print
PNG with alpha), `gangup_preview` (cart thumbnail), `gangup_originals` (zip of source
files plus `manifest.json`, for re-edit), and read-only `gangup_source`,
`gangup_designs`, `gangup_copies`, `gangup_sheet_length`, `gangup_output_dpi`. With a split
cut file it also writes `gangup_cutfile`. Live installs keep these codes; the `px_print_*`
rename waits for a planned per-site update.

**1.2.0 (live on shopper24 since 5 Oct, verified by query): auto-trim.** Every upload is
cropped to its first non-transparent pixel on each side, so a design exported on an oversized
artboard no longer sizes and prices the sheet for the artboard.
- Trims on alpha only (above 8/255) with a 2 px safety margin. **Never trims white**, because
  DTF prints white ink.
- Skipped when the saving is under 3%, on fully transparent files, and above 120 megapixels.
- Automatic, with **Undo per design**. Undo keeps the physical scale (clamped to the roll
  width), so the sheet visibly grows. Background removal and trim both re-derive from the
  uploaded file, so either can be undone in any order.
- The sources zip holds the trimmed file and `manifest.json` records
  `trimmed: { box, fromW, fromH }`. A reopened sheet is never re-trimmed.
- On for every site; per-site off switch `gu_trim: 'false'` on the mount.

**Cut path round each design (built in 1.1.0, shipped in 1.2.0, off by default).** For labs
that cut DTF sheets on a cutter. A configuration option, not a customer choice: mount
arguments `gu_cut*`.
- Outside edge only, holes not cut. Separate pieces are bridged into one outline (closing up
  to 0.5 in), else a convex hull, so each design comes off as one transfer.
- Default offset 1/16 in, clearance 1/16 in. With cutting on, the gap rises to 0.20 in and the
  margin to at least 0.13 in; designs closer than that block the order.
- Default output `combined`: one PDF, lossless image (Flate + soft mask, never JPEG), the cut
  line as `/Separation /CutContour` on its own layer, overprint. `split` keeps the PNG and adds
  `gangup_cutfile`.
- Pages over 200 in are written in points by default; `userunit` is a mount switch. See
  `17_DESIGN_TOOL.md` § PDF pages longer than 200 in.
- Cut geometry is copied from Sticker Designer 5.30.0 into the asset so it ships as one file.
- **Turning cutting on changes every print file on that product from PNG to PDF.** Not live on
  any site: it waits for the lab's RIP to pass three test sheets (CutContour routed to the
  cutter and not printed; a page over 200 in written in points; the UserUnit fallback) and to
  confirm the spot name is literally `CutContour`. A cut line that "does not show" on a site
  without the cut mount is switched off, not broken.

**Planned 1.3.0: sheet preview background.** A swatch control on the sheet (checker, white,
grey, black) so white artwork is visible in the builder. Viewer only: excluded from the print
render and the cart thumbnail. The existing `background` configuration flattens the **print**
file and `previewBackground` is the cart thumbnail only, so neither is the right lever. Not
built.

**Known limit: long sheets lose resolution silently.** Gang Up renders the print file on one
browser canvas, capped at 16,000 px per side and 200 MP (`computeRenderScale()`). On a 36 in
roll at a 300 dpi target the cap holds 300 dpi only up to about 53 in long; 100 in comes out at
about 160 dpi and 300 in at about 53 dpi, with no warning. iPhone Safari allows a smaller canvas
(not verified on a device). Rule for any tool whose output can exceed about 16,000 px on a side:
write a PDF with each source image embedded once at its own resolution and placed per copy,
never one flattened canvas; record the achieved dpi in `px_spec`, and surface any canvas
fallback as a defect. *Verified by reading source (gang-up.js 1.2.0), 2026-10-16; not measured
on a real order.*

### Business Cards: live

Artwork upload, preflight and proof for business cards. On the default **NORMALISED**
output mode the tool *builds* the production PDF at the template's page size and the
customer's upload is kept as an asset on the order; on **PASSTHROUGH** the customer's
file is the production file. The customer can drag and resize their artwork on the
proof, and the proof, the cart thumbnail, the review image and the print file all
render from that one placement. A 3D preview turns the trimmed card.

Mount arguments (`bc_*`): sides (blank when the mount cannot know), sides variant
code, units, trim width and height, bleed, safe, min dpi, max MB, output mode,
placement mode, show bleed, preview, reposition, price footer, requires design, block
on error, designer link, human check, display mode.

Writes: `bc_artwork_front`, `bc_artwork_back`, `bc_preview`, `bc_preflight`,
`bc_proof_state`, `bc_print_front`; reads and writes the `bc_stock`, `bc_shape`,
`bc_corners` and `bc_sides` variants. Under the fulfillment standard: `px_print_file` and
`px_preview` (routing already works, because `bc_print_front` carries `_print_`).

**Install state (29 Sep sweep, verified by query).** 16 templates on 12 client sites share
one option set (`bc_artwork_front` holds the `custom_script`). Two generations: newer installs
carry `bc_sides`, `bc_shape`, `bc_corners` and `bc_stock` as hidden variants; older ones have
no `bc_sides` variant and show shape and corners on the single-sided product only. Some older
installs have **zero values on `bc_stock`**, and a few lack `bc_print_front`. Configuration
still sits in product custom fields (`bc_sides`, `bc_trim_width`, `bc_trim_height`) on every
install; the live snippet reads the mount only, so these are dead values. Quantity is the
orderline quantity, priced by each site's own product formula.

**2.0.0 and the in-place recall (29 Sep).** Built in the repo, not stated as installed.
`business-card.js` 2.0.0 writes the supply mode to a `bc_supply_mode` **variant** when the
product has one, otherwise to the old option, and carries a semver `VERSION` constant. Sides
stay the product: single and double are separate products, each with its own formula, so no
`bc_sides` variant is added where it is missing. Per template: clear `custom_script` on
`bc_artwork_front`, import a standalone `bc_mount` option (blank id, the site's own mount
moved verbatim), import a `bc_supply_mode` variant type onto each product (blank ids,
`hidden: true`, `pos_hidden` unset so the POS shows it), then delete the `bc_supply_mode`
option. This is done **in place** because the re-import pattern would give every recalled
product a `-1` code beside the old one. Mounts differ by generation (a pre-11-Sep sides
argument, bare mounts with no sides argument, one in mm with `bc_sides: 'auto'`); each is
moved verbatim and standardising arguments is a separate step.

**Known defects:**
- The print file embeds the original bytes, which pdf-lib places without the EXIF
  Orientation tag, so a tagged phone photo reaches the press turned a quarter turn from the
  proof.
- 1.0.1 (verified by query on experience.pixfizz.com, 6 Oct): "Review & Continue" opens a
  review **modal** even inline; the review omits Paper and Quantity; inline on a phone it is a
  100dvh panel with its own scroll inside the page scroll. When the page's own Paper and
  Corners controls are left visible they show twice, once in the tool and once below it, and
  "Printed sides" exists only as a page control below the tool. Site CSS can hide the page
  duplicates and move Printed sides above the tool; the review fixes belong in the tool.
- Product `unit_intervals` takes a list (`100,250,500,1000` gives exactly those choices) and
  the tool's quantity chips follow it; a 100 to 1000 in steps of 50 setting gives 19 chips.
  Verified by query, 6 Oct.
- 3.0.0 (24 Oct) labels any rounded-corner surcharge "per order", because it was built on a
  site where corners are a flat amount / quantity. On a site that prices corners per card the
  label is wrong while the cart price is right. Fix in the tool: read `price_forecast` at two
  quantities and label per card when the surcharge scales. Until then, check the corners price
  shape before moving a site from 1.x to 3.0.0.
- Single and double sided as separate products on one shared template: unpublish the other
  `bc_sides` value on each product, or the tool offers "Front and back" at the single price.
  3.0.0 hides the sides choice when one value is published.
- Admin: `POST /admin/variant_values/<id>/update_flags` returned 500 but saved the flag.
  Re-read the value before retrying. *Seen 2026-10-24.*

### Cover Studio: in test

Foil imprint configurator for album and photo book covers. **Produces no print file:**
the cover is `fulfillment="false"` and the foil is struck from a physical die, so the
output is option values only, written to the product or project form. Mounts inline
on the project-edit hub as well as on the PDP; the same asset runs in both places and
field names are suffix-matched (`variants[code]` on the PDP, `book[options][code]` on
project-edit).

Mount arguments (`cvs_*`): cover dimensions, size, family, rate per line, rate per
spine line, design button selector. Writes `cvs_preview` and `cvs_sheet`.

Recall to the variant standard (planned, last in order because it needs a generator for a
range of about 38 templates): material is already on variants; `cover-imprint`,
`cover-line-1`, `cover-line-2`, `spine-imprint`, `spine-line`, `foil-color`, emboss and
`imprint-font` move to variants; `cvs_preview`, `cvs_sheet`, `cover-configured` stay template
options; new `cvs_mount`.

### Publication Upload: built, installed on two client sites

Print-ready PDF upload with browser preflight, for fixed-specification publications
(assessment books, workbooks, perfect-bound titles). Checks: opens, not encrypted,
page count against the title spec, page size against trim plus bleed in both
orientations, bleed presence and consistency, lowest placed-image resolution,
non-embedded fonts (best effort). Measures geometry from the **page boxes the file
declares** (TrimBox, BleedBox, MediaBox) when present, so an export carrying crop
marks and colour bars is measured on its trim, falling back to overhang inference.

Does **not** check color space, overprint, transparency or trapping: pdf.js cannot
see them reliably, so they are reported as not checked and left to prepress.

Mount arguments (`pu_*`): pages, trim width and height, cover mode, bleed, min dpi,
soft dpi floor, max file MB, block on fail, partner, generic, upload required, isbn,
file, file name, and from 1.13.2 `pu_cart_image`. Option codes (`pu_text_code`,
`pu_cover_code`, `pu_preview_code`, `pu_preflight_code`, `pu_state_code`,
`pu_changes_code`) are the contract and are passed only by a site that renamed one.
Under the fulfillment standard: `px_print_file`, `px_print_cover`, `px_preview`.

`pu_pages` blank means no page count check runs at all. That is the tool's only hard
fail, so blank is a real decision rather than an omission, and `pu_generic: true`
declares a title deliberately unspecified, which reads differently to a setup nobody
finished. **"Generic by design" and "someone forgot to fill the fields in" are
different states and must not be inferred from absence.**

**`pu_max_file_mb` defaults to 250**, above the 150 MB server limit (§ 3 Upload size limits): a
150 to 250 MB file passes the tool's check ("This file is N MB. The limit is N MB.") and then
fails the upload. Set it to 150 or lower in the mount until the default is lowered in a release.
*Verified by reading source, 2026-10-26.*

**1.13.2: `pu_cart_image: 'product'`** makes the tool write the catalog image (design image,
then product image, then first design preview image) as its preview file, so the cart and
checkout show the product picture instead of the uploaded page. Falls back to the tool's own
preview when the catalog image cannot be fetched. See §6.

Recall (planned): has no variants today; `cover-paper`, `content-paper`, `cover-finish` and
`binding-type` move to variants; new `pu_mount` (today the mount sits on `pu_text`).

### Document Uploader: live

Upload a document, confirm its page count, configure, price, add to cart. No
personalization, no editor, no page replacement. **The tool computes the price**,
because a pricing formula cannot read the selected paper, colour, sides or finishing:
it resolves the rate card in the browser, computes one per-copy figure, and writes it
to a single number variant whose formula is `value`. **Rates never live in the asset.**
Since 22 Sep the rate card rides **in the mount**, one card per product (it previously
lived in a rate card snippet). All customer choices are on variants.

Mount arguments (`du_*`): max file MB, min dpi, full width, single cart, omit empty,
merge size into paper, thumbs max, brand, write preview, confirm pages, block on
error, the rate card, and the option code overrides. Writes `du_file`, `du_preview`,
`du_price`, `du_pages`, `du_spec`, `du_size`, `du_color`, `du_sides`, `du_paper`,
`du_sheets`, `du_notes`, `du_finishing`. 1.3.1 refuses to sell an all-zero card; 1.3.2
states the expected size under the upload step.

The parent copy of `document-uploader.js` 1.3.2 and `product/document-uploader` is
byte-identical to the baseline override, so a child site needs no asset and no override for
the uploaders (verified by query, 6 Oct). Test order on experience.pixfizz.com, 6 Oct: a
12-page Letter job produced a 12-page print PDF at 8.75 x 11.25 in with trim 8.5 x 11 in,
plus a preview.

**Known defects (shared with Booklet Uploader):**
- **Bleed is read from PDF boxes only.** A file with no TrimBox or BleedBox is measured on its
  MediaBox as the trim, so a correctly bleed-sized page is reported as the wrong size and gets
  a white border. Verified by reading source (1.3.2 / 1.5.1).
- **The preview renders only on a visible page.** The render waits for an animation frame; in
  a hidden tab the print file attaches but the preview does not, and Add to cart is already
  enabled, so the line reaches the cart with no thumbnail. The tool should not enable Add to
  cart until the preview is attached. Verified by query, 6 Oct.
- **Phones:** the parent rule `.du-owns-page .du-col-left` (and `.bu-owns-page .bu-col-left`)
  has `min-width: 440px`, so at 390 px every step card is cut off on the right, on every site.
  The fix belongs in the parent stylesheet (drop the min-width under 768 px); a site can
  override it in `style/custom.css` meanwhile. Verified by query, 6 Oct.
- The cart line shows no paper, color or sides, because the spec variants are hidden.
- Replacing a document could leave a silent "Preparing your print file"; fix planned in
  Uploader 2.0.

### Booklet Uploader: live

Fork of Document Uploader `2026.09.15-7`. Four things differ and everything else is
inherited: a folded sheet carries **four** pages, so saddle stitch is
`ceil(pages / 4)` where coil, wire and perfect stay at `ceil(pages / 2)`, and the
sheet mode comes from the chosen **binding**, so binding feeds the price; only
bindings compatible with the detected page count are offered; the divisible-by-four
rule **pads, it never rejects**, and the padded count is what is printed and priced;
and the preview shows reading order, spreads and the binding drawn over the spread.

**Never impose or reorder pages.** The RIP does imposition; the tool supplies the
flat PDF in reading order and states the page count. Adds `bu_binding` to the
Document Uploader option set. The rate card (interior and bindery bands, covers, an
`overrun_pct`) rides in `bu_mount` and the tool writes the per-book price to the `bu_price`
number variant. An overrun shown to the customer ("Printed, including 5% overrun") reads as an
error, which is why Uploader 2.0 keeps it internal. Same known defects as Document Uploader.
Test order on experience.pixfizz.com, 6 Oct: 16-page Letter and 8-page Half Letter print PDFs
at the trim plus 0.125 in bleed each side.

### Uploader 2.0 (documents, booklets, forms): prototype

**One tool, three modes**, decided 5 Oct: the booklet uploader was forked from the document
uploader and shares its print composer, preflight, pricing engine and rate card model; only the
preview and the sheet maths differ. Uploader 2.0.0 is one asset, one stylesheet and one
snippet, with mount argument `mode: 'flat'` (documents, copies, flyers), `'booklet'` (spreads,
bindings, cover) or `'forms'` (carbonless forms). MAJOR version, because the option codes move
to `px_print_file`, `px_print_cover`, `px_preview` and `px_spec` (`tool=uploader; v=2.0.0;
mode=...` first). The old assets stay on the parent untouched for live mounts until each site
is moved; the new asset reads both `du_mount` and `bu_mount`, so no live mount code needs a
rename.

Carries every standard set since the 27 Sep go-live: customer choices on variants, rates in
the mount, the tool owns its page, an obvious first call to action, the shared look layer, the
cart image via the preview option, the mobile standard, generic and installed on shopper24.

Booklet mode adds, generically: cover as paper x print; per-paper print bands; a conditional
overrun rule (applied only above a copy or page threshold, never shown to the customer); a
max-pages matrix by cover paper x interior paper (marked cells are warnings, not limits); a
blank placement picker shown only when padding is needed (all padding blanks together at the
chosen spot); a grayscale preview for black and white pages; **two production files when the
cover is on its own stock** (`px_print_file` interior and `px_print_cover`), one under a self
cover; a fit choice when the file is not the trim size (scale to fit, or original size and
trim, recorded as `fit` in `px_spec`); and a customer summary without production metrics
(the volume panel shows price per book at other quantities, never sheets). Under a one-sided
cover with the cover in the main file, pages 2 and N-1 of the file do not print, and the
prototype warns.

Flat mode adds: the page count read from the PDF is confirmed automatically, with a Confirm
step only when it cannot be read; replacing a document re-finds the platform input after a
re-render, retries once, then shows a plain error.

Forms mode (carbonless forms, 5 to 6 Oct, not a new tool): a one-page PDF with forms
preflight (exactly one page blocks; size, margins and binding edge, raster resolution,
embedded fonts, RGB and bleed warn), a **matrix rate card** (price by finishing x size x parts
x color x quantity, also useful for flyers, postcards, envelopes and letterhead), a numbering
add-on, a `#####` placeholder found in the PDF text layer and previewed as the starting number,
and a book or loose-set preview. The tool writes the job total to the one price variant with
cart quantity locked at 1. **Request a quote** is a zero-price line flagged `quote=yes` in `px_spec`,
which needs an exception to the all-zero rule for that line only; zero-total orders can check out
(confirmed by Pixfizz, 6 Oct). Whether staff can price a placed order in admin afterwards is not
verified.

Pricing method: where a lab supplies its own Ruby pricing formulas, they go into the rate
card unchanged as tables and are run as an **acceptance oracle**: every selection must match
the formula to the cent (see § 1, *When the tool computes the price*).

Status: prototypes published 5 to 6 Oct, the booklet engine checked against a lab's 20
formulas (97,200 combinations, 0 differences) and the documents engine against 1.3.2
(32,256 combinations, 0 differences) [test]. Nothing built on the platform. A lab-reachable
rate card editor that covers the new fields is still a gap.

**Double-sided flat pieces: default the flip edge from the page shape**, never from the card
alone. A landscape postcard set to flip on the long edge prints its back upside down for a
book turn. Default from the page shape: portrait = long edge, landscape = short edge (both
pages then print as laid out), and read the text direction of the back page (pdf.js text
transforms, minus the page's `/Rotate`) to warn when it is upside down in the file. Tool-level
(uploader 2.6.12). *Seen twice in testing, 2026-11-26.*

### Flyer / Brochure (flyer-fold): live on one site

Takes a PDF, PNG or JPG for a flat or folded piece, reads the fold and size from the
product's own variants and keeps both in sync, computes panel widths with the shared
fold engine, and renders the fold in 3D. Writes the artwork, the geometry and the
artwork-check verdict to the orderline (`flyer_file`, `flyer_preview`, `flyer_spec`; under
the standard `px_print_file`, `px_preview`, `px_spec`).

**The first tool on the generic model** (0.5.0, 3 Oct): parent asset and snippets, one mount
per template, the store's own variants listed by code in `flyer_variants`, the platform price
for its quantity ladder (§1), and a `.pxt-flyer` look. 0.5.1 is the reference implementation
of *the tool owns the page* and 0.5.2 of *where to start is never in doubt* (§3). 0.5.2 is
live on shopper24 and on a client's hidden brochure pages (verified by query, 3 Oct).

Not yet proven on any other site. In the order they close:
1. A generic install end to end on experience.pixfizz.com through the myPixfizz setup page
   (sizes, options from that site's own export, look, download, import, shop page blocks, one
   test order). The template download has only been built from one client's exports; a size
   that differs from the source export has never been imported, and the generic banner HTML
   and collection footer have never run on a generic site [not verified].
2. A lab with no brochure product cannot install, because every file is built from the lab's
   own product export. Needs a neutral starter export per fold (C, Z, half) with no variants
   and no prices.
3. Flat flyers: the tool only knows `flyer_fold` c, z and h. A flat type (1 or 2 sides) is
   planned for 0.6.0 with `flyer_hide`.
4. Feedback from a client call (5 Oct): options do not read as a dropdown; a black and white
   variant should switch the preview to grayscale; the approval message is too long.

On a store that prices with template options rather than variants, the tool must read
choices from `template_options[code]` too (§4), and can point at an existing file upload
option that fulfillment already reads (`flyer_file_code`) instead of adding its own.

**Fold products** (tool-level):
- **A folded piece turns over on the edge parallel to its folds** (left to right for every
  vertical-fold brochure). On a landscape flat sheet that is the SHORT edge. Taking a card's
  default "long edge" flip for a folded brochure rotated the inside 180 degrees in the print
  file: the inside would have printed upside down. Any fold product derives the duplex turn
  from the fold geometry, never from a card default or a customer choice. *Found in test and
  fixed in Uploader 2.6.9, 2026-11-24.*
- **Never rebuild a fold preview: port the existing one** (Outside / Inside / Folded / Watch it
  fold, fold lines, zoom, the flat-to-folded slider, drag to turn; models for tri-fold, Z-fold
  and half fold). Right-angle (quarter or French) folds have no folded model yet and show
  flat, both sides.

### Fan Face: not ready

Head cut-out on a stick. Ported from the Sticker Designer with MediaPipe selfie
segmentation and face detection added for the head clip, neck line and radius
guarantee. Built and delivered 30 Jul 2026, **and not sellable as it stands: the head
cut needs real AI segmentation, not MediaPipe.** Treat it as blocked on that, not as
a tool awaiting an install, although two client sites carry an install (29 Sep sweep).
Recall (planned): `size` is already a variant; `facefan_shape` and `facefan_source` move to
variants; new `ff_mount`.

The two legacy MediaPipe solutions must be initialised strictly one after the other:
constructing the second before the first has finished aborts with
`Module.arguments has been replaced with plain arguments_`.

### Design Brief: unfinished

The Design Service wizard: collects the brief, drives the customer gallery, and
writes the whole thing onto the orderline. The book itself is not priced in the tool:
the customer buys it after approving the design, so everything captured is a
preference for the designer, not a locked specification.

### Film Order Builder: in progress

Film processing order builder: formats, services, scan resolutions and returns
assembled into one order. **The rate card in the current asset is demo data**, blended
from two real customer exports for the prototype. It is not a Pixfizz price list and
must not be quoted to a client. Respecced 16 Sep 2026.

### Greeting Card Studio: live

Holiday and greeting cards in a full-page studio modelled on Photo Book Studio, mounted on a
Pages page (`page_content` JSON block, § 4). Version 0.5.x on shopper24 (October 2026).
Template-level, read from source and installs unless marked.

- **Only its own variants are sent.** `price_forecast` and the cart hand-off are built from the
  mount's variant types only: paper, finish, corners, envelope, `gcs_env_print`,
  `gcs_env_flap`, `gcs_env_logo`. Any other variant on a `gcs-*` product (a lab's proof or rush
  option) is never sent, so it is not applied and, if required with no default, can block Add
  to cart. Do not add other variants to studio products until the studio supports them. A lab
  with no paper, finish or corners choice installs with `gcs_paper_variant`,
  `gcs_finish_variant` and `gcs_corners_variant` set to `'none'` and only `gcs_envelope` on the
  products. *Verified by reading source, 2026-10-27.*
- **A site's own card designs** show next to the Pixfizz and MSP designs: mount arguments
  `gcs_store_collection`, `gcs_store_products` (`role:product id`) and `gcs_store_files` (a
  site asset index). Designs are matched by theme code to a library built from the site's
  template exports; codes ending `-upload` are skipped. Each store design keeps its own card
  type and orientation, with the front fixed (up to 0.7.1; see the live front below) and logo, photo and words on the back and inside,
  handed to the editor by element name. Store products that name variants differently use
  `gcs_store_paper_variant` and `gcs_store_envelope_variant`. Ship the site's own font files
  (woff2) with the library so the preview uses the print fonts.
- **"Your own design" and printed envelopes** on a site, 2026-10-26 (verified by query and on
  the live studio):
  1. The `gcs-own-*` blank card templates live on the Pixfizz Templates provider. A consumer
     site only publishes them: one collection (kept out of the menu), then the Publish
     Products POST per template (`18_ADMIN_NAVIGATION.md`). No import.
  2. Envelope file options (`px_print_envelope`, `px_print_envelope_back`,
     `px_print_addresses`, `px_spec`) live on the shared card templates (hidden, hide from
     cart), so every consumer gets them. Templates without them take an options import.
  3. Per product, the variants `gcs_env_print` (none default, return address, recipients),
     `gcs_env_flap` (front default, flap) and `gcs_env_logo` (none default, logo): a 3-type
     `__variant_types.yml` with blank ids, imported with the product variant type import
     (`61_PIXFIZZ_API.md`). Additive: check the product has no `gcs_env_print` first. A
     `__variant_types.yml` that holds only `gcs_env_print` adds that type and keeps the
     product's existing variants (verified live on a client site, 2026-11-19).
  4. Mount: add the own collection to `gcs_collection`, `gcs_diy true`, `gcs_env full` (or
     `return`), `gcs_env_logo` `either` or `with`, `gcs_env_flap true`, `gcs_env_colors` = the
     `gcs_envelope` value codes the site publishes.
  Not verified: a real order with envelope files reaching production.
- Not verified live: setting `crop: false` on a filled logo element from the editor script.
- **The mount carries every current argument.** From 0.6.41 a mount that has the envelope
  arguments but lacks `gcs_diy` and `gcs_env_logo_ink` logs `[greeting-card-studio] the mount is
  missing: gcs_diy, gcs_env_logo_ink` and sets `data-config-missing`. Write the full current
  argument set (28 § Greeting Card Studio), features that are off included (`gcs_diy: 'false'`,
  `gcs_env_logo_ink: 'color'`). Tool-level. *Verified live on a client site, 2026-11-19.*
- **Gallery width on sites with another frame.** The studio gallery (`.gcs-root .gal`) has its
  own `max-width: 1200px` with 16 px padding, centered. On a site whose `.container` uses other
  widths, the gallery heading does not line up with the header and footer (on one client site
  it sat up to 100 px off). Sites with a 1200 px frame need nothing. Fix per site, travelling
  with the page: a `<style>` block before the mount in the studio's Pages `page_content` that
  copies the site's own container widths onto `.gcs-root .gal` per breakpoint with `!important`
  (the studio rule wins otherwise), for example
  `@media (min-width:1200px){.gcs-root .gal{max-width:1400px!important}}` for a 1400 px frame.
  Read the site's header and footer `.container` widths at each breakpoint first; never copy
  another site's numbers. The design view (stage and side panel) is full width by design and
  needs nothing. A frame setting in the studio itself is a candidate, not built. Template-level,
  fix site-specific. *Verified by query on a live client site, 2026-11-17.*
- **Landing page price elements**, for site scripts that mark prices (px-sale 1.0.5 covers
  them): "From $x a card" is `.gcs-type-price`, the price-per-card tables are
  `.gcs-prices .gcs-table td`, the envelope note is `.gcs-note`. Template-level. *Verified live
  on a client site, 2026-11-19.*
- **Store designs with a live front (site-specific builds only; CORRECTED 2026-11-25).** Store
  designs with a live front are in some site-specific Greeting Card Studio builds only. The
  versions on the Shopper parent line (0.7.9 to 0.7.12, 0.7.16 and 0.7.17 as of 2026-11-25; the version number alone does not tell you, because site-specific builds reuse numbers) were built without
  that layer, so "0.7.2 or later" is not a valid check: a store on 0.7.17 has no live front.
  Per-design occasions for store libraries are in the same site-specific builds. A store files
  index must use absolute URLs (relative `/fz` paths answer 403). *Verified by reading source,
  2026-11-25; the live asset itself not checked.* Store designs can have
  photo windows and words on the front, not only a fixed front. Builder: pixfizz-design-tools
  `greeting-card-studio/designs/store/gen_store_live.py`, also in the Pixfizz Skills plugin
  skill studio-designs (`scripts/gcs_store_live.py`, `references/studios.md`), which no longer
  sends front-photo designs to the design tool. Tool-level. *Stated in the build notes,
  2026-11-20; not verified live.*
- **Localizing the studio** (found building a non-English install, 2026-11-17):
  - The hand-off (`s.plan`) writes every editable text key into the editor, using the design
    default when the customer left it, removes empty ones and skips fixed texts. Localizing a
    studio therefore means localizing its defaults (the note, the constructed sign-off "With
    love, the <name>s", the greeting presets), not the templates. 0.6.26 hardcodes the English
    greeting preset list; language packs need 0.7. *Verified by reading source (0.6.36).*
  - Site fonts are matched by family name, so a font set with renamed families (`Montserrat
    Cyrillic`) needs the studio font picker mapped to the same names. In a template export's
    `__font_map` give a substitute font set its own family name (`Playfair Display Cyrillic`,
    not `Playfair Display`): the library already ships Latin-only builds under the plain names,
    and a match by name would reuse the Latin-only file and print Cyrillic as boxes. Whether
    the import matches fonts by name is not verified; the distinct name removes the risk either
    way. Variable Google fonts go into exports as static instances at the weights the design
    uses (fontTools `varLib.instancer`), like the library's static files.
  - Glyph coverage, read with fontTools: every library font has č ć đ š ž except Gochi Hand
    (none) and Mrs Saint Delafield (no č ć đ), and none of the 39 font files has Cyrillic. On
    non-English sites drop those two from the picker; Cyrillic needs new font files. A checked
    Cyrillic substitute set (Serbian ђ ј љ њ ћ џ plus Latin č ć đ š ž): Josefin Sans to
    Montserrat, Instrument Serif to Old Standard TT, Bodoni Moda to Playfair Display, DM Serif
    Display to Yeseva One, Fraunces to Lora, Libre Caslon Text to EB Garamond, Marcellus to
    Forum, Bricolage Grotesque to Onest, Allura to Marck Script, Pinyon Script to Great Vibes.
    Jost lacks the Serbian letters; Prata and Alice lack č ć š ž.
  - Designs with English words drawn into the art layers (some library designs, cross-stitch
    included) cannot be translated by text: leave them out of non-English sites.
  - Where adjectives agree with the baby's sex (Serbian, Bosnian, Croatian), write birth
    announcement greetings gender-neutral.
  - A text box the studio wraps to two or more lines needs a height of (1.2 x lines + 0.1) x
    font size, or `shrink="true"` makes the platform shrink the wrapped text; 1.3 x font size
    covers one line only.
  Tool-level.

### Photo Book Studio: live

Full-page photo book wizard (3D book stage, collections mode on sites with several sizes),
asset on shopper24, 3.4.x in October 2026.

- **Geometry is in inches inside.** The 3D book is sized as inches x ppi (ppi fitted to a 12 in
  book), and hinge and spine assume inches. In collections mode the size comes from the product
  name or `ga_size` (`25x25`). Before 3.4.2 a cm value was used raw, so a 25 cm book drew as
  25 in and overflowed the stage. 3.4.2 divides by 2.54 (cm) or 25.4 (mm) when the `pbs-config`
  unit is set and multiplies back for labels. *Verified live on four sites, 2026-10-24.* Rule
  for every studio in this family (Calendar Studio, Greeting Card Studio): keep geometry in one
  internal unit and convert only for labels.
- **Rotated elements.** Design XML uses `rotate="90"` on elements (a spine title); the editor
  rotates around the box center. Before 3.4.3 the studio ignored it and spine text drew flat on
  the front cover. 3.4.4 applies a CSS rotate and draws a rotated element only on the face whose
  interior holds its center (spine text sits exactly on the front/spine boundary, so a plain
  bounds check is not enough).
- 3.3.0 got stuck on its snippet loader after Back, because of the platform `popstate` morph
  (§ 3 Page layout, Back and Forward repaint the page).
- **Collections settings live in `#pbs-config` from 3.4.0.** Collections-mode params passed in
  the snippet call are silently ignored and the studio fails with "The studio could not load".
  Details and the key list: 28 § Photo Book Studio. *Verified by query on a live client site,
  2026-11-03.*
- **One landing hero, the 3D one.** The CSS hero animation is retired; from 4.0.1 the 3D hero's
  images and three.js come from the parent mount, so no page block is needed. Install check:
  console `[photo-book-studio] hero {mode: 3d}`. 28 § Photo Book Studio. *Decided by Pixfizz,
  2026-11-03.*
- **"no 3D hero images (heroPlate)" in the console** means the parent mount snippet
  `product/photo-book-studio` is older than the asset: its `pbs-assets` lack `three`,
  `heroPlate`, `heroPlateM`, `heroPoster` and `heroPosterM`, and every studio site shows a still
  photo. Seen with asset 4.0.3 and a 4.0.0 parent snippet; bring the parent snippet level with
  the repo build. *Verified by query, 2026-11-18.*
- **Own page books need `"layflat":"false"` (4.0.4).** Collections mode treated every book as
  lay-flat up to 4.0.3 (spread page names `first`, `spread01` ..., spreads as pages, only
  spread-shaped layouts kept). A page-based own book (`cover`, `page01`, `page02` ...) then
  stopped in boot, and the page stayed on "Setting up your studio" with `TypeError: Cannot read
  properties of undefined (reading 'e')`. From 4.0.4 add `"layflat":"false"` to the
  `collections` block of `#pbs-config` for page books; the default stays lay-flat. Own-book
  designs also need Linked Layouts (the page layouts and cover layouts designs) on every design,
  or `layouts.json` is empty; a design import does not create the links
  (`19_XML_TEMPLATE_REFERENCE.md`). Tool-level. *Verified live on a client site with 4.0.4 on
  shopper24, and by query, 2026-11-19.*
- **Layflat layout libraries are named in the singular** ("Cover Layout Layflat", "Pages Layout
  Layflat"; codes `coverlayout-<size>-layflat`, `layout-<size>-layflat`). A publish filter on
  the names "Cover Layouts|Page Layouts" misses them and publishes the layout libraries as
  designs (18 instead of 16 per layflat product). Filter on the design code instead (keep codes
  containing `-design-`), and retire strays by unpublishing them (`product_theme[published]=0`)
  only. Tool-level (pack install). *Verified by query, 2026-11-18.*

### Wall Design Studio: live engine

The wall studio engine on shopper24 (`wall-design-studio.js`, 0.8.6 live on 27 Oct; behavior read from the 0.8.5 source), used for a
print-on-demand supplier's wall tile range. Separate from the Wall Designer prototype below.

- **Landscape panels use the portrait product.** A layout marked landscape builds panels with
  width and height swapped (`turned = true`) but keeps the portrait size label, and the cart
  hand-off adds the **portrait** product (40x60 for a 60x40 piece); the print file is rotated
  90 degrees and the line name says "landscape". So a lab maps only portrait and square
  products in `wds_products`; landscape twins are not used. *Verified by reading source,
  2026-10-27.* Not yet confirmed in a live cart that production reads the rotation correctly.

### Wall Designer: prototype

Multi-panel wall art: splits (one photo across several panels), clusters and gallery walls.
Inline and full width on the product page, not a modal (an agreed departure from the shell
standard). Two prototypes since 6 Oct, one engine: **0.2.1** for metal and acrylic panels, and
**0.3.0** for a print-on-demand supplier's magnetic wall tiles, glass panels and skateboards,
with a mixed option. Count first, then arrangement; layout cards show piece count and price,
not dimensions; step 1 is the customer's photos, with samples on the wall to play with first;
modes are one photo across all pieces or one photo per piece; drag to swap; a hang guide; a
per-piece sharpness check at print size; in/mm switch; minimum-dpi 100 from the XML.

Data model (standard): layout, panel sizes, material, finish, mounting and the priced quantity
are product **variants**; the price carrier is a number variant, not a number template option.
Below minimum dpi the prototype warns and asks for review; whether to block Add to cart is not
decided.

**Baseline test template (26 Sep):** a triptych, 24 x 16 in panels, built from the Collage
Wall template export as the reference shape. A wall page (`fulfillment="false"
preview="true"`) plus three `editor="false"` panel pages at 24.25 x 16.25 in (0.125 in bleed
each side, taken from the wall around the panel), jpeg, 300 dpi, minimum-dpi 100. Panel pages
use `<ipage crop="true" template="wall">` with zoom 0. Two themes: one placeholder over the
whole wall (split), and one placeholder per panel (cluster). If it imports and renders as
calculated, production gets one platform-rendered file per panel. **Not verified:** that the
import accepts a blank-id product row, that `preview="true"` behaves, and that `<ipage>` with
zoom 0 on a non-square wall crops as calculated. Open with the core developer: whether a
custom tool can write the photo and its placement onto the wall page itself.
- *Resolved 2026-11-09:* `<ipage>` with zoom 0 on a non-square wall page crops as calculated:
  the wall covers the box by height at 1:1 and the `left` formula selects each panel, in order;
  set order editable wall (`fulfillment="false" count="false"`), panels (`editor="false"`,
  distinct `output-name`), preview, imported with min and max pages 3. *Verified by render on a
  test template, 2026-11-01.* Formulas: `19_XML_TEMPLATE_REFERENCE.md` § `<ipage> zoom` is
  derived. Still not verified: whether production drops an uneditable placeholder shape inside
  an `<ipage>`.

Open before platform work: the cart model (one line per piece, or one wall line with several
print files), print window per piece against the supplier's spec, hanging gap. Nothing
installed.

### Board Engraver: prototype

Laser-engraved wooden cutting boards. Kebab `board-engraver`, prefix `be_`, JS global
`BoardEngraver`, proposed mount option `be_mount`. Replaces the editor and produces the laser
file. Prototype 0.0.1 (27 Sep): the board drawn as the product with real thickness, a burn
color per wood multiplied into the grain, tilt on hover or drag; preset designs that adapt to
landscape and portrait engraving areas; values carried between designs by slot id; text that
fits itself to width and blocks below a minimum capital height; up to four extra texts or
elements; a review of the board or the 1:1 laser file; a spelling acknowledgement before Add
to cart.

Proposed, awaiting a decision: **one product per blank, designs chosen inside the tool** (instead of
one product per design); board (wood and size) as the variant and price carrier; template
options `be_mount`, laser file, preview and design state JSON; production file SVG or PDF at
1:1 with fonts converted to outlines in the browser, black engrave, board outline on a named
non-engrave layer. Board geometry from the XML definition where it can; the outline shape is
tool-side. Proposed mount keys (none built): `be_board_variant`, `be_boards`, `be_designs`,
`be_fonts`, `be_min_cap`, `be_extras_max`, `be_output`, labels.

Laser output constraints from research (not platform facts): vector for text and line art,
raster only for photo engraving at 300 dpi minimum; bold sans and slab survive small sizes,
thin serifs and delicate scripts fail; keep strokes at least about 0.5 mm. Edge and groove
margins, laser software and file format must come from the lab.

### Custom Sized Prints: in build

The customer uploads an image, sees a preview, then chooses the exact print size; the tool
detects the photo's ratio and suggests size groups. The preview shows the print at its
relative size against standard objects on a wall. Scope decisions (27 to 28 Sep):
inline, not a modal; **never mixes paper, metal and acrylic in one tool**: one product per
material family, each with its own configuration (for example 1 in steps for canvas, 1/4 in
for prints); size range, increment and bleed configurable per product (plain prints need no
bleed, metal and acrylic usually 1/8 in per side); default unit in the configuration with an
optional switch; stock choice and **all pricing, including the rate per square inch, on
variants**. Writes the print file to a template option file upload (`px_print_file` from its
first installed release) and keeps the original. Banners need a different interface, later.

**Pricing moved to `px_rates` (22 Oct 2026).** The build moved from per-stock area Number
variants with range-hash Ruby formulas (which OrderHub cannot evaluate) to a `px_rates` card in
mode `area`, with the generic codes `px_width_in`, `px_height_in`, `px_stock` and `px_price`
plus `px_hanging`, `px_depth`, `px_edge`, `px_edgecolor` and `px_grommets` (§ 1). (Corrected
2026-10-22: the 27 to 28 Sep scope put the rate per square inch on variants.) A counter-only
product can carry the same card for OrderHub. 0.2.1 is the first tool with the CSS-only page
takeover and quiet drags (§ 3). Room scenes that hold any size are in
`27_LIVE_FINISH_AND_3D_PREVIEWS.md` § 2.11.

### Restoration Estimator: specified, not started

Instant restoration estimate: the customer uploads a photo of the photo, the tool
measures what it can in the browser and returns a price band, a turnaround date and
an honest list of what restoration cannot fix. Tier 1 (browser only) ships without
any server; the vision-model tier needs a Pixfizz-owned proxy to hold the API key,
which is an open decision. **A vision API key may never ship to the browser.**

### Acrylic Statue Designer: specified, not started

Flat acrylic figure, UV printed and laser cut to a contour, standing in a separate
base. The new work over Fan Face is **support geometry**: a figure whose silhouette is
too narrow at the bottom cannot stand, so the die adds a clear support region and a
tab. A tool that only traces the silhouette produces a piece that falls over.

### Collage Wall: unfinished

See Wall Designer: its template emitter is the reference for the Wall Designer baseline test.

### Custom Framing: demo only

A framing tool mounted on one template on experience.pixfizz.com (29 Sep sweep). No build
document in the sources; moves to `px_print_file` from its first installed release.

---

### Upsell Studio: live on one site

Cross-sell offers in the cart and on the offered product's pages: when the cart holds a product
in a trigger category, an offer card goes under the cart lines and a modal opens once per cart,
where the customer designs the offered product and adds it without leaving the cart. Platform
extension on Shopper 24 (template-level); the rules are site-specific. Source of truth:
`pixfizz-design-tools/platform-extensions/upsell-studio/` (README and `docs/RULES.md`, the full
rules reference). *Verified by reading the repo docs, 2026-11-20.*

- **On/off and rules are two child snippets.** `admin/checklist/upsell-studio-enabled` = `TRUE`
  switches it on (blank on the parent = off); `upsell-studio/rules` holds a JSON body (Liquid
  only for `asset_url` on tile images). Off means byte-identical hook output. `?us_test=1` shows
  it while the key is blank; `&us_open=1` reopens the modal on the cart.
- **The trigger is the product category name**, read from `/v1/carts/_mine.json`
  (`product_category`), spelled exactly as in admin. **The first matching rule wins**: one
  offer per cart. Put the offered product's own category in `unless_categories` so the offer
  stops once it is in the cart.
- **Upsell Studio never changes a price.** `discount_percent` only displays the saving. The real
  price change is a separate Automatic Discount per rule, with **Combines ticked**, using the
  same percent and categories (`30_PRICING_ENGINE.md` § Automatic Discounts).
- **What can be offered in 0.1.0:** a design product whose styles are separate product pages
  in one collection folder (`page_dir`), sizes from the collection size filter, every style in
  every size, customer input as template options only (no variants, uploads or crop), at most
  one picture choice, and a preview template on the design (default `preview-design`). Anything
  else is a code change, not a rules change.
- **Add to cart** posts to `/v1/books` with `book[saved]=true` and `editor=add-to-cart` after
  checking `product_id`, `theme_id` and `_cms_form` on the offered page's `#project_create`.
- **The modal waits for other pop-ups** (no `.modal.show` for 600 ms), so site proof modals
  come first. Not shown in kiosk mode.
- **Hooks:** `{% snippet 'upsell-studio/mount' %}` at the end of `checkout/extra-cart-code`,
  and `{% snippet 'upsell-studio/mount', us_where: 'product' %}` at the end of
  `product/custom-scripts` (the site's own override if it has one). Keep the mount lines last.
  *Verified by reading source and live test, 2026-11-18.*
- **Side effect when on:** `style/px-tool-theme` hides `#scrollToTopBtn` and the OrderHub chat
  on pages that load it, so both are hidden on the cart.

### Cross-tool rules added 2026-11

- **WebGL previews must survive a lost context.** After customer uploads a browser dropped the WebGL context of a live 3D preview: the canvas went blank, no error. Every WebGL canvas listens for `webglcontextlost`, calls `preventDefault`, and rebuilds renderer, scene and textures; helper renderers (thumbnails, snapshots) are disposed and `forceContextLoss`'d after use. Test with `gl.getExtension('WEBGL_lose_context').loseContext()`. *Verified by test, 2026-11-10.*
- **Create the upload project when the customer opens a design, not on the upload click.** A studio that opens `px-upload-dialog` against its own project gallery and creates that project on the first "Add your photos" click opened the window 2.9 s late (0 s on later clicks); a hover prewarm does not help on a phone. *Verified live, 2026-11-10.*
- **On `/site/project-edit` a tool cannot read its size from the product heading.** One tool fell back to its default size and drew the wrong size there. Carry the size in the tool's saved state (or read it from the project-edit markup) before any fallback. *Verified by query, 2026-11-11.*
- **Studio collections and Shop All:** `50_SHOPPER_TEMPLATE_REFERENCE.md` § 26.
- **`#product-schema` carries the product code.** Its `sku` and `mpn` are `<design code>:<product code>`, and the schema is replaced on a size swap, so a tool can tell apart products that share one template when no variant on the page differs. *Verified by query, 2026-11-11.*
- **Upload-based tools offer only sizes that have a price.** A document uploader offered one paper size because the other sizes had no price set. *From a support ticket, 2026-11.*
- **Collage Studio:** it reads the first `<page>` of the definition as the print page (`19_XML_TEMPLATE_REFERENCE.md` § Output DPI, Bleed and the First page), and its mount and finish settings each point at one flat variant: it does not follow child variants. Where mounting is a parent plus child variants, give the kit products a flat variant with one value per combination (price = parent + child price). *Verified by reading the tool source, 2026-11-09 and 2026-11-11.*
- **Greeting Card Studio envelope looks** come from the envelope value's code and name (white, natural/ivory/cream, kraft, red, brown, yellow, gold, silver each have photos; "lined" after white shows the plain white envelope). Name values for what the customer gets: a white envelope with a metallic lining must say "lined". Never change the value code to fix a look (fulfillment and the cart read it). A value with code `none` reads as "No envelopes". *Verified 2026-11-10.*
- **Never rebuild a live price bar on every keystroke.** A studio that re-renders its bottom bar (price, links, main button) with `innerHTML` on every input makes the price flash on sites where another script decorates prices after render (px-sale marks sale prices from a MutationObserver plus a 30 ms timer, so each rebuilt price showed unstruck for about 30 ms on every key typed). Keep the nodes that did not change: build the new HTML, compare per child against what was last written (keep a copy of each child's generated HTML on the node, because a decorator changes the live DOM), swap only the children that differ, and touch nothing when the whole string is the same (Greeting Card Studio 0.6.42 `gcsBarSet`). Check: zero `childList` mutations on the bar while typing, and with a sale stand-in zero frames where the price is unmarked. Decorators should mark inside the MutationObserver callback (it runs before the next paint), not after a timer. Template-level. *Fixed in Greeting Card Studio 0.6.42, 2026-11-19.*
- **A function the core calls lives in the core.** Greeting Card Studio 0.5.2 made the core photo tray call a helper defined inside the store-designs layer (`if (GP.storeOn()) { ... }`), which was on for one site only; on every other site a tray pick threw "poolId is not a function" for over three weeks and customers could not swap photos. Define everything the core calls in the core (or guard it with a default), and run every release test once with every optional layer off (no store designs, no MSP, no own design), asserting no page errors after a tray pick, zoom and crop. Tool-level. *Found from customer reports, 2026-11-18.*
- **A button inside a tappable photo takes the taps on Android Chrome.** Chrome's touch adjustment moves a finger tap (and, with unified touch adjustment, pointerdown / touchstart) to the nearest element that answers taps (its own click listener, focusable, a link or form control, or a `:hover` / `:active` style), and skips any such element that holds another one: the innermost wins. A photo spot with `tabindex` that holds a swap `<button>` never wins, so on small spots a tap in the middle of the photo opened Change photo instead of the crop, and a hold-drag started on the button and was cancelled. Fix (px-stage-controls 0.1.2): an empty layer over the tappable area, as a sibling of the button, that answers taps itself: `.spot>.tap{position:absolute;inset:0;z-index:<above the photo, below the button>}` plus `.spot>.tap:active{background-color:transparent}` (the `:active` rule is what marks it as answering taps). The button still wins when the finger is on it. Phone tests use real touch input (`page.touchscreen.tap` or CDP `Input.dispatchTouchEvent`), tap once in the middle and once about 8 px off the corner of any inner button, and start a hold-drag there; mouse clicks and taps far from the button do not show the fault. Browser behavior, hits every tool and template with a small button inside a larger tappable element. *Verified by live test on experience.pixfizz.com at 390 px, 2026-11-20.*
- **A shared block's CSS loses to a studio's theme reset.** `style/greeting-card-studio` starts with `.gcs-root :is(button,input,...,p,label,...){all:revert}` (specificity 0,1,1) and prints in the body, after any style a module injects into the head, so a shared block's rules of equal or lower specificity (`.pxsc-badge`, `.pxsc-pill button`) are reverted inside the studio: buttons lose size, background and blur. Fix used: the studio injects a second copy of the module CSS with every selector prefixed `html .gcs-root ` (root state classes joined without a space: `html .gcs-root.pxsc-reveal ...`), built at runtime from the module's CSS via CSSOM; elements the module puts outside the root (phone bottom sheet, message) keep the module's own rules. Before reusing a shared block in Calendar Studio, Photo Book Studio or another studio, look for an `all:revert` reset in its style snippet. A photo spot with `overflow:hidden` cuts the block's tooltips: clip the photo in an inner box (inset 0, `border-radius: inherit`) and let the spot overflow. Template-level. *Found building Greeting Card Studio 0.7.0, 2026-11-19.*
- **A shared UI block on a non-English site needs its own translation hook.** px-i18n translates text under the tool root (`watch(root)`) and only the `aria-label`, `title`, `placeholder` and `alt` attributes. A shared block that puts elements in the body (phone bottom sheet, toast, drag ghost) or text in other attributes (`data-pxsc-tip` read by CSS `content: attr()`) shows English. Fix used: the block exposes one hook, `setT(fn)`, and passes every word it writes through it, whole sentences included; the tool sets it once (`X.setT(s => CSP.t(s))`). The English stays the key, so the tool's px-i18n table translates the block with exact entries and patterns; names the tool passes in (photo spot names) are passed already translated. Check before calling a non-English install done: px-i18n `missing()` after a full run through every step, and a screenshot of each window the block opens, on a phone too. Template-level. *Verified on a client site, 2026-11-19.*
- **Canvas studios edit like the design tool.** For studios with direct canvas editing (Creative Studio, Mug Studio and later studios on the same code): layer buttons are "Move to front" / "Move to back", all the way in one click (one-step moves look broken in a list that also holds words and labels); never send an item under fixed items (a full-wrap photo) or pattern tiles, and dim a button that would do nothing. Any relayout that rebuilds the item list (size change, pattern scale or shuffle, new picks) keeps the customer's z-order (rank by item key from the old list). A paint loads images for, and draws, the same item list (snapshot it before the async load); index-matched image arrays break when the list changes mid-load. Selection handles: eight like the editor (corners and edge midpoints) plus a grab strip along each edge, each handle's resize cursor set from its direction plus the item rotation, the cursor held on `html` during the drag; drop edge strips under about 56 px so a finger can still move small items. Icons: copy the editor's SVGs from the live editor DOM (`data-px-tooltip` "Move to front", "Move to back", "Delete"); do not draw new ones. Tool-level. *Decided by Pixfizz, 2026-11-19.*
- **A site's money format can have no decimals.** On one client site `{{ 1234.5 | currency }}` renders `1.235 rsd` (rounded, lower-case code, in every site language), and a tool parser expecting `1,234.50` silently fell back to `$`. Every tool money parser accepts a format without decimals. Platform-level (site currency). *Verified by query and in the tool source, 2026-11-19.*
- **`/v1/themes/<id>.json` returns no `calendar_transformations`.** A calendar template whose month names are set-text per month (non-English Calendar Studio templates) shows the placeholder "Month" in any preview drawn from the theme API unless the tool rebuilds the set-text itself. Platform-level. *Verified by query, 2026-11-19.*
- **Studios that read a design collection ignore the Published tick.** `/v1/theme_categories/<name>.json` returns unpublished designs too, each with `published: false`, and a studio that takes every design in the collection without checking that flag keeps showing a design after its Published tick is cleared (seen on Calendar Studio). To hide a design from a studio on one site today, remove its row from the studio's collection; put it back with the Publish Products wizard. *Verified by query and by reading source, 2026-11-25.*
- **Greeting Card Studio and Photo Book Studio do not read a design's preview image for their tiles**; they draw them from the design itself (page XML, or the studio's built-in, MSP or store library). Calendar Studio draws its tiles from page XML; `preview_img` occurs once in its source and that use was not checked. Changing a design's preview image (`print_theme[preview_img]`) changes shop pages and the Publish Products picker only. There is no per-store way yet to change how a standard card tile or book cover tile is drawn (for example a white border for labs that cannot print full bleed, or the lab's own sample photos). *Verified by reading source, 2026-11-25.*
- **Calendar Studio finds a design by its code suffix** `-cs-<word>` or `-cs-<word>-<word>` (lower-case letters only), then only admits designs whose key its built-in generator knows. A design built outside the generator needs a studio change before it shows. *Verified by reading source, 2026-11-25.*
- **MSP spiral calendars use the same page names as Calendar Studio wall templates** (`cover`, `image`, `calendar-month`, `back-cover`). Their coil is an image with `placeholder="true"`, `pdf_layer="coil"` and `show_on_preview="true"`: shown in previews, not printed. A studio hand-off that autofills placeholders must remove it, or a photo can land in the coil. Monthly artwork changes through calendar transformations (`set-image-src` on the elements named `month` and `image`). Some MSP designs carry the month name inside the artwork bitmap; others use a text tagged `cal:calendar-month:fill:month-name`. *Verified by reading the template export, 2026-11-25.*
- **`setImage` takes a photo from another of the customer's projects.** On a design product page, `px-image-upload` `setImage({image_id, src, width, height})` accepts an image from another of the customer's projects: the value becomes `db:<image id>` and Live Finish redraws with it. Template-level (Shopper 24). *Verified live, 2026-11-23.* Adding to the cart with such a value: not verified.
- **Calendar Studio: read the lab's real production file first.** Count pages and page size before building any calendar for a lab. A spread calendar (the Calendar Studio wall kind) has separate photo and date pages, cover + 12 x 2 + back (26 pages); a sheet calendar has photo and dates on one page per month, cover + 12 (13 pages). A file page with the photo on top and the dates below (for example 235 x 470 mm) can be the file layout of a normal middle-coil wall calendar as well as a one-sheet product: check the lab's product photos for the coil position before deciding. "Bleed" in a lab spec sheet may be the safe zone; the real bleed shows in the TrimBox of the lab's print files (`pdfinfo -box`). The calendar generator's font instances are basic Latin only: for languages with accents beyond Latin-1 (Serbian, Croatian, Polish, Czech) use the full fonts (exported as `<name> Ext`). Tool-level. *Found on a client onboarding, 2026-11-17.*
- **Sticker Studio takes artwork from any source** through `root.__sts.loadFile(File, opts)` (6.4.0): a generated transparent PNG goes through the same path as an upload (size suggestions, cut line, print files, `px_original` zip). `opts.state = {shape: null, rot, bg: false, tol}` with `quiet: true` reloads without resetting the size or running the shape check. A first load runs the shape check, so drawn artwork can be read as a round label; until a proper option exists, the `[data-unshape]` button puts it back on its outline. Tool-level. *Found in a tool build, 2026-11-16.*
- **Studio products on a client site carry customer names.** The cart shows the product name, so Pixfizz Templates names (`Calendar Studio 31 x 23.5 cm Wall Calendar SR`) are renamed to customer names at install. Set `hide_edit_in_cart` (`20_SHOPPER_CART_RULES.md`) when a studio product must not route into the design tool from the cart. *Found on a client install, 2026-11-19.*

## 8. Definition of done

A tool is not finished until all of this is true. Each item has cost time at least
once.

- **One real order placed end to end.** Every defect found on this platform so far
  survived every check short of that.
- **The print file measured on a real order** — format, colour mode, alpha, pixel
  dimensions, embedded DPI. None of them are visible in a proof.
- DPI read from the XML definition, never hardcoded. The mount cannot pass `template.*`
  (§ 4), so until the page or an endpoint exposes the definition, the mount's dpi and size
  values are checked against the XML by hand.
- The upload dialog check passes (§ 3), and the dialog wording and accepted types match what
  the product takes.
- Configuration resolved in the browser with source markers and `data-product-seen`.
- The shared notify layer consumed, never reimplemented.
- Dependencies loaded from the **product snippet**, not from
  `integrations/custom-body-scripts` or the layout, both of which child sites
  routinely override, and injected with a `data-<tool>-src` marker so a re-render
  cannot double-load.
- The preview code added to every surface in §6 that still carries a list.
- Production files on the `px_` codes (§3), with `px_spec` in the standard format.
- Every customer choice and price input on a variant, `pos_hidden` set on tool-written values
  (§4).
- Inline, owning its page, with an obvious first call to action (§3), and checked at 1440 and
  390 px wide with no horizontal overflow.
- A `VERSION` constant logged at init.
- The registry row in this file written or updated.
- Rendered against every orderline shape — this product, the other tools, an ordinary
  project product, empty options, nil `template_option` — with **byte-identical
  output for everything that is not this product**.
- On a client site, checked on the live URL: every visible string in the site's language (and
  the site's language switcher changes the tool), no `$` anywhere (tiles, "From", review, cart
  line) and prices in the site's money format, tool headings and buttons matching the site's
  own (computed font family, size, weight, color), product imagery matching what the client
  sells (binding, coil, finish), and no step that offers only one choice. Anything in the
  prototype the client approved that is not live is a fail. *Found on a client install,
  2026-11-19.*

---

## Findings 2026-12 (upload window, crop tool, collections)

- **Skinning `px-upload-dialog` gallery views.** Galleries: `.px-ud-galleries > .px-ud-gallery[data-name]` with a background image, name drawn by `::after { content: attr(data-name) }`; photos: `.px-ud-images > .px-ud-image[data-selected]`. Platform rules are `.px-upload-dialog .px-ud-galleries .px-ud-gallery` (specificity 0,3,0), so a skin written as `px-upload-dialog .px-ud-galleries .px-ud-gallery` (0,2,1) loses silently: prefix every skin selector with `px-upload-dialog .px-upload-dialog`. Size the dialog only on these screens with `dialog.px-upload-dialog:has(.px-ud-gallery, .px-ud-image)`; the login form also renders inside `.px-ud-galleries`, so grid it only with `:has(> .px-ud-gallery)`. *Verified by reading cms_bundle.js, 2026-12-01.*
- **Default upload limit is 50 MB.** With no `max-size` attribute, `px-upload-dialog` uses `max_upload_size: "50Mb"`. The prints page renders its dialog with no `max-size`, so photo prints uploads stop at 50 MB on every Shopper site. `px-image-upload` and `px-multi-image-upload` only pass `max-size` on if they carry it. Because the element has no `observedAttributes`, a site that wants more (up to the 150 MB server limit) wraps `customElements.get('px-upload-dialog').prototype.componentDataProperties` inside `customElements.whenDefined` to set `max_upload_size` when the element has none. Tested with a 75 MB JPEG through the prints page. *Verified by query, 2026-12-03.*
- **Files handed to the window by script are rejected silently when too big.** A dropped file passed to the window's file input that is over `max-size` is refused without the window opening: the customer sees nothing. A tool that passes dropped files on checks type and size itself first. *Verified by reading source and a live drop test, 2026-12-03.*
- **Thumbnails lag the upload.** `upload-success` `detail.changedFile.result.thumbnails` entries are `{size, url}` objects (150 to 1200). For a few seconds after `upload-success` those URLs answer 404 while the site generates them; the original `url` loads at once for PNG and JPG. The thumbnail hash is signed per size: rewriting `/thumbnail/1200/` to another size gave 404. Pattern: draw images from `result.url`, and draw PDFs from the largest thumbnail with a retry every 1.5 s. *Verified live, 2026-12-03.*
- **Opening `px-image-adjust-tool` yourself.** Shopper's own `px-image-upload` feeds the crop the largest thumbnail (1200 px), never the original, and passes the original's width and height as `img-width` / `img-height` (the crop value stays resolution-independent). The button classes are not inherited when you create the tool: set `button-class="btn btn-sm"`, `edit-button-class="btn-secondary"`, `submit-button-class="btn-primary"`, `cancel-button-class="btn-outline-secondary"`. The platform prepends the crop overlay to `body`. *Verified by reading cms_bundle.js, 2026-12-01.*
- **A collection whose parent is missing from `/v1/theme_categories.json` is invisible to studios.** A collection `parent/child` created while `parent` was not listed in `/v1/theme_categories.json` worked as a storefront page but was absent from the JSON, so a studio reading collections found no designs. A studio's range collection is top-level, or sits under a parent that is itself listed. *Verified by query, 2026-12-02.*
- **pdf.js renders: start a fresh path after clipping.** After `ctx.clip()` and before `page.render({canvasContext})`, call `ctx.beginPath()`. `clip()` keeps the clip rectangle as the current path, pdf.js 3.11 does not begin a new one before the PDF's first path, and shapes vanish from the render. *Verified, 2026-11-30.*
- **A tool in its own frame must keep the kiosk awake.** On kiosk pages (`body.kiosk-touchscreen`) the Shopper 24 kiosk script shows the idle screen after `data-idle-timeout` minutes (default 3) and resets only on events on the page's own document (`mousemove`, `mousedown`, `touchstart`, `keydown`, `scroll`, `click`). Events inside an iframe do not reach it, so the idle screen appears while the customer is working. A framed tool reports activity to the page, for example `parent.document.dispatchEvent(new parent.MouseEvent('mousemove', {bubbles: true}))`. Template-level (Shopper 24). *Verified by reading source, 2026-12-16; not run on a kiosk.*
- **Lay text out the way the platform prints it.** The renderer wraps at spaces first, then shrinks (`19_XML_TEMPLATE_REFERENCE.md` § Text Elements). A tool that shrinks one line to the width shows a long name on one line that prints on two. Either match that layout in the tool or write the size the tool shows into the element. *Verified by production PDF of a saved test project, 2026-12-21.*

## Changelog

- 2026-09-19: File created. The custom design tool estate had no home in this
  knowledge base: no list of which tools exist, no per-tool reference, and the
  install order in three other files still taught the retired product-custom-field
  cascade. Registry status supplied by Pixfizz; versions verified by reading asset
  source.
- 2026-09-24: Added the dedicated hidden mount option standard (`<prefix>_mount`) and the counter test; widened "Shopper choice" to every customer selection and commercial value.
- 2026-09-29: Pointer: roll a mount across a live range with Bulk Update Tools; custom_script stored with CRLF. §4 a PDP swap keeps the custom_script root and rewrites its attributes; tools must re-read config on attribute change. Install step 1 must include boolean option flag definitions.
- 2026-10-06: §2 registry and §7 per-tool reference brought up to current state (versions read on shopper24 3 to 6 Oct, install footprint from the 29 Sep sweep, new rows for Uploader 2.0 with forms mode, Wall Designer, Board Engraver, Custom Framing; Gang Up 1.2.0 auto-trim, cut path and planned preview background; Business Cards 2.0.0 in-place recall; uploader and sticker known defects; Flyer / Brochure install gaps; Custom Sized Prints scope); §2 how the install list is found, pointer to 27 for Live Finish and 3D previews. §1 price ladders read price_forecast; tool-computed prices with a Ruby formula oracle and 9-decimal rounding. §3 the px_ fulfillment code contract, the shared px-tool-theme look and dark-site ink, page layout rules (inline, owns the page, obvious first action, one set of controls). §4 the variant recall standard with pos_hidden, stores that price with template options, inches and millimeters, writing back a mount with a JSON script. §5 first price range starts at 1, installing from another site's live template, myPixfizz self-install direction. §6 the tool chooses its own cart image. §8 new done items. Applied spills: Product Previews pointer (B1); §5 px-option override check and strip-false-keys rule (D1); §3 open the platform upload dialog standalone, with events, gallery routing and sign-in behavior (C).
- 2026-10-09: § 3 the shared look: `.pxt-step` and `.pxt-shell` are contract names a tool must not reuse; pointer to the variant-selector rules in 17.
- 2026-10-17: § 1 the rate card moves from the mount to the snippet-type product custom field `px_rates` (printed by `product/design-now` as a JSON script tag), and the agreed `pricing.js` engine contract shared with OrderHub (versioned, `px_price` plus text choice variants); § 4 pointer that `px_rates` is pricing data. § 3 tool assets one stem per tool and a new asset per version; upload dialog button classes and text attributes, `upload-success` storage, progress detail, closing the dialog mid-upload, `preview` is a 250 px long-edge thumbnail; new § Using the platform crop tool standalone (`px-image-adjust-tool`); shared look: text outside tool surfaces on dark sites and full dark mode by tokens, `:where()` element resets, wording and stage standards. CORRECTED § 3 page layout: description and delivery box stay in the tool's right column. CORRECTED § 4 mount option code is `px_mount` for every tool, `px_` codes without tool prefix; filter-switched siblings share one mount. § 6 the project edit page has no price; a tool can reopen its saved state on project-edit. § 7 Sticker Designer `inline` is not full width (site CSS pattern); Gang Up canvas resolution ceiling on long sheets.
- 2026-10-22: § 1 books counted in spreads price in system pages; `px_rates` mode `area` with generic `px_` size codes and counter-only products. § 2 and § 7 Custom Sized Prints moved to in build, priced by `px_rates` (CORRECTED: rate per square inch was on variants). § 3 upload dialog CORRECTED to mandatory for every tool taking a customer file, a tool opens calm, `sources` required, no button look of its own, classes read once at connect, canonical Shopper class set and repo check, `SUPPORTED_FILE_TYPES` and no `accept`, print wording for the five photo-worded attributes, `url` same-host and untainted, feeding files in a test, studio install upload dialog check; new § attaching a file (`file-url` is content addressed, edit-from-cart restore); defend against site `custom.css` (link overrides, generic classes, `img:hover` zoom, contrast check); wording and stage standards (resolution only under 100 dpi, quiet drags, no panel scroll jump, admin terms and collapsed variant trees); page layout (CSS-only takeover with `:has()`, measure the first heading inside the tool); new § the product form refuses silently (`step="any"`, `checkValidity`, retired multiple choice options), § tools that show a design gallery (`preview.webp` tiles, `layouts.json`, `template` nil in the mount), § drawing a design in the browser, § design first from the live tool, § testing a tool (host CSS), § generated template art. § 4 `template` is nil in the mount scope; a tool on a Pages page takes a `page_content` JSON block (parent-only asset resolves from a child). § 5 TemplateOptionType definitions check, price gate covers tool prices, `hidden` is not `hide_from_cart`. § 8 dpi from XML by hand, upload dialog check.
- 2026-10-29: § 2 registry rows for Greeting Card Studio, Photo Book Studio, Wall Design Studio. § 3 upload: `Filedata` field and copy-by-URL on `/upload/image` (also `data`), PDF raster, upload size limits (150 MB and 300 MP server, `px-image-upload` 50 MB default, `max-size`), slow storefront upload throughput and tool-side waits; strings for upload pool ids, shared logo objects; frame with `.container-fluid` and header padding; sticky under `overflow-x: hidden` (use `clip`), `#kiosk-sticky-bar`, takeover flag standard; platform `popstate` morph and `data-px-no-rerender`; muted ink guard and contrast sweep; pdf.js 6.2.108 for customer PDFs and loading it from a style-onload boot. Generated template art: owner decision allows it (A5). § 7 Publication Upload `pu_max_file_mb` default above the server limit; Business Cards 3.0.0 corners label, sides publishing, `update_flags` 500; new Greeting Card Studio, Photo Book Studio and Wall Design Studio entries.
- 2026-11-03: § 4 pointer to the new 28_TOOL_SETTINGS_REFERENCE.md (customer-facing settings per tool).
- 2026-11-09: CORRECTED § 3 tool assets: one fixed-name asset per tool, replaced in place (was a versioned asset per release). § 3: upload the new asset before a snippet change that drops an element; designs file format change installs the tool first; fulfillment contract item 8, a tool on a design product hands off through the project (pending confirmation); upload dialog re-opens itself for progress, `gallery-id` read only on connect, create the project before the first upload, button contrast on the site button tokens; local previews off the main thread (benchmark); scope every part of a selector list to the option; calm studios still name the size range and from-price, one-photo minimum, designed loader; booting class from the first paint, show the page's own size first, two page console errors that are not tool errors; round products turn like a turntable; Safari ignores `ctx.filter`, SVG in canvas never loads external URLs, die-cut previews follow the cut. § 1 `pricing-area.js` engine 2 metric cards. § 4 per-size defaults on the variant value Default flag; asset URLs in a mount via capture; widen an existing mount argument; theme filter `<main>` swap re-init; size-picker swap clears the photo option. § 5 twin template for upload and design products, tool products by Import Template, no tool version in names. § 6 calendar project PUT changes nothing, add to cart with `redirect: 'manual'`. § 2 / § 7 Photo Book Studio `#pbs-config` from 3.4.0 and the 3D-only hero from 4.0.1; Flyer / Brochure 1.0.x pointer. Also: filter swap fade and keep-visible pattern; provider mount reads store facts from the rendering site; rotated art needs its own `_preview`, books PUT echoes missing options; skip the definition preview page in a hand-off; `px-file-upload` 150m default, `px-upload-dialog` `max-size` in bytes (unit suffix pending), admin 50 MB is a browser check (`large_format`); `preview.webp` with `height` for non-photo designs; fonts from the products parent; missing `unit` means mm; SVG `@font-face` and canvas taint; action toasts ignore `ttl`; Wall Designer `<ipage>` zoom 0 crop resolved.
- 2026-11-13: § 7 cross-tool rules: WebGL context loss, create the upload project when a design opens, project-edit has no size heading, #product-schema sku, upload tools offer only priced sizes (support ticket), Collage Studio first page and flat mount variants, Greeting Card Studio envelope looks and the none code.
- 2026-11-20: Registry row and new § 7 entry: Upsell Studio 0.1.0 (switch and rules snippets, category trigger, first rule wins, discount only displayed and needs an Automatic Discount with Combines, what can be offered, side effects). Source: pixfizz-design-tools repo docs.
- 2026-11-21: § 2 checking which tool version a live site runs. § 3 the `px-image-upload` thumbnail is uncropped (shaped products draw their own); shrink-to-fit loops count overlays as overflow; load fonts by name per site from `/v1/fonts.json`. § 4 a tool on a Pages page borrows the product page form (`theme=`); never match the tool root in a `closest()` action selector; size-picker swap clearing the photo now verified, with cause and keep-the-photo fix. § 6 `/v1/books` with `editor=add-to-cart` creates no cart line from `fetch()`. § 7 Greeting Card Studio: full mount from 0.6.41, `gcs_env_print`-only variant import, gallery width on other frames, landing price elements, live-front store designs (0.7.2), localization (hand-off defaults, font names and glyph coverage, baked-text designs, wrapped text box height); Photo Book Studio: `"layflat":"false"` for own page books (4.0.4) and Linked Layouts, singular layflat layout library names, stale parent mount and the heroPlate console line; Upsell Studio hooks. Cross-tool rules: no live price bar rebuilds, core helpers outside optional layers, Android touch adjustment on nested buttons, shared block CSS under an `all:revert` reset, shared block translation hook, canvas studio layers and handles, money formats without decimals, no `calendar_transformations` in the themes API, Calendar Studio spread against sheet and fonts, Sticker Studio `loadFile`, customer product names. § 8 client-site language, currency, type and flow check.
- 2026-11-27: § 1 a tool price call sends every variant it sets. § 3 phone QR source passed always (CORRECTED, no `pointer:fine` gate), upload `max-size` also feeds the QR upload, reference images as file options, the crop on a never-uploaded image, PDF crop to fill, `px-photo-slot-boot` not loaded by the uploader, translated upload words (first attribute wins), `.pxt-step` seen again, price forecast without a panel jump, two theme pairs that collide, why the description moves, a tool draws no `<form>`, `crossOrigin` on every canvas image and chat widgets over the price bar, test photos must differ, new AI image tools in a studio subsection, generated art over a later photo and top layer stops at the trim. § 6 a studio in an iframe lines up with the store. § 7 uploader flip edge from the page shape, fold turn edge and fold preview, Greeting Card Studio live fronts are site-specific builds only (CORRECTED). Cross-tool rules: studios ignore the Published tick, studio tiles drawn from the design, Calendar Studio code suffix and MSP spiral calendars, `setImage` from another project.
- 2026-11-30: AI image tools: AI features ship off by default behind a mount argument, three-place AI status, visible offer. New "Colored substrates and text on a path".
- 2026-12-11: New § Findings 2026-12: upload window skin specificity, 50 MB default and raising it, silent rejection of oversize scripted files, thumbnails lag, opening the crop tool by hand, collections under an unlisted parent, pdf.js beginPath.
- 2026-12-21: § 3 upload window: matching results to files (no index, rebuilt list, compare `result.id`), closing the window mid-upload, `POST /upload/image` retry; PDFs in `px-image-upload` (one page works, multi-page uses page 1). § Findings 2026-12: framed tools and the kiosk idle timer, laying text out like the print.
