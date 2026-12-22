# 31 — Fulfillment Engine

**Authority Scope:** Job ticket schema and generated file logic only.

_Last updated: 2026-12-21_

---

# 08 — Fulfillment Templates (Job Tickets)

Fulfillment Templates generate **job tickets** for external labs and systems. A "job ticket" is any machine-readable payload (JSON/XML/TXT) plus the produced artwork files that a fulfiller needs to manufacture and ship an order.

This document covers:
- A clean **Pixfizz Default Fulfillment JSON** that's safe to share with any integrator.
- How to map Pixfizz Liquid objects into that JSON (including **options/variants**).
- The three layers of a real integration: **asset generation**, **transport/auth**, and **payload schema**.
- Filename Template patterns and the operational settings that affect generated files.

---

## Mental model: the 3 layers

### 1) Asset generation (files)
Controls *what files exist* and *what they are named*.
Common settings you'll see in Admin:
- **Filename Template**
- **Single Page Output**
- **Multiple Cut Print Copies**
- **Color Profile** (often sRGB)
- **Enable Perfectly Clear** (image enhancement): the underlying billing fields for this were renamed from Perfectly Clear-specific naming to a generic "AI tokens" model as of 2026-07-30 (enhancement can now be billed against OpenAI/Gemini as well as Perfectly Clear). Exact new admin label not yet confirmed: treat "Perfectly Clear" references in admin as potentially stale until verified. Fulfillment settings now also carry **Enable Perfectly Clear Upscaling** (AI upscaling of low-resolution images at fulfillment): see § AI Upscaling at Fulfillment (Perfectly Clear).
- **Split By Orderline** (fan-out into multiple requests)

These settings affect:
- number of `generated_files`
- `file.type` values (e.g., `cover`, `pages1`, `pages2`)
- whether quantity is represented as **file duplication** vs **a numeric quantity field**
- whether one order generates **one request** vs **N requests** (one per orderline)

Two platform limits on rendered print PDFs:
- **Images are resampled to the DPI set in the template definition**, and there is no setting to switch the downsampling off. *Confirmed by Pixfizz, 2026-10-16.*
- **Output is RGB only, with no spot or PMS colors** (no `/Separation` or `/DeviceN`), so a named spot ink such as white or CutContour cannot come from the template renderer; a custom design tool's browser-built file can carry one. *Verified by reading source of a rendered PDF, 2026-10-14.* Detail: `19_XML_TEMPLATE_REFERENCE.md` § PDF Layers in Practice.

### 2) Transport + auth (delivery)
Controls *how the payload is delivered*:
- Hotfolder / shared drive (TXT manifests, file drops)
- HTTP API POST/PUT (JSON/XML payloads)

Auth commonly includes:
- Static headers (API keys, subscription keys)
- OAuth2 token retrieval + Bearer token injection

**Where the auth settings live on a Pixfizz destination.** A destination opened on the site-key path (`/site/<site>/superadmin/fulfillment_settings/<id>`) shows only the basic form: type, URL, content type, parameter name, fixed parameters, FTP and output defaults, with no header field. The same destination on the **global** path (`/site/-/superadmin/fulfillment_settings/<id>`) adds a *Danger Area (Only Pixfizz Staff Can See This)* with **HTTP Headers** (`fulfillment_setting[http_headers]`, one `Name: value` per line, for example `x-api-key: <key>`), HTTP token authentication with its token request, FTP SSL flags, FTP callback, Perfectly Clear settings and **Split By Orderline**. So static header auth is available, but only staff can set it, from the global path. A new destination (`/site/-/superadmin/fulfillment_settings/new`) takes only Code and Account; everything else is set on its edit page after creation. Platform-level. *Verified by query, 2026-11-04.*

> Keep transport/auth configuration separate from the payload schema. Don't bake auth into the JSON contract.

### 3) Payload schema (the job ticket)
The vendor-specific shape (JSON/XML/TXT).
Best practice is:
- Define a **canonical internal schema** (Pixfizz Default JSON).
- Build vendor adapters that map canonical → vendor payload.

---

## Fulfillment Code Resolution and Precedence

A fulfillment code routes an orderline to the correct fulfillment destination. The code can be set at more than one level, and the platform resolves them by priority:

- **Template-level fulfillment code (highest priority).** A fulfillment code set on an individual template overrides everything else, including location-based fulfillment codes. (Added June 2026.)
- **Location-based fulfillment code.** Applied when no template-level code is set.
- **Product-level fulfillment code.** The base `fulfillment_code` product attribute (see `50_SHOPPER_TEMPLATE_REFERENCE.md`) used where not overridden above. In the admin product form this is **Fulfillment Code** (`product[fulfillment]`), default "Website default".
- **Site default.** "Website default" resolves to the site setting `website[default_fulfillment]` (Settings → General). *Verified by query, 2026-10-14.*
- **A fulfillment destination is not enough: the site default must name it.** A site can have a working destination and still fail every order. When Settings > General > Default Fulfillment Code (`website[default_fulfillment]`, a plain text field) is blank and products sit on "Website default", confirming an order sets it to status E with the note "Error: No fulfillment code on product: <product name> / ERROR: Failed generating files". Fix: type the destination code into Default Fulfillment Code, then Force Refulfill the errored orders (the refulfill generated and delivered the files in seconds). Launch check: confirm one test order and read its status and notes. The order history page (`/admin/orders/<code>/history`) shows the Fulfillment log with the FTP host and folder, which proves the files reached the FTP account (see "A Destination Record Does Not Prove the FTP Account Exists"). *Verified live on a customer site, 2026-11-24.*
- **A fulfillment code is matched exactly, case included, and is typed by hand.** One wrong character raises no error: the order goes to whatever the code resolves to, or nowhere. After setting a code on a product (for example the OrderHub code), check that one test order arrives where expected. *Confirmed by Pixfizz, 2026-11-26.*
- **The resolved fulfillment code is not stored on the order: it is generated fresh on every fulfillment.** There is no historical record of which code an order actually used, so a later question like "which orders went to destination X" cannot be answered exactly if any site's codes or fulfillment settings changed in between. Two further limits when reconstructing this from logs: **the fulfillment log does not print the fulfillment code** (it records the webservice URL, so a log search has to go by destination URL), and **fulfillment logs only reach back to 8 September 2026**. For an exact answer, query the database by destination rather than searching the log. Platform-level (Pixfizz CMS). *Stated by the core developer, 10 Dec 2026, while reconstructing one destination's order list; a first log-based list was wrong and a database query gave the correct one.*
- **Raster / flattened PDF output is no longer a fulfillment option.** It existed previously and could be brought back if a lab genuinely needs it, but it is not currently selectable. A lab that needs flattened PDFs is handled downstream (OrderHub Desktop can raster) rather than at the Pixfizz fulfillment layer. Platform-level (Pixfizz CMS). *Stated by the core developer, 4 Dec 2026.*

Practical effect: if a template carries its own fulfillment code, that code wins regardless of location or product configuration. Set a template-level code only when you intend to override location/product routing.

**UI lock.** Once a fulfillment code is set on a template, the product-level fulfillment code field for products using that template is locked and cannot be changed from the product screen. This is the expected consequence of the precedence order above: the template code always wins, so editing the product-level value would have no effect. To change routing for such a product, edit (or clear) the code on the template. Added June/July 2026. What the lock looks like (*verified by query, 2026-10-20*): when the product's template has a fulfillment code, the product page shows **Fulfillment Code** as a disabled text input with the template's value, and the form has **no** `product[fulfillment]` field at all. When the template has none, the product gets the editable select `product[fulfillment]` with "Website default" first. So "product fulfillment blank, template fulfillment set" is the expected state, not a fault to fix per product: check the template before planning product-level fulfillment edits.

**Products published from another site's template.** The same rule decides what a lab product gets when it is published from a supplier's or template provider's template (Publish Products → Print on Demand, or a template consumer). The wizard's Product Attributes step shows it before anything is published: open `/site/<lab>/admin/manage_products/product_attributes?continue=1&template_id=<provider template>&print_themes=0` and read the Fulfillment Code row. A provider template with a fulfillment code gives a disabled row with that code, so the lab's orders route to the supplier and the product cannot be pointed at a QA destination. A provider template with none gives the editable select, pre-filled with the **provider product's** fulfillment code (null when the provider product has none too); change it there before publishing when a demo site should send to a QA destination. Platform-level. *Verified by query, 2026-10-19 and 2026-10-20.* See `16_PRODUCT_HIERARCHY.md` § Publishing Another Site's Template.

**Inherited products: the site default can beat the parent product's code.** On a site that inherits products from a parent site, when the site has **no child product** for a product, the site's default fulfillment code (`website[default_fulfillment]`) took precedence over the fulfillment code set on the parent's product, so orders routed to the site's own destination instead of the print-on-demand supplier code on the product. Fix per product: create the child product on the inheriting site, or set its code there. Orders placed before the fix need **Force Refulfill** on each order to reach the right destination. Check: when a product-level fulfillment change does not show on an inheriting site, look for a child product on that site first. Platform-level. *Verified, 2026-11-06 (staff confirmed cause and fix; two reports).*

**Moving one site off a shared destination:** create a new destination (Super Admin → Fulfillment → New: code and super account), copy the HTTP or FTP settings and templates, then switch that site's default. Other sites on the old destination are untouched. Several destinations can post to the same print-partner account; each keeps its **own barcode counter** (starting at 100000000000). *Verified by query, 2026-10-14.*

**Global fulfillment codes are internal-only (from 2026-10-12).** Fulfillment codes shared across sites, formerly called "public", are now called **global** and are listed only for omnipotent (super admin) users, so a site admin cannot switch a product or site to one. A code that is already selected is still added to the dropdown (2026-10-13), so existing assignments show. Reason: switching a global code self-service could mismatch supplier SKUs and print specs. New print-on-demand suppliers are routed with template-level fulfillment codes, with product or variant settings where supplier requirements differ. Platform-level. *Confirmed by Pixfizz (commit log and technical call), 2026-10-12 and 2026-10-13; not verified in admin.*

