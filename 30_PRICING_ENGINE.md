# 30 — Pricing Engine

**Authority Scope:** Ruby pricing formulas and price variables only.

_Last updated: 2026-12-21_

---

# 06 — Pricing Formulas (Ruby) & Price Variables (Locked Guidance)

## What pricing formulas are
- Ruby expressions evaluated in context.
- Must return a numeric price.
- Used for product pricing and option/variant pricing.

### What is in scope, and what was removed (Nov 2026 batch-loading series)
- **`website` is no longer a global inside price functions; it is passed explicitly.** A performance series that landed 29 Nov to 1 Dec 2026 (batch-loading for Liquid) removed the implicit `website` global from price functions and now passes the website in. A formula that referenced `website` directly on the assumption it was always in scope is the shape at risk. Platform-level (Pixfizz CMS). *Reported in the weekly dev summary, 4 Dec 2026; not verified by query — test any formula that names `website` before trusting it.*
- **A price formula is parsed once per process, not once per evaluation.** Since 29 Nov 2026 the formula is parsed a single time per process and the parsed form reused. Consequence to keep in mind: a formula is no longer re-read mid-process, so a change saved in the admin is not guaranteed to take effect for a running process until it recycles. Platform-level (Pixfizz CMS). *Reported in the weekly dev summary, 4 Dec 2026; not verified by query.*

## Where to paste a pricing formula
Pricing formulas are set on the **Product Attribute** in the admin:
- Go to **Products** → open the product → open the **Product Attribute** (the specific size/variant, e.g. "4x6 Glossy")
- Paste the formula into the **Pricing Formula** field on that attribute
- If the same formula applies to multiple sizes, paste it on each Product Attribute individually (prices per size typically differ, but the formula structure may be shared)

## The Three Ways a Product Is Priced

1. **The Product Attribute price**, fixed or a Ruby formula (this file). Platform-level.
2. **Plus variant prices**: variant value prices and Number variant formulas, added to the unit price and multiplied by quantity (§ Number Variant Price Formulas, § Per-Order Charges Must Never Sit on a Variant). Platform-level.
3. **A `px_rates` price card** (JSON in the snippet-type product custom field `px_rates`), priced by one shared engine file that the custom tool, OrderHub and the POS all run. The tool writes the resulting unit price to the hidden Number variant `px_price`, whose Price formula is `value`. Rates change by editing `px_rates` only, never the formula or the tool. Tool-level standard on a platform custom field (the field needs a definition per site).

`px_rates` has a mode `area` for anything sold by size (custom sized prints, canvas, banners): graduated or whole tiers per stock, a minimum per item, extras priced each, per area, per linear foot or per grommet, with the unit in `sq_in` or `sq_ft`. The variant codes are generic, with no tool prefix: `px_width_in`, `px_height_in`, `px_stock`, `px_price`, plus `px_hanging`, `px_depth`, `px_edge`, `px_edgecolor` and `px_grommets`; OrderHub reprices an order line from those values (codes, or the labels the customer saw). Why type 3 instead of type 2 for area pricing: per-stock Number variants with range-hash Ruby formulas price correctly in the cart, but OrderHub cannot evaluate Ruby formulas, so it cannot reprice them. A product that is not published (sold at the counter only) can carry the same card, so OrderHub prices custom work from width and height. *Stated in the tool build notes, 2026-10-22; engine contract and file in `26_CUSTOM_DESIGN_TOOLS.md` § When the tool computes the price.*

**Metric area cards need engine version 2.** From `pricing-area.js` version 2 an `area` card can use `sq_cm` or `sq_m`, but only with `"engine": 2`; a version 1 engine (OrderHub, POS) refuses such a card (reason `engine`) instead of reading square-meter rates as square inches, and a metric unit on a card without `"engine": 2` is refused as `bad-engine`. Metric area is measured in mm rounded to the micron. New extra part `lin_m` (per linear meter). Order lines may carry `px_width_mm` / `px_height_mm` instead of the inch variants (inches win when both are present). Inch cards price exactly as in version 1. Tool-level. *Not verified (stated in the tool build, 2026-11-03).* Full text: `26_CUSTOM_DESIGN_TOOLS.md` § 1, Mode `area`.

## Price Variables
- Admin-defined numeric constants available by name in formulas.
- Used to centralize pricing inputs across products/options.
- `whitelabel` is a **Price Variable** (not a system variable).
- **A new Price Variable's name must not collide with a runtime pricing variable** (`quantity`, `units`, `cut_print_quantity`, `pages`, `uncounted_pages`, `extra_pages`, `value`) and should be a plain lowercase identifier. *Carried from a tool spec, not tested against the engine; confirm before enforcing as a hard block.*
- **A formula referencing a price variable will not save until that variable exists.**
  Create the price variables first, then paste the formula; the save is rejected otherwise.
  Verified live, 2026-09-08.
- **Price Variables have a read/write API** (announced 2026-09-16), which
  supersedes the 2026-09-07 statement that none existed. Endpoints and parameters are in
  `61_PIXFIZZ_API.md` § 13f. **Read and update are confirmed on production** (verified by
  query, 2026-09-23; Corrected 2026-10-06, previously "staging only"). Create and delete were
  exercised only on the staging host, which writes to the production database
  (`61_PIXFIZZ_API.md` § 13e). Admin bulk export/import (below) remains the safe bulk route.
- House convention for tier variables: store **multipliers**, not percentages off.
- **Price Variables also resolve inside template option value price formulas** (`template_option_value[price]`, edited at `/site/<site>/admin/templates/<template>/options/<option>/values/<value id>/edit`), not only in product and variant formulas. *Verified by query, 2026-10-14.* On a template provider, those formulas run on the **provider's** variables when a consumer sells the template (`18_ADMIN_NAVIGATION.md` § Template Provider and Template Consumers).

## Keep formulas basic
Use established patterns; avoid “optimized” Ruby.

## Canonical patterns (examples)
### Linear
`0.85 * cut_print_quantity`

### Tiered unit price × quantity
`{1..10=>0.59, 11..49=>0.49, 50..249=>0.44, 250..499=>0.39, 500..2000=>0.35}.find { |range,unit_price| range.include?(cut_print_quantity) }.last * cut_print_quantity`

### Base + incremental pages
`19.99 + ((pages - uncounted_pages) - 16) / 2.0 * 0.50`
or
`19.99 + extra_pages / 2.0 * 0.50`

**Critical:** The `pages` variable counts ALL pages in the project, including pages
in XML sets with `count="false"` (covers, preview pages, etc.). For book pricing
that charges per interior page, always use `(pages - uncounted_pages)` to exclude
uncounted pages from the calculation. Using raw `pages` will overcharge customers.

Use `2.0` (not `2`) to force float division and avoid Ruby integer rounding.

Why: `pages` includes uncounted XML pages (covers, previews). Without subtracting `uncounted_pages`, book pricing formulas overcharge. Confirmed in client support case, May 2026.

### Volume discount lookup (unit price)
`{1..1=>8.00, 2..5=>6.50, 6..10=>6.00, 11..20=>5.75, 21..30=>5.60, 31..50=>4.80, 51..1000=>4.15}.find { |range,unit_price| range.include?(units)}.last`

### Volume discount + per-page pricing (per unit)
`{1..1=>(19.99 + (pages-16)/2 * 0.50), 2..5=>(18.99 + (pages-16)/2 * 0.45), 6..10=>(17.99 + (pages-16)/2 * 0.40)}.find { |range,unit_price| range.include?(units)}.last`

### Threshold + blocks of pages
`49 + ([0, pages - 50].max / 4)`
or
`49 + ([0, pages - 50].max / 4)*2.5`

### Sheet-based production pricing
`10 + (((pages - 12.0) / 12.0).ceil) * 8`

### Round the total up to the next .95 when the product price is fixed
When a book's product price is a fixed P0 and the per-page price sits on a template option value, put the rounding on the option so the **total** lands on .95:
`((base + (pages - uncounted_pages) * rate) * markup + 0.0499).ceil - 0.05 - P0`
where P0 is the same expression evaluated at the minimum page count. If `base`, `rate` or `markup` changes, P0 must be recalculated and the product price updated with it. Check with `price_forecast` across the page range after any change. Platform-level. *Verified by query (price_forecast on 11 products x 5 page counts), 2026-10-14.*

## Photo Prints — Hard Rule

- `cut_print_quantity` is only valid for Photo Prints.
- Must always be used for cut prints.
- Must never be used for non-cut-print products.

### Enforcement Logic

IF product is Photo Print → use `cut_print_quantity`
ELSE → use `quantity` or `units`

No exceptions.

### First unit + each additional (total price formula)
`(25 + ([0, quantity - 1].max * 15.0)) / quantity`

