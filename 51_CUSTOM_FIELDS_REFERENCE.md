# Pixfizz Shopper v2 Custom Fields Master Reference

**Last Updated:** 2026-12-21

---

## Table of Contents

1. [Summary & Statistics](#summary--statistics)
2. [Key Notes](#key-notes)
3. [Object Type Reference](#object-type-reference)
   - [Product (81 total)](#product-81-total)
   - [Collection (53 fields)](#collection-53-fields)
   - [Design (25 fields)](#design-25-fields)
   - [Post (36 fields across groups)](#post-36-fields-across-groups)
   - [Option (13 fields)](#option-13-fields)
   - [Cart (11 fields)](#cart-11-fields)
   - [User (7 fields)](#user-7-fields)
   - [Order (4 fields)](#order-4-fields)
   - [Address (3 fields)](#address-3-fields)
   - [Subcollection (6 fields)](#subcollection-6-fields)
   - [Promotion (6 fields)](#promotion-6-fields)
   - [Custom_Page (5 fields)](#custom_page-5-fields)
   - [Blog_Post Detail (8 fields)](#blog_post-detail-8-fields)
   - [Service Detail (9 fields)](#service-detail-9-fields)
   - [Business Detail (2 fields)](#business-detail-2-fields)
   - [Value (3 fields)](#value-3-fields)
   - [Variant (3 fields)](#variant-3-fields)
   - [Template_Option (2 fields)](#template_option-2-fields)
   - [Static_Product (2 fields)](#static_product-2-fields)
   - [Promo (2 fields)](#promo-2-fields)
   - [Google_Summary (2 fields)](#google_summary-2-fields)
   - [Top_Collection (1 field)](#top_collection-1-field)
   - [Project (1 field)](#project-1-field)
   - [Page (1 field)](#page-1-field)
   - [School (1 field)](#school-1-field)
   - [Club (1 field)](#club-1-field)
   - [Charity (1 field)](#charity-1-field)
   - [First_Static_Product (1 field)](#first_static_product-1-field)
   - [Next_Option (1 field)](#next_option-1-field)
   - [Previous_Option (1 field)](#previous_option-1-field)
4. [Next Steps](#next-steps)

---

## Summary & Statistics

This reference documents **30 object access patterns** mapping to approximately **15 actual CMS object types** discovered during comprehensive v2 codebase analysis.

| Object Type | Field Count | Notes |
|-------------|-------------|-------|
| Product | 81 (67 in code + 14 export-only) | Largest object type |
| Collection | 53 | Second largest |
| Post (all groups) | 36 | Shared across 7 post group types |
| Design | 25 | Theme/design configuration |
| Option | 13 | Product option handling |
| Cart | 11 | Checkout form inputs |
| Blog_Post | 8 | Detail fields |
| Service | 9 | Detail fields |
| User | 7 | Checkout form inputs |
| Subcollection | 6 | Collection child object |
| Promotion | 6 | Post group type |
| Custom_Page | 5 | Custom page fields |
| Order | 4 | Order data fields |
| Value | 3 | Option value representation |
| Address | 3 | Shipping/billing address |
| Variant | 3 | Cart item variant (via option.variant) |
| Template_Option | 2 | Cart item template option (via option.template_option) |
| Static_Product | 2 | Accessed in specific contexts |
| Promo | 2 | Promotion context variant |
| Google_Summary | 2 | Google review summary |
| Business | 2 | Detail fields |
| Single-field objects | 11 | Top_Collection, Project, Page, School, Club, Charity, First_Static_Product, Next_Option, Previous_Option |

**Total: 30 access patterns across ~15 actual CMS object types**

---

## Key Notes

### Object Type Relationships

- **Post Object Family**: `post`, `blog_post`, `service`, and `business` are all **the same CMS Post object** accessed in different page contexts (blog listing, service listing, business directory, or promotions modal). Custom field definitions are shared across all post groups.

- **Post Groups**: The Post object stores data using different field naming conventions depending on context:
  - Blog posts: `blog_*` fields
  - Service posts: `service_*` fields
  - Business posts: `business_*` fields
  - FAQ posts: `faq_*` fields
  - Promotion posts: `promo_*` fields
  - Our Work posts: `work_*` fields
  - Google Review posts: `google_*` fields

- **Promo Variants**: `promo` and `promotion` are different variable names for **Post objects** in the promotions modal context. `promo` accesses minimal fields; `promotion` accesses full post context.

- **Option Nesting**: `template_option` and `variant` are accessed via `option.template_option` and `option.variant` respectively in cart item loops.

- **Collection Nesting**: `subcollection` and `top_collection` are Collection objects accessed as children and parents of a parent collection.

- **Product Context**: `first_static_product` is a Product object accessed as the first static product in a collection.

- **Checkout Form Input**: Cart and User custom fields are **set via HTML form inputs** during the checkout process, not via CMS admin interface. These fields store shopper-provided data.

- **There is no `html` field type.** Confirmed twice (custom type schema editor, and the Product Attributes → Custom Field Schema → New Field dropdown). The type list is exactly **text · multitext · boolean · number · asset · snippet**. Entries in this file previously typed as `html` have been corrected to `snippet`.
- **A `snippet` user field does not appear in the admin user Custom Fields form at all**, so it cannot hold text an admin edits there. For a list of lines on a user use `multitext` (API array form: `61_PIXFIZZ_API.md` § 3). Platform-level. *Verified by query, 2026-11-25.*
- **A custom type code with dashes is refused** ("Code is invalid", 422). Use underscores (`my_scene`, not `my-scene`); Liquid then reads `website.custom_types['my_scene']`. *Verified by query, 2026-11-23.*

- **What each non-string type returns in Liquid**: `snippet` returns the **rendered snippet**; `asset` returns an **`Asset` object** (pass it through the `asset_url` filter); everything else returns a plain string, or nil. A filename held in an `asset`-type field and the same filename held in a `text`-type field both work through `asset_url`, but they are not the same value — one is an object, one is a string. Pick one type per field and keep every product consistent, or fallback logic such as `{% if x != blank %}` behaves differently product to product.

- **The `Public` flag controls non-admin EDIT rights, not storefront visibility.** `product.custom.<field>` renders from Liquid whether or not Public is ticked. Leave it unticked for any field that exists purely to feed a template, which is nearly all of them. Tick it only where a non-admin user is meant to change the value themselves. The name reads like a visibility switch, and the cautious default of ticking it "so the storefront can see it" silently hands edit rights on template-critical fields to non-admin users.

- **Large content: snippet-type only.** A snippet-type custom field holds 20,000+ characters, returned byte-clean via `item.custom.<field>` with no entity encoding and round-tripping through `parse_json` intact. A **text-type field does not: it caps at 256 characters** (confirmed by Pixfizz, 2026-09-22; supersedes the earlier ~1KB estimate). **`multitext` is a list of short values with an add button, not a multi-line text box**; a single long string written to it does not store as expected (verified in admin, 2026-09-22). **Changing a custom field's type:** the safe route is to delete the definition and recreate it with the same name, which drops stored values, so say so first (confirmed by Pixfizz). An in-place change (`PATCH custom_field_definition[field_type]`, route in `18_ADMIN_NAVIGATION.md`) worked twice: `snippet` to `multitext` on an empty user field (*verified by query, 2026-11-25*), and a type change on a custom type field where the existing values were kept (*verified by query, 2026-11-23*). It kept values in the one case tested with values; whether that holds for every type pair is pending confirmation. For one long string (a prompt, a paragraph) use `snippet` or `text` within its cap, not `multitext`. Snippet-type fields are conventionally used to *reference* a snippet but can also hold content directly. This is a separate limit from the **1,024-character cap on a text template option or text variant value** (confirmed by Pixfizz, 2026-10-06; corrects the earlier "~2KB" note). **Snippet type exists only for custom fields**: template options and variants have no snippet type, so text over 1,024 characters cannot live in an option or variant and belongs in a snippet-type custom field (confirmed by Pixfizz, 2026-10-06).

- **All custom field data on one object is capped at 65,535 bytes in total.** Platform-level (Pixfizz CMS). Applies to projects, orders, products, users and custom type instances. A snippet-type field has no cap of its own but counts toward this total, so a long Pages instance or blog post counts against it too. The core developer: if you are close to that limit, you are probably doing something wrong; custom fields are not meant to hold a lot of data. Put large content in assets or an external store. *Confirmed by Pixfizz, 2025-05-26 and 2026-10-06; custom type instances confirmed by Pixfizz, 2026-10-06.*

- **Length limits in one place:** text template option or text variant value 1,024 characters; text-type custom field 256 characters (reconfirmed by Pixfizz, 2026-10-06); snippet-type custom field no per-field cap; all custom field data on one object 65,535 bytes. Product `description` 1,024 characters is a separate limit (see Per-Product Archive notes below).

- **Field type can differ by object for the same field name**: the product tab fields `details`, `features` and `production` render as markup at the Collection level but not at the Product level. Tab content authored as HTML belongs on the Collection, not on the individual product export. On a `pdp_layout` product page the collection `features` renders as raw HTML, and a script in it runs, when the product has no `features` of its own; the collection description does the same but is replaced by the product's own description when it has one (`50_SHOPPER_TEMPLATE_REFERENCE.md` § 21.1). *Verified live on a client site, 2026-10-29.*

- **Settings → Custom Fields is now a site-wide definitions page** (announced 2026-09-16) with
all-or-subset export and import across object types. Use it instead of per-object exports when
porting definitions between sites. **Its export carries `owner_type` on every row, and the
import honors it** (Corrected 2026-10-06; previously "pending confirmation"): one site-wide
import created Product through Projects definitions in a single unbroken id run, each row on
its own object. Not verified: whether an import run from one object's own custom fields page
overrides `owner_type`. See `18_ADMIN_NAVIGATION.md` § Custom Fields, Schema Order and Bulk
Export/Import.

- **A per-object custom field definition archive contains no object-type key.** (Corrected
2026-10-06: this applies to the per-object archives only, not to the Settings → Custom Fields
site-wide export above.) Verified by reading
source, 9 September 2026. Every `custom_fields_*.tar.gz` contains exactly one member,
`./__custom_field_definitions.yml`, and the YAML is a flat `custom_field_definitions:`
list of `id` / `field_name` / `field_type` / `public` / `description`. There is no
object-type key anywhere in the file. **The object a definition lands on is decided
entirely by where in admin the import is run**, not by the archive, so one archive
imported at two object types creates the fields on both. That is a hazard and a tool in
equal measure.

- **Template options carry custom fields too, and they are a separate object.**
`custom_script` — the field that mounts a custom design tool onto an option — is a
custom field on the **template option**, not on the product and not on the design.
Registering it on Product does not create it on Option. Like every other definition it
does not inherit from the Shopper parent, so a child site that has never run a custom
tool does not have it. This is the single most likely cause of "the tool does not
appear" on a new site. Verified by reading source, 9 September 2026.
- **Variants and Variant Values are Settings → Custom Fields objects** (Corrected 2026-10-06; replaces "product variants and variant values have no custom field schema", 2026-09-26). Their owner types are `VariantType` and `VariantValue`. A site-wide export from a live site held 23 `VariantType` and 3 `VariantValue` rows. Rule: Variants carry the same field list and types as Template Options, and Variant Values the same as Template Option Values. *Confirmed by Pixfizz, 2026-10-02; verified by reading source (site-wide export), 2026-10-03.*

- **Pages is not a Settings → Custom Fields object.** Definitions with `owner_type: Page` in a site-wide import file are not kept: one site showed no Pages count after import, and another consumed two ids for them and created neither. Leave Page rows out of any import file. *Verified by reading source (export ids), 2026-10-03.*

- **With no definition, an imported custom value is stored as a plain string.** A site with no custom field definitions for an object keeps imported values as text, so a boolean exported as `false` arrives as the string `"false"`, which Liquid reads as truthy. On template options this hides the option (`kiosk_mode_only`) or the variant in the cart (`hide_from_cart`), and affects `hide_label` the same way. **When packaging any import file, export only the custom keys that are true or carry a value; strip every key whose value is false.** Platform-level (definitions per site). *Verified by query, 2026-10-02.* Rendering detail: `22_OPTION_VARIANT_RENDERING.md` § 3.1.

- **`custom_script` must be defined as a `snippet`-type field, or the mount prints as text.** On an older Shopper child with no `custom_script` definition on Template Options, an imported mount value was kept and shown in admin, but `{{ option.custom.custom_script }}` printed the Liquid source as raw text on the product page and the tool never ran. The same child also lacked `hide_from_cart`, `read_only` and `edit_from_cart`, so those imported values were plain strings too. **Check before importing any tool kit onto a child:** open `/site/<site>/admin/custom_field_definitions?type=TemplateOptionType` and confirm `custom_script` (type snippet) and the booleans `hidden`, `hide_from_cart`, `read_only` and `edit_from_cart` exist. The demo site has the full set; shopper24 has `custom_script` as snippet. Site-specific definitions (each child has its own `TemplateOptionType` schema). *Verified live, 2026-10-21.* Install order: `26_CUSTOM_DESIGN_TOOLS.md` § 5.

- **Product booleans can arrive as the string `"false"` too.** A field with no definition on the site (an imported value only) or a field typed as text comes through as the string `"false"`; a field with a real boolean definition is safe. A product custom field declared boolean read back as `"false"` on the demo site (whether that field had a definition there was not recorded, pending confirmation). When the definition cannot be guaranteed, tool JavaScript must test `value === true || value === 'true'`, never truthiness; Liquid needs the same care (`22_OPTION_VARIANT_RENDERING.md` § Unset Booleans Export as the String `'false'`). *Verified live, 2026-10-21.* **Checkout example:** on a child with no Product definition for `shipping_unavailable`, imported products carried the text `"false"`; checkout treats any value as set, so one such product in the cart greyed out "Deliver to my address" (`21_SHOPPER_CHECKOUT_POLICY.md`). Importing the shopper24 custom fields kit (or its Product Attributes file) fixed it: once the boolean definition existed, the same products read back `shipping_unavailable: false` (boolean) with no per-product re-save. "Product Attributes" on Settings > Custom Fields is the Product object (owner_type `Product`). Platform-level. *Verified by query, 2026-11-17.*

- **A boolean custom field cannot store "No".** Posting `false` or `0` to a boolean Order custom field (for example from a `cart_update` radio) stores nothing: the value stays nil, the same as never answering. A boolean records "Yes" but cannot tell "No" from "not chosen". Any required Yes/No choice that must survive as "No" needs a **text** field. The custom field Type cannot be changed after creation (greyed out in admin), so create a new text field. To keep a parent gate that tests the old boolean for nil satisfied, post `cart[custom][<old field>]=true` from a hidden input in the same form. Platform-level. *Verified live on a child site, 2026-10-23.* Whether other object types (product, template option) behave the same on save is not verified. On a **Collection**, saving the admin custom fields form stores every unticked boolean as `false` (`18_ADMIN_NAVIGATION.md`, verified by query, 2026-11-05), so the stored result differs by object or write route; pending confirmation.

- **Product custom fields and pricing formulas are public.** A signed-out GET to `/v1/products.json` on a storefront domain returns every product's full `custom` object and its `price`, which is the Ruby pricing formula source (endpoint detail in `61_PIXFIZZ_API.md`). **Never store secrets, API keys, costs, margins or internal notes in a product custom field or in a pricing formula comment.** Keep them in myPixfizz or in an admin-only system. Platform-level. *Verified by query on a live storefront, 2026-10-20.* Not verified: whether a login-only storefront setting hides the endpoint.

- **Collection filters read any field by name.** Shopper's `collection/collection-filters` filters with `where: filter_attribute`, and the attribute path comes from the collection's `collection_filters` text. A field used only as a filter attribute never shows up in a grep for `.custom.<name>`, so filter fields (`category`, `style`, `ratio`, `shop_by_price`, `occasion`, `num_of_photos`) look unused and are not. A `multitext` field works as a filter attribute too, including as a product-page filter that cascades (`product/details-filter-dual-mode`). Template-level (Shopper 24). *Verified by reading source (Shopper 24 parent backup), 2026-10-02; multitext filter verified live logged out, 2026-10-05.*

- **Writing a `multitext` field over the API needs the array form**, `product[custom][<field>][]=<value>`. The scalar form returns 200 and stores `[]`. See `61_PIXFIZZ_API.md` § 13c. *Verified by query, 2026-10-05.* The same holds for user and orderline multitext fields (`orderline[custom][<field>][]=...`, *verified by query, 2026-12-18*). In Liquid a multitext value is a list: loop it with `for`, do not `split` it.

- **The Public checkbox decides whether a shopper can write a field.** From the storefront (guest or signed-in customer) only keys declared as **public** definitions are kept on `orderline[custom]` and `book[custom]`; any other key is dropped with a 200 and no error. Admin accounts are exempt, so test as a guest. Declare Order Line fields at Settings > Custom Fields > Order Lines > Add Custom Field with Public ticked. Platform-level. *Verified by query on Order Line fields, 2026-12-17; the same rule for Project fields is stated by Pixfizz, not yet tested.* Details and the cart line reads: `61_PIXFIZZ_API.md` § 4, Custom fields a shopper can write.

- **Definitions can be created by script** from a logged-in admin tab: `GET /site/<site>/admin/custom_field_definitions/new?type=<Type>` (for example `Orderline`, `Order`, `ThemeCategory`), then POST that form with `custom_field_definition[field_name]`, `[field_type]`, `[description]`, `[public]` and the `authenticity_token`. Fill the description. *Verified on 5 sites, 2026-12-18.* (Route details: `61_PIXFIZZ_API.md` § 13c.)

- **Install order for a custom design tool on a new site.** Getting this wrong produces
a tool that never renders, with nothing in the console and nothing in admin to point at:

  1. **Template-option custom field definitions** — exported from a site that already
     runs the tool. Nothing below works until this exists.
  2. **The template export**, which carries the tool's template options, its variants and
     the mount block held in `custom_script`.

  **There is no step 3.** Since 11 September 2026 a custom design tool reads its
  configuration from its mount argument list and from nowhere else, so it needs no
  product custom field definitions and no site checklist keys. The full rule, and why,
  is in `26_CUSTOM_DESIGN_TOOLS.md` § 4. The `framing_*`, `bc_*`, `pu_*` and other
  per-tool product fields listed in the audit below are the retired model; they are
  recorded because live sites still carry them, not because a new install needs them.

  The wording that causes the confusion in step 1 is calling it "the `custom_script`
  custom field definition"; in admin it is a template-option custom field schema.

- **Order and Cart are the same custom-field object.** Verified by reading source, 9
September 2026. The Order archive carries `cart_option`, `first_name`, `last_name`,
`kiosk_mode` and the `rush*` flags, all of which are read from Liquid as `cart.custom.*`.
There is no separate Cart archive and none is needed. The two tables below are two access
patterns on one object, not two objects.

- **Some fields are platform-consumed only and never appear in Liquid.** `lab_printer`,
`lab_size`, `oversize` and `quantity_from_variants` on Product, plus `ga_client_id` and
`ga_session_id` on Order, which are written server-side for GA4. **Do not prune a field
because a grep of the Liquid tree says it is unused** — the tree shows what the template
*reads*, which is not the same set as what the platform and fulfillment consume. Verified
by query against a parent template tree, 9 September 2026. The Shopper site kit (Pixfizz's
standard set of custom field definitions imported onto Shopper sites; v2.0.0, 2026-10-03)
keeps all six for that reason. Filter-only fields are the other blind spot of a
grep (see *Collection filters read any field by name* above).

- **Kiosk tip Order fields.** `associate_name`, `tip_amount`, `tip_other`, `tip_percent`:
text, Public, on Order. Shipped in the Shopper site kit from v2.0.0 (2026-10-03).

- **New products start with blank custom field values**: field *definitions* exist on the site, but values default to blank (and boolean fields to false) on every newly created product. An export showing empty custom fields is expected behaviour, not a failed export.

- **`manage/custom-fields` is the in-CMS field authority**: the CMS carries a maintained reference page listing every custom field with its object type, field type and description, including fields that are missing from import tars. Where a field's type or purpose is ambiguous, that page outranks any export file.

- **Export-Only Fields**: Product has 14 fields defined in the CMS export but **not referenced in any template**. These are reserved for platform-level features including:
  - Gift Finder (budget_tier, gift_occasion, gift_type)
  - Lab production routing (lab_printer, lab_size, oversize)
  - Variant conversion (quantity_from_variants)
  - Future filtering and production workflows

---
- **Snippet-type custom field rendering requires a non-empty product Description**
  Custom fields of type `snippet` (features, details, options, pricing, production, additional tabs)
  are silently suppressed on the storefront if the product `description` field is empty — even if
  the snippet content is fully populated and saved in admin. Simple-type fields (production_time,
  promotion_badge, shipping flags) are unaffected. The Public toggle has no bearing on this.

  **Fix:** Add any text to the product Description before filling snippet custom field content.
  If the Description must appear blank to shoppers, use a non-breaking space or invisible character.

  ---
## Object Type Reference

### Product (81 total)

**67 fields in code + 14 export-only fields**

#### Template-Referenced Product Fields (67)

| Field | Type | Description |
|-------|------|-------------|
| add_to_cart | boolean | Legacy flag for add-to-cart flow in saved projects |
| hide_from_search | boolean | Exclude this product from the storefront search flyout. Only affects the storefront search flyout — the product stays active elsewhere, including in POS. Per-design hiding is also supported via design.custom.hide_from_search |
| additional | snippet | 'Additional Info' tab content. Falls back to collection if not set |
| btn_add_to_cart | boolean | Show 'Add to Cart' button, skip Design Tool |
| btn_buy_now_design_later | boolean | Show 'Buy Now, Design Later' button |
| btn_design_tool | boolean | Show 'Design More' button (displayed with btn_add_to_cart) |
| cart_product_name_format | text | Format for cart line item name: 'design', 'both', or blank (default) |
| class | text | Display class for static collection filters and grouping |
| custom_pricing | text | Custom pricing text display, e.g. 'From 5 for $10' |
| details | snippet | 'Details' tab content on product page |
| disable_required_form | boolean | Bypass HTML5 form validation on design-now form |
| display_each_pricing | boolean | Show per-unit pricing on quantity selector |
| do_not_save | boolean | With the Add to Cart workflow on, the project is still created and added to the cart but stays unsaved, so it never appears in the customer's saved projects. Read on the product only (no collection or design equivalent). Without it, the Add to Cart button enables the disabled hidden input `book[saved]=true` in `product/design-now`. Template-level (Shopper 24). *Verified by reading source (shopper24 backup 2026-11-02), 2026-11-17; the cart line with it on not verified by order.* (Corrected 2026-11-21: was "Add to cart only, do not create saved project") |
| dynamic_production_time | boolean | Enable dynamic production time calculation |
| envelope_imprinting | text | Envelope design code (must be in 'envelopes-with-cards' collection) |
| extra_charge | number | Extra shipping or handling charge per unit, in **whole currency units** (5 = 5.00), not cents (Corrected 2026-12-21). **Not charged by itself:** the delivery box only shows a note. The charge comes from an Extra Fee whose formula loops `cart.orderlines` and adds `orderline.product.custom.extra_charge` times the line quantity (`30_PRICING_ENGINE.md` § Extra Fees). *Verified by reading admin, 2026-12-15.* |
| features | snippet | 'Features' tab content on product page |
| film_processing | boolean | Show film drop-in vs mail-in option selector |
| from_pricing | number | Minimum price for tiered pricing display |
| gallery_stacked | boolean | Stack preview images vertically instead of grid |
| google_category | text | Google Product Taxonomy code for feed |
| gtin | text | Product GTIN (Global Trade Item Number) |
| hide_design_options | boolean | Hide design options selector panel |
| hide_edit_in_cart | boolean | Hide 'Edit' button in cart for this product (the link to `/site/project-edit?cart=t&project_id=`). Set it on any custom tool product with no edit path. |
| hide_select_month | boolean | Year-only selection on calendar products, hide month selector |
| hide_tooltip | boolean | Disable option tooltips on design-now form |
| meta_description | text | SEO meta description |
| meta_title | text | SEO meta title |
| mpn | text | Manufacturer product number |
| name_alt | text | Superscript alternate name on Shop page listings |
| options | snippet | 'Options' tab content on product page |
| orientation | text | Product orientation filter value (e.g., 'landscape', 'portrait') |
| pickup_unavailable | boolean | Disable local pickup option |
| prepay_only | boolean | Force prepay checkout, disable pay-on-delivery |
| preview_alt_tag | text | Alt tag for live preview images |
| pricing | snippet | 'Pricing' tab content on product page |
| product_filters | snippet | Wildcard filters applied on product page |
| product_footer | snippet | Content footer at bottom of product page |
| product_type_custom | text | Custom product type for feed generation |
| production | snippet | 'Production & Shipping' tab content on product page |
| production_time | number | Days for production (0 = same day production) |
| promotion | snippet | Campaign promotional message displayed on product |
| promotion_badge | text | Badge text: 'On Sale', 'Best Seller', etc. |
| promotion_message | text | Custom promotional message |
| quantity_price_table | text | Comma-separated `<qty>:<unit_price>` pairs, quantities ascending. Blank means no table is rendered. Rendered by the parent snippet `product/additional-each-pricing`; malformed pairs are skipped rather than rendered |
| quantity_unit_label | text | Unit suffix appended to every quantity label on the product page, e.g. `sheets`. Blank leaves current behavior unchanged. Rendered by the parent snippet `product/additional-each-pricing` |
| regular_pricing | text | Regular price displayed with strikethrough + SALE badge |
| remove_live_preview_img_schema | boolean | Exclude live preview image from schema.org markup |
| select_date | boolean | Show month/year selection on product page |
| select_page_count | boolean | Page count dropdown (photo books) |
| select_page_count_label | text | Custom page count label on selector |
| select_quantity | boolean | Quantity input field on product page |
| shipping | text | Legacy: 'false' disables shipping for this product |
| shipping_unavailable | boolean | Disable shipping option. Without a boolean definition on the site an imported value arrives as the string `"false"`, which blocks delivery for the whole cart (Key Notes) |
| size | text | Product size filter value (e.g., '4x6', '8x10') |
| skip_cart_redirect | boolean | Stay on product page after add-to-cart instead of redirect |
| sold_out | boolean | Disable purchase buttons, mark as sold out |
| special_promo | text | Promo message displayed below cart line item |
| spreads_as_pages | boolean | TRUE makes the page-count selector show printed pages while it submits system pages: each `book[pages]` option keeps the system page count as its value, and its label is (value - 1) x 2 (`product/design-now`; for example label 16 = value 9, label 50 = value 26). Pricing formulas and `price_forecast` `pages` take system pages, so a tool that prices by printed pages converts: system = printed / 2 + 1 (`30_PRICING_ENGINE.md`). *Verified by reading a live page and by query, 2026-10-21.* (Corrected 2026-10-22: previously said TRUE simply doubles the number shown.) |
| starting_at | number | Starting price for tiered pricing |
| strikethrough | number | Original price displayed as strikethrough |
| to_pricing | number | Maximum price for price range comparison |
| upsell_img | asset | Cart upsell banner image |
| upsell_label | text | Cart upsell call-to-action label |
| upsell_link | text | Cart upsell URL |
| url | text | Custom URL for structured data |
| url_parameter | text | URL parameter appended to product URL |
| url_path | text | Custom path for static product URL slug |
| video | asset | Product video (webm format) for gallery display |
| requires_design | boolean | Platform-level gate: holds the Add to Cart button until the orderline carries a design. Correct and safe to leave TRUE on products driven by a custom design tool — see the note below |

### `requires_design` on custom-design-tool products

`requires_design: true` makes the platform disable the Add to Cart button. That is
correct and is usually what you want, including on products driven by a custom design
tool.

A tool that submits the product form itself must **release the button before clicking
it** — a disabled button ignores `.click()` silently. If the tool's button resolver is
wrong, the release never happens and the order dies at the last step with no error.

**The symptom is: tool completes, Add to Cart does nothing, customer stays on the product
page, nothing in the console.** That symptom has been misattributed to `requires_design`
itself at least three times. It is not the flag. Verified 10 Aug 2026 by exporting two
products on the same site — one shipping orders, one failing — and diffing them field by
field: **zero differing fields, both `requires_design: true`.** The difference was
entirely in the tool's JavaScript.

Do not set `requires_design: false` as a workaround. Fix the resolver.

#### Export-Only Product Fields (14 — not referenced in templates)

Reserved for platform-level features, production routing, and future functionality.

| Field | Type | Description |
|-------|------|-------------|
| budget_tier | text | Gift Finder budget tier classification |
| category | multitext | Product categories for filtering and organization |
| gift_occasion | multitext | Gift Finder occasion tags (e.g., 'Birthday', 'Wedding') |
| gift_type | text | Gift Finder gift type classification |
| invoice_preview_page | number | Invoice preview page number for product |
| lab_printer | boolean | Lab printer workflow flag for production routing |
| lab_size | text | Lab size code for production routing decisions |
| orientation_img | asset | Custom orientation illustration image |
| oversize | text | Oversize shipping extra fee code |
| product_name | text | Override product name on collection listings |
| quantity_from_variants | boolean | Convert variants to quantity inputs for checkout |
| ratio | text | Product image aspect ratio (e.g., '4x6', '1x1') |
| shop_by_price | text | Price tier for shop price-based filtering |
| style | multitext | Left-hand side filter category values |

---

### Collection (53 fields)

**Where two collection fields render on a filtered collection (template-level, Shopper 24 `collection/collection-filters`):** `banner_html` renders inside the grid column above the H1 row. `collection_footer` renders after the grid, in `div.my-6.col-12` with `col-md-10 offset-md-2`, whenever `collection_filters` is not blank, even with `hide_collection_filters` on. *Verified by query, 2026-10-05.* **On the product page `collection_footer` renders full width.** On `/site/product/<collection>/<product>` the same field renders in `div.my-3`, which is a direct child of `main.single-product .page-content` and a sibling of `.container`, not inside it. It therefore spans the viewport with no side padding, and content written for the collection page breaks out on every product page in that collection. Site-level fix: in the child's `style/custom.css`, give `.single-product .page-content>.my-3` the container widths (width 100%, auto side margins, the site's gutter and the site's container max-width at each breakpoint). The root fix, wrapping the block in `.container` in the parent product snippet, is not done. *Verified by query on a child site, 2026-10-12.* Writing these fields by script: `61_PIXFIZZ_API.md` § 13h (they are not in the admin page's static HTML, and `collection_filters` must be resent on every save).

| Field | Type | Description |
|-------|------|-------------|
| additional | snippet | Additional collapsible details section on product page |
| banner | asset | Banner image displayed at top of collection |
| banner_html | snippet | HTML content displayed below banner image |
| breadcrumb | string | Breadcrumb format: 'product' or design name |
| btn_add_to_cart | boolean | Show 'Add to Cart' on product detail page |
| btn_buy_now_design_later | boolean | Show 'Buy Now & Design Later' button on PDP |
| btn_design_tool | boolean | Show 'Design Tool' button on PDP |
| collection_filters | text | Filter configuration, one per line: "Label \| URL \| Attribute" |
| collection_footer | snippet | Footer content on collection and product pages |
| collection_pdp_filters | text | Product page filter rows, five-field form ("Label \| URL \| Attribute \| Default \| Args"). Liquid-rendered; drives the product page rows even when pdp_layout is false; rows are dependent. See 50_SHOPPER_TEMPLATE_REFERENCE.md § 21.1 (verified by query, 2026-10-29 and 2026-10-30) |
| combine_design_static | boolean | Combine design and static products in same listing |
| contact_label | string | Label for contact section on design-now page |
| custom_filters | snippet | Custom filter UI rendered alongside standard filters |
| design_now_disable_required | boolean | Skip required field validation on design-now |
| details | snippet | 'Details' tab content on product page |
| disable_live_preview_on_shop | boolean | Hide live preview on collection listing page |
| disable_required_form | boolean | Skip HTML5 required field validation |
| dynamic_production_time | boolean | Calculate production time dynamically |
| features | snippet | 'Features' section content on product page |
| gallery_stacked | boolean | Display gallery images vertically instead of grid |
| google_category | string | Google Product Taxonomy category for schema.org |
| help_video | snippet | Embedded help video on product detail page. Printed raw in the right column of every `pdp_layout` size page, above the description and filters, so it is the one-edit slot for an entry card or banner there; older children lack the definition (`50_SHOPPER_TEMPLATE_REFERENCE.md` § 21.1). *Verified live, 2026-11-17.* |
| hide_collection_filters | boolean | Hide sidebar filter panel entirely |
| hide_delivery_options | boolean | Hide delivery/shipping option section on PDP |
| hide_design_options | boolean | Hide design options selector panel |
| hide_pricing | boolean | Hide pricing information on collection listings. Design product cards only: the static product card branch of `collection/collection-filters` has no check, so it still prints "As low as" (`52_SNIPPET_INVENTORY.md`). *Verified by reading source, 2026-11-18.* |
| hide_product_name | boolean | Hide product name on collection listings |
| load_more | boolean | Enable infinite scroll pagination |
| meta_description | string | SEO meta description for collection page |
| meta_title | string | SEO meta title for collection page |
| options | snippet | 'Options' tab content on product page. The product page Options text falls back to this collection field when the product has no options text of its own (seen on a client site, 2026-11-02; not verified by reading source) |
| pdp_layout | boolean | Dual-mode product detail page layout |
| pricing | snippet | 'Pricing' tab content on product page |
| print_ux | boolean | Special photo prints product detail layout |
| production | snippet | 'Production & Shipping' tab on product page |
| production_time | number | Production time in days (0 = same-day) |
| production_time_custom | string | Custom production time text display |
| promotion | snippet | Promotional content displayed on cart page |
| promotion_message | string | Limited-time offer message |
| quickview | boolean | Enable quickview modal on collection listings |
| remove_live_preview_img_schema | boolean | Exclude preview images from schema.org markup |
| reverse | boolean | Reverse product sort order in collection |
| select_quantity | boolean | Enable quantity selector on checkout form |
| show_sub_collections | boolean | Display subcollections on collection page |
| starting_at | number | Starting price display |
| sticker_1 | asset | Badge/sticker image 1 |
| sticker_2 | asset | Badge/sticker image 2 |
| sub_collections | boolean | Enable subcollections with detail view |
| sub_collections_position | text | Subcollection render order relative to products on a collection page: ABOVE = before products, blank or BELOW = after products (default). Only applies when show_sub_collections is also enabled. Created on the parent, overridden per child site/collection. |
| subtitle | string | Subtitle displayed under collection heading |
| title_format | string | Title display format: 'design', 'both', 'collection', or blank |
| url_path | text | Full href of this collection's crumb in product breadcrumbs (for example /site/stationery), for top collections and, since 2026-11-05, sub-collections; blank falls back to /site/shop/<path>. Create the definition per site where missing. Never set it on a parent collection that holds other products. See 50_SHOPPER_TEMPLATE_REFERENCE.md § 24 (verified by query, 2026-11-05) |
| url_path_parameter | string | URL parameter added to product links |
| wildcard | boolean | Enable wildcard carousel display |
| wildcard_filter | boolean | Enable wildcard filtering on product page |

---

### Design (26 fields)

| Field | Type | Description |
|-------|------|-------------|
| badge | string | Badge text on product cards (e.g., 'Limited Edition') |
| cart_edit_url | string | Where the cart Edit button (and the line's picture and title links) goes: `editor` (the design tool) or `project-edit` (`/site/project-edit`, the options form). See the note under this table. |
| disable_live_preview_on_shop | boolean | Disable preview on collection listing page |
| hide_from_search | boolean | Exclude this specific design from the storefront search flyout (per-design override) |
| disable_required_form | boolean | Bypass form field validation |
| display_name | string | Custom name overriding design code name |
| envelope_imprinting | string | Envelope design code reference for cart display |
| extra_info | string | Extra metadata for prints JSON output |
| features | snippet | Features content (cascade: design > product > collection) |
| holiday_dates | boolean | Enable holiday date picker on design-now |
| img_alt | string | Alt text for shop gallery images |
| meta_description | string | SEO meta description for design page |
| meta_title | string | SEO meta title for design page |
| msp_code | string | Marketplace SKU code for search/discovery |
| only_add_to_cart | boolean | Show only 'Add to Cart', hide 'Design Now' option |
| only_design_now | boolean | Show only 'Design Now', hide 'Add to Cart' option |
| personal_dates | boolean | Enable personal date picker on design-now |
| preview_alt_tag | string | Alt text for gallery preview images |
| promotion | snippet | Promotional content on cart page |
| promotion_badge | string | Badge on product cards and PDP (e.g., 'On Sale') |
| reverse_live_preview_on_shop | boolean | Swap front/back preview image on shop listings (read by `collection/collection-filters` and `search/index.json`). The second image then shows first on the listing, so on touch devices, which have no hover, the shopper sees the view that is normally the hover image. Behavior stated on a client call, 2026-09-24 |
| shop_label | string | Custom label on product cards in shop |
| style | string | Style category for sidebar filter matching |
| url_parameter | string | Additional URL parameters for tracking |
| url_path | string | Primary custom URL slug |
| url_slug | string | Fallback URL slug when url_path not set |

**`cart_edit_url` set to `project-edit` must be a design custom field, not a product
one.** Verified by reading source. Without it on the design, the cart's Edit button opens
the standard design tool, which cannot open a project created by a custom design tool.
The customer gets an empty or broken editor rather than their own configuration.

**More on `cart_edit_url`** (template-level, Shopper 24; *verified by reading source and live on a customer site, 2026-12-15 and 2026-12-17*):
- **`cart_edit_url = editor` beats the product's `btn_add_to_cart`** in `account/v2/projects` (Saved Projects card and button) and `checkout/cart-page-fast`. Use it on products that have both `btn_add_to_cart` and `btn_design_tool`, so a project made in the design tool reopens in the design tool instead of the options form. It also applies to projects already saved. Size and color stay editable in the cart when `admin/checklist/cart-editable-options` is on.
- **`cart_edit_url = project-edit`** sends Edit, the picture and the title link to `/site/project-edit`.
- **`account/v2/dashboard` ignores both** and tests `product.custom.add_to_cart == 'true'`, so the dashboard can open a different view from the projects page and the cart. Parent fix candidate.
- **The definition does not exist by default on Shopper 24 children.** Create the Design custom field `cart_edit_url` (text) before setting a value, or the value is dropped.


---

### Post (36 fields across groups)

Post is a single CMS object type with context-dependent field naming. Fields are organized by post group type.

#### Blog Posts (blog_*)

| Field | Type | Description |
|-------|------|-------------|
| blog_date | text | Publication date |
| blog_description | text | Excerpt for blog listing |
| blog_path | text | URL slug for blog post |
| blog_thumbnail | asset | Thumbnail image for blog listing |
| blog_thumbnail_alt | text | Alt text for thumbnail image |
| blog_title | text | Blog post title |
| blog_unpublished | text | 'true' to hide from blog listing |

#### Service Posts (service_*)

| Field | Type | Description |
|-------|------|-------------|
| service_meta_description | text | SEO meta description / listing excerpt |
| service_path | text | URL slug for service page |
| service_thumbnail | asset | Thumbnail image for service listing |
| service_thumbnail_alt | text | Alt text for service thumbnail |
| service_title | text | Service name/title |
| service_unpublish | boolean | Hide service from listing |

The services index cards read `service_thumbnail` and `service_thumbnail_alt`; a record with no thumbnail renders `<img src="">`. Definitions are per site. *Verified by query on child sites, 2026-11-02.*

#### FAQ Posts (faq_*)

| Field | Type | Description |
|-------|------|-------------|
| faq_content | snippet | Answer/content for FAQ item |
| faq_header | text | Question heading |
| faq_order | number | Sort order in FAQ listing |

#### Business Posts (business_*)

| Field | Type | Description |
|-------|------|-------------|
| business_meta_description | text | Business description for listing |
| business_path | text | URL slug for business directory listing |
| business_thumbnail | asset | Business photo/logo thumbnail |
| business_thumbnail_alt | text | Alt text for thumbnail |
| business_title | text | Business name |

#### Promotion Posts (promo_*)

| Field | Type | Description |
|-------|------|-------------|
| promo_end_date | text | Promotion end date |
| promo_img | asset | Promotion card background image |
| promo_message | text | Description text |
| promo_name | text | Promotion title |

#### Our Work Posts (work_*)

| Field | Type | Description |
|-------|------|-------------|
| work_description | text | Project description |
| work_image | asset | Portfolio gallery image |
| work_image_alt | text | Alt text for image |
| work_title | text | Project title |

#### Google Review Posts (google_*)

| Field | Type | Description |
|-------|------|-------------|
| google_name | text | Reviewer name |
| google_publish_time | text | Review publication date |
| google_rating | number | Star rating (1-5) |
| google_text | text | Review content/text |

#### Generic/Top Picks Posts

| Field | Type | Description |
|-------|------|-------------|
| image | asset | Post image |
| path | text | Link path/URL |
| title | text | Title |

---

### Option (13 fields)

| Field | Type | Description |
|-------|------|-------------|
| description | text | Option description shown to shopper |
| display | boolean | Show option on product page |
| snippet | snippet | Custom HTML for option rendering |
| img | asset | Option preview image |
| img_alt | text | Alt text for preview image |
| label | text | Display label for option |
| name | text | Internal option name |
| order | number | Sort order in option list |
| required | boolean | Mark option as required |
| selected | boolean | Default selected state |
| template_option | object | Template option metadata (accessed via option.template_option) |
| type | text | Option type (select, checkbox, radio, etc.) |
| variant | object | Variant data (accessed via option.variant) |

**Never set `read_only` on anything a tool writes.** Verified by reading source. A
`read_only` option renders a display chip plus a hidden input, so a script that expects a
live control finds nothing to drive and every write silently no-ops. The symptom is a
tool that appears to work and an orderline with empty options. Use `hidden: true` with
`read_only: false` for an option the tool owns.

`custom_script` — the field that mounts a custom design tool onto an option — is a
custom field on **this** object, not on Product or Design. See Key Notes.


---

### Cart (16 fields)

**Note:** Cart custom fields are set via HTML form inputs during checkout, not CMS admin.

| Field | Type | Description |
|-------|------|-------------|
| expedited_shipping | text | Expedited shipping selection from checkout form |
| gift_message | text | Gift message entered by shopper |
| gift_wrap | boolean | Gift wrap option selected |
| locale | text | Shopper's locale preference |
| note | text | Order note from checkout form |
| option1 | boolean | Generic white-labelled order flag, wording configured per client. Reaches OrderHub once whitelisted. Rolling out from 2026-08. |
| option2 | boolean | Generic white-labelled order flag. Rolling out from 2026-08. |
| option3 | boolean | Generic white-labelled order flag. Rolling out from 2026-08. |
| phone | text | Shopper phone number from form |
| preferred_delivery | text | Preferred delivery method |
| rush | boolean | Standard rush delivery tier. Mutually exclusive with `urgent`. Rolling out from 2026-08. |
| rush_production | boolean | Rush production option selected (older single-purpose flag; superseded by `rush` on sites moved to the delivery-speed radio group) |
| scheduled_delivery_date | text | Scheduled delivery date if applicable |
| special_instructions | text | Special handling instructions |
| timezone | text | Shopper's timezone for scheduling |
| urgent | boolean | Faster-than-rush delivery tier (typically same day). Mutually exclusive with `rush`. Rolling out from 2026-08. |

**Naming.** `option1`–`option3` carry no underscore. All five flags must be
lowercase and whitelisted in OrderHub before they route — see
`45_ORDERHUB.md` § The five order-level boolean slots.

**Value convention.** Write the explicit strings `true` and `false`, never blank.
Blank is not confirmed to clear a cart custom field, and a flag that sticks on
`true` keeps charging the customer after they switch back. Because `false` is a
non-empty string, every Liquid test must be `== 'true'`; a blank value means the
field was never set, which reads as off.

---

### User (7 fields)

**Note:** User custom fields are set via HTML form inputs during checkout, not CMS admin.

| Field | Type | Description |
|-------|------|-------------|
| company | text | Shopper company name from checkout |
| email | text | Shopper email address |
| first_name | text | Shopper first name |
| last_name | text | Shopper last name |
| phone | text | Shopper phone number |
| preferences | text | Shopper communication preferences |
| title | text | Shopper job title |

---

### Order (5 fields)

| Field | Type | Description |
|-------|------|-------------|
| gift_message | text | Order-level gift message |
| order_notes | text | Internal order notes |
| special_handling | text | Special handling requirements |
| store_id | text | Per-store order tracking identifier (set at order time; used for multi-location fulfillment routing). Added 2026-02-27. |
| tracking_update_preference | text | Shopper's tracking notification preference |

---

### Address (4 fields)

| Field | Type | Description |
|-------|------|-------------|
| apartment | text | Apartment/unit/suite number |
| hide_address | boolean | Hide the address lines from the customer-facing UI while keeping the address data in the backend. Used for named pickup locations where the shopper should not see the physical address, but the address is still needed for order routing/fulfillment. |
| instructions | text | Delivery instructions |
| phone | text | Address-specific phone number |

---

### Subcollection (6 fields)

**Subcollection is a Collection object accessed as a child of a parent collection.**

| Field | Type | Description |
|-------|------|-------------|
| description | text | Subcollection description |
| image | asset | Subcollection thumbnail image |
| meta_description | string | SEO meta description |
| meta_title | string | SEO meta title |
| title | text | Subcollection display name |
| url_path | text | URL slug for subcollection |

---

### Promotion (6 fields)

**Promotion is a Post object accessed in promotions modal context.**

| Field | Type | Description |
|-------|------|-------------|
| active | boolean | Promotion is active/displayed |
| discount_code | text | Discount code if applicable |
| end_date | text | Promotion end date |
| promotion_message | text | Promotion description |
| promotion_name | text | Promotion title |
| start_date | text | Promotion start date |

---

### Custom_Page (5 fields)

| Field | Type | Description |
|-------|------|-------------|
| content | snippet | Page content |
| meta_description | text | SEO meta description |
| meta_title | text | SEO meta title |
| title | text | Page title |
| url_path | text | Custom page URL slug |

---

### Blog_Post Detail (8 fields)

**Blog_Post accessed as a detail/item object (vs. the Post listing context).**

| Field | Type | Description |
|-------|------|-------------|
| author | text | Blog post author name |
| blog_date | text | Publication date |
| blog_description | text | Post excerpt |
| blog_path | text | URL slug |
| blog_thumbnail | asset | Feature image |
| blog_thumbnail_alt | text | Image alt text |
| blog_title | text | Post title |
| content | snippet | Full post content |

---

### Service Detail (9 fields)

**Service accessed as a detail/item object (vs. the Post listing context).**

| Field | Type | Description |
|-------|------|-------------|
| content | snippet | Service page full content |
| service_description | text | Service excerpt |
| service_meta_description | text | SEO meta description |
| service_path | text | URL slug |
| service_thumbnail | asset | Service image/icon |
| service_thumbnail_alt | text | Image alt text |
| service_title | text | Service name |
| contact_info | text | Service contact information |
| related_services | text | Links to related services |

---

### Business Detail (2 fields)

**Business accessed as a detail/item object (vs. the Post listing context).**

| Field | Type | Description |
|-------|------|-------------|
| business_title | text | Business name |
| business_description | text | Business description/info |

---

### Value (3 fields)

**Value is typically accessed within option value iteration.**

| Field | Type | Description |
|-------|------|-------------|
| label | text | Display label for value |
| name | text | Internal value name |
| price | number | Price adjustment if applicable |

---

### Variant (3 fields)

**Variant is accessed via `option.variant` in cart loops.**

| Field | Type | Description |
|-------|------|-------------|
| id | text | Variant identifier |
| label | text | Display label for variant |
| price_adjustment | number | Price modification from base product |

---

### Template_Option (2 fields)

**Template_Option is accessed via `option.template_option` in cart loops.**

| Field | Type | Description |
|-------|------|-------------|
| label | text | Template option display name |
| value | text | Selected template option value |

---

### Static_Product (2 fields)

| Field | Type | Description |
|-------|------|-------------|
| name | text | Static product name |
| price | number | Static product price |

---

### Promo (2 fields)

**Promo is a Post object in minimal promotions modal context (vs. full Promotion).**

| Field | Type | Description |
|-------|------|-------------|
| promo_name | text | Promotion title |
| promo_message | text | Promotion description |

---

### Google_Summary (2 fields)

**Google_Summary for Google reviews/ratings display.**

| Field | Type | Description |
|-------|------|-------------|
| rating | number | Average star rating |
| review_count | number | Number of reviews |

---

### Top_Collection (1 field)

**Top_Collection is a Collection object accessed as a parent collection.**

| Field | Type | Description |
|-------|------|-------------|
| name | text | Parent collection name |

---

### Project (1 field)

| Field | Type | Description |
|-------|------|-------------|
| name | text | Project name/title |

---

### Page (1 field)

| Field | Type | Description |
|-------|------|-------------|
| title | text | Page title |

---

### School (1 field)

| Field | Type | Description |
|-------|------|-------------|
| name | text | School name |

---

### Club (1 field)

| Field | Type | Description |
|-------|------|-------------|
| name | text | Club name |

---

### Charity (1 field)

| Field | Type | Description |
|-------|------|-------------|
| name | text | Charity organization name |

---

### First_Static_Product (1 field)

**First_Static_Product is a Product object accessed as the first static product in a collection.**

| Field | Type | Description |
|-------|------|-------------|
| name | text | First static product name |

---

### Next_Option (1 field)

| Field | Type | Description |
|-------|------|-------------|
| label | text | Next option/button label |

---

### Previous_Option (1 field)

| Field | Type | Description |
|-------|------|-------------|
| label | text | Previous option/button label |

---

## Next Steps

### Phase 1: Export Current Definitions

Export custom field definitions from CMS admin for each object type:

1. **Collection** — Export current custom field definitions
   - Target file: `__custom_field_definitions_collection.yml`
   
2. **Design** — Export current custom field definitions
   - Target file: `__custom_field_definitions_design.yml`
   
3. **Post (all groups)** — Export current custom field definitions
   - Target file: `__custom_field_definitions_post.yml`
   - Includes: blog_*, service_*, business_*, faq_*, promo_*, work_*, google_*
   
4. **Option** — Export current custom field definitions
   - Target file: `__custom_field_definitions_option.yml`
   
5. **User** — Export current custom field definitions
   - Target file: `__custom_field_definitions_user.yml`
   
6. **Order** — Export current custom field definitions
   - Target file: `__custom_field_definitions_order.yml`
   
7. **Address** — Export current custom field definitions
   - Target file: `__custom_field_definitions_address.yml`

### Phase 2: Diff & Identify Gaps

1. Compare exported definitions against this codebase reference
2. Identify missing field definitions
3. Document missing descriptions for fields lacking proper labeling
4. Flag fields with incorrect type classifications

### Phase 3: Add Missing Definitions

1. For each missing field, create definition with:
   - Proper field name (lowercase, snake_case)
   - Type (text, multitext, boolean, number, asset, snippet — there is no `html` type)
   - Description from this reference
   - Any relevant UI hints or validation rules

2. Prioritize by impact:
   - Product (65 in code)
   - Collection (53)
   - Post groups (37)
   - Design (25)
   - Option (13)

### Phase 4: Generate Import Packages

1. Create `__custom_field_definitions.yml` files for each object type
2. Package each as individual tar.gz:
   - `custom-field-definitions-collection.tar.gz`
   - `custom-field-definitions-design.tar.gz`
   - `custom-field-definitions-post.tar.gz`
   - `custom-field-definitions-option.tar.gz`
   - `custom-field-definitions-user.tar.gz`
   - `custom-field-definitions-order.tar.gz`
   - `custom-field-definitions-address.tar.gz`

3. Root-level tar structure (one file per archive):
   ```
   __custom_field_definitions_[object_type].yml
   ```

4. Import at Settings > Custom Fields > Import, `https://admin.pixfizz.com/site/<site>/admin/custom_field_schemas` (not `admin/custom_field_definitions`). *Confirmed by Pixfizz, 2026-11-30.*

---

**Reference Document Version:** 1.1  
**Generated From:** Comprehensive Pixfizz Shopper v2 codebase analysis  
**Maintenance:** Update this document when new custom fields are added or existing fields are modified.

---

## Site-Specific Custom Field Patterns

These are custom field patterns seen on individual client sites. They are **not
platform-level** and should not be added to the master Shopper v2 baseline — but
they are worth documenting as real-world examples for similar use cases.

### Wholesale / Retail / Margin Pattern (2026-02-10)

A wholesale/retail client site uses Product-level custom fields to store pricing inputs that
feed into the pricing formulas:

| Field | Type | Purpose |
|-------|------|---------|
| wholesale_price | number | Base wholesale cost (source of truth for margin calcs) |
| retail_price | number | Retail price for the product |
| margin | number | Margin % or fixed-margin adjustment used by the pricing formula |

These fields are **exposed in the template-import flow** so they can be set in bulk
when importing product templates, and they are **referenced directly from the Ruby
pricing formula** on the product (e.g. `retail_price` or `wholesale_price * (1 + margin/100.0)`).

This is a useful reference pattern for any wholesale/retail dual-pricing scenario
where the same product is sold under both models — the pricing variable lives on
the product as a custom field rather than as a global Price Variable, keeping
per-SKU variation local to the product.

## The per-product export archive is also an import format

Manage Products → Product Attributes → *product* → **Export** produces an
archive that **imports** back through Product Attributes → **Import**, one
product per archive. Unlike the Static Product Importer CSV — which creates flat
products with a single price and cannot create variants — this format carries
`variant_types`, each with a full `variant_values` list. A size ladder is
therefore expressible, which makes a large catalogue a generated artifact rather
than a five-minute-per-product hand build.

**Archive shape** (gzipped `.tar.gz`, same five-empty-media-directory convention
as the Custom Type instance archive):

```
./assets/  ./fonts/  ./glb_files/  ./images/  ./pdfs/     (all empty)
./__product.yml
```

`__product.yml` holds the product row, its `custom:` hash, `linked_assets`, and
`variant_types`, then the four `__*_map: {}` keys.

**Verified behaviour:**

- **A blank `id:` is accepted** at product, variant-type and variant-value
  level; the platform assigns its own. No id reservation, no collision handling.
- **An asset-type custom field is set from a plain filename string**, with
  `__asset_map: {}` left empty. The asset must already exist in Website →
  Assets, so import the CMS backup (which carries `asset_files/`) **before** the
  products.
- **Unset custom fields simply do not appear.** The `custom:` hash of a fresh
  product contains only the boolean schema fields at `false`. Absence is not an
  error and is not the same as an empty string.
- **`price` can be a Ruby formula string.** A generated archive with blank ids, the five empty media directories, `__product.yml`, a formula string in `price` and multiple-choice variant types with priced values imports cleanly; the platform sets `price_formula: true` itself. *Verified by query, 2026-10-05.*
- **Conditional (child) variant types** go inside the parent type's `children:` list with `trigger_value_code`; shape in `22_OPTION_VARIANT_RENDERING.md` § Variant Type Exports. *Verified by query, 2026-10-05.*
- **Emit with no line folding** (`to_yaml(line_width: -1)`): a folded long description made one import fail silently (`01_CODE_GOVERNANCE_UPDATED.md` § Archive Emission). The import routes are in `18_ADMIN_NAVIGATION.md` § Bulk Update Tools, *Import and publish routes*.

**A product description over 1,024 characters fails silently.** In a per-product archive import, 1,024 characters imports (stored as 1,023 after `\r\n` normalization) and 1,025 or more throws a bare *Application error* naming no field. In the admin product form, saving an existing product with a description over 1,024 characters returns 200 and **silently fails the whole save**, not just the description: in one catalogue 94 of 169 products kept no description and no URL path for this reason. Keep `description` at 1,024 characters or fewer in any generator and assert it; longer copy belongs in a snippet-type custom field. *Verified by live bisection and by query, 2026-09-23.*

**Re-importing an archive whose `code` already exists creates a duplicate product and
assigns new IDs. It does not update.** Verified from platform experience, 6 September
2026 — this closes what this file previously flagged as untested. Product, variant-type
and variant-value IDs all change on the new object.

The blank-`id:` behaviour above is therefore not an id-reservation convenience. It is the
whole mechanism: **the archive format is create-only. There is no upsert on `code`.**

**The archive is a seeding format, not a management format.** It remains the right tool
for standing up a new site's catalogue, generating a size ladder that would otherwise be
hand-built per product, and site rebuilds. It must **never** be used to push a change to
a live catalogue: the original product stays in place alongside the duplicate, anything
resolving by ID now points at the wrong one, and the storefront shows both products.

Three consequences to carry forward:

1. **Bulk price editing cannot go through the archive.** Any interface that edits prices
   on an existing catalogue has to write through the admin API per object, not by
   regenerating and re-importing an archive.
2. **Site-rebuild runs are one-shot.** Re-running a rebuild bundle against a site that
   already has the products is a duplication event, not an idempotent refresh.
3. **Whether the Static Product Importer CSV upserts on `handle`/`sku` is not
   verified — pending confirmation.** Do not assume it behaves differently just because
   it is a different format.

**Still untested — flag before relying on:** whether `linked_assets` drives the Preview
Images panel; whether `image:` accepts a bare filename the way an asset-type field does.

**If generating the YAML, reproduce Ruby Psych's whitespace exactly.** Psych
writes a nil as `key: ` (key, colon, one **trailing space**) and a mapping or
sequence key as `key:` with no trailing space. Python's `yaml.dump` gets both
wrong. Parse a real export, re-emit it, assert byte-identical, and refuse to run
otherwise — and keep that reference export next to the generator, or the
assertion has nothing to assert against.

**Naming rule that pairs with this:** put print dimensions in the variant name
(`8x10`, `16 x 20 in`, `50 x 70 cm`) so size-aware storefront features can read
them off the platform's own rendered controls rather than needing injected data
attributes.

---

## The Standalone `__template_options.yml` Archive

**Verified live, 9 September 2026** — blank `id:` accepted and new records created on two
separate templates on one site, first attempt, no error. This is the export produced from
a template's options alone, not the whole `__print_product.yml`. Archive shape is the
usual one: `./__template_options.yml` plus the five empty media directories.

**Two traps when reusing an options export taken from another site.**

- **It carries every option on that template, not just the ones you want.** Paper,
  binding and finish options travel with the tool's own options. Where the target site
  has options with the **same codes and different values** — the normal case, since
  these codes are conventional — importing as exported replaces the target's options
  with the source site's, silently. Option codes resolve outside the archive, so nothing
  downstream detects it. **Strip the archive to the options you are actually adding.**
- **`order` collides.** Check what the target template already uses and number the
  additions above it. An export written for a template whose tool options sat at 1 to 6
  will fight a target whose own options occupy 1 to 4.

**Still untested — flag before relying on:** whether re-importing an archive whose option
`code` already exists updates in place or duplicates. Avoided rather than answered, both
times it has come up. Ten minutes on a test site settles it, and it blocks nothing until
someone tries it in anger.

---

## Prefer an Existing Snippet-Type Custom Field Over a New Snippet

A new snippet has to be created on the Shopper parent, where it becomes every lab's
default. A custom field value is site data. **Where content needs to reach the product
page, use a snippet-type product custom field that already renders there rather than
creating a snippet.**

Snippet-type product custom fields that already render on the PDP: `pricing`, `details`,
`features`, `options`, `production`, `product_footer`. A snippet-type field returns the
**rendered** snippet and holds 20,000+ characters byte-clean (see Key Notes).

**Caveat, already recorded above and repeated here because it decides the choice:**
`details`, `features` and `production` render as markup at **Collection** level but not
at **Product** level. `pricing`'s behavior at product level is **not verified — pending
confirmation**; confirm it on one product before committing a price-break table or any
other markup to it. Fallback ladder if it does not render: product-level field →
collection-level field → parent snippet.

---

## This Reference's Counts Are Stale — Regenerate, Do Not Patch

**Verified by query, 9 September 2026**, against a parent template tree and the served
custom field definition archives.

The Product count recorded in this file as **81** reads **207** on the parent template.
**121 of those 207 are custom design tool fields**, by prefix:

| Prefix | Count |
|---|---|
| `framing_` | 22 |
| `facefan_` | 19 |
| `bc_` | 17 |
| `gangup_` | 16 |
| `pu_` | 13 |
| `flyer_` | 12 |
| `sticker_` | 11 |
| `cut_` (shared) | 5 |
| `dsn_` | 3 |
| shared `tool_config`, `tool_pricing` | 2 |

The **non-tool** fields missing from this reference are enumerable and small:

| Object | Missing from this file |
|---|---|
| Product | `cover_dimensions`, `hide_from_index`, `options_layout`, `quantity_price_table`, `quantity_unit_label`, `size_unit`, `spreads_as_pages`, `subheader` |
| Design | `hide_from_index`, `hide_from_search`, `subheader` |
| Option | `hide_pricing` |
| Order | `purchase_order`, `school`, `year` |
| Address | `hide_address` |

Several of those rows have since been added to the tables above; the list is kept whole
so the gap can be checked against a fresh export rather than against memory.

**Do not try to fix the counts by hand.** This file should be regenerated from a fresh
Settings → Custom Fields export taken from a site that actually runs the custom design
tools, then reconciled against the parent tree. A hand-corrected count next to a
generated table drifts again on the next pass.

---

## Fields Seen Live But Absent From This Reference

Recorded so the next person does not conclude they do not exist. **Unconfirmed —
each needs a one-object test before being relied on.**

| Object | Field | Seen | Status |
|---|---|---|---|
| Collection | `unpublished` | 2026-08-26, in a live collection's `custom` hash | **Partly answered 2026-11-09:** it hides the collection's Shop All tile only; the collection page still opens by direct link (verified by query, 2026-11-03; `50_SHOPPER_TEMPLATE_REFERENCE.md` § 12). Earlier status: unconfirmed whether the Shopper `/site/shop` index respects it. Not the same as `blog_unpublished` or `service_unpublish`, both of which are listed above. |

This one matters because Shopper generates its shop index from **all** collections,
so a private or corporate collection is publicly listed by default unless something
hides it. Test on one collection before promising it to a client.

## Custom Field Definitions Cannot Be Renamed (2026-12)

The edit screen of a definition shows Name and Type read-only; only Description and Public can change. To "rename" a field, create a new definition with the right name, move the values over, and mark the old one as not used before deleting it. Before creating a field a tool will read, check the exact name the tool expects in its source. Screens: `/site/<site>/admin/custom_field_definitions?type=Product` (list), `.../custom_field_definitions/new?type=Product` (new), `.../custom_field_definitions/<id>?type=Product` (one). *Verified, 2026-12-03.*

## Changelog
- 2026-06-01: Added Collection field sub_collections_position (subcollection render order).
- 2026-06-30: Added hide_from_search boolean (Product + Design) — excludes a product/design from the storefront search flyout. Deployed platform-wide on Shopper.
- 2026-07-04: Clarified hide_from_search scope — affects the storefront search flyout only; the product remains available in POS.
- 2026-07-11: Added Address field hide_address (boolean) — suppresses address display in the customer-facing UI for pickup locations while keeping the backend address for order routing (Address count 3 → 4).
- 2026-07-25: Added Product field spreads_as_pages (boolean, display-only page-count doubling on the page selector). Removed blog_meta_description from both the Blog Posts group and Blog_Post Detail tables — the field does not exist; Shopper SEO Settings exposes blog_post.custom.description and blog_post.custom.blog_description instead. Normalised Product counts to 81 total / 67 template-referenced (summary stats row had drifted to 79/65), Post to 36, Blog_Post Detail to 8.
- 2026-07-28: Added Key Notes entries — product tab fields (`details`, `features`, `production`) are snippet-type at Product level and html-type at Collection level; new products start with blank custom field values by design; `manage/custom-fields` is the in-CMS authority for field types and descriptions.
- 2026-08-14: Added the checkout delivery-speed and generic order flags to the Cart table (`rush`, `urgent`, `option1`, `option2`, `option3`; count 11 → 16), with the no-underscore naming rule, the OrderHub lowercase/whitelist dependency, and the explicit `true`/`false` value convention. Noted `rush_production` as the older single-purpose flag it supersedes.
- 2026-08-11: Corrected the field type list — there is no `html` type; all 18 table rows typed `html` changed to `snippet`, and the Phase 3 type list corrected to text/multitext/boolean/number/asset/snippet. Added Key Notes for what each non-string type returns in Liquid, the `Public` flag controlling non-admin edit rights rather than storefront visibility, and large-content capacity being snippet-type only (text-type caps around 1KB). Added Section — the per-product export archive as a bulk-creation format carrying variant types and values.
- 2026-08-21: Added snippet-type custom field rendering gotcha (requires non-empty Description).
- 2026-08-29: Added Fields Seen Live But Absent From This Reference — `unpublished` observed in a live Collection `custom` hash, distinct from `blog_unpublished` and `service_unpublish`, with the open question of whether the Shopper shop index respects it (Shopper lists all collections by default).
- 2026-09-09: Closed the "Untested" flag on the per-product export archive — re-importing an archive whose `code` already exists **creates a duplicate and reassigns IDs**, it does not update. The format is create-only with no upsert on `code`: seeding and site rebuilds only, never a live catalogue change. Bulk price editing must write through the admin API per object, and site-rebuild runs are one-shot. Whether the Static Product Importer CSV upserts on `handle`/`sku` remains not verified. Added Key Notes: a custom field definition archive carries no object-type key, so the import target in admin decides the object; template options are a separate custom-field object and `custom_script` lives there, with the four-step install order for a custom design tool on a new site; Order and Cart are the same custom-field object; some fields are platform-consumed only (`lab_printer`, `lab_size`, `oversize`, `quantity_from_variants`, `ga_client_id`, `ga_session_id`) and must not be pruned on the strength of a Liquid-tree grep. Added Product fields `quantity_unit_label` and `quantity_price_table`. Added the Option rule never to set `read_only` on anything a tool writes, and the Design rule that `cart_edit_url: project-edit` must be a design custom field. Added the standalone `__template_options.yml` archive section (blank ids create records; the two reuse traps; duplicate-code behavior still untested). Added the rule preferring an existing snippet-type custom field over a new parent snippet, with the product-level rendering caveat. Added a section recording that this file's counts are stale — Product reads 207 against the 81 recorded, 121 of them custom design tool fields — and that it needs regenerating from a fresh export.
- 2026-09-16: Pointed to the new Settings → Custom Fields site-wide definitions page for porting definitions.
- 2026-09-19: Corrected the custom design tool install order — two steps, not four. Recorded that the per-tool product field families in the audit table (`bc_`, `pu_`, `framing_`, `sticker_`, `facefan_`, `gangup_`, `flyer_`, `dsn_`) are the retired configuration model, kept because live sites carry them, not because a new install needs them. Cross-referenced `26_CUSTOM_DESIGN_TOOLS.md`.
- 2026-09-24: Text-type fields cap at 256 characters (replaces the ~1KB estimate); multitext is a list field; a field type cannot be changed after creation. Added the 1,024-character product description limit that silently fails imports and admin saves.
- 2026-09-29: Design field reverse_live_preview_on_shop: what it does on touch devices. No custom field schema for variants or variant values.
- 2026-10-06: Key Notes: corrected "variants have no custom field schema" (Variants `VariantType` and Variant Values `VariantValue` are Settings → Custom Fields objects, same fields as Template Options and Template Option Values); site-wide export carries `owner_type` and the importer honors it; the no-object-key note limited to per-object archives; Pages is not an importable custom field object; values with no definition are stored as strings, so strip false keys before packaging; collection filters read any field by name (filter-only fields look unused), multitext works as a filter; multitext API writes need the array form; site kit keeps the platform-consumed fields; kiosk tip Order fields. Collection: where `banner_html` and `collection_footer` render on a filtered collection. Per-product archive: `price` may be a formula string, child variant types go in `children:`, emit with no line folding (from group D2 spill).
- 2026-10-06 (later): CORRECTED the template option limit: a text template option or text variant value holds 1,024 characters, not ~2KB. Snippet type exists only for custom fields. Added the 65,535-byte total for all custom field data on one object (projects, orders, products, users, custom type instances) and a one-place summary of length limits.
- 2026-10-17: Collection: `collection_footer` renders full width on the product page (outside `.container`), with the child CSS fix. Product: `hide_edit_in_cart` hides the `/site/project-edit` link; set it on custom tool products with no edit path.
- 2026-10-22: Key Notes: `custom_script` must be a snippet-type Template Option definition or the mount prints as raw text, with the definitions list to check on a child before any tool import; product flags without a boolean definition (or typed as text) arrive as the string `"false"` (test `=== true || === 'true'` when the definition cannot be guaranteed); product custom fields and pricing formulas are publicly readable through `/v1/products.json`, so never store secrets, costs or internal notes there. CORRECTED Product `spreads_as_pages` row: label = (value - 1) x 2, submitted value and pricing are system pages.
- 2026-10-29: Key Notes: a boolean custom field drops `false` and `0` on save (nil), so a required Yes/No that must keep "No" needs a text field; Type cannot be changed after creation.
- 2026-11-09: Fields Seen Live: collection `unpublished` hides only the Shop All tile. Key Notes: collection `features` and description run HTML on a `pdp_layout` product page; boolean save differs on a Collection admin form (stores `false`, pending confirmation). Collection: `collection_pdp_filters` row (five fields, Liquid, drives product page rows without `pdp_layout`), `options` falls back from product to collection (not verified by source), new `url_path` row (breadcrumb href). Service Posts: index cards need `service_thumbnail`.
- 2026-11-21: Key Notes: product booleans as the string `"false"`, checkout example (`shipping_unavailable` blocks delivery) and the fix by importing the definitions, no re-save; Product Attributes is the Product object. Product: CORRECTED `do_not_save` (project still created and added to the cart, only kept out of saved projects; product-level only); `shipping_unavailable` string caveat. Collection: `help_video` is the entry-card slot on `pdp_layout` size pages; `hide_pricing` does not reach static product cards.
- 2026-11-27: Key Notes: type change narrowed (delete and recreate is the safe route; an in-place change worked on an empty field and on a field with values (kept), pending confirmation for every type pair); a `snippet` user field is not in the admin user form; custom type codes take underscores, not dashes.
- 2026-11-30: Definition archives: import screen given as the confirmed `custom_field_schemas` URL.
- 2026-12-11: New § definitions cannot be renamed (Name and Type read-only), with the screens.
- 2026-12-21: Product: CORRECTED `extra_charge` units (whole currency, not cents) and that it is charged only through an Extra Fee. Design: `cart_edit_url` values, `editor` beats `btn_add_to_cart` on the projects page and fast cart, the dashboard ignores it, the definition is missing on Shopper 24 children. Key Notes: multitext as a list on user and orderline fields too; the Public checkbox decides what a shopper can write (admins exempt); definitions created by script for any object type.