**Order fulfillment page lists every code (from 2026-10-22).** The order fulfillment page lists all fulfillment codes. Whether this includes global codes for a site admin is not stated. *Observed in release commits 2026-10-22; behavior not verified.*

**A print-on-demand supplier's order callback can update orders on any site (from 2026-10-22).** A supplier's order callback, hosted on the supplier's own Pixfizz site, was allowed to update orders on any site, not only on its own site. The change was made for one supplier; whether it is a general setting is not stated. *Observed in release commits 2026-10-22; behavior not verified.*

## Pixfizz Default Fulfillment JSON (vendor-neutral)

This is the "baseline contract" for Starter Pack v4.

**Key goals**
- Simple enough to share with any vendor.
- Expressive enough for most products (prints, books, merch).
- Options/variants included as `{ key, value }` pairs.
- Assets included as typed file descriptors.

### Schema: `pixfizz.fulfillment.default.v1`

```json
{
  "schema": "pixfizz.fulfillment.default.v1",
  "order": { "..." : "..." },
  "shipping": { "..." : "..." },
  "jobs": [ { "..." : "..." } ]
}
```

### Field semantics

#### `order`
Commercial + customer context:
- ids, status, timestamps
- totals (numeric)
- notes (order-level)

#### `shipping`
Delivery context:
- `method` is the storefront shipping method label/code
- `ship_to` is the destination address

> For **pickup/collection flows**, many integrations treat `order.address.is_public` as "pickup" (system/public address).

#### `jobs[]`
One producible unit per orderline.
- `job_id` should be stable and unique within the order.
- `quantity` is the commerce quantity (for cut prints use `cut_print_quantity`).
- `print_quantity` is the production quantity (can differ when "Multiple Cut Print Copies" is enabled).

#### `options[]`
A normalized list of template options + product variants:
```json
{ "key": "paper", "value": "lustre" }
```

Rules:
- Exclude `image_upload` / `file_upload` options.
- Exclude blanks.
- Prefer stable identifiers (`code`) when available; fall back to `name`.
- **Map the option codes of every template on the site.** Two templates on one site can use different option codes for the same choice (for example `cover_material` on one, `cover-paper` on another). A job ticket that reads `chosen_template_options` by one code set sends empty attributes for every product on the other template, silently. Before writing or reviewing a job ticket, list each template's option and value codes (`GET /site/<site>/admin/templates/<id>/options` with `Accept: application/json`) and map each one.
- **Never send an option value name raw.** Names can carry price notes ("310gsm +1.00"). Map value codes to the partner's exact text. Platform-level lesson. *Verified by query and render, 2026-10-15.*

#### `assets[]`
A normalized list of generated files:
- `type` (e.g. `cover`, `pages1`, `pages2`, `print`)
- `url`
- `filename`
- `pages` (best-effort; often `1` for cover, and project page count for interiors)

---

## Liquid mapping: Pixfizz Default Fulfillment JSON

Copy/paste template (Shopper + CMS environments). Uses **hard tabs** for indentation.

```liquid
{
	"schema": "pixfizz.fulfillment.default.v1",

	"order": {
		"order_id": "{{ order.code | escape_json }}",
		"external_order_id": "{{ order.id }}",
		"source": "pixfizz",
		"status": "confirmed",
		"ordered_at": "{{ order.confirmed_at }}",

		"customer": {
			"name": "{{ order.first_name | escape_json }} {{ order.last_name | escape_json }}",
			"email": "{{ order.email | escape_json }}",
			"phone": "{{ order.telephone | escape_json }}"
		},

		"totals": {
			"subtotal": {{ order.orderlines_total }},
			"shipping": {{ order.shipping }},
			"tax": {{ order.tax }},
			"discount": {{ order.discount }},
			"total": {{ order.total }},
			"currency": "{{ website.currency_code | escape_json }}"
		},

		"notes": "{{ order.notes | escape_json }}"
	},

	"shipping": {
		"method": "{{ order.shipping_method | escape_json }}",
		"ship_to": {
			"name": "{{ order.address.first_name | default: order.first_name | escape_json }} {{ order.address.last_name | default: order.last_name | escape_json }}",
			"address_1": "{{ order.address.street | escape_json }}",
			"address_2": "{{ order.address.street2 | escape_json }}",
			"city": "{{ order.address.city | escape_json }}",
			"region": "{{ order.address.region | escape_json }}",
			"postal_code": "{{ order.address.postcode | escape_json }}",
			"country_code": "{{ order.address.country.code | escape_json }}",
			"email": "{{ order.email | escape_json }}",
			"phone": "{{ order.address.telephone | default: order.telephone | escape_json }}"
		}
	},

	"jobs": [
		{%- for line in orderlines -%}
		{
			"job_id": "{{ order.code | escape_json }}-{{ forloop.index }}",
			"external_line_item_id": "{{ line.id }}",

			"product": {
				"name": "{{ line.product.name | escape_json }}",
				"code": "{{ line.product.code | escape_json }}",
				"category": "{{ line.product.category | escape_json }}"
			},

			"quantity": {% if line.is_cut_print %}{{ line.cut_print_quantity }}{% else %}{{ line.quantity }}{% endif %},
			"print_quantity": {% if line.is_cut_print %}{{ line.cut_print_quantity }}{% else %}{{ line.quantity }}{% endif %},

			"options": [
				{%- assign opt_first = true -%}

				{%- comment %} Template options {%- endcomment -%}
				{%- for opt in line.chosen_template_options -%}
					{%- if opt.template_option.type == "image_upload" or opt.template_option.type == "file_upload" or opt.value == blank -%}
					{%- else -%}
						{%- unless opt_first -%},{%- endunless -%}
						{ "key": "{{ opt.template_option.code | default: opt.template_option.name | escape_json }}", "value": "{{ opt.template_option_value.code | default: opt.value | escape_json }}" }
						{%- assign opt_first = false -%}
					{%- endif -%}
				{%- endfor -%}

				{%- comment %} Product variants {%- endcomment -%}
				{%- for v in line.chosen_variants -%}
					{%- if v.variant.type == "image_upload" or v.variant.type == "file_upload" or v.variant_value.name == blank -%}
					{%- else -%}
						{%- unless opt_first -%},{%- endunless -%}
						{ "key": "{{ v.variant.code | default: v.variant.name | escape_json }}", "value": "{{ v.variant_value.code | default: v.variant_value.name | escape_json }}" }
						{%- assign opt_first = false -%}
					{%- endif -%}
				{%- endfor -%}
			],

			"assets": [
				{%- for file in line.generated_files -%}
				{
					"type": "{{ file.type | escape_json }}",
					"url": "{{ file.url | escape_json }}",
					"filename": "{{ file.filename | escape_json }}",
					"pages": {% if file.type == 'cover' %}1{% elsif line.project and line.project.page_count %}{{ line.project.page_count }}{% else %}1{% endif %}
				}{% unless forloop.last %},{% endunless %}
				{%- endfor -%}
			]
		}{% unless forloop.last %},{% endunless %}
		{%- endfor -%}
	]
}
```

---

## Filename Templates (default vs customized)

Filename Templates control how output files are named (and optionally which folders they land in).

### Common variables
- `order.code`
- `order.last_name`
- `orderline.id`
- `orderline.barcode`
- `orderline.quantity`
- `print_quantity` (production quantity; may differ from orderline quantity)
- `page_output_name`
- `layer_output_name`
- `idx` (useful for uniqueness across multiple outputs)
- `format` (file extension)