Use when the first unit has a higher base price and each additional unit costs less.
The `/ quantity` is required because Pixfizz multiplies the returned value by quantity —
the formula must return a **per-unit price**, not a total.
Use `15.0` (not `15`) to force float division and avoid Ruby integer rounding errors.

### Cut prints: a variant value price is not per copy unless the formula says so

On a cut print product priced `<unit price> * cut_print_quantity`, a **flat** price on a
variant value (a paper or finish upgrade, say) is **not** charged per copy. To charge it per
copy, give the variant value a price formula of the form:

```
<delta> * cut_print_quantity
```

The admin variant value form accepts it, and the price forecast multiplies it per copy.
Illustrative numbers only (not real prices): a unit price of 2.00 and a delta of 1.00, at 3
copies, forecast `2.00 * 3 + 1.00 * 3 = 9.00`.

- The Photo Prints component receives the variant value price **evaluated at one copy**, so its
  per-print display shows the single-copy delta.
- The same applies wherever the prints flow runs: `/site/prints?collection=<path>` runs it on any
  collection of cut-print designs, and one design can sit in two collections.

Platform-level (pricing engine), with the prints flow template-level (Shopper 24). *Verified by
query (price forecast) on a client site, 2026-10-05.* *Verified in the cart, 2026-12-02:* a
variant value priced `21.00 * cut_print_quantity` on an 8x10 at `6.99 * cut_print_quantity`, 2
copies, gave $55.98 in the prints flow and on the cart line, with the variant shown on the line.
Still run a cart test on each new product before reporting it done (see the save-is-not-proof
note in § `value` and `quantity` Are Both In Scope).

---

**A variant price written as `<price> * cut_print_quantity` still applies on a template that is not a cut print.** `price_forecast` on such a product added each variant value's price once on top of the base price (base plus a finish plus a mounting value summed as expected). *Verified by query, 2026-11-01.*

### Converting variant-only print prices to a base price plus differences

The product price must carry the cheapest option. The Photo Prints flow reads variant prices only at the crop and options step, so a cut print priced 0 with the full prices on its variants shows 0 or "+$x" until then. Convert without changing any total at any quantity:

- **Cut prints with a tiered ladder on every finish:** product price = the per-tier minimum across the published finishes, in the ladder shape
  `{1..1=>a, 2..9=>b, ...}.find { |range,unit_price| range.include?(cut_print_quantity)}.last * cut_print_quantity`.
  Each finish = its per-tier difference in the same ladder shape, or `d * cut_print_quantity` when the difference is the same at every tier, or blank when it is zero.
- **Design products with flat variant prices** (for example fine art papers): product price = the cheapest paper, each paper = its flat difference.
- Use the per-tier minimum, not the default value: a default finish can be dearer than another finish on some sizes.

**`price_forecast` ignores quantity on cut prints.** `/v1/products/<id>/price_forecast.json?quantity=10` on a cut print returned the one-copy tier (the same unit price at quantity 1 and 10, while the ladder's tier for 10 was lower). The forecast cannot verify cut print tiers; check them by arithmetic or a cart test. Platform-level. *Verified by query, 2026-10-23.*

---

## `pages` Includes Uncounted Pages — Use `(pages - uncounted_pages)` for Books

The `pages` variable in pricing formulas counts **every** page in the project,
including pages in XML template sets marked with `count="false"` (typically covers,
preview thumbnails, and other non-interior pages).

For any book or multi-page product where pricing is based on interior page count,
always use `(pages - uncounted_pages)` instead of raw `pages`.

```ruby
# WRONG — includes covers/preview pages in the count
74.90 + (pages - 42) / 2.0 * 1.90

# CORRECT — excludes uncounted pages
74.90 + ((pages - uncounted_pages) - 42) / 2.0 * 1.90
```

Using raw `pages` causes the formula to calculate more "extra" pages than the
customer actually added, resulting in overcharging.

This applies to all page-based pricing patterns: base + incremental, threshold +
blocks, sheet-based, and volume discount + per-page.

Why: High-impact pricing gotcha. Raw `pages` silently includes uncounted XML pages, causing overcharging on book products. Not previously documented.

### Never use `extra_pages` in an option value price on a single-page product with a preview page

On a single-page product whose XML definition has a `<page type="preview">` set (for example a puzzle with a preview page before its print page), **`extra_pages` is 1 in the cart**. An option value priced `<add-on> + extra_pages * <add-on>` therefore charged the add-on twice in the cart, while `price_forecast.json` and the product page label showed it once, so the mismatch only appears at the cart. The same doubled total came through the store's own product form, so it was not caused by the custom tool on the page. Fix: a plain price on each option value (read back after the edit; the cart then matched the forecast). Rule: on such a product, never reference `extra_pages` in an option value price; and compare a cart total against `price_forecast.json` for any product whose option values carry formulas. Platform-level (pricing variables), seen on a client site. *Verified by query, 2026-11-02.*

### `pages` on a product whose artwork is uploaded, not designed

On a design product where the customer never opens the editor — a custom upload tool writing
`file_upload` template options — the project keeps the template's **default** page count. A
formula of the form `5 + (pages - 20) / 4 * 1` therefore prices the template default, not the
uploaded PDF, however many pages that PDF actually has.

There is no error and no warning. The price is simply wrong, it is wrong *consistently*, and
that consistency is what makes it look deliberate rather than broken.

This is the pricing face of the rule already recorded for fulfillment: page count on an
upload-driven line must come from an explicit source, never from `project.page_count`. If
price depends on page count and the artwork arrives by upload, the tool has to write the
count into a `number` template option and the formula has to read that option instead of
`pages`.

Verified live on an upload-driven design product, 2026-09-09.

#### Variable choice: `quantity` vs `units`
- `quantity` — quantity within a single orderline only. Use when pricing is per-orderline.
- `units` — total units across all orderlines in the cart for this product. Use when
  tiered or stepped pricing should accumulate across multiple separate orderlines.

For the yard signs case: using `quantity` charges $25 for the first sign per orderline.
If a customer adds 1 sign, goes back, and adds another as a second orderline, they would
be charged $25 twice. Using `units` would recognise 2 total signs across the cart and
apply the $15 additional rate to the second. Choose based on the intended pricing behaviour.

`quantity` is scoped to a **single orderline** — two separate lines of the same product do
not combine. `units` aggregates across the cart. Switching a product from one to the other is
a find/replace across **every** formula on that product; miss one and the product prices
inconsistently between branches. It is also a commercial decision rather than a technical
one, so make it once, before the formulas are written. Verified by reading source.

---

## Worked Example — Unified Base + Variant Adjustment + Quantity Breaks

Source: client implementation, 2026-04-10. First documented Pixfizz pattern that combines variant
price adjustments **and** quantity breaks under a single base price.

### Model
- One base price per product (e.g. a photo restoration service).
- "Color correction" is the **default** variant.
- "No color correction" applies a **negative variant adjustment** (≈30% off base).
- Quantity break tier discounts apply **only on the non-corrected path** (so the
  corrected path keeps its full price).
- Customer-facing tier pricing is shown on the product page as a simple HTML table
  with a tooltip — no dynamic formula display.

### Why this pattern
It keeps a single base price in the admin (simple to manage, simple to report on)
while still letting a single product serve two distinct price ladders depending on
which labour-level variant the customer picks.

---

## Negative Extras / Discount Variants — Workaround

The platform does **not** currently support negative extra fees or negative variant
adjustments directly. Attempts to set a negative extra value will not price correctly.

### Variant Formula Editor — Leading Minus Sign Error

The variant formula editor does **not** accept a leading minus sign (`-`). Entering a formula that starts with `-` causes an editor error and the formula cannot be saved.

**Confirmed workaround:** multiply by `-1` at the end of the formula instead.

```ruby
# This errors:
-(base_price * tier_1)

# This works:
(base_price * tier_1) * -1
```

Confirmed on client cut print pricing, April 2026. The `* -1` pattern is logically equivalent and the editor accepts it.

Why: Platform editor limitation with a non-obvious workaround. Affects any negative variant adjustment using cut print formulas.

### Canonical workaround (2026-04-08)
1. **Lower the base price** of the product to the discounted value.
2. **Add a positive surcharge** to the "standard" variant so the net price of the
   standard path matches the original intended base.
3. Customers who pick the "discounted" path (e.g. delayed service, no correction)
   land at the genuinely lower base price with no extra applied.

This inverts the mental model — the discounted option becomes the default — but it
is the only reliable way to get a discount-variant effect today.

### Use cases seen in production
- Rush fee **+20%** — rush is the surcharge variant, standard turnaround is the base.
- Delay discount **−10%** — delayed turnaround is the base, standard is the surcharge.

When documenting these for a client, always label the variants in customer-facing
terms ("Standard / Rush" or "Standard / Delayed — save 10%") — do not expose the
inverted base-price mechanics.

---

## Variant Price Formula Validator — Narrower Than Ruby

The Price field on a variant type has its own validator, and it accepts less than Ruby does.
A rejected formula returns `Error saving: Price isn't valid` and nothing else — the message
names no token, no position and no reason.

Verified by live admin test on a copy-shop client's product, 2026-09-08. Four saves.

### What the validator accepts and rejects

| Formula body | Result |
|---|---|
| `value * <price_variable>` | saves |
| Range-hash + `.find` + block + `.last`, keyed on `quantity` | saves |
| Price Variables as the hash **values** (`{0..24=>tier_1, ...}`) | saves |
| A large finite top range (`1000..99999999`) | saves |
| Block params of any spelling (`\|r,m\|`, `\|range, mult\|`) | saves |
| An arithmetic expression as the `include?` argument — `range.include?(value * quantity)` | saves |
| `range.include?([1,(value * quantity).to_i].max)` | **rejected** |

The rejection was not isolated to a single token. The failing string carried an array literal
`[ ]`, `.max` and `.to_i` together; the passing string carries none of the three. Which one
is the offender is **not verified** — do not claim it without a further bisect.

A large top range saving in the editor proves only that the validator accepts it. Still
prefer a modest cap at runtime.

### Practical rule

In a variant price formula, stick to:

- arithmetic on the in-scope variables,
- the range-hash + `.find` + `.last` tier idiom,
- Price Variables.

No array literals. No method calls beyond `.find` / `.last` on the hash — in particular no
`.max` and no `.to_i`. Guard against a nil `.find` by **starting the first range at 0**, not
by wrapping the lookup in `[1, x].max`.

### Debugging rule

`Error saving: Price isn't valid` names nothing, so **bisect — do not rewrite**. Start from a
formula that is known to save, add one construct at a time, and save after each. Four saves
located the failure above; guessing at it first cost two rounds, including one confident
wrong diagnosis (the range cap) that a single test disproved in seconds.

### A product price formula must cover quantity 1

A range-hash formula whose first range starts above 1 (`{100..250=>...}`) fails to save with
`Price isn't valid` (`ActiveRecord::RecordInvalid`), even when the product only sells from 100.
Start the first range at 1, and restrict the quantities the customer can choose with the
product's `unit_intervals` (a list such as `100,250,500,1000`). *Verified by query, 2026-10-06.*

---

## Platform Price per Quantity and Cart Rounding

Platform-level (Pixfizz CMS).

- **`price_forecast.json` is the platform's own price for a given quantity.**
  `GET /v1/products/<product id>/price_forecast.json?print_theme_id=<design id>&variants[<CODE>]=<value>&...&quantity=<n>`
  returns `{ parameters, price, variants_applied: { <CODE>: amount }, template_options_applied }`.
  `price` is the unit price. It accepts `template_options[code]` exactly like `variants[code]`.
  Variant amounts add to the base unit price; an amount whose formula contains `/quantity`
  changes with quantity. Same-origin only, about 160 ms per call. It is what Shopper's
  `px-product-price` uses. Tool usage: `26_CUSTOM_DESIGN_TOOLS.md` § 1. *Verified by query,
  2026-10-03.*
- **Cart line total is `round(price * quantity, 2)`; the unit is not rounded first.** At quantity
  500, a unit of 1.0078727 gave a 503.94 line, where rounding the unit first would give 505.00.
  A price ladder shown on the page must compute the same way to match the cart. *Verified by
  query, 2026-10-03.*
- **Unconfirmed: how the platform rounds inside a Ruby pricing formula.** A JS reimplementation
  that must match a formula to the cent should know that Ruby `Array#sum` uses compensated
  (Kahan-Babuska) summation and JS `+` does not; round at 9 decimals before rounding to the cent
  on both sides (`26_CUSTOM_DESIGN_TOOLS.md` § 1).
- **`price_forecast` returns raw float sums when a formula adds decimals** (for example
  `1.9900000000000002`). Wrap such formulas in `(...).round(2)`; after that `price_forecast`
  returns clean values. *Verified by query on six products, 2026-10-16.*
- **`price_forecast` prices only what you send.** Variants not sent are not applied at their
  defaults: with a default-valued variant left out of the call, its price was missing from the
  answer. Template options likewise: `?print_theme_id=<design>&pages=<n>` without
  `template_options[...]` returns the product formula only, and the cart price needs the
  default template options passed too (read the checked inputs on the storefront product page).
  A tool must send every variant and template option explicitly. *Verified by query, 2026-10-19
  and 2026-10-21.* For a design product the same `variants[<code>]=<value code>` parameter works
  (*verified by query, 2026-10-20*).
- **Reading a product's real prices into a prototype.** The call answers as the shopper (no
  admin login); the design id is the `design-id` attribute on `px-product-price` (or `theme_id`
  in the product form). A full table (80 sizes x 16 quantities, about 1,300 requests in browser
  batches of 60) loaded in under a minute, so a prototype never needs invented sample prices,
  and the table shows rate-card mistakes (a value priced ten times too high) before a customer
  does. `px-product-price` can stay empty on a page where an old tool hid the price while the
  endpoint still answers. *Verified by query, 2026-10-19.*