### Operational guidance
- Ensure **uniqueness**: include `order.code` + `orderline.barcode` + `idx`.
- Avoid unsafe filename characters: strip/replace `|`, `/`, `\`, `:` and quotes.
- **Spaces from a customer field can stall the transfer.** A folder or filename template that prints a customer-entered value (for example `order.last_name`) can produce a folder or filename with a space or an illegal character, and the transfer to the destination stalls on it. Replace spaces in the template, for example `{{ order.last_name | replace: ' ', '_' }}`, and strip the characters above. Cause observed by Pixfizz support on a stuck order folder, fix *confirmed by Pixfizz, 2026-10-22.*
- Use folder routing sparingly (e.g., by category) when a lab watches many hotfolders.
- **Reverting to the default template flattens folders.** The output filename template controls folder structure. If a customized template that routes into product-category subfolders is reverted to the default, those category subfolders disappear and every file lands flat in the per-order folder. Re-check the template after any reset when a lab relies on category subfolders.
- **Cut print filenames use an index counter, not page numbers.** For cut print output, the page number is no longer included in the generated filename; an index counter (`idx`) is used instead to keep filenames unique across the set. If a lab previously relied on page numbers appearing in cut print filenames, expect the sequential `idx` value in that position now.

### Option choices in the file name (filename tags)
A filename template can run Liquid before the name (`assign` and `for` with whitespace-trimming tags `{%- -%}`), so the customer's option choices can be added to the file name. Pattern: a boolean custom field `filename_tag` on the variant type and on the template option type marks which choices to add; an optional text field `filename_code` on the variant value and template option value gives a short code. Loop `orderline.chosen_variants` and `orderline.chosen_template_options` (each item exposes `option_type` and `option_value`), and for every tagged type append `-<filename_code, or the value code when empty>`. Both custom fields need a definition per object on each site (`51_CUSTOM_FIELDS_REFERENCE.md`). A job JSON that writes `file.filename` follows any filename template change automatically. Template-level pattern on platform objects. *Tested in a python-liquid harness, 2026-10-27; not yet verified on a live order.*

- **Logic in an FTP destination's filename template is applied only when Pixfizz writes the file.** Filename tags built from option custom fields (`filename_tag`, `filename_code`) or prefixes from order flags are lost when the lab moves to the OrderHub HTTP destination: it sends the options as key and value pairs and uses its own file names (`45_ORDERHUB.md`).
- **Option-type and option-value custom fields never travel with the order line.** If a downstream system needs them, compute the result in the destination's Liquid and send it as a field of the job. Order custom flags (such as `option1`) do reach OrderHub. *Verified by reading both live destination templates, 2026-11-26.*

A fulfillment destination and its templates are edited under superadmin: `/site/<site>/superadmin/fulfillment_settings/<id>` and `.../templates/<template id>`; the `/edit` suffix answers 500. On 2026-10-27 the `/site/-/superadmin/...` form of the path returned an application error, while on 2026-10-14 and 2026-11-04 it worked (`18_ADMIN_NAVIGATION.md`). *Verified by query, 2026-10-27 and 2026-11-04.* **Prefer the global path `/site/-/superadmin/fulfillment_settings/<id>`:** only it shows the destination's staff-only *Danger Area* (HTTP Headers, token authentication, FTP SSL and callback flags, Perfectly Clear settings, Split By Orderline; § 2 *Transport + auth*). The site-key path shows the basic form only. Fall back to the site's own key when the global path errors, for anything outside the Danger Area. *Corrected 2026-11-09: this line previously said to use the site's own key in the path, which hides the Danger Area fields.*

### Example: adjusted filename template
A real-world example that routes into a category subfolder and forces PDF for a specific category:

```liquid
{{ orderline.product.category }}/{{ order.last_name }}_{{ page_output_name }}_{{ order.code }}_{{ orderline.product.category }}_{{ orderline.product.name | replace: "|" }}_{{ orderline.barcode }}_{{ idx }}{% if layer_output_name %}_{{ layer_output_name }}{% endif %}_Q{{ orderline.quantity }}.{% if orderline.product.category == 'MSP-Posters-Collage Prints' %}pdf{% else %}{{ format }}{% endif %}
```

> Note: Liquid `replace` normally takes two arguments: `replace: 'from', 'to'`. Sites often use this pattern to remove pipes from filenames; standardize your preferred sanitization approach per site.

---

## Provider patterns to expect (for adapters)

These patterns show up repeatedly across real integrations:

- **Barcode-first line IDs** (`line.barcode` is the primary key in payloads).
- **sold_to vs ship_to** split (billing identity vs delivery identity).
- **Customs value** blocks conditionally included by country.
- **Page count transforms** (e.g., "interior pages" excludes covers).
- **Component-level manufacturing** (per-file components with attributes like Paper/Finishing/Binding).
- **Pickup vs ship** driven by `order.address.is_public`.
- **Hotfolder manifests** that group by size/media/quantity and list file paths.

Keep the Pixfizz Default schema simple, then implement these as adapter-level transforms.

### Partner job tickets: four patterns from a wholesale print partner integration

From a wholesale print partner (folders and badge products) integration closed 2 Dec 2026. Each
point says what was verified and when. The patterns generalize to any partner whose ticket is
built from a shared fulfillment template.

- **An offset ink colour is read from inside the area, not from a design attribute.** For a
  two-colour product where the partner needs the accent ink named, send `print_process` set to
  `offset` plus `print_process_material_id` **in the area**. Reading it from a design attribute
  does not reach the partner. *Verified with a test order, 2026-08-14.*
- **Gate partner-specific blocks in a shared fulfillment template behind a SKU allow-list.** Hold
  the list on the partner's site (for example a `folder_skus` custom field) and wrap the
  partner-only blocks in a check against it, so tickets for every other product on the same
  shared template are untouched. *Verified with the same test order.*
- **Keep internal-only values out of a partner JSON with `skip_keys`.** Without it, internal
  references leak into the ticket: a `db:` asset reference (a logo file) and a hex colour both
  reached a partner payload before `skip_keys` was applied. Check a real generated ticket for
  `db:` and for raw hex values before going live. *Verified with the same test order.*
- **A production OAuth failure to a partner can be a mismatched token URL and scope pair.** The
  fix was to use the matching production pair rather than a non-production one. Date not recorded.

Known open on that integration, carried as **pending confirmation**: `item_parts` `"id"` comes
back empty (`""`) on folder and approved-badge orders, and setting a custom field
`item_parts_id` did not change it. Whether the partner needs that field populated is unconfirmed.

---

## JSON/XML/TXT formatting tips

- For JSON: use `escape_json` on strings; keep booleans as booleans and numbers as numbers.
- Avoid producing the string `"null"` when you mean JSON `null`.
- For XML: use `escape` (and CDATA where required by a provider).
- Validate the output (JSON validity, XML well-formedness) before sending to a provider.

---

## Worked Example — QR Code Element + Fulfillment Transformation (stationery client)

Source: a stationery client project, 2026-04-01. Concrete example of using a design element plus
a fulfillment transformation to inject a **per-order unique value** into the
production artwork at fulfillment time — without requiring the shopper to do
anything at design time.

### The pattern

1. **In the design tool** — a QR code design element is placed on the template.
   The element is tagged with a reference to the Shopify order line ID (a Liquid
   expression that evaluates to an empty placeholder in the design preview).
2. **At fulfillment time** — a fulfillment transformation detects the tagged
   element and **dynamically generates a unique QR code** on each production file,
   encoded with the real order line ID for that order.
3. **The shopper** never sees the QR code in the design tool preview. They see a
   normal card. The production file has the QR code embedded at the tagged
   location, ready for scanning in the fulfillment / delivery workflow.

### Why this matters

Before fulfillment transformations supported this pattern, injecting per-order
dynamic content (QR codes, barcodes, serial numbers, routing codes) required
either:

- Post-processing the generated PDF with an external script (extra moving parts,
  slower, hard to debug), or
- Generating the code in JavaScript inside the design tool (exposes the code to
  the shopper, who could remove or edit it).

The transformation approach is clean: the design template stays the same for
every customer, the shopper cannot tamper with the injected content, and the
logic lives in one well-defined place.

### When to reach for this pattern

Any time a customer order needs a **per-order dynamic production artefact** that
should not be editable by the shopper — QR codes for tracking, serialized
numbers, vendor routing codes, delivery confirmation codes, etc.

Use a tagged element in the design tool + a fulfillment transformation. Do not
embed the dynamic value in the design tool itself.

### Which accessor: chosen_variants, not chosen_template_options

Shopify identifiers (`shopify_product_id`, `shopify_variant_id`, `shopify_line_id`)
are stored on the orderline as **chosen_variants**, not `chosen_template_options`.
A fulfillment transformation or job ticket that reads them must use:

```liquid
{{ orderline.chosen_variants['shopify_line_id'].value }}
```

Reading them from `chosen_template_options` resolves to nothing, so the QR code
(or barcode, or any injected value) comes out blank with no error.

Diagnostic note: the admin orderline view lists every option under a single
generic "Options" label and does not distinguish variants from template options.
Confirm which bucket a value lives in by inspecting the product attribute
(Variants tab vs template Options tab) or by looping both collections in Liquid.

The `barcode_datauri` Liquid filter is a related but distinct capability — that
filter generates a barcode inline in Liquid-rendered templates (job tickets,
emails), whereas this pattern generates a per-order graphic on the production
artwork during fulfillment processing.

---

## Original Customer Files Are NOT Copied to FTP by Default

Original customer-uploaded files (photos, artwork) are **not** automatically copied to the FTP/hotfolder alongside generated production artwork. They require a separate `_additional_files.json` fulfillment template to be added to the fulfillment settings.

If a client asks "why aren't the originals on the FTP?", the answer is always: `_additional_files.json` is missing or not configured.

---

## `_additional_files.json` — Delivering Additional Files to FTP

The `_additional_files.json` fulfillment template controls which additional files are fetched and placed on the FTP/hotfolder **alongside** the generated production artwork. Use this for anything that needs to land on the FTP beyond the standard rendered files — PDF job tickets, user-uploaded artwork files, text manifests, etc.

The template outputs a single JSON array. Each entry specifies a `source` (where to get the file) and a `destination` (where to put it on the FTP).

### Source formats

`_additional_files.json` supports three `source` formats:

#### 1. Simple URL (string)

Fetch the file at this URL and deliver it directly:

```json
{
	"source": "https://example.com/path/to/file.pdf",
	"destination": "/Artwork/ORDER-123/file.pdf"
}
```

Use for: delivering user-uploaded files, fetching existing assets by URL.

#### 2. HTTP request (object with `url`, `method`, `headers`, `payload`)

Make an HTTP request (typically POST) and deliver the response as a file:

```json
{
	"source": {
		"url": "https://yoursite.pixfizz.com/custom/craftmypdf/pdfinvoice/12345.pdf",
		"method": "post",
		"headers": {"Content-Type": "application/json"},
		"payload": "{{ captured_json_body | strip | escape_json }}"
	},
	"destination": "/PDF Job Tickets/ORDER-123.pdf"
}
```

Use for: generating PDF job tickets or invoices via external API (e.g. CraftMyPDF), calling any web service that returns a file.

#### 3. Literal content (object with `content`)

Write literal string content directly as a file:

```json
{
	"source": { "content": "Order ORDER-123 ready for production" },
	"destination": "/Manifests/ORDER-123.txt"
}
```

Use for: simple text manifests, trigger files, status markers.

---

### Pattern 1: PDF Job Ticket via CraftMyPDF

This pattern generates a PDF invoice/job ticket by POSTing order data to a CraftMyPDF API endpoint. The resulting PDF lands on the FTP alongside the production artwork.

**How it works:**

1. A `{% capture %}` block builds the full JSON payload containing order details, customer info, shipping/pickup logic, line items, options, and generated filenames
2. The captured body is passed through `| strip | escape_json` (double-encoding — the JSON is itself embedded inside the outer `_additional_files.json` JSON)
3. The `source` object POSTs to the CraftMyPDF endpoint, which returns a rendered PDF
4. The PDF is delivered to the specified FTP destination path

**Template structure:**

```liquid
{% capture pdfinvoice_json_body %}
{
	"template_ID": "YOUR_CRAFTMYPDF_TEMPLATE_ID",
	"store_image_url": "https://{{ website.hostname }}/path/to/logo.svg",

	{%- comment %} Site-specific label strings go here {%- endcomment -%}
	"order_label": "Order",
	"customer_details_label": "Customer Details",
	"order_no_label": "Order #",
	"order_date_label": "Order Date",
	"order_delivery_method_label": "Delivery Method",
	"special_instructions_label": "Special Instructions",
	"order_sub_total_label": "Order Sub Total",
	"discount_total_label": "Discount",
	"shipping_total_label": "Shipping",
	"tax_total_label": "Tax",
	"total_label": "Total",
	"source_label": "Source",
	"orderline_description_label": "Description",
	"orderline_options_label": "Options",
	"orderline_qty_label": "QTY",
	"orderline_each_label": "Each",
	"orderline_total_label": "Total",

	{%- comment %} Standard order data — reusable across sites {%- endcomment -%}
	"pixfizz_order": "{{ order.code }}",
	"order_confirmed_date": "{{ order.confirmed_at | date: "%Y-%m-%d %H:%M" }}",
	"order_total": "{{ order.total | currency }}",
	"order_orderlines_total": "{{ order.orderlines_total | currency }}",
	"order_discount": "{{ order.discount | currency }}",
	"order_shipping_cost": "{{ order.shipping | currency }}",
	"order_tax": "{{ order.tax | currency }}",

	{%- comment %} Order code — use Shopify order number if available {%- endcomment -%}
	{%- if order.custom.shopify_order_number == blank %}
	"order_code": "{{ order.code }}",
	{%- else %}
	"order_code": "{{ order.custom.shopify_order_number }}",
	{%- endif %}

	{%- comment %} Pickup vs Ship logic {%- endcomment -%}
	{%- if order.address.is_public or order.custom.shopify_shipping_service == "" %}
	"flash_header": "Pick Up",
	"ship_to_label": "",
	"order_shipping_method": "Pick Up (in store)",
	"delivery_firstname": "",
	"delivery_lastname": "",
	"delivery_email": "",
	"delivery_address": "",
	{%- else %}
	"flash_header": "SHIP",
	"ship_to_label": "Ship to:",
	{%- if order.custom.shopify_shipping_service == blank %}
	"order_shipping_method": "{{ order.shipping_method | escape_json }}",
	{%- else %}
	"order_shipping_method": "{{ order.custom.shopify_shipping_service | escape_json }}",
	{%- endif %}
	"delivery_firstname": "{{ order.first_name | escape_json }}",
	"delivery_lastname": "{{ order.last_name | escape_json }}",
	"delivery_email": "{{ order.email | escape_json }}",
	"delivery_address": "{%- if order.address.street != blank %}{{ order.address.street | escape_json }}<br>{%- endif %}{%- if order.address.street2 != blank %}{{ order.address.street2 | escape_json }}<br>{%- endif %}{%- if order.address.city != blank %}{{ order.address.city | escape_json }}<br>{%- endif %}{%- if order.address.region != blank %}{{ order.address.region | escape_json }}<br>{%- endif %}{%- if order.address.postcode != blank %}{{ order.address.postcode | escape_json }}<br>{%- endif %}{%- if order.address.country.name != blank %}{{ order.address.country.name | escape_json }}{%- endif %}",
	{%- endif %}

	{%- comment %} Payment status {%- endcomment -%}
	{%- if order.payment_reference == blank %}
	"payment_status": "Payment Due",
	{%- else %}
	"payment_status": "Paid",
	{%- endif %}

	"source": "Pixfizz",
	"customer name": "{{ user.first_name | escape_json }} {{ user.last_name | escape_json }}",
	"customer_email": "{{ user.email }}",
	"email": "{{ order.email }}",
	"phone": "{{ order.telephone }}",
	"order_notes": "{{ order.user_notes | escape_json }}",

	{%- comment %} Rush fee extraction from extra_fees {%- endcomment -%}
	"rush_flash": "{% for fee in order.extra_fees %}{{ fee.name | replace: 'Rush Fee','RUSH' }}{% endfor %}",
	"rush_fee": "{% assign rush_fee = order.extra_fees | first %}{% if rush_fee and rush_fee.amount > 0 %}{{ rush_fee.amount | currency }}{% else %}{{ 0 | currency }}{% endif %}",

	"lines": [
		{%- for line in order.all_orderlines %}
		{
			"product_name": "{{ line.product.name | escape_json }}",
			"project_id": "{{ line.project.id }}",
			"product_code": "{{ line.product.code | escape_json }}",
			"qty": "{% unless line.is_cut_print %}{{ line.quantity }}{% else %}{{ line.cut_print_quantity }}{% endunless %}",
			"unitprice": "{% unless line.is_cut_print %}{{ line.unit_price | currency }}{% else %}{{ line.unit_price | divided_by: line.cut_print_quantity | currency }}{% endunless %}",
			"subtotal": "{{ line.price | currency }}",
			"options": "{%- for option in line.chosen_template_options %}
				{%- if option.template_option.type == "image_upload" or option.value == blank %}{%- else %}<b>{{ option.template_option.name | escape_json }}:</b> {{ option.value | escape_json }}<br>
				{%- endif %}
				{%- endfor %}
				{%- for option in line.chosen_variants %}
				{%- if option.variant.type == "image_upload" or option.value == blank %}{%- else %}<b>{{ option.variant.name | escape_json }}:</b> {{ option.value | escape_json }}<br>
				{%- endif %}
				{%- endfor %}",
			"files": "{%- for file in line.generated_files %}
				{%- if line.is_cut_print %}{%- else %}{{ file.filename }}<br>{%- endif %}
				{%- endfor %}"
		{%- unless forloop.last %}},{% endunless %}
		{%- endfor %}
	}
	]
}
{% endcapture %}
```

**Key implementation notes for the CraftMyPDF pattern:**

- The `template_ID` is a CraftMyPDF template identifier — each site gets its own branded template designed in the CraftMyPDF dashboard.
- `order.all_orderlines` is used inside the capture block (includes all lines for the complete job ticket), while `orderlines` is used in the outer file delivery loop.
- The `| strip | escape_json` on the captured body is critical — `strip` removes trailing whitespace from the capture, then `escape_json` escapes the entire JSON string so it can be embedded inside the outer JSON's `payload` field. This is a double-encoding pattern.
- Pickup vs Ship logic uses `order.address.is_public` — when `true`, the order is a collection/pickup (system address); when `false`, it's a delivery with a real shipping address.
- For Shopify sites, shipping service name comes from `order.custom.shopify_shipping_service`; for Full Pixfizz sites, from `order.shipping_method`.
- Payment status is inferred from `order.payment_reference` — blank means unpaid.
- Rush fee detection loops `order.extra_fees` and replaces "Rush Fee" text with "RUSH" for visual flagging on the printed job ticket.
- Cut print orderlines need special handling: quantity comes from `cut_print_quantity`, and unit price must be divided by `cut_print_quantity` to get the per-unit price.
- Preview image URLs can be constructed from `line.preview_url` with modified height parameters and a `share` query parameter using `line.project.share_code`.
- Label strings (e.g. `order_label`, `customer_details_label`) are site-specific and should be customized per deployment. For multilingual sites, translate these values.
- The `show_payment_status` field should be set to `"false"` for Shopify sites (payment is handled externally).
- The order summary PDF template with images and additional fees expects `customer_name` (underscore; the sample above writes `customer name`), `payment_status_label`, `show_payment_status`, `order_additional_fees` and `order_additional_fees_label`, `rush`, and per line `code`, `image`, `imageshow`, `pages`. Match the template's names exactly. When you change a PDF template that other sites use, clone it and change the clone. *Verified by reading the template, 2026-11-26.*

---

### Pattern 2: Delivering user-uploaded files (file_upload options/variants)

This pattern delivers files that end users uploaded via `file_upload` type template options or product variants. These are files the customer attached during the ordering process (e.g. a custom logo, a PDF of their own artwork, a photo for engraving).

**How it works:**

1. Loop through all `orderlines`
2. For each orderline, check both `chosen_template_options` and `chosen_variants`
3. If an option/variant has type `file_upload` and `uploaded_file.url` is not blank, add it to the array
4. The file is fetched from its Pixfizz-hosted URL and delivered to the FTP

**Template (standalone version — without a fixed first entry):**

```liquid
[
	{%- assign af_first = true -%}

	{%- for line in orderlines -%}

		{%- comment %} Template options — file_upload type {%- endcomment -%}
		{%- for opt in line.chosen_template_options -%}
			{%- if opt.template_option.type == "file_upload" and opt.uploaded_file.url != blank -%}
				{%- unless af_first -%},{%- endunless -%}
				{
					"source": "{{ opt.uploaded_file.url | escape_json }}",
					"destination": "/Artwork/{{ order.code | escape_json }}/Uploaded_Files/{{ forloop.parentloop.index }}-{{ opt.uploaded_file.filename | escape_json }}"
				}
				{%- assign af_first = false -%}
			{%- endif -%}
		{%- endfor -%}

		{%- comment %} Product variants — file_upload type {%- endcomment -%}
		{%- for v in line.chosen_variants -%}
			{%- if v.variant.type == "file_upload" and v.uploaded_file.url != blank -%}
				{%- unless af_first -%},{%- endunless -%}
				{
					"source": "{{ v.uploaded_file.url | escape_json }}",
					"destination": "/Artwork/{{ order.code | escape_json }}/Uploaded_Files/{{ forloop.parentloop.index }}-{{ v.uploaded_file.filename | escape_json }}"
				}
				{%- assign af_first = false -%}
			{%- endif -%}
		{%- endfor -%}

	{%- endfor -%}
]
```

**When combined with CraftMyPDF (or any fixed first entry):**

When a fixed entry always occupies position 1 in the array, the comma handling simplifies — hardcode the comma inside each conditional block rather than using a flag variable:

```liquid
[
	{
		"source": {
			"url": "https://{{ website.hostname }}/custom/craftmypdf/pdfinvoice/{{ order.id }}.pdf",
			"method": "post",
			"headers": {"Content-Type": "application/json"},
			"payload": "{{ pdfinvoice_json_body | strip | escape_json }}"
		},
		"destination": "/PDF Job Tickets/{{ order.code }}.pdf"
	}

	{%- for line in orderlines -%}

		{%- comment %} Template options — file_upload type {%- endcomment -%}
		{%- for opt in line.chosen_template_options -%}
			{%- if opt.template_option.type == "file_upload" and opt.uploaded_file.url != blank -%}
			,
				{
					"source": "{{ opt.uploaded_file.url | escape_json }}",
					"destination": "/Artwork/{{ order.code | escape_json }}/Uploaded_Files/{{ forloop.parentloop.index }}-{{ opt.uploaded_file.filename | escape_json }}"
				}
			{%- endif -%}
		{%- endfor -%}

		{%- comment %} Product variants — file_upload type {%- endcomment -%}
		{%- for v in line.chosen_variants -%}
			{%- if v.variant.type == "file_upload" and v.uploaded_file.url != blank -%}
			,
				{
					"source": "{{ v.uploaded_file.url | escape_json }}",
					"destination": "/Artwork/{{ order.code | escape_json }}/Uploaded_Files/{{ forloop.parentloop.index }}-{{ v.uploaded_file.filename | escape_json }}"
				}
			{%- endif -%}
		{%- endfor -%}

	{%- endfor -%}
]
```

---

### Key rules for `_additional_files.json`

- The entire template must output a **single `[...]` array**. Multiple arrays or objects outside the array is invalid JSON and will cause a silent parse error.
- When a fixed entry (e.g. a PDF job ticket) always occupies position 1, **hardcode the comma inside each conditional block** rather than using a flag variable. This avoids the leading-comma problem entirely.
- Do not use generic variable names like `needs_comma` — they can collide with variables set in other fulfillment templates rendered in the same context. Use a unique prefix (e.g. `af_first`) if a flag variable is needed.
- Use `uploaded_file.filename` (not the option code/name) in the destination path to **preserve the original file extension** (e.g. `.pdf`, `.psd`, `.ai`).
- Always use `order.code` as the default folder identifier — only use `order.custom.shopify_order_number` when explicitly required for a Shopify site.
- `order.all_orderlines` includes all orderlines (use inside payload capture blocks for complete data). `orderlines` is the standard loop variable in the fulfillment template context (use for file delivery).
- The double-encoding pattern (`capture` → `| strip` → `| escape_json`) is required when embedding a JSON payload inside another JSON structure. The `strip` removes trailing whitespace from the capture block; `escape_json` escapes the entire string for safe embedding.

---

### The trailing-comma failure — `forloop.last and forloop.parentloop.last`

This is the same rule as the one stated above, restated at the point where it actually
fails, because templates written before the rule existed are still live and still shipping
this pattern.

Any `_additional_files.json` that suppresses the comma like this:

```liquid
}{% unless forloop.last and forloop.parentloop.last %},{% endunless %}
```

emits **invalid JSON on any order whose final orderline produces zero project images**. The
inner loop never runs on that last line, so the last entry actually emitted belongs to an
earlier orderline, where `forloop.parentloop.last` is false — and it gets a comma. The output
ends `},\n]`.

**Operator-visible symptom:** the order goes to `Error` with

```
Failed generating files: unexpected token at ']'
```

**Reproduce it in thirty seconds:** open the order's Job Ticket view in admin and run
`JSON.parse` on the rendered textarea for each fulfillment template. The broken one returns
`Unexpected token ']'`; the others parse or are non-JSON by design. This localises the fault
to one template without touching the site.

**Failure condition, generally:** any order whose *final* orderline produces zero project
images. Every upload-tool line — business cards, stickers, gang sheets, document copies —
sitting last on a mixed order will do this. It is not order-specific and it will recur.

**The correct pattern is the uniquely-prefixed first-entry flag with the comma emitted
before each entry**, exactly as documented under Pattern 2 above. Restated because the
failing templates predate that rule and reading them does not reveal the fault — it only
appears on a particular mix of orderlines.

_Verified by reading source (the live template) and verified live (`JSON.parse` on the
rendered job ticket), 2026-09-09._

---

### The four source buckets a complete `_additional_files.json` must cover

`line.project.images` alone is **not** a complete delivery. A template that only loops
project images delivers nothing at all for a tool-driven product, because such products
typically have no project images and, where every `<set>` is `fulfillment="false"`, no
rendered production file either (see `19_XML_TEMPLATE_REFERENCE.md`). The orderline looks
complete in admin and production receives nothing.

A complete template covers four buckets:

| # | Bucket | Test |
|---|---|---|
| 1 | The customer's own photos | `line.project.images` |
| 2 | The print file generated by a custom design tool | the tool's output option code, `opt.uploaded_file.url != blank` |
| 3 | `file_upload` template options | `opt.template_option.type == "file_upload" and opt.uploaded_file.url != blank` |
| 4 | `file_upload` variants | `v.variant.type == "file_upload" and v.uploaded_file.url != blank` |

```liquid
[
{%- assign af_first = true -%}
{%- assign af_exclude = 'bc_preview' | split: ',' -%}

{%- for line in orderlines -%}

	{%- comment %} 1. Project images {%- endcomment -%}
	{%- for image in line.project.images -%}
		{%- unless af_first -%},{%- endunless -%}
		{
			"source": "{{ image.url | escape_json }}",
			"destination": "{{ order.code }}_{{ line.id }}/original-files/{{ forloop.index }}-{{ image.filename | escape_json }}"
		}
		{%- assign af_first = false -%}
	{%- endfor -%}

	{%- comment %} 2. Print file generated by a custom design tool {%- endcomment -%}
	{%- for opt in line.chosen_template_options -%}
		{%- if opt.template_option.code == 'bc_print_front' and opt.uploaded_file.url != blank -%}
			{%- unless af_first -%},{%- endunless -%}
			{
				"source": "{{ opt.uploaded_file.url | escape_json }}",
				"destination": "{{ order.code }}/{{ line.product.code | escape_json }}.{{ order.code }}.Q{{ line.quantity }}.{{ line.barcode }}_design.pdf"
			}
			{%- assign af_first = false -%}
		{%- endif -%}
	{%- endfor -%}

	{%- comment %} 3. Uploaded files on template options {%- endcomment -%}
	{%- for opt in line.chosen_template_options -%}
		{%- if opt.template_option.type == "file_upload" and opt.uploaded_file.url != blank and opt.template_option.code != 'bc_print_front' -%}
			{%- unless af_exclude contains opt.template_option.code -%}
				{%- unless af_first -%},{%- endunless -%}
				{
					"source": "{{ opt.uploaded_file.url | escape_json }}",
					"destination": "{{ order.code }}_{{ line.id }}/original-files/{{ opt.uploaded_file.filename | escape_json }}"
				}
				{%- assign af_first = false -%}
			{%- endunless -%}
		{%- endif -%}
	{%- endfor -%}

	{%- comment %} 4. Uploaded files on variants {%- endcomment -%}
	{%- for v in line.chosen_variants -%}
		{%- if v.variant.type == "file_upload" and v.uploaded_file.url != blank -%}
			{%- unless af_first -%},{%- endunless -%}
			{
				"source": "{{ v.uploaded_file.url | escape_json }}",
				"destination": "{{ order.code }}_{{ line.id }}/original-files/{{ v.uploaded_file.filename | escape_json }}"
			}
			{%- assign af_first = false -%}
		{%- endif -%}
	{%- endfor -%}

{%- endfor -%}
]
```

Three things to carry from that shape:

- **`af_exclude` keeps cart thumbnails off the FTP.** A tool that writes a preview raster into
  a `file_upload` option will otherwise ship that raster to production alongside the real
  artwork. Once the tool's own print file is live and proven, extend the exclusion list to the
  customer's raw uploads too, so originals stop travelling in the production package. That is
  a one-line edit, not a rewrite.
- **Bucket 2 is inert until the option exists.** A site where the tool's output option has not
  been created skips it silently — which is exactly why the work can look done when it is not.
- **Destination conventions:** production files go to the **order code directory**; originals
  go to `<order code>_<line id>/original-files/`. **The exact production destination filename
  above is a proposal, not verified** — it is shaped like the destination's own filename
  template, but what a given lab's press or OrderHub picks up has to be confirmed per site.

_Verified by reading source and verified live (delivered file measured on a real order),
2026-09-09; destination filename not verified._

---

### FTP Path Prefix: `originals/` vs `/originals/`

The path prefix in a fulfillment filename or directory template determines where files land on the FTP server **relative to the order folder**:

- `originals/` — places files in a subfolder **inside** the order folder (e.g. `/ORDERFOLDER/originals/filename.jpg`)
- `/originals/` — places files in the **root** of the FTP server under `originals/`, outside the order folder hierarchy

This distinction is silent — both are valid syntax and neither produces an error. Wrong choice results in files landing in an unexpected location.

**Both the main fulfillment template AND the `_additional_files.json` template must be updated** when changing path structure. Updating only one will produce inconsistent delivery — production files in one place, original files in another.

### Job Tickets Folder Naming Consistency

When FTP routing uses a `Job Tickets` folder (e.g. to deliver PDF job tickets alongside production files), the **folder name must be consistent** across all sites and fulfillment templates in the same FTP setup.

A mismatch (e.g. `Job Tickets` on one site, `job-tickets` on another) causes routing to fail silently — the FTP receives the file but the production system cannot find it.

Establish a naming convention at the start of each FTP integration and apply it identically to every template that writes to that folder.

---

## Routing One Customer Group's Files Separately

- **Same destination, separate folder.** Flag the customer (for example a user custom field `category` set to `B2B`) and use an order-level flag such as `order.is_priority` in the filename or directory template to write their files to a subfolder on the same FTP account. The same user field can drive Liquid conditionals on the storefront. A single shared flag sends every flagged customer to **one** folder; separating several B2B customers needs a fulfillment code each or more logic. *Stated on a client call, 2026-09-22.*
- **Fully separate destination.** Create a dedicated fulfillment code (its own FTP server, credentials and filename template) and assign it to the products concerned (see § Fulfillment Code Resolution and Precedence). A new fulfillment code can take from a few minutes to about 30 minutes to become active. *Stated on a client call, 2026-09-22.*

## Custom Tool Print Files — Name the Option, Not a List

In `_additional_files.json` and the filename template, identify a custom tool's print-file options by a **token in the option code**, not by a maintained list of codes: a print-file option's code contains `_print_` (`bc_print_front`, `stk_print_sheet`), and a cart-thumbnail-only option's code contains `preview`. A new tool then needs no edit to the fulfillment template. The document and booklet uploaders (`du_file`, `bu_file`) do not follow the convention yet and must be special-cased until they are renamed. `_additional_files.json` and the main filename template must describe the same destination path and be edited as a pair. *File-verified with python-liquid, not yet verified on a live order.*

**Exception: a tool whose piece count can shrink.** Saving an empty `px-file-upload` from the project edit page does **not** remove the stored file: a project edited from 9 pieces to 8 kept its old 9th print file on the option, while the tool's spec said 8. For such a tool, never send "every `_print_` option that has a file". Drive the file list from the tool's own spec option (piece count and piece keys in `px_spec`) so a leftover file is ignored. The same applies to the custom tool bucket of `_additional_files.json`. Platform-level finding. *Verified by query, 2026-10-16.*

The standard files of 3 to 4 Oct (file-verified only) handle the old tool codes with a legacy
list, and every tool moves to the generic `px_` codes: see the next section.

## Custom Tool Fulfillment Standard (3 to 4 Oct 2026)

One standard for how every custom design tool hands production files to fulfillment, so an
order mixing a sticker, a brochure, business cards and a photo print goes out correctly on any
site, whatever its route. Decided by Pixfizz, 3 and 4 Oct 2026. Live Finish and preview-only
extensions are out of scope: they make no production file.

**Status: file-verified only.** The three standard files were rendered with python-liquid
(below). They are not installed on any client site and **no live order has gone through
them**. The next step is a baseline mixed order (photo, business cards, sticker, document)
into a Pixfizz test destination, with the FTP listing read to see where files land.

### The tool side

Every tool writes the same generic codes on file-upload template options: `px_print_file`
(production file), `px_print_<part>` for a second production file on the same line
(`px_print_cut`, `px_print_cover`), `px_preview` (cart thumbnail), and a text option `px_spec`
(job record, `key=value; key=value`, starting `tool=<prefix>; v=<version>;`). Customer
originals keep any other code. Every set in the template XML is `fulfillment="false"`, so the
`px_print_` option is the only production source. The full contract and the retirement of the
old per-tool codes are in `26_CUSTOM_DESIGN_TOOLS.md` § 3.

- **A tool on a design product hands off through the project, not `px_print_file`.** A design product's page posts `form#project_create` to `/v1/books` (*verified by query on a lab site, 2026-11-01*), so the order is a project of that design and production gets the design render. A tool that writes `px_print_file` on a design product still creates the project, so the order would also send the design render with an empty photo slot next to the print file. Use the project route instead (photo uploaded to the project gallery, placed in the design's photo element, project saved, then `POST /cart/add_print_product`); see `26_CUSTOM_DESIGN_TOOLS.md` § The fulfillment contract, item 8. `px_print_file` stays the route for static products and flat-file tools. Template-level. *Not verified (decision proposed 2026-11-01, awaiting confirmation).*