- **Page count in `price_forecast` comes only from the `pages` parameter.** `book[pages]` alone
  is ignored and the price stays at the base.
- **`pages` is the count of SYSTEM pages, not printed pages.** On a book product with the
  product custom field `spreads_as_pages` on, Shopper's `product/design-now` shows printed pages
  but submits system pages: the `book[pages]` option value is the count and its label is
  `(count - 1) * 2` (label 16 = value 9). The pricing formula and `price_forecast?pages=N` both
  use the system count; `pages=9` returned the product page's price for 16 printed pages, and
  adding `print_theme_id` did not change it. A tool that prices a book by page count must read
  `custom.spreads_as_pages` from `/v1/products/<id>.json` and convert: system = printed / 2 + 1.
  `pages` alone is enough for a product priced by formula with no paper option
  (`template_options_applied` empty). *Verified by reading a live product page and by query,
  2026-10-21.* The `pages` parameter is platform-level; `spreads_as_pages` is template-level
  (Shopper).
- **A wrong template option value code looks applied.** Template option prices apply when passed
  as `template_options[<code>]=<value code>`, with or without `print_theme_id`, but a value code
  that does not exist is still listed in `template_options_applied`, at 0. A tool that relies on
  an option's per-page price should check that a longer book costs more.
- **A per-page formula goes negative below its base count.** `(pages - uncounted_pages - 40) * rate`
  forecasts a 30-page book below the 40-page price. Never offer or forecast below the product's
  minimum page count (the API does not clamp it, `61_PIXFIZZ_API.md` § 4). *Verified by query,
  2026-10-13.*

---

## `value` and `quantity` Are Both In Scope in a Variant Price Formula

A variant price formula can read its own `value` — the number the customer entered on that
variant — **and** `quantity`, the orderline quantity, and can combine them arithmetically.

This does not contradict the rule that a Ruby formula is blind to option values. That rule is
about reading a *different* template option, variant code or product custom field. The
variant's **own** `value` is in scope.

Confirmed saving on a `number` variant type, 2026-09-08:

```ruby
value * unit_rate * {0..24=>tier_1, 25..49=>tier_2, 50..99=>tier_3,
100..249=>tier_4, 250..499=>tier_5, 500..999=>tier_6,
1000..1000000=>tier_7}.find { |range, mult| range.include?(value * quantity) }.last
```

`value * quantity` drives the tier lookup, so the ladder tiers on **a customer-entered number
multiplied by the orderline quantity** — two independent axes. That is the shape a
document-copies or multi-page-upload product needs: pages in the file x number of copies.

The first range starts at 0 so a zero entry cannot return nil from `.find`.

> **A save proves the validator accepts the string. It does not prove the engine prices it.**
> The cart test is separate and mandatory: confirm that the product page display and the
> orderline agree, and that changing quantity in the cart re-tiers. Never report a tiered
> variant formula as done on a successful save. Runtime behaviour for this shape is
> **not verified — pending a cart test**. (That the platform multiplies a number variant's
> result by the orderline quantity is now verified: § Number Variant Price Formulas. This
> exact tiered shape is still untested in a cart.)

> **The API write path skips even this validator.** `PUT /v1/admin/products/<id>.json` with `product[price]` saves any syntactically valid formula with no product check: `12.99 * cut_print_quantity` saved on a static product. A tool that writes prices in bulk must probe the storefront after every formula write (`61_PIXFIZZ_API.md` § 13g). *Verified by query, 2026-09-23.*

### Whole-order stepped ladders are not monotonic

Applying a tier to the whole order rather than marginally means the total can **fall** as the
order grows across a band boundary. Using neutral figures — a first band at $1.00 per unit up
to 100 units, a second band at $0.90 from 101:

- 100 units x $1.00 = **$100.00**
- 101 units x $0.90 = **$90.90**

One more unit costs less. This is inherent to whole-order stepped tiering, not a formula bug,
and it is normally exactly what the client's own published table specifies. **State it to the
client; do not fix it.** The alternative is marginal tiering, which is a different commercial
model and a different formula — and a client decision, not ours.

---

## Photo Enhancement Variants — Charge Once Per Photo, Not Per Quantity

Recurring support issue: photo enhancement add-ons (e.g. "enhance this image") must
charge once per image, not multiplied by the print quantity the customer orders.
The standard Pixfizz behaviour of multiplying the option price by `quantity` is
wrong for this case.

The formula must explicitly flatten the quantity multiplier — return a per-unit
value that divides out the quantity the engine will re-multiply by. Confirm the
exact snippet against the live site before reusing; the pattern is known but the
canonical formula has not yet been locked in to this reference.

---

## Test Orders with 100% Voucher

**Platform rule, since 2026-03-24.** Orders paid with a 100% voucher report at **$0** in
billing reports.

**Gift voucher amount: use the face value, issue at fulfillment.** Issue voucher codes from the
Orderline Fulfilled email with the `promocode` tag (after payment, `18_ADMIN_NAVIGATION.md` §
Marketing, Gift Vouchers) rather than from a script that runs at order time (before cash on
delivery or bank transfer is paid). Set the amount from the voucher's face value variant (for
example `orderline.chosen_variants['value'].value | plus: 0`), not `orderline.unit_price`, so a
voucher sold at a discount still carries its full value. *Confirmed by Pixfizz, 2026-11-23.*

---

## Automatic Discounts (Liquid-Based Cart Discounts)

**Feature type:** Platform-level. Configured in Main Admin.

Automatic Discounts apply cart-level discounts without requiring a promo code. The discount is calculated using a **Liquid formula** that has access to the full cart and user context, and the result appears automatically at checkout.