### One token rule in every route

| Code contains | Meaning | FTP | OrderHub Desktop | HTTP push |
|---|---|---|---|---|
| `_print_` | production file | `artwork/<order code>/` | the line folder | `production_files` |
| `preview` | cart thumbnail | not written | not written | `preview` |
| neither (a file upload) | customer original | `artwork/<order code>/original-files/` | line folder `original-files/` | `original_files` |

`<part>` is whatever follows `_print_` (`px_print_file` gives `file`, `px_print_cut` gives
`cut`). The extension comes from the uploaded file name (pdf, png, jpg, jpeg, tif, tiff) and
falls back to pdf. Both template options and variants are read. **A new tool needs no site
change**, because the files key on `_print_` and `preview` only. All three files use the
`af_first` comma pattern (the separator goes before an entry, see § The trailing-comma
failure).

### One file set per route, chosen once per site

| Route | Install as |
|---|---|
| FTP | template `_additional_files`, extension `json` |
| OrderHub Desktop | templates `_additional_files` and `%order_code%`, both extension `json`, **always edited as a pair** |
| HTTP push | template body of an HTTP destination, content type `application/json` |

Template settings: `_additional_files` with Description in Dir on and Skip if empty off;
`%order_code%` with a blank file name, Description in Dir on and Skip if empty off. Fulfillment
templates are edited in Super Admin; every customer company has at least one person with Super
Admin access to its own destinations and templates (confirmed by Pixfizz, 5 Oct).

**Checking these settings by script or by eye** (platform-level, Super Admin fulfillment templates; *verified by query, 2026-11-01 and 2026-11-06*):
- **Description in Dir has a hidden `0` input before the checkbox.** `querySelector('input[name$="job_description_in_dir]"]')` returns the hidden `0` first and reads every template as unticked. Read the `type=checkbox` input, or the raw `checked="checked"` attribute.
- **Use the destination's template list as the check.** With Description in Dir unticked, the list shows the template as `%order_code%.<ext>` even when its File name holds `_additional_files`; ticked, it shows `_additional_files.json`.
- **Read a template body from the page's `const content = "..."` literal.** `/site/<site>/superadmin/fulfillment_settings/<destination>/templates/<id>` renders the body in an Ace editor, and the stored body is in the page HTML as a JSON-style string: fetch the page, find `const content = `, `JSON.parse` the literal. Do **not** call `ace.edit(element)` on the existing editor element to read it: that builds a second editor from the element's text and returns the body mixed with the page's own text (title, gutter line numbers), which looks like a corrupted template although nothing is saved. `snippet_url` in the page parameters is the snippets endpoint, not the body. Use the same literal to copy a template to another destination.
- Bodies read back with CRLF line ends: normalize before comparing or hashing.
- FTP host and password sit on the destination page, not on the template pages; a body check only needs the template pages.