Reference: [https://help.pixfizz.com/triage/automatic-discounts](https://help.pixfizz.com/triage/automatic-discounts)

### How it works

- The formula is a Liquid template that must return a **numeric discount amount** (not a percentage — the output is the actual value to subtract).
- The formula has access to `cart`, `user`, `orderlines_total`, and other standard Liquid objects.
- The discount appears automatically in the cart/checkout — no customer action required.
- Multiple automatic discounts can be active simultaneously.

### Available context variables

- `cart.orderlines_total` — subtotal before discounts
- `cart.promocode_code` — the applied promo code (blank if none)
- `cart.orderlines` — the orderlines collection
- `user.category` — user category label (e.g. "VIP", "Wholesale")
- `user.orders_count` — number of completed orders (if available on the user object — confirm with Pixfizz support)
- Standard Liquid filters: `date`, math operators, etc.

### Canonical patterns

**Tiered cart discount (spend more, save more):**

```liquid
{%- if cart.orderlines_total >= 250 %}
    orderlines_total * 0.20
{%- elsif cart.orderlines_total >= 150 %}
    orderlines_total * 0.15
{%- elsif cart.orderlines_total >= 75 %}
    orderlines_total * 0.10
{%- endif %}
```

**User category conditional discount with promo code guard:**

```liquid
{% if user.category == 'VIP' and cart.promocode_code == blank %}
    orderlines_total * 0.10
{% endif %}
```

The promo code guard (`cart.promocode_code == blank`) prevents stacking a category discount with a manual promo code. Whether to include this guard depends on the business intent.

> **Property-name trap:** the property is `cart.promocode_code`, not `cart.promocode`. `cart.promocode` (without `_code`) is not a valid Cart property and resolves to nil, which is falsy. A guard written as `{%- unless cart.promocode -%}` therefore never blocks, and the discount fires even when a promo code is applied. Always use `cart.promocode_code`.

**Seasonal / time-based discount:**

```liquid
{%- assign current_month = 'now' | date: '%m' | plus: 0 -%}
{%- if current_month == 1 or current_month == 2 -%}
    orderlines_total * 0.15
{%- endif -%}
```

Runs automatically during slow months, turns itself off when the month changes.

**Percentage off by number of items (cannot be one promo code):** a "more items, bigger percentage" offer was built as one Automatic Discount whose Liquid counts the eligible orderlines and returns the discount amount for the matching tier, inside a date window. Shape (category, tiers, rates and dates are placeholders):

```liquid
{%- assign today = 'now' | date: '%Y%m%d' | plus: 0 -%}
{%- if today >= 20261101 and today <= 20261130 -%}
  {%- assign n = 0 -%}{%- assign eligible = 0 -%}
  {%- for line in cart.orderlines -%}
    {%- if line.product.category == '<category>' -%}
      {%- assign n = n | plus: line.quantity -%}
      {%- assign eligible = eligible | plus: line.price -%}
    {%- endif -%}
  {%- endfor -%}
  {%- if n >= <tier 3 count> -%}{{ eligible | times: <rate 3> }}
  {%- elsif n >= <tier 2 count> -%}{{ eligible | times: <rate 2> }}
  {%- elsif n >= <tier 1 count> -%}{{ eligible | times: <rate 1> }}
  {%- endif -%}
{%- endif -%}
```

Whether an orderline exposes `price` and `quantity` under exactly these names, and whether "items" means lines or copies, must be checked on the site before use. *Reported working by a customer, Nov 2026 (customer-written, built on `cart.orderlines` and `line.product.category`); not verified by query.*

### Key rules

- The formula must return a numeric value. If the formula returns nothing (no branch matches), no discount is applied.
- The discount is an **amount**, not a percentage — the formula does the percentage math itself.
- Automatic discounts are separate from promo codes and extra fees. They are a distinct discount mechanism.
- Admin location: **Marketing → Automatic Discounts** in Main Admin. Not Promotions, which is the wrong guess people reach for first. Confirmed by Pixfizz staff, 2026-09-19. Admin routes (list, new, edit) and the Promocodes route are in `18_ADMIN_NAVIGATION.md` § Marketing. *Verified by reading source (live admin navigation), 2026-11-03.*
- **A percentage Automatic Discount rounds the saving, half up.** A formula of the form `sum | times: pct | divided_by: 100.0 | round: 2` rounds the **saving**, not the discounted total. A custom tool or page that displays the discounted price must do the same, or it shows a saving one cent low on some carts while the cart charges one cent more. In JavaScript work in whole cents: `save = Math.round(cents * pct / 100)`, `net = cents - save`. *Verified by query on a client site, 2026-11-02.* See `20_SHOPPER_CART_RULES.md` § Hiding options and variants from the cart line.
- **An Automatic Discount acts on the cart total only.** It shows as one summary row; product pages (`px-product-price`, Pricing tab), collection "As low as" (`from_pricing`), studio prices and cart line prices keep the full price. Platform-level. *Verified live on a client site, 2026-11-18.*
- **Inside an Automatic Discount formula, `line.price` is the line total (unit price x quantity), not the unit price.** Looping `cart.orderlines | page_size: 1000` works and `line.product.category` resolves. A formula that subtracted the voucher lines' `line.price` from the cart total gave the same discount after the voucher quantity went from 1 to 2, so `line.price` had doubled with the quantity. Platform-level. *Verified live, 2026-11-23.*
- **Gift vouchers are promo codes (`reuse_credit`).** A `cart.promocode_code == blank` guard on an automatic discount therefore also switches the discount off for anyone redeeming a gift voucher. On a site that sells vouchers, do not guard on the promo code; exclude voucher lines by category instead. *Reasoned from the voucher mechanism, not tested with a redemption.*
- **`/v1/carts/_mine.json` returns `auto_discounts`** as `[{code, name, amount, combines, formula}]`, the full formula included, but only for discounts that apply to the current cart (empty array otherwise). A product page therefore cannot read a running discount for a visitor with no qualifying cart line. Platform-level. *Verified by query, 2026-11-18.*
- **The admin edit page keeps the formula history.** `/site/<slug>/admin/auto_discounts/<id>/edit` holds the formula in an Ace editor plus a History table of past formulas with the editing user. *Verified by reading source, 2026-11-18.*
- **`product.custom.regular_pricing` does not cover a cart-level discount.** It assumes the product price is already the sale price and cannot follow a tiered formula or a dated rate. Template-level (Shopper 24).
- **Showing the discount on storefront prices (Sale Prices extension, `px-sale`).** Tool-level platform extension. A Liquid settings head in the child's `integrations/custom-body-scripts` mirrors the Automatic Discount (product code list and the same date windows with the same `'now' | date` expression, so page and cart switch on the same server day) and renders `window.PxSale = {pct, ends, name, codes}` only while a window is open; one script decorates every price of a product on sale as `<s class="pxs-was">regular</s><span class="pxs-now">sale</span>` and never touches the charge. It rounds like the discount (`save = round(cents * pct / 100)`), but the discount rounds the summed saving once per cart, so a multi-line cart can differ by a cent between the struck lines and the discount row. Only one struck price per element: a platform tier strike inside the element is dropped. Live on one client site as 1.0.4, 2026-11-18; a parent version is planned.

---

## Extra Fees (Liquid-Based Cart Fees)

**Feature type:** Platform-level. Configured in Main Admin under **Shipping → Extra Fees**.

Extra Fees are the fee-side twin of Automatic Discounts. Each fee can be driven by a
**Liquid formula** with full cart context, and the result is **added** to the order
(Automatic Discounts subtract; Extra Fees add). This is the supported way to add a
conditional surcharge — the platform does not support negative discounts or negative
variant adjustments to achieve the same effect (see "Negative Extras / Discount
Variants — Workaround" above).

Confirmed in production use for minimum-order-value fees and extra shipping / oversize
surcharges.

### How it works

- Each Extra Fee has a **Code** and **Name** (for example `rush` / "Rush Fee",
  `oversize` / "Oversize shipping charge") plus a Liquid formula.
- The formula returns a **numeric amount** — the actual fee value to add, in the
  site's currency (not a percentage).
- Same cart / user context as Automatic Discounts: `cart.orderlines`,
  `cart.orderlines_total`, `cart.promocode_code`, `user.*`, and standard Liquid filters.
- `cart.custom.<field>` — any cart custom field written by the storefront **does** resolve
  inside an Extra Fee formula. A production `rush` fee has been gated on
  `{% if cart.custom.rush %}` for months. Verified by reading source (admin screenshot of the
  live fee), 2026-09-09. No test order needed.
- `orderlines_total` and `orderlines_discount` are available **unprefixed** inside the
  returned expression — see *The formula is a Liquid wrapper around a bare arithmetic
  expression* below.
- This context list records **what has been observed so far. It is not exhaustive.** Absence
  from the list means "not yet tried", not "not available" — reading it as complete is what
  parked a build for six weeks on a question a live fee had already answered.
- Multiple Extra Fees can be active at once; each is evaluated independently.
- If the formula returns nothing (no branch matches, or empty output), no fee is added
  — mirrors the Automatic Discounts "return nothing = nothing applied" behaviour.

### Canonical use cases

- **Minimum order fee:** add a flat handling fee when the cart subtotal is below a threshold.
  - A "top up to the minimum" fee (adds the difference when the order is under $X) keeps the amount **in the Extra Fee formula** (Shipping → Extra Fees, `/site/<site>/admin/extra_fees/<id>/edit`), usually written twice (the test and the difference). Change both. The checklist snippet only switches the fee on and holds the checkout label. *From support ticket #1321, 2026-11-17.* A minimum can be bypassed by a cart button that skips the check: `20_SHOPPER_CART_RULES.md` § The light cart pop-up.
- **Extra shipping / oversize surcharge:** add a fixed amount when the cart contains an oversized product.
  - **The product custom field `extra_charge` is not charged by itself.** On the delivery box it only shows a note. To charge it, an Extra Fee must loop `cart.orderlines` and output `orderline.product.custom.extra_charge`. The value is in **whole currency units** (5 means 5.00), not cents. *Verified by reading admin, 2026-12-15.*
  - **Sum the amounts and multiply by quantity.** A formula that prints `{{ orderline.product.custom.extra_charge }}` inside the loop outputs one number per surcharged line and ignores quantity; with two such lines the output is two numbers, not a total. Accumulate instead, and print once (same shape as the per-duplicate pattern below; pickup or delivery gating goes in the outer condition):

```liquid
{% assign px_fee = 0 %}
{% for orderline in cart.orderlines %}
	{% assign px_each = orderline.product.custom.extra_charge | plus: 0 %}
	{% if px_each > 0 %}
		{% assign px_fee = px_each | times: orderline.quantity | plus: px_fee %}
	{% endif %}
{% endfor %}
{% if px_fee > 0 %}{{ px_fee }}{% endif %}
```

  *Not verified in a cart.* Test it on a test site first: see Extra Fee formulas that break the cart (2026-12) below, which saw a 501 from whitespace-control tags combined with `page_size` in the loop; this version uses plain tags and no `page_size`, the form that worked there. On a cut print line `orderline.quantity` is 1 and the copies are in `orderline.cut_print_quantity`.

### Pattern — Per-Duplicate-Orderline Surcharge (count distinct lines)

Use case: charge a flat amount for each **additional** order line of the same product
beyond the first (for example, multiple separate cut-print lines of the same size).
Documented from a photo lab client implementation.

The reusable technique is a **seen-string + `contains`** idiom to count distinct
products across `cart.orderlines`. The first line of a given product is the original
(no charge); every later line of the same product adds the per-duplicate amount.

```liquid
{%- assign per_duplicate = 1 -%}
{%- assign fee = 0 -%}
{%- assign seen = '' -%}
{%- for orderline in cart.orderlines -%}
	{%- if orderline.is_cut_print -%}
		{%- assign token = '|' | append: orderline.product.id | append: '|' -%}
		{%- if seen contains token -%}
			{%- assign fee = fee | plus: per_duplicate -%}
		{%- else -%}
			{%- assign seen = seen | append: token -%}
		{%- endif -%}
	{%- endif -%}
{%- endfor -%}
{%- if fee > 0 -%}{{ fee }}{%- endif -%}
```

- Five cut-print lines of one product returns 4. Add three lines of a second product
  and it returns 6 (each product is counted independently).
- **Grouping key:** `orderline.product.id` groups by product. Correct only when each
  print size is its own Product. If size is a variant on a single product, every size
  shares one product ID — include the chosen size variant in the `token` to keep sizes
  distinct.
- Drop the `orderline.is_cut_print` guard to apply the same duplicate-line logic to any
  product type, not just cut prints.

### The formula is a Liquid wrapper around a bare arithmetic expression

The documented patterns above all show `{{ ... | times: ... }}` filter chains. The live
production fee does not use them. The house form is:

```liquid
{% if <liquid condition> %}
	<bare arithmetic expression>
{% endif %}
```

The output line is evaluated as **arithmetic**, with `orderlines_total` and
`orderlines_discount` available as bare identifiers — no `cart.` prefix, no `{{ }}`, no
Liquid filters. The live `rush` fee is exactly:

```liquid
{% if cart.custom.rush %}
	(orderlines_total - orderlines_discount) * 0.25
{% endif %}
```

This is the same shape as the Automatic Discount examples above (`orderlines_total * 0.20`),
which confirms the two mechanisms share one evaluator.

**For anything percentage-based, interpolate the percentage with Liquid** rather than
referencing the custom field inside the arithmetic. Liquid renders the literal before the
expression is evaluated, so the expression only ever sees numbers:

```liquid
{%- assign px_pct = cart.custom.tip_percent | plus: 0 -%}
{%- if px_pct > 0 -%}
	(orderlines_total - orderlines_discount) * {{ px_pct }} / 100.0
{%- endif -%}
```

**Not verified:** whether a custom field referenced *inside* the arithmetic
(`orderlines_total * cart.custom.tip_percent`) resolves. The interpolation form above
sidesteps the question entirely, and it should be the default recommendation, which makes the
question moot in practice.

Verified by reading source (admin screenshot of the live fee), 2026-09-09.

### Charge percentage fees on the post-discount subtotal

The live fee uses `orderlines_total - orderlines_discount`, not `orderlines_total`.

A percentage fee computed on the pre-discount subtotal charges the customer a percentage of
money they did not pay. Use `(orderlines_total - orderlines_discount)` as the default base for
any percentage-based Extra Fee, and state it explicitly when documenting one for a client.

### Taxable is a per-fee checkbox in the admin

The Extra Fee admin screen (Main Admin -> Shipping -> Extra Fees) carries three fields above
the formula: **Name**, **Code**, and a **Taxable** checkbox.

Whether a fee is taxed is therefore **configuration on the fee** — per fee, per site. It is
not a code change and it is not a platform-wide policy, so the same fee code can be taxable in
one jurisdiction and not in another. Unchecked means the fee is excluded from the tax base.

Verified by reading source (admin screenshot), 2026-09-09.

**Open — whether the checkbox reaches what the shopper is shown.** `pages/checkout` sums every
fee into its VAT tax base with no reference to the flag, and the template is never handed a
`fee.taxable` to test against. See `21_SHOPPER_CHECKOUT_POLICY.md`, *Extra fees and the VAT tax
base*. Until that is settled, do not assume the checkbox changes the tax displayed on a Shopper
checkout. **Not verified — pending one live test.**

### A minimum-order fee survives a 100%-off promo code

A cart-level Extra Fee of the "if the order total is under $X, add $Y" shape is applied
**after** discounts. A 100%-off promo code therefore still leaves the fee sitting on the order,
and a "free" item is never quite free.

The same mechanism seen from the other side: a percentage promo code applies to the **whole
cart**, so adding a second item can take the entire order to zero.

Excluding a product code inside the fee formula has been proposed as the fix. It has **not**
been written and **not** verified — do not offer it to a client as something that exists.

Stated from a client call, not independently verified.

### Key rules

- The formula returns an **amount to add**, in the site currency, as a raw number (no
  `currency` filter on the output — the engine formats it).
- **Confirmed 2026-10-10 (verified live with a guest cart; Corrected 2026-10-17: was "verify
  on first test order"):** an Extra Fee formula can loop `cart.orderlines`,
  `orderline.product.code` resolves to the design product's code, a cart custom field such as
  `cart.custom.rush_option` resolves, and a bare `{{ px_fee }}` output is added as the fee
  amount; empty output adds no line. Pattern for a multi-speed rush: one Extra Fee per speed
  (for example `rush-sameday`, `rush-nextday`), so the order's extra fee name tells production
  which speed was bought with no Order custom field needed.
- Admin location: **Shipping → Extra Fees** (confirmed via admin screenshot).

---

### Extra Fee formulas that break the cart (2026-12)

- **A fee formula is rendered on every cart and checkout load, even when its condition is false.** A formula the platform cannot handle returns HTTP 501 "Sorry, Application error" on `/site/cart` and `/site/checkout` for every shopper. Output that is not a number (for example a JSON string) gives HTTP 500 on checkout.
- A formula using whitespace-control tags (`{%- -%}`) together with `{% for line in cart.orderlines | page_size: 1000 %}` gave 501 even with the condition false; the same logic with plain tags and no `page_size` works. Which of the two is the trigger was not isolated.
- `[(orderlines_total - orderlines_discount) * 0.20, 15.0].max` works as fee output.
- Shopper standard rush (radios `cart[custom][rush]`, values `"0"` and `"on"`): in the fee, rush chosen reads as boolean `true`. Gate with `{% if cart.custom.rush == true %}`; `== 'on'` never matches.
- `line.product.code` is the cut print product code for cut print lines and the design product code for design lines.
- Saving a fee by script: post the form that holds `extra_fee[formula]`; the first form on the edit page is the delete form.
- **Rule:** build every new fee on a test site first, load `/site/cart` and `/site/checkout` with an item in the cart, then copy it to the live site.

*Verified live on two sites, 2026-12-04.*

### Showing a promo code's percentage in the cart (2026-12)

Cart Liquid gives the applied code (`cart.promocode_code`) and the money off (`cart.discount`), not the code's own percentage; orders store only the amounts. To show "25% off", derive it: `cart.discount | times: 100.0 | divided_by: cart.orderlines_total`, snap to the nearest 5 and show it only within 0.5 points, which hides it for gift vouchers and fixed-amount codes. `round` with no argument prints a whole number. In the admin promo form, "a percentage per product is deducted" is stored as a multiplier (`"percentage": 0.75` means 25% off). *Verified live, 2026-12-01.*

## Shipping Rate by Cart Content Inside One Shipping Service

Platform-level (shipping formula). One shipping service can charge a cheaper ladder when the
cart holds only certain products. Liquid picks which Ruby tier formula to output:

- Loop `cart.orderlines | page_size: 1000`, build `|<product.category>|` per line and test it
  with `contains` against a pipe-delimited allow list.
- If every line is on the list, output the cheaper ladder; any other line, or an empty cart,
  outputs the normal ladder. A missing or renamed category can then only overcharge, never
  undercharge.
- The output after Liquid is the usual Ruby `if`/`elsif` on `orderlines_total`.
- Trap: product categories are free text per product. Renaming a category, or adding a product
  with a new category, silently moves it to the normal ladder; re-check the list when products
  are added.

*Saving verified by reading admin; checkout verified by a signed-in test checkout on a live
site, 2026-10-13.*

### A per-cart weight estimate by product code (pending platform test)

The same Liquid layer can compute a real per-cart shipping estimate instead of picking a ladder:

- Loop `cart.orderlines`, map `orderline.product.code` to a packing class (box size, depth added
  per extra piece, weight per piece).
- Take billable weight as the larger of actual weight and dimensional weight
  (`L x W x H / 139`), split the cart into packages at 50 lb, and output one number.
- For paper products, take the weight from the chosen paper variant's name through
  `orderline.chosen_variants` (`opt.variant_value.name`).
- Map unknown product codes to a large-box default, so a missing code can only overcharge, never
  undercharge.

Status: platform-level mechanism, **rendered and tested only in a local Liquid engine
(python-liquid)**. A platform test checkout is pending, in particular for `page_size` inside an
`assign`, `ceil`, float `divided_by` and `variant_value.name` in a shipping formula. *Not verified
on the platform.*

---

## Price Variable Bulk Export / Import

**Status: shipped (2026-07-28).** Previously on the roadmap as planned/not-yet-shipped; this is now live.

Price Variables can be exported and imported, including across sites — export to a spreadsheet, edit in bulk, and re-import rather than editing them one at a time in the admin. This is useful for onboarding scoping involving hundreds of price variables, and for replicating a pricing setup from one site to another.



---
## Packaging Tab — Do Not Use

The **Packaging** tab exists in the product admin but is a legacy feature — almost no live clients
use it, and it is not recommended for new setups.

**Why:** In mixed-product orders, per-package prices aggregate unpredictably (multiple products go
into one package, but the formula can't know what else is in the order at pricing time). The result
is often an expensive and confusing checkout experience.

**Recommended approach:** Always use **shipping pricing formulas** instead of the Packaging tab.
If a client asks about Packaging, redirect them to shipping formula configuration.
---
## Per-Order Charges Must Never Sit on a Variant

A variant price adjustment is **per orderline** and multiplies by orderline
quantity. A flat per-order amount placed on a variant therefore multiplies by the
item count — the trap that bit the flyer tool, where postage multiplied by the roll
count.

- **Per-order charge** (postage, a handling fee, a rush fee): a separate orderline
  against a dedicated product, or an Extra Fee. Never a variant.
- **Per-item charge** (a finish, a substrate upgrade): safe on a variant, precisely
  because orderline quantity is the item count.

### A flat charge per order line on a variant value is `amount / quantity`

A variant value price is added to the **unit** price, so a plain number is charged per piece:
`6.00` on a "rounded corners" value of a 100-card line adds 600.00, not 6.00. Where a flat charge
per line belongs on the variant (rounded corners, painted edges, a setup fee chosen with the
product), give the value the formula `6.0 / quantity`. `price_forecast` then returns a unit price
that includes a 0.06 share at quantity 100, and unit x quantity gives exactly 6.00 at 100, 250 and 750;
no rounding of the unit price was seen. Check every flat charge on a variant with
`price_forecast` at two quantities before publishing. Platform-level. *Verified by query
(`price_forecast`), 2026-10-20.* A per-**order** charge across several lines still belongs in an
Extra Fee or its own line, as above.

### A per-order charge must never multiply by copies either

The same trap reappears inside a custom design tool. Where a fee is configured `per: "order"`
and the tool writes a **per-unit** number into the price option, the platform multiplies that
number by the orderline quantity and the per-order charge is levied once per copy.

Where `per` is `"order"`, the tool divides the amount by the unit count before folding it into
the per-unit number, **and carries a comment saying why**. Without the comment the division
reads as a bug and gets "fixed" by the next person to open the file.

Stated in a build spec, consistent with the variant behaviour above; not independently
verified in production.

### Custom tools: who owns the quantity break

A `number` template option whose pricing formula is `value` makes the entered
number the price. The division of labour with a custom design tool is fixed:

- **the tool writes a quantity-1 unit figure**
- **the formula owns quantity breaks**

Writing an already-tiered price double-discounts. Writing a finished total freezes
the price at add-to-cart, and the cart quantity stepper then stops re-pricing.

Where a tool prices from a rate card, the card lives in the product custom field `px_rates` (so
OrderHub and the POS price from the same numbers) and the agreed standard is one versioned
`pricing.js` engine shared by the tool and OrderHub. Custom-tool standard, see
`26_CUSTOM_DESIGN_TOOLS.md` § When the tool computes the price.

### The escape hatch when the tier driver is not quantity

The division of labour above assumes the tier driver **is** `quantity`. Where it is instead a
product of two inputs — `input_a x input_b`, for example a customer-entered page count
multiplied by the number of copies — the variant / price-variable model can only express it by
smuggling one input into `value` on every branch, which multiplies the formula count by every
new size and every new option branch.

The established escape hatch, proven on a custom framing tool: **compute the price in
JavaScript inside the tool, write one number to a `number` template option, and set that
option's formula to `value`.** The tool owns the whole ladder; the platform only multiplies by
orderline quantity.

Record its cost rather than discovering it later. Two costs, both real:

- **The number is frozen at add-to-cart.** Changing the quantity in the cart will not re-tier.
  Mitigate by owning the quantity control inside the tool on the product page, by making the
  cart stepper read-only for that product, or by prompting the shopper to reopen the tool to
  re-price. This is the honest weakness of the approach and it needs a decision per product,
  not a default.
- **The obvious alternative is worse.** Setting cart quantity to the total page count instead
  lets the formula own the ladder and re-tiers correctly, but then everything downstream keyed
  on quantity — shipping formulas, Extra Fees, per-order charges, packaging, order management
  job counts — starts reading page counts as item counts. That is the same trap as a per-order
  charge on a variant, running in the other direction.

Do not mix the two. Pick one per product.

The JS-computed route is verified in production on one tool. The frozen-price mitigations are
**not verified** — they are design options, not tested behaviour.

---

## Additive Pricing via Hidden `number` Child Variants

A product can be priced additively from hidden `number` child variants — one per selection
branch, each returning `value * <price variable>`. The platform sums every branch's result and
multiplies the sum by the orderline quantity.

Worked shape, a per-page document product: a base rate variant, a color uplift variant, a
heavier-stock uplift variant and a second-side uplift variant, each `value * <rate>`. The
customer enters the page count once; the branches they did not choose return `value * 0`.

Those `value * 0` siblings are **deliberate no-ops**, not leftover configuration. Tidying them
away breaks the branch the moment a rate is set on it.

The model works and is in production, but it has a ceiling: the formula count is the product of
every axis, so each new size or option multiplies the number of formulas to maintain. See *The
escape hatch when the tier driver is not quantity* above for when to stop extending it.

Verified by reading source (product export), 2026-09-08.

---

## Number Variant Price Formulas

Platform-level (Pixfizz CMS). *Verified by query on real carts, 2026-10-06 and 2026-10-07, unless marked.*

- **Where it lives.** A Number variant has no values. Its formula is the variant type's own Price field (`variant_type[price]`), beside Default, Min, Max and Step. Admin form write: PATCH `/site/<site>/admin/variant_types/<id>` resubmitting every field.
- **The result is multiplied by the orderline quantity.** A cart line of $20.33 at quantity 1 became $203.31 at quantity 10 with no `quantity` in the formula. Do not append `* quantity`: a formula that does charges quantity twice.
- **Decimals price exactly** (340.6875 x 0.045 = 15.3309375), but the variant's Step must allow the value (0.0001 for four decimals). The storefront input carries the step, and the browser rejects an off-step value **silently**: the form will not submit and the console only says "An invalid form control is not focusable". A tool writing decimals writes at a known precision.
- **Several priced Number variants add** to the base price; one at 0 adds 0. In `price_forecast` each variant's share is listed in `variants_applied`, and quantity 2 still returns the unit price.
- **A hidden (not read-only) Number variant** renders as a hidden `<input type="number" name="variants[<code>]">`. A script that sets the value and dispatches `change` reprices `px-product-price` live, and the value reaches the orderline.
- **A hidden Number variant posted to `/v1/books.json` prices the cart line,** and project-edit renders it as `book[options][<code>]` (type number): changing it there and saving reprices the same cart line with no duplicate. Project-edit has no `px-product-price`, so a tool that formats money from it needs a fallback. A project-edit save that also re-uploads a file can take more than 10 seconds before it returns to the cart. *Verified by query, 2026-10-13.*
- **Range hashes on a decimal value: share the boundaries.** `{0..300=>a, 301..1200=>b}` has a hole at 300.5 (`.find` returns nil and the price errors). `{0..300=>a, 300..1200=>b, 1200..999999=>c}` is accepted, and `.find` gives a boundary value to the lower tier.
- **Whole-area tier rates make a price cliff** (300 sq in at 18.00, 300.25 sq in at 13.51). The graduated form saves and prices: `value * {rates}.find {...}.last + {0..t1=>0, t1..t2=>o2, t2..max=>o3}.find {...}.last`, with `o2 = t1 x (r1 - r2)` and `o3 = o2 + t2 x (r2 - r3)`. Two range hashes added together pass the validator.
- `px-product-price` renders its text in a shadow root: read `el.shadowRoot.textContent`, not `innerText`.
- Importing a priced number variant needs `default_value: '0'` (`22_OPTION_VARIANT_RENDERING.md` § Variant Type Exports).
- The product show page `/site/<site>/admin/products/<id>` is the product edit form; `/products/<id>/edit` returns 500.

---

## A Transcribed Price Table on the PDP Will Drift From the Formula

Any storefront display of a price ladder that is **transcribed** from a pricing formula rather
than derived from it is a mirror, and nothing enforces that the two agree.

This is not hypothetical. A tiered product shipped with a price table that had been generated
from a **different** product's formula, and the product detail page then advertised prices the
cart did not charge. It was caught only because someone compared the header price against the
table.

**Interim rule:** any change to a tiered product's pricing formula must be mirrored into its
price-table field **in the same sitting**. No exceptions, and no "I will update the table after
the cart test".

**This technique has a ceiling, and the fix is a platform capability.** Named platform ask:
expose a product's price ladder to Liquid, so a tier table can be derived from the formula
instead of transcribed from it. Until that exists, every published tier table is a maintenance
liability.

Verified live (the incident), 2026-09-01.

### Withdrawn claim — `product.price` does not evaluate in a mid tier

Recorded because it was stated with confidence and it was wrong.

The claim was that `product.price` evaluates in a middle tier, so every tiered product on every
Shopper site advertises a mid-tier headline price. **Withdrawn.** The product header showed the
formula's correct value at quantity 1. There is no platform fault here — the discrepancy was
entirely a stale transcribed price table, the incident above.

If a tiered product's header price disagrees with its published table, suspect the table first.

---

## Catalogue and Category Pages Show $0 for Variant-Driven Prices

Listing and category pages show **$0** for any product whose price lives entirely on variants
rather than on the product itself. Seen independently at two clients in the same window.

The fix is the **product-level starting-price field**: populate it and the listing shows a real
"from" figure instead of zero.

### `Custom pricing` is the only product custom field that takes free text

- `From pricing`, `To pricing` and `Starting at` are **number** fields. Where the real price
  lives on variants, they render as `$0`.
- `Custom pricing` accepts a **string**, so it is the only one of the four that can carry a
  worded price label. It is **display only** and does not interfere with the pricing formula —
  the product still charges what its formula returns, whatever the label says.

Open, unresolved: the `Custom pricing` label renders at a smaller font than the sibling price
label. Suspected parent snippet CSS. **Not verified.**

Stated from client calls, not independently verified.

---

## Pack Prices Are Entered Per Unit

A product attribute price with `min_units` 24 and intervals 24, 48 is a **per-unit** price. A pack price from a client's price sheet (for example 24 units for 30,000) is entered as 30,000 / 24 = 1,250. Platform-level. *Verified 2026-11-10.*

## Shipping Formulas Break the Cart Page on a Liquid Error

A shipping service formula renders on the cart page, so a syntax error in it breaks every add to cart, not just the shipping line. The most common cause is a filter inside a `for` tag (`50_LIQUID_REFERENCE.md` § Two Silent Liquid Failures). Test one cart on the live site after every formula save. *Verified on a client site, 2026-11-09.*

## Uploader Price Cards (`px_rates`): Engine Version and Flat Prints

Template-level (Shopper uploader asset) with a product custom field.
- The storefront uploader refuses any card whose `"engine"` is higher than the pricing engine bundled in the live `uploader.js`: the page shows "This product is not set up yet" and Add to cart is disabled. **Upgrade the shopper24 `uploader.js` first, then raise cards.** A point-of-sale or production system may run a newer engine than the storefront, but the storefront must never be older than any card. *Verified live, 2026-11-10 (every uploader product on one site broke when cards were raised by hand).*
- **Corrected 2026-11-24:** `pricing.js` version 5 (built 20 Nov 2026) prices every px_rates mode: `flat`, `booklet`, `area`, `prints` (Flat Prints), `forms` (NCR) and `sheet` (stickers). Version 4 and older refuse `prints`, `forms` and `sheet`. OrderHub runs version 4 (24 Nov 2026), so those three modes sell on the website but cannot be priced at the till until version 5 is installed. Card format, engine numbers and the check list: `33_PX_RATES_PRICE_CARDS.md`. Tool-level. *Verified by reading the v5 source, 2026-11-24.*
- **Every uploader pricing mode ships in `pricing.js` in the same release.** A price the website can calculate must also be in the `pricing.js` OrderHub runs. A website-only price works for web orders and fails at the OrderHub till, where staff key in a custom order and OrderHub must price it itself. OrderHub's fallback of copying `px_price` from the order line (2026-11-11) covers website orders only; a till order has no `px_price`. On one client site Flat Prints (`prints`) and NCR forms were never added to the `pricing.js` package, and the forms card stayed in the template's `px_mount` option instead of the product's `px_rates`, so OrderHub found no card. Before calling any uploader mode done: (1) the mode is in `pricing.js` and in the package OrderHub runs, (2) the product carries the card in `px_rates`, not only in `px_mount`, (3) a till test: create a custom order in OrderHub for the product and get a price. Tool-level. *Checked against the delivered package contents, 2026-11-19.* See `45_ORDERHUB.md` § Repricing Custom Tool Lines.

## Changelog
- 2026-11-24: Uploader Price Cards: corrected the modes line (v5 prices all six modes; OrderHub on v4) and pointed to `33_PX_RATES_PRICE_CARDS.md`.
- 2026-05-19: Added Automatic Discounts section — Liquid-based cart discounts with tiered, user category, and seasonal patterns.
- 2026-07-03: Added Extra Fees (Liquid-Based Cart Fees) section — fee-side twin of Automatic Discounts (adds instead of subtracts), configured under Shipping → Extra Fees. Includes per-duplicate-orderline surcharge pattern (seen-string + contains idiom); orderline-iteration specifics pending live confirmation.
- 2026-07-20: Added property-name trap — `cart.promocode` (without `_code`) is nil and silently defeats promo-code guards; always use `cart.promocode_code`.
- 2026-07-31: Price Variable Bulk Export/Import shipped (2026-07-28) — moved out of Roadmap, now documented as a live feature.
- 2026-08-21: Documented Packaging tab as legacy feature; shipping formulas recommended instead.
- 2026-08-29: Added per-order charges must never sit on a variant — a variant adjustment is per orderline and multiplies by orderline quantity, so postage or a flat fee on a variant multiplies by the item count; use a separate orderline or an Extra Fee. Added the custom-tool division of labour for a `number` option priced as `value`: the tool writes a quantity-1 unit figure and the formula owns quantity breaks, since a pre-tiered price double-discounts and a finished total freezes the price at add-to-cart.
- 2026-09-09: Corrected the Extra Fee context list — `cart.custom.<field>` does resolve inside an Extra Fee formula, confirmed on a live production `rush` fee, and the list is now marked as observed-so-far rather than exhaustive. Added the bare-arithmetic-expression formula shape (`orderlines_total` / `orderlines_discount` unprefixed, same evaluator as Automatic Discounts) with the Liquid interpolation pattern for percentage fees, the rule to charge percentage fees on the post-discount subtotal, the per-fee Taxable checkbox in Main Admin -> Shipping -> Extra Fees with its open question about the Shopper checkout display, and the note that a cart-level minimum-order fee survives a 100%-off promo code.
- 2026-09-09: Added the variant price formula validator section — the field's validator is narrower than Ruby and rejects with `Error saving: Price isn't valid`, with the accepted/rejected table, the practical grammar rule, and the bisect-from-a-known-good-formula debugging rule.
- 2026-09-09: Recorded that `value` and `quantity` are both in scope in a variant price formula and can be combined (`range.include?(value * quantity)`), with the working formula shape, the warning that a successful save does not prove the engine prices it, and the note that whole-order stepped ladders are not monotonic.
- 2026-09-09: Added `pages` behaviour on upload-driven design products — the project keeps the template default page count when the editor is never opened, so a page-count formula prices the default; cross-referenced to the `project.page_count` fulfillment rule.
- 2026-09-09: Added that a price formula will not save until the price variables it references exist, and that Price Variables are not reachable via the API (confirmed by Pixfizz, 2026-09-07).
- 2026-09-09: Extended the quantity/units note with the switching cost — a find/replace across every formula on the product, and a commercial decision.
- 2026-09-09: Added the escape hatch for a tier driver that is a product of two inputs (JS-computed price into a `number` option priced as `value`) with its two costs, and the rule that a per-order charge written by a tool must be divided by the unit count.
- 2026-09-09: Added additive pricing via hidden `number` child variants (`value * 0` siblings are deliberate no-ops), the transcribed-price-table drift hazard with the same-sitting mirroring rule and the platform ask to expose a price ladder to Liquid, and the withdrawal of the claim that `product.price` evaluates in a mid tier.
- 2026-09-09: Added zero-priced catalogue/category pages for variant-driven prices (fix is the product-level starting-price field) and the note that `Custom pricing` is the only product custom field accepting free text for a price label.
- 2026-09-16: Replaced 'Price Variables are not reachable via the API' with a pointer to the new experimental Price Variables API in `61_PIXFIZZ_API.md` § 13f.
- 2026-09-19: Confirmed the Automatic Discounts admin location as Marketing → Automatic Discounts, replacing the open "confirm with Pixfizz support" note.
- 2026-09-24: The API write path skips the formula validator; reserved names for Price Variables (not engine-tested).
- 2026-10-06: Price Variables: corrected the stale "staging only" API note (read and update confirmed on production 2026-09-23). Photo Prints: a flat variant value price on a cut print is not per copy; use a `<delta> * cut_print_quantity` variant value formula (price forecast multiplies per copy; the Photo Prints component shows the one-copy price), with illustrative numbers. From group B2 spill: a product price formula must cover quantity 1 (use `unit_intervals`); new section Platform Price per Quantity and Cart Rounding (`price_forecast.json`, cart line rounding, unconfirmed formula rounding).
- 2026-10-09: New § Number Variant Price Formulas: where the formula lives, the result is multiplied by orderline quantity (do not append `* quantity`), decimals and Step, priced number variants add, hidden number variants reprice live, shared range-hash boundaries, graduated area tiers, `px-product-price` shadow root. Linked from the tiered-ladder cart-test note.
- 2026-10-17: Price Variables resolve in template option value formulas (provider's variables on a consumer); canonical pattern for rounding a book total to .95 with a fixed product price; `price_forecast` float sums need `.round(2)`, page count only from `pages`, wrong option value codes listed at 0, per-page formulas go negative below the base count; Extra Fee `cart.orderlines` loop and bare-number output confirmed live (replaces the pending note), one fee per rush speed; new § Shipping Rate by Cart Content Inside One Shipping Service; hidden Number variant on `/v1/books.json` and project-edit reprices the same line; pointer to the `px_rates` / `pricing.js` tool standard.
- 2026-10-22: New § The Three Ways a Product Is Priced (attribute price, variant prices, `px_rates` card; `px_rates` mode `area`, generic `px_` variant codes, why OrderHub needs type 3). § Platform Price per Quantity: `price_forecast` prices only the variants and template options sent; reading real prices into a prototype; `pages` is SYSTEM pages on `spreads_as_pages` books (system = printed / 2 + 1). New subsection: a flat charge per order line on a variant value is `amount / quantity`. New subsection under Shipping Rate by Cart Content: a per-cart weight estimate by product code (mechanism only, pending a platform test checkout).
- 2026-10-29: Photo Prints: converting variant-only cut print prices to base price plus per-tier differences (per-tier minimum, not the default); `price_forecast` ignores quantity on cut prints.
- 2026-11-09: New: never use `extra_pages` in an option value price on a single-page product with a preview page (doubles in the cart). Automatic Discounts: percentage off by number of items pattern (customer-reported, not verified). Round 2: metric `area` cards need engine version 2 (not verified); `* cut_print_quantity` variant prices still apply on a non-cut-print template; Automatic Discounts: saving rounded half up (tools must match), admin routes pointer.
- 2026-11-13: Pack prices are entered per unit (min_units and intervals). Shipping formulas render on the cart page, so a Liquid error breaks every add to cart. Uploader px_rates cards: upgrade uploader.js before raising a card's engine; Flat Prints (mode prints) is priced in uploader.js, not pricing.js.
- 2026-11-20: Extra Fees, minimum order: the amount lives in the fee formula (twice), not the checklist snippet; pointer to the light cart pop-up bypass.
- 2026-11-21: Automatic Discounts, Key rules: acts on the cart total only (line and page prices keep the full price), `auto_discounts` in `/v1/carts/_mine.json` only for applying discounts, formula history on the admin edit page, `regular_pricing` does not cover it, the Sale Prices extension (`px-sale`) and its one-cent rounding difference. Uploader Price Cards: every pricing mode ships in `pricing.js` the same release, with the three-step check including a till test.
- 2026-11-27: Automatic Discounts, Key rules: `line.price` is the line total; a promo code guard also blocks gift voucher redemptions. Test Orders: gift voucher amount from the face value variant, issued at fulfillment.
- 2026-12-11: What pricing formulas are: new § What is in scope, and what was removed — `website` is no longer a global in price functions (passed explicitly since the 29 Nov to 1 Dec batch-loading series), and a price formula is parsed once per process.
- 2026-12-11: Cut prints: per-copy variant price now verified in the cart. Extra Fees: formulas that break the cart (501/500), rush gate, fee output, test-first rule. Promo code percentage in cart Liquid and the per-product multiplier.
- 2026-12-21: Extra Fees, oversize surcharge: the product field `extra_charge` is charged only through an Extra Fee, in whole currency units; a summed, quantity-aware fee formula (not verified in a cart).