**FTP names** (decided by Pixfizz, 3 and 4 Oct):
- Production: `artwork/<order code>/<order code>_<line barcode>_Q<qty>_<product code>_<part>.<ext>`
- Customer original: `artwork/<order code>/original-files/<line barcode>_<option code>_<original filename>`
- Project photo: `artwork/<order code>/original-files/<line barcode>_<n>-<filename>` (the index
  keeps two same-named phone photos apart)
- No line id in any folder. Cart previews go nowhere. The root `artwork` is one variable,
  `af_root`, at the top of the file. A leading slash on `af_root` starts at the FTP root; none
  stays inside the destination folder. Which one a site needs is **not verified** until the
  baseline test shows where `artwork/` lands.

**OrderHub Desktop names** (line-id layout, following how the platform names its own files for
the same line, verified by query):
- Production: `<order code>_<line id>/<order code>_<line id>_Q<qty>_<part>.<ext>`
- Original: `<order code>_<line id>/original-files/<option code>-<original filename>`
- Photo: `<order code>_<line id>/original-files/<n>-<filename>`
- The production path expression is the same text in `_additional_files.json` (destination)
  and `order_code.json` (`filename`); the test harness asserts it byte for byte. Sites on
  OrderHub Desktop today write tool production files to
  `<order>/<product>.<order>.Q<qty>.<barcode>_design.pdf`, so moving a live site to the new
  path means replacing **both** of its templates together.

**HTTP push payload:** per order `order`, then `lines[]`. Per line: `id`, `barcode`,
`product_code`, `quantity`, `production_files[]` (each `source`, `part`, `filename`, `url`,
`quantity`), `original_files[]`, `preview`, and `spec` (the `_spec` text split into keys; `;`
or `; ` separators). Platform-rendered files appear in `production_files` with
`source: generated` and the file name only. **Not verified** on a live HTTP order: `opt.value`
as the text of a template option, and any URL property on a generated file; if either is
missing, `spec` comes out empty and generated files carry no URL.

**One cart line can become many supplier items.** A supplier that needs one item per printed
piece does not force one cart line per piece. The HTTP template loops the line's `px_print_`
file options and emits one item per file, each with its own id suffix, item code and image;
the customer keeps one line to edit as a whole. The per-piece supplier code rides in the
tool's `px_spec` (`p01=<code>; p02=<code>`), written from mount arguments, so the codes travel
with the template and the fulfillment file needs no product map. Use a separator-before-entry
flag rather than `forloop.last`, because a line can emit zero, one or many items. *File-verified
only (python-liquid, 10 shapes, mutants fail as expected), 2026-10-06; no live order.*

**OrderHub (cloud)** is answered as FTP: it reads the store's normal FTP route and needs no
file pair of its own. *Unconfirmed: confirmed by Pixfizz, 5 Oct, not tested; the baseline test
should include one OrderHub (cloud) site.*

### Old codes: the legacy list

`af_legacy` (FTP and OrderHub additional files), `oh_legacy` (OrderHub job file) and
`http_legacy` are empty in the standard. On a site that still has an old tool code, fill the
same `code:part` list in every file for that site, for example
`du_file:file,bu_file:file,sticker_artwork:file,sticker_cutfile:cut,gangup_artwork:file,gangup_cutfile:cut`.
Remove a pair when that site's templates have been updated to the `px_` codes. **Without the
list an old code is treated as a customer original** and no production file is written for
that line (harness shape 12).

### What the standard fixes over the earlier live files

1. A tool print option without `_print_` (`du_file`, `bu_file`, `sticker_artwork`,
   `gangup_artwork` and similar) no longer falls into originals once it is in the legacy list.
2. Two print options on one line no longer overwrite each other: the part is in the name.
3. A PNG print file (Gang Up) keeps its extension.
4. Production files on **variants** are read, which the earlier generic file did not do.
5. Order code, barcode and option codes are escaped in destinations.
6. Quoted or backslashed file names stay valid JSON in every file.

### How it was tested (python-liquid harness)

All four templates were rendered for 13 order shapes and every output run through
`json.loads`: 0 failures. Shapes: photo prints only; tool only with no generated files;
photo line then tool line; cut print with quantity per file; empty line; two `_print_`
options on one line (two distinct names); a file upload on a variant; artwork attached with
no print file yet (no production entry); adversarial (nil template option, nil project, blank
URL, quote and backslash in file names, product code and order code); a mixed order on `px_`
codes (nothing duplicated, no preview written, the OrderHub pair agrees); the same product
twice on one order with the same uploaded file name (two distinct names via the line
barcode); old codes with the legacy list set; the same order with the list empty. Invariants
asserted on every shape: no duplicate destination; every FTP production path is exactly
`artwork/<order>/<file>`; every FTP original starts with a line barcode; every OrderHub tool
file name is an additional-files destination.

**Engine caveat:** python-liquid treats `nil != blank` as true and Ruby Liquid does not. The
files avoid the difference for upload URLs by assigning `url | default: ''` and comparing to
`''`. The `lab_size` / `size` / `"None"` cascade copied from the earlier live file renders
`""` in the harness where the platform renders `None` (not verified on the platform).

### Not covered by these files

- **The platform's own rendered files** (photo prints, books) are named by the destination's
  file name template and directory template, not by these files. For the FTP route to put
  photo files in `artwork/<order code>/` too, the destination needs `directory_template` set
  to `{{ order.code }}` and a flat file name template carrying the line barcode. Whether
  `_additional_files.json` destinations resolve against the same base as `directory_template`
  is **not verified**. Destination settings are Super Admin changes per site.
- JSON preflight records kept in file-upload options (`bc_preflight`, `pu_preflight`) are
  neither a print file nor a preview, so they land in `original-files/`. Harmless.

### Rolling it out

Per site, one at a time: the site's fulfillment files first (standard file set for its route,
legacy list filled from its live template codes), one test order with a tool line, then that
site's tool templates move to the `px_` codes with the bulk updater and the legacy pairs come
out. Sites on OrderHub Desktop move to the line-id path with both templates replaced together.
A one-time, per-store setup wizard in myPixfizz (route, paste current files, updated files with
a plain diff, paste back, test order) is at prototype stage; it must not reach customers before
the baseline test passes, and every comment in the standard files must read as customer-facing
text first.

## Where No Production File Is Rendered At All

Where **every** `<set>` in a template definition carries `fulfillment="false"`, the platform
renders no production artwork for that orderline. This is the normal shape for a product
whose print file is built by a custom browser tool. Everything production receives for such a
line therefore travels through `_additional_files.json` — there is no rendered file to fall
back on.

Full detail, with a real definition, in `19_XML_TEMPLATE_REFERENCE.md` under "Sets With No
Fulfillment Output".

_Verified by reading source, 2026-09-09._

**The global OrderHub HTTP destination sends both.** For each line it sends the platform's renders
(`generated_files`) and the uploaded print files. A custom tool template whose XML still has a set
with `fulfillment="true"` therefore delivers a blank render beside the real print file. Keep every
set of a custom tool template at `fulfillment="false"`. Platform-level. *Verified by reading source,
2026-11-24.*

---

## AI Upscaling at Fulfillment (Perfectly Clear)

From October 2026, images that would print below the target resolution can be enlarged with Perfectly Clear AI upscaling when the order is fulfilled. Platform-level. *Confirmed by Pixfizz (New Feature: Automatic AI image upscaling at fulfillment time), October 2026.*

**Settings** (fulfillment settings, visible to omnipotent (Pixfizz staff) users only):

| Setting | Behavior |
|---|---|
| **Enable Perfectly Clear** | Prerequisite. Must be checked. |
| **Enable Perfectly Clear Script** | Optional Liquid script. When filled, it must return `true` for the order, or nothing is processed. |
| **Enable Perfectly Clear Upscaling** | Liquid script that returns `true` for orders to upscale. Plain `true` upscales every order. |
| **Perfectly Clear Upscaling DPI** | Optional target DPI. Defaults to the template's output DPI (`dpi` on the definition). |
| **Perfectly Clear Preset Name** | `none` switches off color correction while still upscaling. |

**Per-template override.** The template definition can switch upscaling on or off for one template and set its own target: `output-perfectly-clear-upscale="true|false"` and `output-perfectly-clear-upscale-dpi="300"`. Perfectly Clear itself must still be enabled in the fulfillment settings. See `19_XML_TEMPLATE_REFERENCE.md` § `<definition>` Attributes.

**Limits.** When the target DPI would need more than Perfectly Clear's maximum output size or scale, the image is upscaled as far as Perfectly Clear allows. Release commits (19 to 21 Oct) also say images are not upscaled more than 10x their original size, resolution checks were fixed for zoomed images, project pages link to the Perfectly Clear processed images, and the `order` Liquid variable was fixed in Perfectly Clear scripts. *Observed in release commits 2026-10-19 to 2026-10-21; behavior not verified.*

**Billing.** Upscaling is usage-based and consumes AI tokens per image by output size: see commercial terms. No rates are recorded here.

How this relates to the earlier rename of the billing flag to **Enable AI Tokens** (Super Admin, `18_ADMIN_NAVIGATION.md` § AI Tokens) is not confirmed: the developer's 2026-10 note names the fulfillment prerequisite **Enable Perfectly Clear**.

---

## FTP Drop Retention — Files Are Auto-Deleted After a Week

Files left on the Pixfizz FTP drop are **automatically deleted after a week**.

Consequence worth designing around: a multi-location workflow can copy files to all
locations and simply leave them, rather than building retrieve-and-delete logic and carrying
the risk of deleting a file a second location has not collected yet.

_Confirmed by Pixfizz, 2026-09-09 (stated, not independently verified by test)._

---

## Custom Tools Should Fail Open, and Record Why

A custom design tool whose output option does not exist on the product should **not** error.
The established behaviour is:

1. Write no print file.
2. Attach the customer's original file unchanged, exactly as a passthrough product would.
3. **Record the reason in a preflight record** — e.g. `production.fallback_reason` inside the
   tool's own preflight/state option.

Nothing is broken and nothing is normalised. That is the right trade — an unconfigured
product still takes orders — but it is also precisely why the install can look complete when
a step was skipped. The order carries the tool's options, a proof and an acknowledgement, and
no print file, and nothing in admin flags the difference.

**Diagnostic:** when a tool-driven product is delivering the customer's raw file rather than
a normalised one, read the fallback reason on the orderline before re-reading any code. It
names the missing step.

_Verified by reading source and verified live on a real order, 2026-09-09._

---

## `project.page_count` and Pricing

The `pages` value emitted in the job ticket above falls back to `line.project.page_count`.
On an **upload-driven design product** — one where the customer never opens the editor — the
project keeps the template's default page count, so `project.page_count` describes the
template, not the uploaded document.

The fulfillment consequence is that a job ticket built on it reports the wrong extent. The
pricing consequence is now recorded in `30_PRICING_ENGINE.md`: a page-count pricing formula
on such a product prices the template default, not the book the customer uploaded. Take the
page count from an explicit source the tool writes, never from `project.page_count`.

_Verified by reading source, 2026-09-09._

---

## A Destination Record Does Not Prove the FTP Account Exists

A fulfillment destination (`/site/<site>/superadmin/fulfillment_settings/<id>`) can hold an FTP host, user and password while the FTP account itself was never created on the Pixfizz FTP server. Nothing in admin shows it. At setup, log in with the stored credentials, then prove the route with a test order. Platform-level. *Verified 2026-11-10.*

## Server-Side PDF Color Conversion: Ghostscript Keeps Spot Colors

For any server-side PDF color conversion (preflight of a customer's print PDF). *Verified on Ghostscript 10.02.1 with a designer's InDesign PDF carrying two PANTONE spots, 2026-11-20.*

- `-sDEVICE=pdfwrite -sColorConversionStrategy=CMYK` converts RGB and CalRGB to CMYK and converts the spot's alternate space, but the Separation itself survives: the spot plate still prints. `-dPreserveSeparation=false -dPreserveDeviceN=false` did not change that.
- Routing through `ps2write` removes the spots but rasterizes the whole page (no vector text, Trim and Bleed lost). Do not use it for print.
- `-sColorConversionStrategy=Gray` works for 4C to 1C: K plate only, text stays vector, Trim and Bleed kept.
- Check results with `-sDEVICE=tiffsep` (one TIFF per plate) and measure ink inside the trim. `-sDEVICE=inkcov` folds spots into CMYK and hides them.
- A Photoshop `.csf` color settings file can contain a full ICC profile: find the `acsp` signature; the profile starts 36 bytes earlier and its size is in its first 4 bytes.
- Real spot-to-process conversion needs a preflight engine (callas pdfToolbox, Enfocus PitStop Server) or the press RIP.

## Advertek Phoenix API (v2): Field Limits

Print-on-demand partner integration (Advertek, Phoenix API v2), the global Advertek destination, site-agnostic. *Verified from a live staging error, 2026-11-20, unless marked.*

- `items[].customer_item_number` has a maximum of 20 characters; a product slug such as `11x85-layflat-photo-cover` (25) is rejected. The field is optional (*stated by the partner, Apr 2025*) and prints on labels and packing lists.
- `items[].product_code` must exist on the Phoenix environment being called. Staging only has the SKUs the partner added by hand, so "invalid" there means not set up on staging, even when the code matches the partner's price list.
- `ship_to.company` must be JSON `null` when empty, not the string `"null"`, which would print on the label.
- Asset types are `page` (singular) and `cover`; leather cover books are sent without a cover file.
- Endpoints: separate staging and production order endpoints (`/api/v2/orders`); hostnames are in the partner's API documentation. Basic auth; production usernames are per customer account.
- Price list page ranges: layflat 22 to 40 pages, Classic Image Wrap 22 to 50. Check page count rules before sending.

## Findings 2026-12 (file URLs, HTTP destinations, SKUs)

- **`/fz/` file URLs are signed per host, even between a site's own two hosts.** In fulfillment templates `item.uploaded_file.url` is issued on the site's primary (live) hostname, while `line.generated_files` `file.url` is issued on `<sub>.pixfizz.com`. The segment after `/fz/` is signed for the host: swapping the host to the site's own `.pixfizz.com` subdomain returns 403 "invalid security key". A host rewrite in Liquid is never a fix. Consequence: an HTTP receiver that only accepts `*.pixfizz.com` URLs rejects every uploaded print file on sites with a custom domain. *Verified by query, 2026-12-02.*
- **An HTTP destination can POST a raw JSON body** (the rendered template, no files) with a custom `Authorization` header, so a print partner's order API can be called directly, with the partner downloading the files from the URLs in the body. *Confirmed by Pixfizz, 2026-12-11.*
- **There is no `line.sku` in fulfillment Liquid.** A ticket that reads it gets blank and falls back to whatever default it prints. Read a SKU from a template or product custom field instead (for example `product_sku`). *Verified by reading the template against `50_LIQUID_REFERENCE.md`, 2026-12-08.*
- **White borders on cut prints.** Pixfizz does not add a white border on its own. A border option changes the production file only through an element substitution, and a substitution that swaps the layout changes `layout_id` and resets the crop. Two working routes: a per-page smaller image frame, which carries into the production file (`19_XML_TEMPLATE_REFERENCE.md` § Drawing Order), or a border applied by the lab's own print driver from an order-line value (`17_DESIGN_TOOL.md` § Known issue: element substitutions on the photo prints interface). The Shopper photo prints flow stores the border choice as a template option (key `border`, value `full` = no border), not as a variant, so production routing for borders keys on that template option. *Verified by query and by reading production files, 2026-12-14.*

## Changelog
- 2026-04-10: Initial content from platform documentation export.
- 2026-05-21: Restructured _additional_files.json section — documented three source formats (simple URL, HTTP request object, literal content), added full CraftMyPDF PDF job ticket worked example with capture block and implementation notes, separated file_upload delivery as distinct Pattern 2 with standalone and combined versions, added double-encoding and orderlines scope rules.
- 2026-06-01: Added chosen_variants accessor note to the QR Code worked example.
- 2026-06-30: Documented fulfillment code resolution/precedence — template-level codes (added June 2026) have highest priority and override location-based codes.
- 2026-07-04: Noted that reverting the output filename template to default flattens product-category subfolders (files land flat in the per-order folder).
- 2026-07-11: Documented UI lock — the product-level fulfillment code field is locked when the template carries its own fulfillment code (extends the code resolution/precedence note).
- 2026-07-11: Noted cut print filenames now use an index counter (`idx`) instead of page numbers for uniqueness.
- 2026-07-31: Renamed "Enable Perfectly Clear" billing field to "Enable AI Tokens" — confirms shift from Perfectly Clear-specific billing to a generic AI token model (OpenAI/Gemini).
- 2026-09-09: Restated the trailing-comma rule at its point of failure — a `_additional_files.json` suppressing the comma with `forloop.last and forloop.parentloop.last` emits invalid JSON on any order whose final orderline has zero project images, surfacing as `Failed generating files: unexpected token at ']'` and reproducible with `JSON.parse` on the rendered job ticket. Added the four source buckets a complete template must cover (project images, the tool's generated print file, `file_upload` options, `file_upload` variants), the exclusion-list pattern for keeping cart thumbnails off the FTP, and the production-versus-originals destination conventions (production filename marked as a proposal). Added that where every `<set>` is `fulfillment="false"` no production file is rendered at all, cross-referenced to 19_XML_TEMPLATE_REFERENCE.md. Added that files left on the Pixfizz FTP drop are auto-deleted after a week. Added the fail-open rule for custom tools, with `production.fallback_reason` as the diagnostic. Cross-referenced `project.page_count` on upload-driven products to the pricing consequence now in 30_PRICING_ENGINE.md.
- 2026-09-24: Added "Routing One Customer Group's Files Separately" and the `_print_` / `preview` option-code convention for custom tool print files (file-verified only).
- 2026-10-06: Added "Custom Tool Fulfillment Standard": the `px_` code contract, one token rule across FTP, OrderHub Desktop and HTTP push, file sets and names per route, the legacy list for old codes, the fixes over earlier files, the harness test, what is not covered, and rollout (file-verified only, no live order yet). Pointer from "Custom Tool Print Files". Scrubbed the client name from the QR code worked example heading.
- 2026-10-09: HTTP push: one cart line can become many supplier items (loop the `px_print_` files, per-piece codes in `px_spec`, separator-before-entry flag). File-verified only.
- 2026-10-17: § Asset generation: print PDFs resample to the template DPI with no off switch, and are RGB only with no spot colors. § Fulfillment Code Resolution: admin field `product[fulfillment]` and the "Website default" site setting, moving one site off a shared destination (own barcode counter per destination), global (formerly public) fulfillment codes now internal-only. § `options[]`: map the option codes of every template on the site; never send value names raw. § Custom Tool Print Files: a file emptied on project-edit is not removed, so tools whose piece count can shrink drive the file list from `px_spec`.
- 2026-10-22: § Fulfillment Code Resolution and Precedence: what the template lock looks like on the product page (disabled text, no `product[fulfillment]` field; editable select with "Website default" when the template has none); products published from another site's template take the provider template's code (locked) or the provider product's code (pre-filled, editable), read from the wizard before publishing. § Asset generation and new § AI Upscaling at Fulfillment (Perfectly Clear): settings, per-template override, limits, usage-based billing (no rates). § Filename Templates: spaces from a customer field stall the transfer, `replace: ' ', '_'`. § Fulfillment Code Resolution: order fulfillment page lists every code; a POD supplier callback can update orders on any site (commit titles only).
- 2026-10-29: § Filename Templates: option choices in the file name (`filename_tag` / `filename_code` pattern over `chosen_variants` and `chosen_template_options`, harness-tested only); destination edit path with the site key.
- 2026-11-09: § 2 Transport + auth: where a destination's auth settings live (Danger Area with HTTP Headers, token auth, Split By Orderline only on the global super admin path; new destination takes Code and Account). § Fulfillment Code Resolution: inherited products without a child product routed to the site default (fix per product, Force Refulfill old orders). § Filename Templates CORRECTED destination path advice (prefer the global path). § One file set per route: Description in Dir hidden-input trap, list label check, reading a template body from `const content` (never `ace.edit`), CRLF, FTP credentials on the destination page. Round 2: § The tool side: a tool on a design product hands off through the project, not `px_print_file` (proposed, not verified).
- 2026-11-13: A destination record does not prove the FTP account exists: log in with the stored credentials and run a test order.
- 2026-11-21: New sections: Server-Side PDF Color Conversion (Ghostscript pdfwrite keeps spot plates when converting to CMYK, Gray strategy works for 1C, check with tiffsep not inkcov, ICC in .csf files, use a preflight engine for spot-to-process) and Advertek Phoenix API (v2) field limits (customer_item_number 20 chars, product_code per environment, null company, asset types, endpoints, page ranges).
- 2026-11-27: Fulfillment Code Resolution: a blank Default Fulfillment Code errors every order (fix and refulfill), codes are case-sensitive and a typo misroutes silently. Filename tags: FTP filename logic does not survive OrderHub HTTP; option custom fields never travel with the line. CraftMyPDF pattern: the order summary template's field names. Where No Production File Is Rendered: the global OrderHub HTTP destination sends renders and uploaded files, so custom tool sets stay `fulfillment="false"`.
- 2026-12-11: Fulfillment Code Resolution: the resolved code is generated fresh per fulfillment and never stored (so no historical record), the fulfillment log prints the webservice URL not the code, logs reach back only to 8 Sep 2026, and raster/flattened PDF output is no longer a fulfillment option. Provider patterns: new § Partner job tickets: four patterns from a wholesale print partner integration (offset ink from the area, SKU allow-list gating, `skip_keys` for internal values, OAuth token URL and scope pair), with empty `item_parts` id pending.
- 2026-12-11: New § Findings 2026-12: `/fz/` URLs signed per host (uploaded files on the primary host), HTTP destinations posting raw JSON with an Authorization header, no `line.sku`.
- 2026-12-21: § Findings 2026-12: white borders on cut prints (no automatic border, the two working routes, the photo prints flow stores `border` as a template option).
