# 18 — Admin Navigation

**Authority Scope:** Pixfizz Core admin interface sections and settings only.

_Last updated: 2026-12-21_

---

## Admin Overview

The Pixfizz Core admin is the central interface for managing your store, products, orders, and settings. Since 2026-09-23 it lives at `https://admin.pixfizz.com/site/<slug>/admin/`. The old `{your-domain}/admin` address still works in a browser: it answers 301 to the same path on the admin host.

> **The admin moved host on 2026-09-23** (a security update, confirmed intentional and permanent
> by the core developer). Paths in this file are written relative to `/admin`; in a browser they
> resolve under `admin.pixfizz.com/site/<slug>/admin/`. The same deploy converted parts of the
> admin to htmx, and tools and bookmarks with hard-coded admin URLs broke (stated by the core
> developer, 2026-09-23). Two consequences:
>
> - Some admin forms and field values are now rendered client-side and are **not in the fetched
>   HTML** (for example template option custom fields and the Ace-backed `custom_script`
>   textarea). Read them from a rendered page, never from a `fetch` of the page.
> - **The API did not move.** Integrations keep calling `https://<slug>.pixfizz.com/v1/admin/...`,
>   never the admin host. See `61_PIXFIZZ_API.md` § 2.
>
> Re-check any path recorded here against the live admin before sending it to a customer.
> *Host change verified live, 2026-09-23 and 2026-09-28.*

---

## Admin Sidebar Sections

### Dashboard
Key business metrics: Gross Revenue, Orders Fulfilled, Average Order Value, Sessions, Conversion Rate. Quick links to OrderHub, community, help center.

The dashboard also surfaces active (in-progress) carts, giving visibility into carts in flight for account management and follow-up. Exact location and any configuration to be confirmed.

### Orders
- **Orders** — view/manage with status filters, CSV export, barcode search
    - **Design custom fields in the orderline CSV:** to output a design-level custom field as a column in the orderline CSV export, reference it with the nested path `custom:print_book:print_theme:<field-name>` (for example `custom:print_book:print_theme:primary_collection_path`). The standard orderline CSV cannot filter on these fields, but it can output them using this path.
    - **Money log:** the order detail page shows a payment **summary** only. The individual money log entries for that order live in Super Admin, reached with the **Show details** link on the summary. Go via Show details for per-transaction history, partial captures, or when a payment total on the order page looks wrong.
- **Abandoned Carts** — incomplete checkouts
- **Production Files** — production book files with project, page count, status
- **Projects** — end users' saved personalization projects
- **Order status form: which status emails are ticked by default.** The admin order status form (`/admin/orders/<code>`) has a send-email checkbox for every status (Pending, Draft, Confirmed, Canceled, Downloaded, Manufactured, Shipped, Error). **Downloaded, Manufactured and Shipped are ticked by default; Confirmed is not.** *Verified by reading the form, 2026-11-24.* What this means for customer emails: `32_ORDER_LIFECYCLE.md` § Which notification email fires when.
- **Order history:** `/admin/orders/<code>/history` shows the Fulfillment log with the FTP host and folder of each delivery. It is the proof that a delivery actually reached the FTP account.

### Galleries
Public galleries where customers share and view photo projects.

### Users
Customer accounts and access management.
- **API Keys** (since 2026-09-23): a section on each user's page, below Change Password and Custom Fields, with **Add API Key** at its top right. A key belongs to that user on that site; there is no site-level keys page. The full key is shown once. See `61_PIXFIZZ_API.md` § 2 for how to use it.
- **API keys for super users** are assigned in the **super admin**; such a key reaches every site that super user can access, so treat it as more sensitive than a site key. A key assigned to a super user from a site's regular admin still works and reaches only that site. *Confirmed by Pixfizz, November 2026.*
- **Service user** checkbox (on the user page in admin and super admin): marks a user that exists only for automation. A service user accesses only with API keys and cannot log in with username and password. Tick it on every user created only for API access. *Confirmed by Pixfizz, November 2026.*
- The user page sections, in order: user details (User Status, Email, names, Telephone, Category, the Admin checkbox), AI Tokens, Change Password, Custom Fields, API Keys, Promocodes, Orders, Projects, Galleries, Calendars, Addresses. *Verified from admin screenshots, 2026-09-28.*
- **The New User form (`/admin/users/new`) has only Email, Password, First Name and Last Name.** Category, Telephone and the Admin checkbox are set afterwards on the user's own page (`/admin/users/<id>`), which also carries **Send signup email** and **Log in as user**. To create an approved trade account, create the user, then open its page and set Category. Platform-level (Pixfizz CMS). *Verified from an admin screenshot, 2026-10-20.*
- **Site admin access is all-or-nothing.** The Admin checkbox is the only admin setting on a user; there are no admin roles. See `11_USER_IDENTITY_MODEL.md` § Admin / Super Admin.
- **A user's category** is the `user[category]` text field on `/site/<site>/admin/users/<id>`. The Pixfizz connector reads it (`users_find`) but cannot write it. *Verified, 2026-11-23.*
- **An account created in admin with the password left blank** (Users > Add User) can request a password reset on the storefront and receives the reset email, in the requester's session language. *Verified live, 2026-11-24.*

### Shipping
- **Shipping Services** — carrier and method configuration. A service's page is `/site/<site>/admin/shipping_services/<id>`, its price formula field `shipping_service[formula]`; a formula of `0` shows as free at checkout. *Verified by query, 2026-11-03.* (Script detail in `61_PIXFIZZ_API.md` § 13h.)
- **Packaging** — package type definitions
- **Taxes:** tax rules. The screen is `admin.pixfizz.com/site/<site>/admin/taxes/index` (`/admin/taxes` is a 404) and holds only an Import CSV form (file and Import); the CSV format is in `21_SHOPPER_CHECKOUT_POLICY.md`. *Verified live, read-only, 2026-11-24.*
- **Addresses** — address management
- **Extra Fees** — additional fee configuration. Full path: **Main Admin → Shipping → Extra Fees**. Each fee carries three fields above the formula: **Name**, **Code**, and a per-fee **Taxable** checkbox. Whether a fee is taxed is configuration on the fee — per fee, per site — not a template change and not a site-wide policy, so the same fee code can be taxable in one jurisdiction and not another. Verified by reading source (admin screenshot, 2026-09-09). For the formula itself see `30_PRICING_ENGINE.md`.

### Marketing
- **Automatic Discounts** — cart-level discounts that apply with no promo code, each driven by a Liquid formula that returns an amount. This is where they live, not under Promotions. See `30_PRICING_ENGINE.md` § Automatic Discounts for the formula patterns and the `cart.promocode_code` trap.
    - Admin routes: list `/site/<slug>/admin/auto_discounts`, new `/site/<slug>/admin/auto_discounts/new`, edit `/site/<slug>/admin/auto_discounts/<id>/edit` (on the admin host, `admin.pixfizz.com`). Platform-level. *Verified by reading source (live admin navigation), 2026-11-03.*
    - Form fields: `auto_discount[name]`, `auto_discount[code]`, `auto_discount[combines]`, `auto_discount[formula]` (Ace editor). *Verified by reading the live form, 2026-11-23.*
- **Promocodes** — promotional code management. Admin route: `/site/<slug>/admin/promocodes`. *Verified by reading source (live admin navigation), 2026-11-03.*
- **Gift Vouchers** — gift voucher / gift card issuing and tracking
    - **A voucher's value can be changed after the voucher has been created.** It is not fixed at issue. Updating the value is supported through the API, which makes it possible to top up or reset an existing voucher rather than issuing a replacement code. Useful for re-use-credit promotions where the customer already holds the code. TO CONFIRM: whether the value is also editable directly in the admin UI, and the exact API endpoint and payload.
    - Gift voucher emails are sent through the `email-shopper/templates/gift-voucher` template (see `52_SNIPPET_INVENTORY.md`).
    - **How a working Shopper gift voucher site issues the code: the Orderline Fulfilled email template, not an orderline script.** On a live gift voucher site the Super Admin orderline script is empty. The Orderline Fulfilled template's body, subject and To field are each gated on `orderline.product.category == 'Gift Vouchers'`. Inside the body the Liquid tag `{% promocode amount: orderline.unit_price, name: <name>, reuse_credit: true, applies_to_shipping: true, expires_in: '3 year' %}` creates the promo code and prints it; the codes appear under Promocodes named "Gift voucher<order code>-...". The To field sends the email to the recipient when the buyer gave one: `{% if orderline.product.category == 'Gift Vouchers' %}{{ orderline.chosen_variants['recipient'].value | default: order.email }}{% endif %}`. The product is a static product with category exactly `Gift Vouchers`, price 0, a multiple choice variant `value` priced per value and a text variant `recipient` (optional `note`). The Shopper 24 parent's `email-shopper/templates/gift-voucher` uses the same pattern with a 1 year expiry. Platform-level (the `promocode` tag and email templates). *Verified by query (website form and the site's promo code list), 2026-11-19.* Not verified, inferred from the tag: opening Preview on that email template runs the tag and creates a real code, so do not preview it on a live site. On a multi-language site, do not translate the product category: the gate compares it. Tag arguments: `61_PIXFIZZ_API.md` § 13a.
    - Voucher codes can be **embedded in fulfillment output** — printed into the production/packaging files for an order — so an online-issued voucher can be tracked when it is redeemed in store. Implemented through the fulfillment template, the same mechanism as any other per-order dynamic value (see `31_FULFILLMENT_ENGINE.md`). TO CONFIRM: the exact Liquid accessor for the voucher code on the orderline.

### Products
- **Published Products** — published products list (everything in a Collection). Renamed from "All Products" on 2026-03-30 to make it clear the listing is scoped to published items only.
  - The button that adds a product here is labelled **Publish Product** since the 2026-09-28 deploy (previously **Add Product**). *Confirmed by Pixfizz, 2026-09-28.*
- **Product Attributes** — commercial product definitions. Prices are now **editable inline** directly from the product attributes list — click on any price field, type the new value (simple price or formula), press Enter for simple prices or click OK for multi-line formulas, Esc to cancel. No need to open each product individually.
  - **The product show page is also its edit page**, at `/site/<site>/admin/products/<id>`, as for collections. `/products/<id>/edit` answers "Sorry, Application error" (500). The page carries five forms: Copy (`POST .../copy`), DELETE (`_method=delete`), the edit form (`_method=patch`, about 180 fields, Save is `input[name=commit]`), the linked assets replace form and the variant type import form. Select the edit form by its `_method`, never by position (§ Bulk Update Tools, DELETE form bullet). A partial update works: `POST /site/<site>/admin/products/<id>` with `_method=patch`, the token and only `product[description]` changed the description and left every other field as it was (*verified by query, read back, 2026-11-01*); the description field is on this page, not on `/edit` (*verified by query, 2026-11-05*). Fulfillment is the select `product[fulfillment]`, listing the site's fulfillment codes, unless the template carries a fulfillment code, in which case the row is a disabled text field (`31_FULFILLMENT_ENGINE.md` § Fulfillment Code Resolution and Precedence). Platform-level. *Verified by query, 2026-10-19 and 2026-10-21.*
  - **Copy a product: the page's Copy button** (`POST /site/<site>/admin/products/<id>/copy`, behind a browser confirm dialog, `data-confirm`). The copy is named `<name> (clone)` with a numeric code, keeps the template, price, units, custom field values and the variants (with new ids), and is in **no collection**: publish it afterwards. **Change a product's template** with the `product[print_product_id]` select on the same page, then Save. Platform-level. *Verified by query, 2026-11-04.*
  - **Variant types move with the product page's Import Variants and Export All buttons.** Import Variants posts to `/site/<site>/admin/products/<id>/variant_types/import` (`exported_file`); Export All is `/site/<site>/admin/products/<id>/variant_types/export_all`. To give a product a variant set, build the import tar from a real export and link the product page, rather than adding types and values by hand. The file format is in `22_OPTION_VARIANT_RENDERING.md` § Variant Type Exports. *Verified by query, 2026-10-22.*
    - **Change a variant export as text, never through a YAML parser or a block split.** `__variant_types.yml` nests child variant types under the parent type's `children:` list, with their values indented further. A rewrite that splits blocks on `\n  - id:` treats the child types as values of the parent, flips their `published` flag and misses their prices, and a parse-and-dump rewrite also unpublished child types. What worked: change only the `price: '<n>'` lines (regex `^(\s*)price: '([\d.]+)'$` at any indent), blank the `id:` lines when importing onto another product, and keep every other byte. Children, triggers, published states and defaults then came through equal on 88 of 88 products. Single values can also be repriced afterwards with `PUT /v1/admin/variant_values/<id>.json?sitename=<site>` (`61_PIXFIZZ_API.md` § 13g); a loop of 200 or more such writes from a browser tab can outlast the caller's script timeout and keep running, so re-read before any retry and send only the mismatches. Platform-level. *Verified by query, 2026-11-16 and 2026-11-17.*
- **Templates** — production specifications. Includes a bulk **Text Upgrade** action (shipped 2026-03-05) that applies text-box vertical alignment fixes across all templates in one step — use when migrating older templates that pre-date the current text rendering.
  - **Template option `custom_script`** is an Ace editor over a hidden textarea, `template_option_type[custom][custom_script]`. Save it with the **Custom Fields** Save button on the option page, not the top form's Save. The value is stored and exported with CRLF line ends (a browser form submit sends CRLF), while the textarea in the page shows LF; compare mounts after folding CRLF to LF. *Verified live, 2026-09-25 and 2026-09-26.*
  - **The template Versions page is a diff, not a list of XMLs.** `/site/<site>/admin/print_theme/product/<template>/versions` renders each version as `ul > li.del | li.ins | li.unchanged`. Reading its `innerText` shows deleted lines as if they were current. **Do not rebuild the current XML from it** (Corrected 2026-10-29: this line previously said the current XML is the newest diff with the `li.del` lines removed). A diff can show only the changed hunk, so whole sets go missing: one template showed 1 set on Versions and 5 on the template page. Read the current XML from the template page, `/site/<site>/admin/print_theme/product/<id>`, where it is the Ace content (`const content = "..."`). *Verified by query, 2026-10-15 and 2026-10-24.*
  - **The Templates list is paginated, 20 per page:** `/site/<site>/admin/print_theme/index?page=N`; `per_page` is ignored. A template a site gets from a template provider is **not** in the consumer's list; read it on the provider site. *Verified by query, 2026-10-24.*
  - There is no `/admin/templates/<id>` page. The template page is `/print_theme/product/<id>`, the design page `/print_theme/theme/<id>`; `/templates/<id>/...` exists only for options. *Verified by query, 2026-10-14.*
  - **To import a template export, open the Templates list** (`/site/<site>/admin/print_theme/index`) and use its **Import Template** button. Never open `/print_theme/import_print_product` as a link: it is the import form's POST target, and in a browser it shows "Sorry, Application error". Template options are imported from the template page (`/print_theme/product/<id>`, **Import Options**); `/templates/<id>/options/import` is the POST target only and answers 404 to a GET, so never send it as a link (*verified by query, 2026-11-03*). The template page also links its product attribute under **Product Attributes** (`/admin/products/<product id>`), which is where to read the product id after an import. Platform-level. *Verified by query and from an admin screenshot, 2026-10-22.*
  - **Deleting a template is a soft delete.** Its page stays at `/print_theme/product/<id>`, shows "This template has been deleted." and the Code field is blank. A 200 from that URL does not mean the template is live: check for the banner or an empty code. A deleted template can be restored. *Verified from an admin screenshot, 2026-10-20.* Designs behave the same way (`19_XML_TEMPLATE_REFERENCE.md` § Linked Layouts drive the layout picker).
- **Collections** — product groupings for storefront
  - **The collection show page is also its edit page**, at `/site/<site>/admin/theme_categories/<id>`. The `/edit` path returns 500. *Verified by query, 2026-10-05.* **Its first form is the collection DELETE form** (`button_to`, `_method=delete`) with the same action URL as the edit form, so a script that picks the form by action deletes the collection with no confirmation. Submit only the form whose `_method` is `patch` and that contains `theme_category[display_name]` (or the custom fields). Deleting a collection leaves its products and designs; recreate it and re-add the designs. *Verified by query, 2026-10-10.* See § Bulk Update Tools (DELETE form bullet).
  - **The collection image is the collection's `asset_name`**: any asset on the site, WebP included.
  - **The Collections index has no create button** (only Import). A collection is created either from the Publish Products wizard's **Create and Tick** (§ Import and publish routes), or by the form at `/site/<site>/admin/theme_categories/new`: `POST /site/<site>/admin/theme_categories` with its `authenticity_token`, `theme_category[display_name]`, `theme_category[name]` (the path), `theme_category[asset_name]` and `theme_category[description]`, which redirects to `/theme_categories/<id>`. *Verified by query, 2026-10-19 and 2026-10-21.*
  - **Hide a sub-collection:** `PATCH /site/<site>/admin/theme_categories/<id>` with `_method=patch`, `authenticity_token` and `theme_category[custom][unpublished]=1` (a partial update). It then shows neither on `/site/shop` nor on the parent collection page. The write is platform-level; `unpublished` is a Shopper template custom field and works on sub-collections only (`16_PRODUCT_HIERARCHY.md` § Collections). *Verified by query, 2026-10-21.* `unpublished` hides the collection's **tile** only (Shop All, parent page); the collection page still opens by its direct link. To close the page, unpublish every design in it: `/site/shop/<path>` then shows "Coming soon". Template-level (Shopper 24). *Verified by query, 2026-11-03.* A newly created collection shows at once as a card in the storefront's collection grids, so a collection made only to hold a studio's or tool's designs is set `unpublished` right after it is created; a studio still reads an unpublished collection through `/v1/theme_categories`. Template-level (Shopper). *Verified by query on a lab site, 2026-11-04.*
  - **There is no product-to-collection field** in `/v1/admin/products`. To find which collections hold a product, read every admin collection page (`/site/<site>/admin/theme_categories`, then each id) for `tr[data-id]` rows that link to it. *Verified by query, 2026-10-18.*
  - **Removing a product from a collection is done on the collection page**, `/site/<site>/admin/theme_categories/<id>`. The Publish Products link (`manage_products/theme_categories?print_themes=...&product_id=...&template_id=...`) only adds; it cannot take a product out. *Verified on a client site, 2026-10-27.*
  - **Collection custom fields that are Ace editors** (snippet-type fields such as `collection_filters`, `banner_html`, `collection_footer`) are not in the page's form HTML: their current values sit in the page script as `const content = "..."`. A script that saves the collection's custom fields form must read those values from the script and send them with the rest. Write route: `61_PIXFIZZ_API.md` § 13h. *Verified by query, 2026-10-26.* Read back, those values come with CRLF line ends. *Verified by query, 2026-11-05.*
  - **Name and custom fields are two separate forms** on the collection page. The name/path form holds `theme_category[display_name]` and `theme_category[name]`; the custom fields form (a PATCH of about 70 fields) holds `theme_category[custom][...]`. To write one custom field, submit that field's own form (`element.form`), not the name form. Saving the custom fields form once stores **every unticked boolean as `false`** where the collection's custom data was empty before: storefront behavior is the same, but the stored JSON changes. A site with no Collection custom field definitions shows **no custom fields form at all** until one exists. Platform-level. *Verified by query, 2026-11-03 and 2026-11-05.*
  - **Renaming a collection's path.** The path is `theme_category[name]` in the name form, and it can be changed: post that form (picked by the `theme_category[name]` field, `_method=patch`) and read back from the same URL. Products published in the collection keep their publish state, settings and ids, and their pages answer at the new path at once (`/site/product/<new path>/<url_path>`, `/site/product/c/<new path>?product=..&theme=..`). **The old path stops resolving**, so every link to it must be changed in the same sitting. On a Shopper site the links sit in the navigation snippet, in Pages entries (`page_content`) and in the descriptions of other collections (for example a "need a different size?" strip): search all three before renaming. The text replace can be scripted without retyping the bodies: read each one from `/v1` (snippet, custom type instance), replace in JS, write it back (`61_PIXFIZZ_API.md` § 13f and § 13i; a collection description through its admin form) and compare the read-back with CRLF folded to LF. The rename is platform-level; where the links live is template-level (Shopper 24). *Verified by query and live load, 2026-11-17.*
  - **The per-row Published tick saves on click.** Each Design Products row has a hidden `false` input plus the checkbox `#product-theme-<row id>`, which auto-submits its own row form. In a script, select it by that id, not by name (the hidden input shares the name). The route behind it is in `16_PRODUCT_HIERARCHY.md` § Unpublishing Does Not Make a Product Unreachable. *Verified by query, 2026-11-03.*
  - **Copy a collection, with its publications, to another site.** `GET /site/<source>/admin/theme_categories/<id>/export`, set every id to null (including `product_id` and `print_theme_id` in `product_themes`), then `POST /site/<target>/admin/theme_categories/import`. The import resolves each row by **product code plus design code** on the target site, so the whole set is published in one go, in source order, with the target's ids, as long as the templates were imported there first. Collection custom field values (for example `collection_pdp_filters`) and linked gallery assets come along. Platform-level. *Verified by query (55 designs), 2026-11-01.*
  - The **Design Products** table on that page is rearrangeable: Move to Top and Move to Bottom each resend the whole row order, so a whole collection can be re-sorted in one request. Script routes for the image, custom fields, product order and removing a product are in `61_PIXFIZZ_API.md` § 13h.
- **Fonts** / **Font Palettes** / **Color Palettes** — typography and color management
  - **Gotcha:** the default font palette tooltip implies fonts are auto-assigned, but fonts must be **manually assigned** to a palette. If a design shows fallback typography, check the palette assignment rather than assuming the admin auto-populated it.
- **Variant Types** — the commercial option types a product offers. **Variant price formulas are edited on the variant type, not on the product attribute**, at `/site/<site>/admin/variant_types/<id>/edit`. That field runs its own validator, which is narrower than Ruby — see `30_PRICING_ENGINE.md`. Verified by reading source (live admin test, 2026-09-08).
  - New variant types are created from the product (`/site/<site>/admin/products/<id>/variant_types`) and their values from the type (`/site/<site>/admin/variant_types/<id>/variant_values`). The form routes are in `61_PIXFIZZ_API.md` § 13h; the experimental `/v1/admin` variant writes opened on 2026-10-06 are in § 13g (Corrected 2026-10-09: there is now an API write, experimental). *Verified by query, 2026-10-05.*
- **Element Substitutions** — swap rules
- **Calendars** — calendar product configuration
- **Inventory tracking** — see the dedicated Inventory Management section below.

### Website (CMS)
Manages storefront content. What's visible depends on Shopper vs standalone CMS:

- **Pages** — CMS pages forming storefront URL structure (standalone CMS only — Shopper manages these automatically)
    - **Admin-only visibility:** individual pages and blog posts can be set to admin-only, so they are visible to logged-in admins but hidden from the public. Use this to stage and review content before its public release, then switch it on to publish. This is a publish gate, distinct from `d-none`, which only hides an element visually while leaving its links crawlable.
- **Layouts** — wrapper templates that pages render inside (standalone CMS only)
- **Snippets** — HTML/Liquid template fragments (building blocks of pages)
    - **A snippet override gets a new id when it is reverted and overridden again.** "Revert to parent", or deleting an override and pressing Override Snippet again, creates a new snippet row; the old `/admin/snippets/<id>/edit` link then returns 404. In run sheets, demos and help articles, link to `/admin/snippets` (search by name), and look snippets up by name in scripts. To change a value live, edit it inside the existing override rather than revert and re-override. Platform-level. *Observed on the demo site, 2026-10-28.*
- **Custom Types** — dynamic content types for flexible page content
    - **Add an instance from the custom type's own page** (`/site/<site>/admin/custom_types/<type id>`). `/custom_types/<type id>/custom_type_instances/new` is not a working link (404); link the type page instead. The form routes are in `61_PIXFIZZ_API.md` § Custom types. *Verified by query, 2026-10-19; confirmed by Pixfizz, 2026-10-22.*
    - Whether a new instance is public on save depends on the type: a Pages type without an `admin_only` field publishes every instance as soon as it is saved. Check the type's fields before creating a page you want to stage. *Observed on a client site, 2026-10-22; not verified.*
- **Assets** — file manager for images, fonts, media
- **Crawler** — website crawl management for sitemaps and product feeds. Accessed at `{domain}/admin/website_crawls`. Each crawl run lists every URL the crawler followed, with response status (200, 404, etc.) and the page that contained the link (shown in the rightmost column). Use this to track down broken internal links — the linking page column tells you exactly which snippet or page to fix.
    - **Sitemap:** generated at `{domain}/sitemap.xml`. Product feed at `{domain}/product-feed.json`. Both are platform-level features, not Shopper-specific.
    - **Storefront search reads the crawl's product feed (since November 2026).** The storefront search was reimplemented for performance and now reads the product feed that the daily website crawl generates. A product the crawler did not reach is missing from search, and a new product appears in search only after the next daily crawl. Troubleshooting a product missing from search: open the latest crawl and look for that product's URL. One cause, fixed on 2026-11-04: product links whose `href` started with whitespace were marked invalid and not crawled (browsers ignore the whitespace); the crawler now ignores it too. Platform-level. *Confirmed by Pixfizz, 2026-11-04.*
    - **`/sitemap.xml` returns 404 until the first crawl has run.** Seen on a new site with an empty storefront search index and no crawl yet. *Verified by query, 2026-09-30.*
    - **Gotcha:** the sitemap is **not** at `/site/sitemap`. Do not invent this URL. Confirm against the live admin.
    - **Gotcha (2026-02-02):** product XML feed URLs have shipped with an explicit `:80` port in the URL, making them unreachable for some consumers (Google Merchant Center rejected ~915 URLs on one site). If you see products missing from a feed with no obvious cause, inspect the raw XML for `:80` in the URLs before looking elsewhere.

> On Shopper sites, Pages and Layouts are pre-configured. You primarily work with Snippets, Custom Types, and Assets.

### Settings
- **General** — website title, timezone, language, currency, domain hosting, currency formatting. Route: `/site/<site>/admin/site/index` (form `update_site_settings`); `website[title]` is the company name the parent legal pages print. *Verified by query, 2026-11-03.*
- **Email Notifications** — email templates for order lifecycle events (14 templates)
- **Design Tool** — Design Tool Configurations (branding, features, defaults)
- **Translations** — see the dedicated Translation Support section below.
- **Webhooks** — webhook configuration for external integrations (e.g. order.created, order.status_changed, and since November 2026 `order.fulfilled`)
  - **Webhooks beyond one site** (November 2026): super users on a super account can create webhooks in the **super admin**, which fire for the event on any site of that super account; global staff can create global webhooks in the global super admin, which fire for any site. Payload shape and events: `61_PIXFIZZ_API.md`. *Confirmed by Pixfizz, November 2026.*
  - **Analytics pattern — server-side GA4 via webhook (2026-03-26):** client-side GA4 typically captures only ~10% of conversion events due to ad blockers, cookie consent drop-off, and tracking prevention. Piping `order.created` / `order.confirmed` through a Pixfizz webhook to a server-side GA4 endpoint (via a middleware like GTM Server, Stape, or a simple Cloud Function) lifts capture to ~50%+. Recommend this for any site where attribution accuracy matters for paid media decisions.

---

## Inventory Management

Pixfizz supports per-product inventory tracking, allowing you to monitor available stock and automatically reduce quantities when orders are placed.

### Enabling inventory tracking

Inventory is managed at the **product attribute level** — it is not active by default. To enable:
1. Open the Product Attribute in admin.
2. Enable the inventory tracking toggle.
3. Set the current inventory count (how many units are currently available).

### How stock is reduced

When an order includes a product that tracks inventory, the system automatically subtracts the purchased quantity **the first time** the order enters one of these statuses:
- **Confirmed (C)**
- **Draft (W)**

Stock is only reduced once — the first time the order hits either status. Subsequent status changes do not re-deduct.

### Negative stock and out-of-stock behavior

Inventory tracking **does not automatically block purchases**. If stock reaches 0, customers can still place an order — the inventory count will go negative. This gives operators flexibility but means you may want to add storefront controls.

### Liquid properties for storefront logic

Two Liquid properties are available on products for CMS-level stock management:

- `product.tracks_inventory` — boolean, true if inventory tracking is enabled for this product
- `product.current_inventory` — integer, the current stock count (can be negative)

Use these to:
- Display stock levels ("Only 3 left")
- Show "Out of stock" messaging
- Disable or hide the Add to Cart button when inventory reaches 0

Example logic pattern:
```
{% if product.tracks_inventory and product.current_inventory <= 0 %}
  <!-- show out of stock message, hide add-to-cart -->
{% endif %}
```

### Dynamic stock messaging

Pair inventory tracking with configurable product display names via Liquid (`50_LIQUID_REFERENCE.md`) to show threshold-based messages like "Only 3 left" directly in the product title or product card. The ability to block orders below a configured stock level is also available.

### Who is this for

Inventory management is designed for store owners who track physical stock or limited-quantity products — limited edition items, seasonal products, pre-produced goods, or physical items with fixed inventory.

---

## Built-in Translation Support

Pixfizz includes built-in translation support for core platform objects. This allows multi-language stores to manage translations directly in the admin and display the correct content automatically based on the user's language.

### Enabling multi-language support

1. Go to the **Super Admin**.
2. Enable **Multi-language support**.
3. Select the languages you want to support — to select multiple, hold **Command (Mac)** or **Ctrl (Windows)** while clicking.
4. Save.

Once enabled, translation options become available across supported objects.

### What can be translated

The following core objects support translation:

- **Products** — names and descriptions
- **Designs** — names, tags (layouts, backgrounds, clipart)
- **Collections** — names and descriptions
- **Templates** — names, page captions
- **Variant types and values** — the commercial options customers see on the storefront
- **Template option types and values** — production-level options

This covers both the storefront (CMS) and the design tool — customers see localized content end to end.

### Editor translations are a separate namespace, and enabling a language does not create them

**Enabling a language under Settings → Translations does not translate the editor.** Neither
does passing the locale into the theme `setup()` call. Editor strings live in their own
`editor` namespace, and if that namespace has no entries on the site, the editor opens in
English however the storefront is configured.

- Admin path: `/admin/translations?namespace=editor&locales[]=<iso>`.
- The editor-namespace translations must **exist on the site**. They are obtained by
  **exporting them from a site that already has them** and importing them into the new site;
  they are not generated by enabling the language.

Verified by reading source (theme setup call and admin translations path, 2026-09-09).
This corrects the reasonable assumption, implied by the enable flow above, that switching a
language on covers every surface — it covers the storefront objects listed above, not the
editor.

**Editor translation keys: format, and finding the missing ones.**

- **Key format.** The editor looks up `Px.t(key, default)` as `Px.translations.get(key.toLowerCase()) || default || key`: the key is the English source string, lowercased, in namespace `editor`. *Verified by query, 2026-11-23.*
- **An imported set only covers what was exported at the time.** One site's imported set lacked about 280 of the roughly 400 strings the editor bundle uses, so those showed in English.
- **Finding what is missing:** in the editor, fetch `editor_bundle.js`, collect every `Px.t("...")` literal and list those whose lowercase form is not in `Px.translations`. A few keys are symbolic, with an English default as second argument, for example "project permission error", "mobile upload prompt instructions", "badly cropped warning", "glyphs missing warning", "text cropping warning", "browser not supported message", "image upload error message", "pdf upload error message", "token error message", "project load error".
- Keys added by a layer on top of the editor live in the same namespace and need a value per site; without one the layer shows its English text.
- **Import:** YAML `namespace > "key" > <locale>: "value"`, each key and value JSON-quoted, posted as `csv_file` to `admin/translations/import_translations`; 405 keys imported in one call. The import redirects to the referrer with no flash: confirm by counting the filled `textarea[name="locale[<xx>]"]` on `admin/translations?namespace=editor&locales[]=<xx>`. *Verified by read-back, 2026-11-23.*
- Layout sample text ("Add Title") is theme data inside the layout, not a translation key.

### Where to find translations in admin

When multi-language support is active, a **"Translate"** link appears in the top-left corner of supported objects. Clicking it opens the translation page where you can manage content for each enabled language.

### Translation forms by route

Platform-level (Pixfizz admin). Paths are on the admin host.

- **One object's Translate page:** `GET /site/<site>/admin/translations/model_translations?model_id=<id>&model_type=<Product|VariantType|VariantValue|ThemeCategory>`. It has one form per attribute (Product: name, category, description; VariantType: name, description, and placeholder for text types; VariantValue: value, description; ThemeCategory: display_name, description). Each posts to `/site/<site>/admin/translations/update_translations` with `_method=put`, key `<attr> [attribute]`, namespace `builtin:<Model>[<id>]` and one `locale[<iso>]` field per language, English included. *Verified by query (storefront checked in each language after `POST /session/set_locale`), 2026-11-19.*
- **A collection's name and description per language:** for `model_type=ThemeCategory` the namespace is `builtin:ThemeCategory[<id>]` with keys `display_name [attribute]` and `description [attribute]`, one column per site language. Set the base description in English and fill the other languages there; the product page Description tab then shows the translated text per locale, no `t` key needed. *Verified by query, 2026-11-23.*
- **An English translation overrides the stored value in English.** A site whose stored data is in another language can show English this way without changing the stored values. *Verified by query, 2026-11-19.*
- **Never translate a value that Liquid compares**, for example a product category used as a gate (§ Marketing, Gift Vouchers).
- **Add one key to a namespace:** `POST /site/<site>/admin/translations` with `authenticity_token`, `locales[]=<iso>`, `namespace` (free text; a new name creates the namespace), `tr_key` (the English source string, lowercased) and `text[<language id>]` per language. Language ids differ per site (seen: en 1, el 15, bg 18, ro 19 on one site; sr 21 on another): read them from the form. *Verified by query, 2026-11-17 and 2026-11-19.*
  - The form's per-language text fields are `text[<locale id>]`; locale ids differ per site, so read them from the form. *Verified by query, 2026-11-23.*
- **The enabled languages** are the Super Admin website form's `website_settings[enabled_locales][]` (**Apply Settings**). *Verified by query, 2026-11-17.*

### How translations are applied

Translations are automatically resolved based on the user's current language. In Liquid templates, standard object properties return the translated value automatically. For example:

```
{{ design.name }}
```

This displays the design name in the current language — no conditional logic needed.

### Bulk translation management

A major upgrade shipped 2026-03-30 added:
- Built-in translation support for **products and templates** (previously only pages and snippets were translatable).
- **Automatic translation key detection** during import.
- **Per-template and per-product-variant** translation handling.
- **Export / import** flow for bulk translation editing — export all translation keys to a file, translate externally, and re-import.

### What this is useful for

- Offer a fully localized experience across storefront and editor
- Manage translations in one place (Pixfizz admin) rather than external systems
- Ensure consistency across all touchpoints (product pages, design tool, options, captions)

---

## Custom Fields, Schema Order and Bulk Export/Import

### Admin import screens (confirmed)

The admin screen each import is run from. Give only these, or a URL read from the live admin;
never build an import URL by pattern. *Confirmed by Pixfizz, 2026-11-30.*

| Import | Admin screen |
|---|---|
| Custom field definitions (site-wide, all objects or a subset) | `https://admin.pixfizz.com/site/<site>/admin/custom_field_schemas` (Settings → Custom Fields) |
| Custom types, and the instance import per type | `https://admin.pixfizz.com/site/<site>/admin/custom_types` (Custom Types index) |
| CMS backup: download and import of the CMS tar | `https://admin.pixfizz.com/site/<site>/admin/pages` (Website screen) |
| Templates: Import Template | `https://admin.pixfizz.com/site/<site>/admin/print_theme/index` |

Not import screens, never send anyone there to import: `admin/custom_field_definitions` (the
per-object definition list, used to check field names and by scripts), `admin/custom_types/import`
(a form target; opened as a page it answers 404) and `admin/cms_snippets` (not the CMS backup
screen).

### Imports and exports became background tasks (Dec 2026)

A rework of the admin import/export machinery landed on `master` between 4 and 9 Dec 2026. It
changes how every import and export screen behaves, so treat earlier notes in this section as
describing the pre-December synchronous behavior until each is re-checked on a live site.
Platform-level (Pixfizz CMS). *Read from the commit series on `master`, 4 to 9 Dec 2026; no
screen in this section has been re-verified live since. Re-check before relying on any of it.*

What the series says changed:

- **Imports and exports now run as background tasks, not in the request.** Template, design,
  collection, custom field, custom type and option-type imports and exports were each converted
  to an async task, with an `ImportExportTask` record behind them. A task is considered **stale
  after running for 15 minutes**. Workers watch a dedicated `import_export` queue. Practical
  effect: the browser no longer holds the import open, so the old habit of batching uploads to
  stay under a request timeout may no longer be the real constraint — but the browser upload
  size cap is a separate limit and is unchanged.
- **Three import modes: `add`, `merge` and `replace`,** offered in the import modal. Option-type
  imports take all three. This is the part most likely to change documented behavior: the note
  below that *"re-importing the same site-wide file changes nothing"* was written when `add` was
  the only behavior. Do not assume `merge` or `replace` is safe on a live site until it has been
  tried on a throwaway site. **Unverified and potentially destructive — `replace` has not been
  tested here at all.**
- **Dry run mode for imports.** Use it before any `merge` or `replace` on a site that matters.
- **Template options and variants import into each other.** An export of template options can be
  imported as variants and the reverse; both now use the same import method, and import order is
  kept for option types and other ordered types.
- **An invalid `cut_print` flag aborts the entire import,** rather than importing part of the set.
- **The print product query is scoped to the current website** on import, which is the fix for
  cross-site bleed when importing onto a child site.
- **Export modal lists past exports** for every type, and a worker deletes old import and export
  tasks. There is a **drag-and-drop area for imports**, and a select all/none checkbox in the
  export modals.
- **CMS backups use the new export framework.** Re-check the full CMS backup link in § More Admin
  Screens before relying on it for a backup tar.
- **Export files use a new standard with YAML frontmatter,** and exported YAML uses **string keys
  instead of symbols**. This matters for anything that reads or writes those files by script: the
  note elsewhere in this file that a JSON `__print_product.yml` with symbol keys fails was written
  against the old format.

### Settings → Custom Fields — one page for every definition

A dedicated admin page at **Settings → Custom Fields** (`https://admin.pixfizz.com/site/<site>/admin/custom_field_schemas`) lists every custom field definition on
the site, across object types. From it you can **export and import definitions for all
supported object types, or a chosen subset**, in one pass instead of visiting each object's
own custom fields screen.

- It moves **definitions**, not values.
- **Resolved 2026-09-21: the site-wide export carries the object type.** Every definition has an `owner_type` key (the per-object archive described below still does not). Admin label → class: Product Attributes → `Product`, Collections → `ThemeCategory`, Designs → `PrintTheme`, Template Options → `TemplateOptionType`, Template Option Values → `TemplateOptionValue`, Orders and carts → `Order`, Order Lines → `Orderline`, Users → `User`, Addresses (pickup locations) → `Location`, Pages → `Page`, Projects → `PrintBook`. Not yet seen: Galleries, Templates. *Verified by reading source.*
- **Variants and Variant Values are on this page too** (Corrected 2026-10-06): owner_type `VariantType` and `VariantValue`. A site-wide export from a live site held 23 `VariantType` and 3 `VariantValue` rows. *Verified by reading source (export), 2026-10-03.* See `51_CUSTOM_FIELDS_REFERENCE.md` § Key Notes.
- **`Page` rows do not import.** Definitions with `owner_type: Page` in an import file were not kept: no Pages count appeared on one site after import, and on another the importer consumed two ids for them and created neither. Do not ship Page definitions in a site-wide import file. *Verified by reading source (export ids), 2026-10-03.*
- **The importer honors `owner_type`.** One site-wide import created Product through Projects definitions in a single unbroken id run, each row on its own object. Not verified: whether an import run from one object's own custom fields page overrides `owner_type`.
- **Re-importing the same site-wide file changes nothing.** It is refused with *No custom fields were imported. They may already exist on this site.* Existing definitions are skipped, never duplicated and never updated: a changed type, description or Public flag does not propagate by re-import. *Verified live, 2026-09-21.*
- **Export the definitions of chosen object types by URL.** `GET /site/<source>/admin/custom_field_schemas/export_all?types[]=ThemeCategory` returns the definitions of that type (repeat `types[]`, for example `types[]=Orderline`). Import the file on the target's Settings → Custom Fields page; a script posts it as `exported_file` to `/site/<target>/admin/custom_field_schemas/import` with no authenticity token. A same-origin fetch of the export as a blob, posted as a File, imported 67 Collection definitions in one call ("67 custom field definitions successfully imported"). *Verified by query, 2026-12-16.*
- **Creating one definition that already exists answers 422** "Field name has already been taken" (seen on a Collection `banner_html` that an older site already had). Before adding a definition by form or script, list the object's definitions at `/site/<site>/admin/custom_field_definitions?type=<Type>` (for example `ThemeCategory`). The `custom_field_schemas` page does not show field names, so it cannot be used for this check. *Verified by query, 2026-11-04.*

### Custom type definition export/import

The **Custom Types** index page can now export and import **all, or a subset of, custom type
definitions**. It exports the **type definitions only, not the instances** — content has to be
moved separately (for example with the `/v1/admin/custom_types/<id>/custom_type_instances`
endpoint in `61_PIXFIZZ_API.md` § 13c).

The index is `https://admin.pixfizz.com/site/<site>/admin/custom_types`; the import of types, and of the
instances of each type, starts there. Both screens, Settings → Custom Fields and the Custom Types index, are
confirmed. *Confirmed by Pixfizz, 2026-11-30.*

### Reordering product custom fields — Edit Schema

Beside the custom fields on a product there is an **Edit Schema** link. It reorders which
custom fields appear at the top of the product editor.

- It is a **view preference only** — it changes presentation, never data, and never which
  fields exist.
- The order is **per admin user**, and it applies **across all products**, not to the one
  product it was opened from.
- It is freely changeable, so there is no cost to getting it wrong.
- **It saves automatically. There is no Save button** — the absence of one is not a bug and
  is the thing people get stuck on.

Stated on a client call and reproduced in admin in the same session; **verified live**, not
verified by reading source.

### A custom field definition archive has no object type in it

A custom field definition export contains one member,
`./__custom_field_definitions.yml`, and that file is a flat list of definitions with
**no object-type key anywhere in it**. The object the definitions land on is decided
entirely by **where in the admin the import is run**.

The consequence, and it is the one that bites: **one archive imported at two different
object types creates the fields on both.** Import at the wrong screen and the fields exist,
but not on the object the code reads. Verified by reading source (archive contents,
2026-09-09). See `51_CUSTOM_FIELDS_REFERENCE.md` for the per-object field inventories.

This applies to the **per-object** archives only. The Settings → Custom Fields site-wide
export carries `owner_type` on every row and its import honors it (above). Prefer the
site-wide file when porting definitions between sites.

### Bulk export and import

- **Price variables** can be bulk exported and imported from admin — a full export of every
  price variable on the site, edited externally and re-imported. Stated, not independently
  verified; a help article dated 2026-08-05 is the canonical reference.
- **Full variant exports can be exported and edited, but re-importing one never updates in
  place.** A code collision appends `-1` to every code in the set (settled 2026-09-20, see
  `22_OPTION_VARIANT_RENDERING.md` § Variant Type Exports), so an export, edit, re-import round
  trip is not a bulk price-editing route. To copy a variant set from one template to others, use
  Bulk Update Tools (below). Per-product prices are edited per product: there is no write API
  for variant prices (`61_PIXFIZZ_API.md` § 13g).

---

## Bulk Update Tools: Rolling a Change Across Live Templates

**Admin → Advanced → Bulk Update Tools** (super admin only) copies **Product Variants**,
**Template Options** and **Design Options** from one template to a chosen set of other templates
in one pass. Platform-level (Pixfizz CMS).

- **Before 2026-10-13 the Template Options copy form also listed design options** and silently ignored them on submit while still reporting success. Since 2026-10-13 it lists template options only; design options are copied under **Design Options**. A "successful" template option copy from before that date may have copied nothing. *Confirmed by Pixfizz (fix commit), 2026-10-13.*

- **This is the route for rolling a template option or a variant set across a range that is
  already live**, for example adding a custom design tool's `custom_script` mount option to every
  template in a range. Do not delete and re-import the range (imports never update in place, see
  `01_CODE_GOVERNANCE_UPDATED.md` § Never Re-Import to Update), and do not hand-edit each template.
- It copies those three things only. **Per-product values**, such as a different price per size,
  still need per-product edits after the copy.
- **XML definitions and design pages are not covered.** They need per-template edits, which can
  be scripted from a logged-in admin tab through the admin's own forms (paths relative to
  `admin.pixfizz.com/site/<slug>/admin`):
  - XML definition: the template form, `PATCH /print_theme/product/<id>` (fields
    `print_product[name|code|description|category|editor_configuration_id|fulfillment|layout]`,
    `save=Save`). The current layout is not in the fetched textarea; read it from the page's Ace
    mount script. **Writing it in a rendered page:** setting the hidden `print_product[layout]`
    textarea is wiped on Save (the Ace editor writes its own value back), and a new template is not
    created. Set the XML through the editor, `ace.edit(document.querySelector('.ace_editor')).setValue(xml, -1)`,
    then Save. *Verified by query, 2026-11-04.*
  - Add a design page: the page row's Copy form, `POST /print_theme/copy_page/<design>?page=<page id>`,
    creates a copy with the same name. Find it by its new id, rename it with
    `PATCH /print_pages/<id>` (`page[name]`) and set its XML with `PATCH /print_pages/<id>` (`page[data]`).
  - Read a page's current XML from `GET /print_pages/<id>/edit`: it is in the Ace mount script as `const content = "..."` (a JSON string). Write with `POST /print_pages/<id>`, `_method=patch`, the page form's `authenticity_token`, and `page[data]`. Layouts are print pages, so the same route edits them. The saved XML comes back with CRLF line endings. See `19_XML_TEMPLATE_REFERENCE.md` § Editing Design Pages and Layouts in Place, and § Linked Layouts drive the layout picker for the link and unlink endpoints. *Verified by query, 2026-10-03 to 2026-10-04.*
  - **Renaming a design page does not change the `name` attribute inside its page XML.** `page[name]` renames the row only; edit the XML `name` too, in the same `PATCH /print_pages/<id>` if you like (`page[name]` and `page[data]` together). *Verified by query, 2026-10-14.*
  - Preview flag on a design page: `PUT /print_theme/set_page_as_preview/<design>` with
    `page=<page id>` and `preview=1` (what the Preview checkbox does). A 2026-10-19 run sent it as
    `POST /site/<site>/admin/print_theme/set_page_as_preview/<design id>` with `page` and
    `print_theme_template[preview]` (*verified live*); use the field names the page's own form
    sends. Imported designs arrive with no "Use as preview" page and no preview image
    (`print_theme[preview_img]`, **Choose Asset Image** on the design page), and a design product
    shows no image on the storefront until it has one or the other: set both before publishing a
    range (`50_SHOPPER_TEMPLATE_REFERENCE.md`, shop tile image for design products).
  - Template option custom fields (for example `custom_script`): `PATCH /templates/<t>/options/<option>`
    with **every** `template_option_type[custom][...]` field (checkboxes as a hidden 0 plus 1 when
    on). The form is rendered client-side, so build the field list from a rendered edit page, not
    from a fetch, or the fields left out are blanked.
    Unconfirmed (conflicting test, 2026-10-05): posting only `template_option_type[custom][<key>]=`
    (blank) per key with `_method=patch` deleted those keys and **kept** `custom_script`, which
    suggests the form merges. Possibly both hold (a blank value deletes, an omitted key is kept).
    Keep sending every field until this is tested. See `22_OPTION_VARIANT_RENDERING.md` § 3.1.
  - **The template option edit page carries three forms with the same action URL** (Corrected
    2026-10-22: previously said the DELETE form was the page's only server-rendered form). Form 0
    is the DELETE form (`_method=delete`, deletes the option), form 1 the option record
    (`template_option[...]`), form 2 the custom fields (`template_option_type[custom][...]`).
    Never take `forms[0]`: pick the form by a field it must contain. `custom_script` is not a
    form field in the HTML; it is an Ace editor whose content sits in the page as a JS string
    literal (`const content = "..."` after `field_name":"template_option_type[custom][custom_script]"`).
    To save it, POST form 2 as FormData with `template_option_type[custom][custom_script]` set and
    `commit=Save`. Every other custom field travels in the same form, so checkboxes (`hidden`,
    `hide_from_cart`) survive; read back after saving. *Verified by query, 2026-10-19.*
  - **Unpublish an option without the UI:** fetch its edit page, take the PATCH form that contains
    `template_option[name]`, set `template_option[published]=0` and POST it. Returns 200.
    *Verified by query (15 options), 2026-10-22.*
  - **List a template's options as JSON:** `GET /site/<site>/admin/templates/<template id>/options`
    returns every template option on the template (id, type, name, code and the custom fields).
    Use it to enumerate what is already attached before importing, or to audit which templates
    carry a mount. *Verified by query, 2026-10-19 (229 templates) and 2026-10-22.*
  - **Design options** share the template option routes. Edit: `/templates/<template>/options/<option>/edit`; the main form posts `template_option[...]` (name, code, placeholder, min_length, max_length, pattern, crop_aspect_ratio, target_element_name, required, published). Custom fields are a separate `template_option_type[custom][...]` form. New design option: `GET /templates/<t>/options/new?print_theme_id=<design>`. *Verified by query on a Pixfizz test site, 2026-10-06.*
  - Export one option: `GET /templates/<t>/options/<o>/export` (a tar.gz with `__template_options.yml`, values and value substitutions included). Import onto a design: `POST /templates/<t>/options/import?print_theme_id=<design>` (field `exported_file`). *Verified by query on a Pixfizz test site, 2026-10-06.* The import needs an `authenticity_token`, taken from `/templates/<t>/options/new` or from the template page HTML (a `csrf-token` meta tag works too where the page has one: seen on the Templates list and collection pages, 2026-11-20) (Corrected 2026-11-21: was "the admin has no CSRF meta tag"). *Verified by query, 2026-10-18 and 2026-10-22.* **An import with `print_theme_id` creates a design option, not a template option.** To roll it across a range use Bulk Update Tools **Design Options**; Template Options finds nothing on the template and copies nothing. To create a template option, import without `print_theme_id`. *Verified by query, 2026-10-13.*
  - **In the admin, the template option import is the Import button in the Options section of the template page** (`/site/<site>/admin/print_theme/product/<template id>`, next to Add Option): a hidden form posting to `/site/<site>/admin/templates/<template id>/options/import`. Opening that URL directly answers "Sorry, not found", so never give it as a link. *Verified by reading the live admin page, 2026-11-24.*
  - **Add one option to a design without touching its others:** `GET /templates/<t>/options/export_all?print_theme_id=<seed design>`, keep only that option in `__template_options.yml`, replace any YAML alias in it (for example `zone: *1`) with the full value (the anchor may sit in an option you removed), and POST it to `/templates/<t>/options/import?print_theme_id=<design>`. *Verified on 3 designs, 2026-11-17.*
  - **Element substitutions:** a new substitution on a template option value is `GET /element_substitutions/new?owner_type=TemplateOptionValue&owner_id=<value id>&substitution_type=<type>`. Image upload options have no substitution panel (the form returns 500). See `17_DESIGN_TOOL.md` § Image crop flag. *Verified on a Pixfizz test site, 2026-10-05.* A new option value with its substitution can be scripted: POST `/templates/<t>/options/<option>/values` (`template_option_value[...]`), then POST `/element_substitutions` with `owner_type=TemplateOptionValue`, `owner_id`, `element_substitution[substitution_type|element_name|content]` (form from `element_substitutions/new?...&substitution_type=text_font_size`). The 404 that comes back is the `return_url` redirect; the substitution is saved. *Verified by export, 2026-11-17.*
  - Template options and variants created by form POST, and collection writes: `61_PIXFIZZ_API.md` § 13h.
  - **Per-object export and import:** template options export at `/templates/<id>/options/export_all`; a product's variant types export at `/products/<id>/variant_types/export_all` (returns `__variant_types.yml`, including the `custom` flags) and import onto one product at `/products/<id>/variant_types/import`. *Verified by query, 2026-09-29.* Tool install use: `26_CUSTOM_DESIGN_TOOLS.md`.
  - **Admin show and edit pages carry a DELETE form with the same action URL as the edit form.** Seen on snippets, template options, collections (`theme_categories/<id>`) and assets. On a snippet edit page the first form carrying `_method` is the DELETE form (`button_to`). Never select an admin form by its action URL: select it by a field only the edit form has (for example `[name="snippet[name]"]`, `[name="theme_category[name]"]`, `[name="asset[file]"]`), and assert `_method` is `patch` (or absent for a create), never `delete`, before posting. Picking a collection form by action alone deleted the collection with its settings and product publications (products and designs survived). *Verified by query, 2026-10-15.* The same trap is on custom type instance pages (`custom_types/<type>/custom_type_instances/<id>`, where a script that found the form by action and submitted `new FormData(form)` deleted a live landing page) and on product attribute pages (`products/<id>`). Rule for any scripted admin write: select the form by a field it must contain, refuse to submit unless its `_method` is `patch` or `put` (or absent for a create), build the FormData field by field rather than `new FormData(form)` on a form you have not checked, and keep a restore copy (an export or the source) before the write. *Verified by query, 2026-10-19.* Ace-editor values read from these pages carry `<\/script>`, which must be unescaped before posting back. Details: `61_PIXFIZZ_API.md` § 13h. *Verified by query, 2026-10-06.*

### Import and publish routes (admin tab, logged in)

Platform-level (Pixfizz CMS). Paths are on the admin host.

Admin changes deployed 2026-10-12 (confirmed by Pixfizz): large admin dropdowns are type-to-filter, search forms have a clear button, the Publish Products (manage products) workflow selects no design by default and encodes design ids in a shorter custom form in its URL. The `print_themes` range and `print_theme_ids[]` parameters below were still accepted when verified on 2026-10-13 and 2026-10-14.

- **Full template import:** `POST /site/<site>/admin/print_theme/import_print_product`, multipart field `exported_file` (a `.tar.gz`). A tar can be built in page JS (CompressionStream), so nobody has to pick a local file. *Verified by query, 2026-10-06.*
  - **How to tell whether it worked.** Success redirects to `/site/<site>/admin/print_theme/product/<new template id>` with the flash "Template successfully imported." A refused file redirects to `print_theme/index` with "Failed to import template." and no detail; a corrupt gzip creates no template and gives no other signal. Read the response URL (or the template list) after every import; never assume a 200 means a template. A same-origin `fetch` from a logged-in admin tab worked with only the `exported_file` field and no `authenticity_token` (*verified by query, 2026-11-02*); other runs sent the Templates list form's token, which also works (*verified by query, 2026-11-04*). Platform-level.
  - **Read the Templates heading before importing onto a child site.** When `print_theme/index` is headed "Templates (inherited from <parent>)", the child lists the parent's templates, not its own. An import posted to such a child still creates the template and its product on the child (variants, price, units and custom values intact, no -1), but the new template cannot be opened: `print_theme/product/<id>` and `export_print_product/<id>` render the admin 404 page with HTTP 200, and the index does not list it (it does appear in the product's Template dropdown and in Publish Products). The redirect lands on that 404 page, which still carries the flash "Template successfully imported." Check the page title, not the status or the flash, and decide first where the template should live (usually the parent that holds the templates). *Verified by query, 2026-11-25.*
  - **`__print_product.yml` may be plain JSON.** YAML is a superset of JSON, so a file that is `---` on its first line followed by `JSON.stringify(<object>)` imported with its products, variant types, values and design (10 imports). A template import can therefore be generated inside the admin page with no YAML library: build the object in the shape of a real export, write the ustar tar, gzip it with CompressionStream and POST it. *Verified by query, 2026-11-04.* The keys a real export carries still apply (`16_PRODUCT_HIERARCHY.md` § Import Behavior).
  - **JSON fails when the media maps are present.** With `__image_map` and the other media maps in the file, a JSON import answers HTTP 500 and creates nothing: their Ruby symbol keys (`:name:`) become strings. Use YAML with the symbol keys unquoted, or drop or rebuild the media maps. *Verified by query, 2026-11-17.*
- **Design-only import:** `print_theme/import_print_theme/<template>`, expects `__print_theme.yml`. **Product-only import:** `products/import?print_product_id=<template>`, expects `__product.yml`. Each is the matching section of a template export moved to the top level, followed by the `__asset_map`/`__image_map`/`__pdf_map`/`__font_map` keys. *Both routes verified by query, 2026-10-13.* From page JS, `import_print_theme/<template>` with only `exported_file` needed no token, and success ends redirected to `print_theme/theme/<new design id>`. **A folder of design imports with no file picker:** inject a drop box on any admin page of the site whose drop handler walks the dropped folder (`DataTransferItem.webkitGetAsEntry`, directory readers), routes each design tar to its template and posts them one at a time; the person drags the folder once. Keep a list of file names already sent so a second drop cannot import twice, and count designs per template afterwards. *Verified by query (456 of 456 designs, 1.4 to 3 s each), 2026-11-18.* **Many designs from one seed:** rewrite a seed design export in page JS, tar and gzip it there (CompressionStream) and post it the same way; option value ids in the tar are ignored (`19_XML_TEMPLATE_REFERENCE.md` § Design Import). *Verified by re-export (22 designs), 2026-11-17.*
- **Copy a design to another site:** `GET /site/<site>/admin/print_theme/export_print_theme/<design id>` returns a tar.gz (`__print_theme.yml`, fonts, images, assets) carrying the design options with their values, element substitutions and option custom fields, the description and the linked assets. It is a valid design import as it stands: POST it as `exported_file`, with the form's `authenticity_token` (form on `/print_theme/product/<template>`), to `/site/<dst>/admin/print_theme/import_print_theme/<template id>`. Both sites are on the admin host, so page JS can move it with no file handled by a person. Fonts are matched to existing site fonts by name; images get new ids. A second design with the same name on a site gets `-1` on the name, code unchanged. Check first that the design option codes do not collide with the destination template's own option codes. *Verified by query (24 designs), 2026-10-07.* A design export carries its clip art and backgrounds as `galleries.clipart[]` and `galleries.backgrounds[]`, each `{id, design_tags: [<folder name>]}`, where the folder name is the editor's Clipart (or Backgrounds) folder; the images travel in `images/<id>` with `__image_map`. *Read from an export, 2026-11-17.* Not verified: that a design import keeps these galleries on the new site.
- **Copy whole templates to another site from one admin tab.** Every site's admin is on the same `admin.pixfizz.com` origin, so one logged-in tab can `GET /site/<source>/admin/print_theme/export_print_product/<template id>?print_theme_ids[]=<design>&product_ids[]=<product>` and POST the returned `.tar.gz` straight to `/site/<target>/admin/print_theme/import_print_product` as `exported_file`, with no download and no file picked by a person. Pass the design and product ids you want (`16_PRODUCT_HIERARCHY.md` § Import Behavior: without them the lists are empty). Leaving out `print_theme_ids[]` exports the template without designs, which is far smaller (one print template: 0.6 MB without its design, 41.6 MB with it). *Verified by query, 2026-12-14.* Large runs: start each import and poll the target's template list rather than waiting on one long request (see the large-import bullet below). Platform-level. *Verified by query (64 templates, 127 designs, 87 products; no `-1` suffixes, no duplicates), 2026-11-05.* The ids to pass are on the source template page, in `AdminTemplateExportModal.open({ export_url, print_themes: [...], products: [...] })`: take every design id and, on a template provider, only the product whose `website` is null (the provider's own; the others are consumer copies on other sites). Posting the fetched Blob from the page means the bytes are never retyped or downloaded. *Verified by query (12 imports), 2026-11-20.*
  - A template with no design exports with `product_ids[]` only. The product attribute's custom fields (for example a `px_rates` card) travel with the export, so overwrite the source site's values on the target straight after import. *Verified by query, 2026-11-23 and 2026-11-24.*
  - **A child site's designs and templates can belong to its parent brand.** Then export, import and publish run under `/site/<brand>/admin/...`; the child path answers 404. *Verified by query, 2026-11-24.*
- **A consumer site cannot export a provider's template.** A product on a template consumer can sit on a template owned by its provider (its `print_product_id` is the provider template). The consumer's export route for that template returns a tar with **no `__print_product.yml`**. Check which site owns a template before planning a copy, and export it from that site; a target that consumes the same provider needs no copy at all (§ Template Provider and Template Consumers). *Verified by query, 2026-11-05.*
- **The Templates list shows template names, not codes.** The link text on `/print_theme/index` is the template name. Read a template's code from the `print_product[code]` input on `/print_theme/product/<id>`. *Verified by query, 2026-11-05.*
- **A design export does not carry linked layouts.** A design whose layouts come from linked designs exports with `layouts: []`, so importing it loses the links. The admin **Copy** button keeps them: `POST /print_theme/copy_theme_modal/<design>` returns a form, then `POST /print_theme/copy/<design>` with `print_product_id`; the copy is named `<name> (clone)` with a numeric code. To relink after an import, see `print_theme/link_layouts` in `19_XML_TEMPLATE_REFERENCE.md`. *Verified by query, 2026-10-08.*
- **Per-product archive import:** Admin → Products → Product Attributes (`/site/<site>/admin/products/product_attributes`). The file input `exported_file` (accepts `.gz`) auto-submits and posts to `admin/products/import`; the page redirects to the new product. A multipart `POST` to `/site/<site>/admin/products/import` from page JS works too, with no authenticity token taken from the form; the response URL is the new product. A failure redirects back to the referring page with no product and no error (see `01_CODE_GOVERNANCE_UPDATED.md` § Archive Emission for one cause). *Verified by query, 2026-10-05.*
- **Add a static product to a collection.** *Corrected 2026-11-13:* the `GET .../theme_categories/<collection id>/add_products?products[]=<product id>` link documented here on 2026-10-05 now answers Not Found. The collection page's **Add Static Product** button opens a picker loaded from `/site/<site>/admin/theme_categories/<collection id>/static_products_picker` (search box, 20 rows per page with `?page=N`, products already in the collection shown checked and disabled), then **Add Selected Products**. By script: `POST /site/<site>/admin/theme_categories/<collection id>/add_products` with `authenticity_token` and `products[]`. Rows append in call order. Never send anyone a GET `add_products` link. *Verified on two client sites, 2026-11-10 and 2026-11-11.*
- **Publish design products to a collection: use the wizard route.** *Corrected 2026-10-14:* `POST /admin/theme_categories/add_themes.json` (with `product_id`, `category_ids[]`, `theme_ids[]` and the CSRF token) now answers `{"error":"Not Found"}` and adds nothing (row count unchanged on re-read; also seen on 2026-10-12 on both the `/admin` and `/site/<site>/admin` paths, and on a template provider site on 2026-10-13). The Publish Products wizard can be driven by URL: `GET manage_products/print_themes?template_id=<tpl>&theme_category_ids[]=<cid>` (tick designs; the hidden `print_themes` field becomes a position range such as `9-24`), then `GET manage_products/product_attributes?continue=1&...&product_id=<pid>`, which lands on `manage_products/theme_categories?...`; its form POSTs to `manage_products/publish` with `authenticity_token`, `print_themes` (design positions, see below), `product_id`, `template_id`, `parent_id=''`, `theme_category_name=''` and `theme_category_ids[]`. The button reads "Publish N designs to 1 collection", the rows land published and append in call order. The last step opens directly: `/site/<site>/admin/manage_products/theme_categories?print_themes=<range>&product_id=<pid>&template_id=<tpl>&theme_category_ids%5B%5D=<cid>` (or `print_theme_ids[]=<id>` per design), which also pairs designs with the right product attribute. On a consumer site, `manage_products/product_attributes?continue=1&template_id=<provider tpl>&print_theme_ids[]=<theme>&product[name]=..&product[code]=..&product[price]=..&product[category]=..&product[fulfillment]=` returns the form with `product_id=new`, so the publish creates the lab product; the redirect to `manage_products/published` carries the new id. Design products only; static products use `add_products` above. *Verified by query, 2026-10-12 to 2026-10-14.*
- **The publish POST needs `print_themes` positions, not design ids.** (Corrected 2026-10-22: the bullet above previously said the publish form takes `print_themes` or `print_theme_ids[]`.) Seen from 2026-10-20: `POST manage_products/publish` with `print_theme_ids[]` publishes nothing: it answers 200 and redirects to `manage_products/print_themes?...`, the "choose at least one design" step. Send `print_themes=<positions>` with the `authenticity_token` read from the `manage_products/theme_categories` step, plus `product_id`, `template_id`, `theme_category_name=''` and `theme_category_ids[]`. `manage_products/available_designs.json` also answers 404 (with `add_themes.json`). *Verified by query (68 designs), 2026-10-19 and 2026-10-20.*
- **How `print_themes` encodes designs.** It lists **design positions**, not ids: the `print_theme_position` checkbox values on `manage_products/print_themes?template_id=<t>`, which are **0-based** (`0-84` is all 85 designs of a template; `0` is the only design of a one-design template). **`print_themes=0` means position 0 only**, never "all designs": on a multi-design template a link built with `0` publishes the first design alone. Ranges and single positions are joined with dots: `52-72.74-77`, `15-29.31`, or a plain dot list `0.1.2.3`. The same page lists the template's designs with their names. One run per template; rows land published. *Verified by query, 2026-10-19 to 2026-10-21.* A comma list (`0,2`) or brackets redirect back to `print_themes` with no form; the page's own `encodePositions()` builds the dotted string. Positions can have gaps (one template had no position 85 and went up to 90), so read positions and names from `input[name=print_theme_position]` on `manage_products/print_themes?product_id=..&template_id=..` and pick by name or code, never by order. One `manage_products/publish` POST can then publish a whole chosen set into a collection. *Verified by query, 2026-11-17.*
  - **Positions belong to each template.** In one set of eight templates, seven had the same designs at 55-111 and one at 56-112, so never reuse a range across templates: read positions by design name from each template's list page, then check "N of M designs chosen" before publishing. Positions are also not the order of the template's designs in the storefront `/v1` themes list; building a range from API order published a design into the wrong collection. *Verified by query, 2026-11-23 and 2026-11-24.*
- **The publish POST works as a plain `fetch`.** From any logged-in admin tab: GET `manage_products/theme_categories?print_themes=<ranges>&product_id=<pid>&template_id=<tid>`, read `#theme-categories-form` (`authenticity_token`, `print_themes`, `product_id`, `template_id`), add `theme_category_ids[]=<collection id>` and POST it urlencoded to `/site/<site>/admin/manage_products/publish`. No jQuery and no CSRF header are needed; the form token is enough. Success: the response URL is `manage_products/published?...`. The product id for a template is the `product_id` radio on `manage_products/product_attributes?print_themes=<ranges>&template_id=<tid>`. Read back on the admin collection page, then the storefront `/v1/theme_categories.json` (current within a minute). *Verified by query, 2026-11-25.*
- **The design list page shows names, not codes.** The cards on `manage_products/print_themes?template_id=<tid>` carry only the position checkbox, the design name and the picker image; there is no design code. Positions are not in list order: pick by label. Unpublished designs with no SKU are listed here too (they are not on `print_theme/product/<tid>`), so check a name there before creating designs for a new theme. Confirm by code afterwards on the admin collection page, which does show codes. *Verified by query, 2026-11-24 and 2026-11-25.* Which list shows unpublished designs: `16_PRODUCT_HIERARCHY.md` (Checking a design's content without the editor).
- **Before building sizes that look missing, list the site's own templates.** A size list built from collections only sees published products: one range showed 72 "missing" canvas sizes whose templates and products all existed, never published, so no resize or import was needed. `GET /site/<site>/admin/manage_products/print_products?category=<category>&source=your&source_website_id=<website id>&page=N` with the header `HX-Request: true` returns one `.card[id^=template-card-]` per template with its id, the design id (`px-design-preview` `design-id`), the name, and a `.collections-pill` when the design is in a collection. Publishing such a template's design links the existing product; no copy is made. Never-published products also missed later per-range fixes (a variant type palette, a template option added to the published range): check those before publishing. *Verified by query, 2026-11-16.*
- **The publish link for an imported template.** After any template import, open `https://admin.pixfizz.com/site/<site>/admin/manage_products/theme_categories?print_themes=0&product_id=<product id>&template_id=<template id>` (ids read from the admin after the import: the template page links its product). It opens on the wizard's Collections step: tick the collection, or create one with **Create and Tick**, then Publish. Use a position range in `print_themes` for a template with several designs. A product attribute page has no route to a storefront collection: never send anyone to the product page to add a collection. *Confirmed by Pixfizz, 2026-10-22; route verified by query, 2026-10-20 to 2026-10-22.*
- **`product_id=new` creates the product attribute at price 0 with minimum units 1.** Set the price and units on the product page after publishing. *Verified by query, 2026-10-26.*
- **Publishing onto an existing product.** The wizard's Product Attributes step offers the site's existing product attribute for the template (`product_id` radio, pre-selected) next to "new". With `product_id=<existing id>` the three wizard requests (`print_themes`, `theme_categories`, `publish`) add the chosen designs without creating a product; `GET manage_products/product_attributes?continue=1&...` redirects to `theme_categories`. To publish an existing product to **one more** collection, open `manage_products/theme_categories?print_themes=0&product_id=<existing>&template_id=<tpl>&theme_category_ids[]=<new collection>` and post the form with only that collection id: the row is added and the first collection gets no duplicate. *Verified by query, 2026-10-19 to 2026-10-21.*
- **Create a collection inside the wizard: Create and Tick.** The Collections step has a **Create and Tick** button, a submit with `formaction` `/site/<site>/admin/manage_products/create_theme_category` that sends the whole publish form plus `parent_id` (a collection id, or the "Top level" option) and `theme_category_name`. It creates the collection (the name is slugged and prefixed with the parent path, for example `<parent path>/<new-name>`) and returns the same step with the new collection ticked ("Publish N designs to 1 collection"); posting that form to `manage_products/publish` then publishes. *Verified by query, 2026-10-21.* This is also the route on a site with **no collections yet**: posting the plain publish form to `manage_products/publish` with only `theme_category_name` filled answers "Please choose at least one collection." and creates nothing; post it to `create_theme_category` first. On the Select Designs step each design card's id is `print-theme-card-<design id>`, in the same 0-based order as the positions. *Verified by query, 2026-11-04 and 2026-11-05.*
- **Publish many products into one new collection:** create the collection once with `POST manage_products/create_theme_category` (returns the new id), then per product `POST manage_products/publish` with `print_themes=0`, `product_id`, `template_id` and `theme_category_ids[]=<new id>`. The design's other collections are not touched. *Verified by query, 2026-11-24.*
- **Consumer publish: the Price row is pre-filled from the provider product.** On a consumer of a template provider, the Product Attributes step pre-fills `product[price]` (a textarea that takes a formula) with the provider product's price. When that formula uses a price variable the consumer site does not define, the step answers "Price isn't valid" and will not continue: send the price in the GET (`product[price]=<price>`) with `product[name]`, `product[code]`, `product[category]` and `product[fulfillment]`, and the wizard goes to Collections with `product_id=new`. Change only the price: on a supplier (print on demand) template the product code must stay the supplier's code. The Fulfillment Code row follows the provider template (`31_FULFILLMENT_ENGINE.md` § Fulfillment Code Resolution and Precedence). What the new product carries is in `16_PRODUCT_HIERARCHY.md` § Publishing Another Site's Template. *Verified by query, 2026-10-19 and 2026-10-20.*
- **A template the site is not offered** redirects the `product_attributes` request to the template list, so a script must never take `forms[0]` from that response. *Verified by query, 2026-10-18.* On a new Shopper child, a template from the Pixfizz templates site (a template provider in the same super account) was offered to `manage_products/product_attributes?continue=1&template_id=..&print_themes=0&product[name]=..&product[price]=..` and published with `product_id=new`; a template owned by another ordinary site in the same super account answered "Please choose a template" and had to be copied by template export and import. *Verified by query, 2026-11-06.* Pending confirmation with the core developer: the Super Admin help text says sites in the same super account already share templates (§ Template Provider and Template Consumers); it is not confirmed whether that sharing covers the publish wizard or only sites flagged as template provider.
- **Read collections back from the admin host.** A fetch from an admin page to `https://<site>.pixfizz.com/v1/...` fails CORS, and a `catch` that turns it into an empty result reads as "0 rows". `/v1/theme_categories/<name>.json?sitename=<site>` on the admin host works same-origin. *Verified by query, 2026-10-20.* The public `/v1/theme_categories` JSON can lag a product custom field update by several minutes (a value read back as the old one after it was changed): re-read after a few minutes, or read the product itself, before calling a write failed. *Verified by query, 2026-11-03.*
- **A large full import (`import_print_product`) can take over a minute.** Poll the template list (`/admin/print_theme/index`, paginated with `?page=N`) rather than waiting on the response. *Verified by query, 2026-10-13.*
- **A template import that timed out on the caller's side can still land, and a retry then lands a second copy with a `-1` code.** Run a scripted import as a background request and poll the template list (`/admin/print_theme/index`) before any retry; never retry on a timeout alone. Duplicate suffix behavior: `16_PRODUCT_HIERARCHY.md` § Import Behavior. *Verified by query, 2026-11-06.*
- A failed full import answers 500 and leaves a partial template; the 500 page gives a reference to look up under Admin → Error Query (`16_PRODUCT_HIERARCHY.md` § Import Behavior).

*Bulk Update Tools scope confirmed by Pixfizz, 2026-09-26 and 2026-09-29. The per-template routes
verified live on a 90-template range, 2026-09-27.*

---

## Website Settings Worth Knowing

- **Website → Crawler.** A daily automatic crawl keeps the sitemap and product feed current; a manual crawl is super-admin only. There is a per-site field for the sitemap URL. *Stated on a client call, 2026-09-22.*
- **Website → robots.txt** is editable in admin, as a second way to block crawling alongside page-level meta tags. *Stated on a client call, 2026-09-22.*
- **Advanced → Redirects** holds 301 redirects as JSON (an outer array of `[from, to]` pairs; a bare single pair silently fails). It is tucked away deliberately because a bad redirect can break the site. *Stated on a client call, 2026-09-22.* Route: `/site/<site>/admin/pages/redirects`, one JSON textarea `website_redirect_config[json_redirects]` with an **Update** button; to add a rule by script, parse the array, append the pair and submit the form. *Verified by query, 2026-11-17.*
- **The site default fulfillment is a text field and may hold Liquid.** `website[default_fulfillment]` (Settings → General, `/site/<site>/admin/site/index`) can be a plain destination code or a Liquid expression that returns one (for example a code chosen by the order's address). A product set to "Website default" sends `product[fulfillment]` as `""`. `/site/<site>/superadmin/fulfillment_settings` lists every destination of the super account, not only this site's, so find the site's destination from that default code. *Verified by query, 2026-10-24.*
- **Website → Snippets** has a **Search CMS** box that full-text searches snippet content. On a child site the list shows only that site's overrides (`13_TEMPLATE_BOUNDARIES.md`).
- **A snippet saved through an admin form comes back with CRLF line endings.** The content is otherwise unchanged; normalize line endings before calling a read-back a mismatch. Platform-level. *Verified on a client site, 2026-11-17.*
- **Super-admin password reset** from the regular admin currently throws an application error; it is a known bug. Reset it from the super admin panel until fixed. *Confirmed as a bug by the core developer, 2026-09-23.*

## Pixfizz Kiosk App — Idle Timeout

The Pixfizz Kiosk desktop app (download at `my.pixfizz.com/kiosk`; staff guide at `my.pixfizz.com/kiosk/guide`) locks the computer to the site's kiosk domain, allows USB image import, and has its own idle timeout that **defaults to 4 minutes** and can be set to 0 (off). This timeout is separate from the storefront's post-order logout (`21_SHOPPER_CHECKOUT_POLICY.md` § Kiosk Sessions). A site that turns it off to stop customers losing carts mid-order also loses the only logout that does not depend on reaching the thank-you page. *Stated on client calls, 2026-09-22 and 2026-09-24.*

### Pixfizz Kiosk app 1.x: what staff need to know

From the published staff guide (`my.pixfizz.com/kiosk/guide`, source `src/content/kiosk-guide.md` in the myPixfizz repo), version 1.0.x, November 2026. Point customers at the guide for steps; these are the facts that come up in support.

- **Requirements:** Windows 10 or 11, internet, a Windows administrator name and password for install and every update. The installer is unsigned, so Windows SmartScreen shows "Windows protected your PC" (More info, Run anyway). Installing over an older version keeps the settings.
- **Setup fields:** Kiosk URL (the store address), Terminal number (1 to 999, one per kiosk), Store ID (only for multi-store labs Pixfizz has given one), Staff PIN (4 to 8 digits).
- **Staff menu:** Ctrl + Alt + Shift + X on a keyboard plugged into the kiosk, then the PIN (five wrong PINs lock it for one minute). It holds Exit kiosk, Configuration (including Reset settings) and the installed version. A forgotten PIN: an administrator edits `exitPin` in `C:\ProgramData\PixfizzKiosk\kiosk.json` and restarts the PC.
- **Reset settings (defaults):** idle reset 4 minutes (0 = off), "Still there?" countdown 30 seconds, and longer waits of 5 minutes while a phone upload QR is open, while a USB upload is moving (stuck upload) and while a third-party payment or captcha box is in use (secure box). A Start over button (default left edge) appears once there is something to clear. The screensaver delay cannot be shorter than the longest wait plus the countdown.
- **A reset clears the customer's photos, basket and sign-in** and returns to the store's start page.
- **Photo sources (1.0.7+):** besides USB sticks and memory cards, the photo picker now lists **external USB hard drives** and any **folders on the kiosk PC** that staff add under Configuration, then Photo sources (for example `D:\Kiosk photos`). Each folder can have its own PIN: staff type it in the picker to open that folder for one customer, and it locks again when the kiosk resets. The picker title reads "Select your photos". Hard drive support was not tested on hardware by the developer at release.
- **USB file types:** on by default JPEG, PNG, HEIC/HEIF and PDF; WebP, TIFF and DNG can be turned on. **A stick that "looks empty" usually holds a type that is turned off** (TIFF or raw).
- **Updates:** a terminal already on 1.0.6 is offered 1.0.7 through this update tab. The app checks at start and every 4 hours and downloads in the background; an "Update available" tab shows bottom right. **Nothing installs on its own:** staff press Update in the staff menu and enter an administrator password; settings are kept.
- **Unattended restart** needs three one-off steps on the PC: the app's Enable auto-restart script (run as administrator for the kiosk's Windows account), Sysinternals Autologon for a limited account, and the BIOS "Restore on AC power loss" set to Power On.
- **Log for tickets:** `C:\ProgramData\PixfizzKiosk\logs\kiosk.log`. Ask for it with the version from the staff menu.

*Verified by reading the published guide source, 2026-11-20. Update mechanism (version check URL, release flow) stated by its developer, 2026-11-18.*
*1.0.7 changes (hard drives, Photo sources, per-folder PIN, picker title) stated by its developer, 2026-11-26; not verified on a terminal.*
## Admin Login: Two-Factor and Passkeys

Platform-level (Pixfizz CMS). Rolling out from 2026-09-28: super users first, then site admins. *Confirmed by Pixfizz, 2026-09-28.*

- Admin login runs through `login.pixfizz.com` and adds a **TOTP challenge** (an authenticator app).
- A user can also register a **passkey**. Once a passkey is registered, login requires it, unless an authenticator app is registered too, in which case the app is offered as the alternative.
- **Passkeys are bound to a device; an authenticator app works on any device.** An admin who signs in from more than one computer should register an authenticator app as well as a passkey, or they are tied to the device that holds the passkey.
- **Impersonated sessions** (logging in as a user from admin) expire after **30 minutes of inactivity**.
- **2FA is enforced for every admin since 2026-10-14.** An admin locked out (for example a lost phone with the authenticator app) is recovered by a super admin resetting that user's 2FA; the super admin must complete 2FA themselves before resetting another user's. *Confirmed by Pixfizz, 2026-10-14.*
- Super admin location: see § Super Admin below.
- **"Sign in expired" on every login means a bookmarked hand-back link.** Sign-in goes through `login.pixfizz.com`, which returns the user to the admin with a one-time link. A bookmark taken on that page stores a used link and shows "Sign in expired" each time. Replace the bookmark with `https://admin.pixfizz.com/site/<site>/admin`. *From support ticket #1307, 2026-11-16.*

## Super Admin

Cross-website management layer (for organizations managing multiple Pixfizz websites).
Super admin now lives on the admin host: `admin.pixfizz.com/superadmin`, with deep links of the form `admin.pixfizz.com/site/-/superadmin/...`. Old `login.pixfizz.com/superadmin/...` links return not found. Signing in needs the second factor (§ Admin Login). *Verified live, 2026-09-25; entry URL confirmed by Pixfizz, 2026-09-28.*

### Customer Super User Access
- **Websites** — manage all Pixfizz websites, configuration, feature flags, integrations
- **Super Users** — admin access across organization
- **Orders** — cross-website order aggregation and search
- **Fulfillment** — configure fulfillment destinations (FTP and HTTP endpoints). A destination's template page is `/site/-/superadmin/fulfillment_settings/<id>/templates/<template id>` (Ace editor, field `fulfillment_template[template]`); a new template is `.../templates/new`. The `/edit` routes answer 404 or 500. *Verified by query, 2026-10-14.*

### Website Management (Super Admin)
Per-website configuration includes:
- Core settings (name, subdomain, theme, language, currency)
- Feature flags enabling/disabling platform capabilities
- External integrations (Shopify, Etsy, Google OAuth, Dropbox, HappyAR, ReCAPTCHA)
- Website inheritance — share Design, Products, Tax, Email configurations across websites

**Products inheritance shares the parent's records; it does not copy them.** A new Shopper site set to inherit Products from another site returned the same 39 collections with the **same collection ids** and the same 363 products as the parent. Consequences:

- Any product, price, collection or collection custom field change made through either site changes both. A per-site markup on inherited products is not possible: give the child its own products instead.
- Identical collection or product ids on two sites mean shared records, not a copy (this answers the inheritance test left open in `01_CODE_GOVERNANCE_UPDATED.md`, for Products inheritance).
- Products inheritance brings the catalog only. The inheriting site had no snippet overrides and no custom types of its own while the parent had many, so Pages custom type instances (landing pages, studio entry pages) do not come across: the inheriting site needs its own Pages custom type and instances (`13_TEMPLATE_BOUNDARIES.md`).
- Pattern for a group of sites that should share one catalog but price independently of an existing lab: a dedicated product parent site that holds only that catalog, which every site in the group inherits.

Platform-level. *Verified by query, 2026-11-05.* For how fulfillment codes resolve on an inheriting site that has no child product, see `31_FULFILLMENT_ENGINE.md` § Fulfillment Code Resolution and Precedence.

**Re-pointing a site's CMS (Design) parent needs the global website form.** The website form opened from a site's own super admin (`/site/<site>/superadmin/websites/website_form/<id>`) lists only the sites already related to it in the parent dropdowns (`website[parent_id]` for Design). The global form, `/site/-/superadmin/websites/website_form/<id>`, lists every site. To make a standalone Custom CMS site a Shopper 24 child, open the global form and set **Design** to the Shopper 24 parent. Platform-level, staff step. *Verified by query, 2026-11-03.*

**Moving a Shopify + Pixfizz site onto Shopper 24** is also done in place on this form (Design parent from the Shopify master to the Shopper 24 parent). Every other field round-trips. What the site then lacks and what to clean up: `13_TEMPLATE_BOUNDARIES.md` § Moving a Shopify + Pixfizz Site onto Shopper 24 in Place. *Verified by query, 2026-12-16.*

**Moving a live Custom CMS site onto Shopper** is done in place: load a Shopper child's CMS backup onto the old site and re-point its Design parent as above, rather than moving the domain to a new site. Users, passwords, orders, gateway configuration and the domain stay where they are. Custom Types and their field definitions do not travel in the CMS tar: copy them separately (Custom Field Definitions Export All / Import with `type=CustomType`, then the custom type instances; `13_TEMPLATE_BOUNDARIES.md`). *Verified by query, 2026-11-03.*

> Some Super Admin features are managed by Pixfizz staff. The customer-facing view is deliberately focused.

---

### Semi-Inheritance — Granting a Parent Lab's Templates to a Child Site

For a child site to publish a parent lab's templates, the **parent's Super Admin** adds that
child site to the template's site list. Nothing on the child can grant this.

Once the site has been added:

- The template becomes selectable on the child's **Publish Products** screen.
- Selecting it **auto-populates the product code from the template code**.
- **That auto-populated code stays editable by the child admin**, and editing it is exactly
  how print-on-demand price lookups silently fall to zero — see `45_ORDERHUB.md`.

Stated on a client call, not independently verified against the Super Admin screen.

### Template Provider and Template Consumers

A site can be set up as a **Template provider**: Super Admin → Websites → open the site →
**Danger Area** → Template provider. A provider site has a **Template consumers** list. Adding a
site to that list makes **every** template on the provider appear in the consumer site's Product
Attribute **Template** dropdown. On one consumer site the dropdown went from 234 to 521 options
after it was added to a provider. Platform-level (Pixfizz CMS). *Verified live, 2026-10-05.*

This is whole-library sharing, set on the provider. Semi-inheritance (above) grants one

**"Show other sites' collections" (November 2026).** An admin view lists which sites a product or design is published to, and in which collections. Use it before changing or unpublishing a shared template on a provider site. Admin path: to confirm. *Confirmed by Pixfizz, 2026-11-24.*
template at a time.

**Setting it up.** The website form in Super Admin carries **Template provider**
(`website_settings[template_provider]`) and **Template consumers** (add by subdomain). Its help
text: sites in the same super account already share templates; the consumers list is for sites in
other super accounts. Adding a consumer from a staff session is
`POST /site/-/superadmin/websites/website_form/<provider website id>/add_template_consumer` with the
form's `authenticity_token` and `subdomain=<consumer subdomain>`; the response re-renders the
consumer list. Removing one is the `remove-template-consumer-form` with `consumer_website_id`. Super
admin only, so it stays a staff step. *Verified by query, 2026-10-18 and 2026-10-19.*

**Where Pixfizz-built templates live.** Any template Pixfizz builds, custom design tool templates
included, is held on Pixfizz's own template provider (pxtemplates.pixfizz.com), and customer sites
get it as template consumers: never by importing a copy onto the customer site, and never by making
the demo site or a lab site the provider. A customer site in another super account needs the
consumer add above. IPI MSP designs stay on the msphub provider. *Pixfizz rule, confirmed by Pixfizz,
2026-10-21.*

**Publish Products tabs and sources.** Publish Product (`/site/<site>/admin/manage_products/print_products`)
shows the tabs **Your Templates** (`source=your`), **Pixfizz Templates**, **3rd Party Templates**
(`source=third`) and **Print on Demand** (`source=pod`), with a **Template provider** filter. A
provider's templates are listed with `?source=your&source_website_id=<provider website id>`, then
`&category=<template category>` for one category's templates; each links to
`manage_products/print_themes?category=..&template_id=<id>`. **Provider templates that carry no
product attribute are listed too**, with their design counts (verified by query, 2026-10-20), and
publishing one with `product_id=new` creates the consumer's product attribute on the provider
template (verified by query, 2026-10-21). Platform-level.
**A provider that is a print on demand source is listed under Print on Demand only.** Its products
appear on the **Print on Demand** tab, not under **3rd Party Templates**, so a consumer looking for
that provider in the Template provider filter on the other tabs will not find it. *Reported on a
support ticket, 2026-11-08.*

**Template dropdown grouped by source (from 2026-10-21).** In Manage Products, the template dropdown groups templates by their source website and shows the template provider's logo. Only 8 template categories are listed at first, with a **+ show more** link for the rest. *Observed in release commits 2026-10-20 to 2026-10-21; behavior not verified.*

**What puts a supplier on the Print on Demand tab.** No field on the website form or the super
account form separates print on demand sources from other provider sites (*verified by query,
2026-10-18*). For a supplier that is already a print on demand source, adding the lab as that
supplier's Template consumer is what puts it on the lab's Print on Demand tab (*verified by query,
2026-10-18*: the supplier appeared on two labs' tabs once they were added, and products were
published to each). A lab that is a consumer of a provider which is not a print on demand source
gets nothing on that tab. Reading that fits both results (*inference, not verified in code*): the
tab lists the platform-coded print on demand sources that the site consumes or shares a super
account with, so making a new supplier a print on demand source is a developer change, while
enabling an existing supplier for a lab is a super admin consumer add.

**What a consumer actually gets when it publishes a provider design.** Publishing a provider template on a consumer site (Products → Publish Products, or the wizard route in § Import and publish routes) puts the **provider's own design** in the consumer collection: same theme id, with the provider's design custom fields. The product attribute is a **new record on the consumer**, with empty custom fields. On the provider itself the same publish links the provider's existing product, with no copy. Consequence: template options and their `custom_script` (for example a Live Finish mount) live on the **provider template**; editing them there changes every consumer at once, and there is nothing to edit on the consumer. To bulk edit a mount across a provider range, list a template's options as JSON with `GET /site/<provider>/admin/templates/<tpl>/options` and `Accept: application/json`, then post each option's custom fields form as in § Bulk Update Tools. *Verified by query, 2026-10-14 and 2026-10-15 (253 templates edited, read back).*

**A provider mount must not hard-code site facts.** Because the mount renders on every consumer, any store fact written into it (store address, pickup text) shows on the consumer's storefront: a consumer showed the provider lab's own street address. Read the fact from the **rendering** site instead: snippet tags inside a mount resolve on the site that renders the page, so `{%- capture store -%}{% snippet 'website/contact/address' %}{%- endcapture -%}` returns the consumer's own address on the consumer. Snippet parameters accept captured variables (`{% snippet '<name>', pickup: my_var %}`). Platform-level behavior; the snippet name is template-level (Shopper). *Verified on a provider and a consumer storefront, 2026-11-03.* Mount rules: `26_CUSTOM_DESIGN_TOOLS.md`.

**A provider design's custom fields apply on the consumer.** A design `url_path` set on the provider site is read on the consumer: its collection cards link to `/site/product/<collection>/<url_path>`, and the consumer's wildcard product page renders it (`50_SHOPPER_TEMPLATE_REFERENCE.md` § 24). Linked assets set on the provider design (`61_PIXFIZZ_API.md` § Design previews) and the design custom field `disable_live_preview_on_shop` are read on the consumer too, and so is the design's URL parameter field (`url_parameter`, seen as `?size[]=<value>` on a consumer's product links, 2026-10-20): fix a wrong `url_path` or URL parameter on the provider design, not per consumer. A consumer's own template index (`/admin/print_theme/index`) lists only its own templates; the provider's appear only in the Product Attribute **Template** dropdown. *Verified on a live URL and by query, 2026-10-10 to 2026-10-14.*

**Design preview images from a provider.** Publish Products → Select Designs (`manage_products/print_themes?template_id=<t>`) draws a card as `<img>` when the design has a preview image (`print_theme[preview_img]`, an asset name) and as a live `<px-design-preview>` when it has none. On 2026-10-15 a consumer first showed provider preview images as `<img src="">` (blank cards) while designs with no preview image live-rendered; an asset with the same file name in the consumer's parent (shopper24) Assets made that card appear. (Corrected 2026-10-15, later the same day: every card of a provider template then rendered its preview image on the consumer picker. Whether that is the same-named parent asset or a platform fix is not verified.) (Corrected 2026-10-29: on the consumer **storefront**, an asset uploaded only to the provider site's Assets resolves as the design's shop tile image, and no same-named copy in the consumer parent's Assets is needed (*verified by query on two consumer sites, 2026-10-28*). Set `preview_img` once on the provider design and every consumer picks it up; details in `50_SHOPPER_TEMPLATE_REFERENCE.md` § 24. The admin picker case above was not re-tested.) Set the image with the design form, `POST /site/<site>/admin/print_theme/update/<design id>` with `_method=patch`, `authenticity_token`, `print_theme[preview_img]=<asset name>`. *Verified by query, 2026-10-15.*

**A deleted design's admin URL still answers.** After Delete, `/site/<site>/admin/print_theme/theme/<id>` returns 200 with the full form, although the design is gone from the template and the picker. Verify deletes through the Publish Products picker, not the design URL. *Verified by query, 2026-10-15.*

**Template option prices run on the provider's price variables.** A template option value price formula on a provider template is evaluated with the **provider** site's price variables when a consumer sells it. The consumer does not need the variable, and cannot change it. The consumer sets its own product (base) price, but per-page and other option increments are the provider's. To add the consumer's own margin on extra pages, put it in the consumer product's price as a formula, for example `<base price> + ((pages - uncounted_pages - <min pages>) * <rate per page>).ceil`. It saves (`price_formula` true, `starting_price` unchanged), and `price_forecast` adds it on top of the provider's option increment. Do not "fix" a provider formula per consumer. *Verified by query, 2026-10-15.* See also `30_PRICING_ENGINE.md` § Price Variables.

On a provider site, Publish Products groups the provider's templates by **template category**. Name categories as the product family a consumer lab should see. *Verified by query, 2026-10-13.*

### AI Tokens (Super Admin)
 
AI token access is **off by default on every website**. It is a Super Admin
feature flag, activated per website by a Pixfizz staff member. A site owner
cannot turn it on themselves, and it is **not** a fulfillment template setting.
 
- Setting: **Enable AI Tokens**, in the website's Super Admin configuration.
- Formerly labelled **Enable Perfectly Clear**. Renamed 2026-07-31, when it became a
  generic AI token setting that also covers OpenAI and Gemini.
- Until Pixfizz activates it on that website, any AI feature that consumes
  tokens is unavailable to the site regardless of other configuration.
- Enabling it is a request to Pixfizz, not self-service.
Token allowances, daily limits and per-lab billing behaviour are separate from
this flag — see `17_DESIGN_TOOL.md` for AI restyle limits. TO CONFIRM: the exact
Super Admin screen and field position, and whether the flag is per website or
per organization.
 
---

## More Admin Screens and Form Routes (2026-11)

Platform-level (Pixfizz admin) unless marked. Post a whole form from the page it came from; read back after every write.

- **Email Notifications.** The list is `/site/<site>/admin/site/email` (`.../email/email_template` is 404). One template: `/site/<site>/admin/site/email/email_template/<slug>`, preview at `.../<slug>/preview`. The preview takes `order_code`, `abandoned_cart_id` and `sequence_number` (cart reminder send 2: `?abandoned_cart_id=<id>&sequence_number=2`); the rendered email is in the iframe `srcdoc`. The body is an Ace editor over `email_template[body]`; the form posts subject, to, bcc, body and one `settings_schedule[]` per send. **Check the To field of every customer email when a site moves to new email templates:** a staff address left in To means customers never get that email (seen on Order Shipped). *Verified by query, 2026-11-10.* **The Subject is capped at 512 bytes** (Cyrillic and Greek letters take 2 bytes each). A save over the cap shows "Failed to update email template" and stays on the page, so read the stored value after every save. *Verified by query, 2026-11-17.*
- **Email settings and templates by route.** Email settings save with `POST /site/<site>/admin/site/update_email_settings` (`contact_email_setting[setting]`, `orders_email_setting[setting]`, `website[html_email]`). An email template that was never saved has no `_method` field: a POST with `email_template[subject]` and `email_template[body]` creates it (after that `_method=patch` appears). *Verified by read-back, 2026-11-23.*
- **Email domain CNAMEs are listed in admin.** The exact CNAME records a site needs for its sending domain are at `/site/<site>/admin/site/email_advanced` (Email Domain, host, data, and a Valid column). Read that first, then check those hosts in DNS. *Verified live, 2026-11-25.*
- **Unverified email domain badge (November 2026).** The admin shows a warning badge when the site's sending domain is not verified for email. A periodic job refreshes the status, so the badge goes away on its own after the DNS records are fixed. A dashboard warning is planned. *Confirmed by Pixfizz, 2026-11-24.* Launch use: `80_ONBOARDING.md` Phase 3.
- **Pages entry edit screen:** `/site/<site>/admin/custom_types/<Pages type id>/custom_type_instances/<id>`. The `.../edit` URL answers 500. The form saves CRLF line endings. *Verified 2026-11-10.*
- **Design admin page:** `/site/<site>/admin/print_theme/theme/<design id>` (linked from the collection page). Name is `theme[name]`; the design preview image `print_theme[preview_img]` takes an asset file name. Template name: `print_product[name]` on `/print_theme/product/<id>`. Names only; never touch codes. *Verified by query, 2026-11-10 and 2026-11-11.*
- **Template options as JSON, hidden ones included.** The template page does not list a hidden option (for example a Live Finish mount). `GET /site/<site>/admin/templates/<template id>/options.json` lists every option with its `custom_script`; edit at `/templates/<template id>/options/<option id>/edit` (the `custom_script` box is an Ace editor: set the editor value, not only the textarea). *Verified 2026-11-09.*
- **An imported design whose name already exists gets "-1" on its name** (code unchanged). Shopper shows design names in the product breadcrumb and as the photo prints size label, so customers see it. Rename after import. *Verified by query and live, 2026-11-10.* The suffix counts up per name (`-1` to `-7` when designs for 8 templates shared names). **Design names are not unique on a site:** renaming back to the plain name saves while other designs carry it. Rename by posting the design form with every field resubmitted and only `theme[name]` changed (fields: `16_PRODUCT_HIERARCHY.md` § Import Behavior). *Verified by query (510 and 400 renames, read back), 2026-11-16 and 2026-11-18.*
  - Design names are unique per brand: importing one design name onto nine templates gives `Name`, `Name-1` ... `Name-8`, so any tool that shows design names should strip a trailing `-<n>`. *Verified by query, 2026-11-24.*
- **Design names are not unique within one template.** One template can hold designs for several products, and they can share a name (four designs with the same name on one template). When scripting a publish onto an existing product, require exactly one name match; otherwise pick by thumbnail file or product and confirm `product_id` in the publish form. *Verified by query, 2026-11-09.*
- **Publishing into one more collection adds; it does not remove.** `POST manage_products/publish` with `theme_category_ids[]` adds the design to the ticked collections and leaves it in the ones it was already in (the form shows those unticked). Including them again is harmless. Pass the template id as `template_id`: a design id there redirects to template selection. *Verified by query, 2026-11-10 and 2026-11-11.*
- **Template export comes from the provider site.** `export_print_product/<template>` run on a consumer site answers an HTML page, not the tar. On the provider, `product_ids[]` can include consumer products on other sites (listed in the template page's export modal config), and the export brings them with all their variant types. A product attribute with no linked template is left out even when its id is passed. *Verified by query, 2026-11-11.*
- **Collection export includes child collections** as extra items in the same `__theme_categories.yml`. The import answers 500 when a row references a product the target site lacks: keep only the collection you want, null its ids, and keep rows whose `product_code` exists on the target (rows resolve by `product_code` + `print_theme_code`). *Verified by query, 2026-11-11.*
- **Imports finish after the browser gives up.** An 80 MB template import took 2 to 6 minutes and completed although the browser call timed out. Never re-submit: count templates or products first. With small tars, leaving the page 4 to 5 s after submitting lost 2 of 14 imports (no template created, no duplicate); 8 s was reliable. Always count after a run. *Verified by query, 2026-11-11.*
- **Template import does not remap a page's `layout_id`.** Image ids and option ids are remapped, but a canvas page's `layout_id` still points at the source site's mirror layout. Repoint it to the imported layout's page id after import. *Verified by query, 2026-11-11.*
- **Template import from a page script:** `POST /site/<site>/admin/print_theme/import_print_product` with `exported_file` needs no token and redirects to `print_theme/product/<new template id>`. Never pass a tar through typed base64 text: binary does not survive transcription. Rebuild the YAML in the page and check its SHA-256 against the local file before posting. *Verified 2026-11-09 and 2026-11-11.* Retyped bytes corrupted 3 of 9 uploads on 2026-11-20: two answered "Failed to import template." and **one imported with changed values (code, price, page size, minimum dpi) and no error**, so a damaged gzip does not always fail. A failed import is no evidence about the definition: a failure that looked like a dpi limit imported cleanly from the real file. Post the file itself, or a Blob fetched in the page, and after every import read back code, name, price, definition and design page XML, not only the success redirect. *Verified by query, 2026-11-20.*
- **Bulk Updates, Template Options Copy:** the form posts to `/admin/bulk_updates/copy_template_options` with `source_print_product_id`, `target_print_product_ids[]` (labels "Name (code)"), `template_option_type_codes[]` and `destroy_existing` (leave unticked). Many templates share a name, so pick by the code in brackets. Before copying, list the products attached to each target template so no unrelated product inherits the option. *Verified by query, 2026-11-11.*
- **Variant forms.** New type: `GET /site/<site>/admin/products/<pid>/variant_types/new` (`?parent_id=<vt>` for a child), post `variant_type[name|code|value_type|required|published]`; the answer URL is `/variant_types/<new id>/edit`. A child's trigger value is set afterwards on `/variant_types/<id>/edit` (`variant_type[trigger_value_id]`); the new form has no trigger field. New value: the form on `/variant_types/<id>/edit` that posts to `/variant_values` (`variant_value[value|code|price|image|description|default|published]`; `image` is an asset name). Edit one value on `/variant_values/<id>/edit` (price blank = no charge). Reorder types: `POST /site/<site>/admin/variant_types/<product id>/reorder` with `variant_types[]` in order. Unpublish a type: its edit form, published unchecked. *Verified by read-back, 2026-11-11.*
- **Copy a product with every variant, child and trigger:** `POST /site/<site>/admin/products/<pid>/copy` with the page token. The copy is named "(clone)" with a timestamp code; set both. *Verified 2026-11-11.*
- **The product page is one form.** Price, name, code, description, `product[image]` (an asset name) and `product[custom][...]` post together; a second post from the same parsed page writes the first change back. Gallery images are linked assets, set separately (`linked_assets/replace?owner_type=Product&owner_id=<id>` with `asset_ids[]` in display order). *Verified by query, 2026-11-10.*
- **Collection snippet-type fields load by script.** Ace-editor fields (`collection_filters`, `collection_footer`, `banner_html` and the like) are not inputs in the server HTML; their value sits in the page script. Safe write: open `admin/theme_categories/<id>` in a tab, wait for the editors to load, set the textarea `theme_category[custom][<field>]` in the custom fields form, post that form, then reload and check every non-empty field. A post without an Ace field was seen to leave that field unchanged on one site (2026-11-10); do not rely on it. *Verified by query, 2026-11-10 and 2026-11-11.*
- **Page XML save** on `print_pages/<id>/edit`: set the Ace editor value, then click `input[name=save]`. Read back with a fetch. *Verified 2026-11-11.*
- **Shared designs are edited on the owning site.** On a site that shows another site's shared designs, `/site/<child>/admin/print_pages/<id>/edit` for those design pages answers HTTP 403 "Access not permitted". Edit them on the owning site (`/site/<owner>/admin/print_pages/<id>/edit`); the change shows on every site that shares the design. *Verified by query, 2026-11-23.*
- **Design layouts by route.** Make a layout from a design page: `POST /print_theme/layout_from_page/<design>` with `page=<page id>`. Rename or rewrite it: `PATCH /print_pages/<layout id>` with `page[name]` and `page[data]`. Set its picker group: `POST /print_theme/add_layout_tag/<design>` with `layout_id` and `tag`. Form token from the design page. *Verified by query, 2026-11-26.*
- **Upload to a design's Backgrounds gallery from script:** `POST` multipart to the panel's upload path `/upload/resource?tag=<subgallery tag id>&sitename=<site>`, fields `code` (any GUID) and `data` (the file); it answers the new image JSON. Read source files from the admin origin with `/v1/themes/<id>/clipart.json?sitename=<site>` (storefront-host image URLs are blocked by CORS from the admin tab). *Verified by query, 2026-11-26.* (also `16_PRODUCT_HIERARCHY.md` § Designs)
- **Admin asset create refuses an existing name** (`POST /site/<site>/admin/assets.json`: "Name has already been taken"). To change a file, replace it through the asset's edit form (same id) or upload under a new name and repoint. *Verified 2026-11-12.*
  - Replace a file in place from the asset's edit form (`assets/<id>/edit`, field `asset[file]`). Uploading a file with the same name again through the Assets Upload button does not replace the existing asset. The asset URL changes on replace. *Verified by query, 2026-11-24.*
- **A browser save is verified only by a fresh load.** After a save on an admin form, the page it was made on shows the value you set whether or not it was stored. On 2026-11-19 a template option `custom_script` read back from that page looked saved; a fresh load of the edit URL and the storefront both showed the old value. Verify by loading the edit URL again with a cache-busting query (`?r=2`) or by fetch plus `DOMParser`, then on the storefront. What saved: POST the form as FormData with the field set explicitly, `_method=patch` and `commit=Save` to `form.action`, then reload and compare. *Verified by query, 2026-11-19.*
- **Admin `/v1` calls from a page script only work on an admin.pixfizz.com page.** Run on a storefront origin, `/v1/admin/cms_snippets...?sitename=` silently returns nothing. Check `location.origin` first. *Verified 2026-11-09.*
- **The admin Content Security Policy blocks `eval` and `new Function`.** Redefine page helpers instead of patching their source. *Verified 2026-11-11.*

- **Import as Design takes large files.** Design tars of 94 MB and 106 MB imported in 17 and 18 s by posting `exported_file` to `/site/<site>/admin/print_theme/import_print_theme/<template id>`. *Verified by query, 2026-11-25.*
- **Font upload:** `POST` multipart to `/site/<site>/admin/print_fonts` with `authenticity_token`, `print_font[name]` and `font_file`. The response URL is `print_fonts/<new id>` and the font is listed in `/v1/fonts.json?sitename=<site>` at once. A static TTF cut from a variable font was accepted. *Verified by query, 2026-11-25.*
- **Full CMS backup with assets:** the Download button on the Website screen (admin pages) with "include assets" ticked; direct link `https://admin.pixfizz.com/site/<site>/admin/pages/backup_cms?assets=true`. *Read from the form, 2026-11-24.* The CMS tar is imported on the same screen, `https://admin.pixfizz.com/site/<site>/admin/pages`. *Confirmed by Pixfizz, 2026-11-30.*
- **Promo codes are deleted from the list, not the edit page:** `POST /site/<site>/admin/promocodes/destroy_multi` with `_method`, `authenticity_token` and `id[]` per code. *Verified by read-back, 2026-11-23.*
- **Change a custom field definition's type:** `PATCH /site/<site>/admin/custom_field_definitions/<id>?instance_id=<custom type id>&type=CustomType` with `custom_field_definition[field_type]`. When and whether this is safe: `51_CUSTOM_FIELDS_REFERENCE.md`. *Verified by query: a custom type field with its values kept (2026-11-23) and an empty user field (2026-11-25).*
- **Site holiday calendars:** `/site/<site>/admin/calendars`; create with Name and Code, then **Import Dates CSV** on the edit page; single dates on `edit_date?calendar_date_id=<n>`. Check the stored dates after a CSV import (`23_XML_CALENDAR_REFERENCE.md` § Site holiday calendars). The connector has no calendar tools: browser only.
- **A product copied by template export and import keeps the source description.** Clear or rewrite it after the copy (descriptions are edited in admin only). *Verified on a customer site, 2026-11-24.*
- **`product.tax_exempt`** (API field) has no control on the admin product page, the template page or the Taxes screen. It exists on the API product record and as a static product importer column (`50_SHOPPER_TEMPLATE_REFERENCE.md`); writing it through the API is not verified. *Verified by reading the admin pages, 2026-11-24.*
- **"Log in as user" on the store domain asks for the admin password** in a fresh browser profile (`session/impersonate_user`) before it opens the customer's session. *Verified live, 2026-11-25.*

## More Admin Screens and Form Routes (2026-12)

- **Product description: 1024 characters maximum.** A longer description fails with "Description is too long (maximum is 1024 characters)", and the form re-renders with the rejected values, so nothing looks wrong until you read the flash. Read the flash after every save. *Verified, 2026-12-03.*
- **Saving the Product Attribute form writes every boolean custom field** explicitly as false, including ones not touched. Expected, not a change. *Seen 2026-12-07.*
- **Template import returns HTTP 500 when an asset in the export already exists on the site** (including one the site resolves from its parent). Nothing is created. Before importing onto a child, check every name in `__asset_map` against the site's assets and drop any that is taken (with its `preview_img` reference). *Verified, 2026-12-02.*
- **Importing the same provider template twice on one site as a different product:** change the template `code`, every product `code`, the template `custom.product_id` and the design `code` in `__print_product.yml` first, or the platform appends `-1` to all of them. Clear `preview_img` if the provider's picture shows the other product. A `-1` suffix after any import means the code already existed: treat it as a duplicate. *Verified by query, 2026-12-05.*
- **Copying templates to a new site: import the field definitions first.** Template exports carry option custom values (`custom_script` and others). If the target site has no definition for a field, the value is stored and shown in the admin JSON but not treated as a snippet: the product page printed the `{% snippet ... %}` text raw. Importing the definitions afterwards does not fix existing values; each option must be re-saved through its custom fields form, passing `template_option_type[custom][custom_script]` explicitly (the Ace field is not in the parsed form). Import the source site's definitions for `TemplateOptionType`, `TemplateOptionValue`, `Product`, `VariantType`, `VariantValue` and `PrintTheme` first (these are the `?type=` values; `TemplateOptionValueType` exports an empty file), then the templates. *Verified by query, 2026-12-11.*
- **Publish links pick designs by position, in design id order.** `manage_products/theme_categories?print_themes=<n>` counts designs by id, oldest first, not by name, and positions can skip numbers after a delete and re-import. `print_themes` takes one position (`5`) or a range (`5-20`); a comma list returns no form. `print_themes=0` publishes one design, the one at position 0, which on an imported template is often a layouts-only design. Read the positions on `manage_products/print_themes?template_id=<id>&product_id=<pid>` (`input[name=print_theme_position]`) and check the bottom line says "Publish N designs" with the N you expect. *Verified by query, 2026-12-02 and 2026-12-11.*
- **Create and Tick sets the new collection's description to the literal word "description"**, which then renders as a Description tab on product pages. Clear `theme_category[description]` right after creating. *Verified live, 2026-12-03.*
- **Collection row order:** `POST /site/<site>/admin/theme_categories/<id>/order` with `product_themes[]=<tr data-id>` in order, sending `authenticity_token` in the body and as `X-CSRF-Token` (403 without). The first `data-id` row on the collection page is a linked asset, not a design: leave it out. *Verified by query, 2026-12-01 and 2026-12-02.*
- **Template option values by admin form** (no connector route): add with `POST /site/<site>/admin/templates/<template>/options/<option>/values` (`template_option_value[value|code|price]`), edit with `PATCH .../values/<id>`. The option form offers `control_type` dropdown or radio_buttons only: an option imported as `radio` shows the dropdown, and any form save writes dropdown, so send `radio_buttons` explicitly. *Verified, 2026-12-07.*
- **Renaming a variant value:** `PATCH /site/<site>/admin/variant_values/<id>` with `variant_value[value]` and `[description]`; keep the code, because codes feed filename tags. *Verified, 2026-12-03.*
- **Linking a layouts theme to a design.** The design page's Linked Layouts panel opens a picker (`print_theme/link_layouts_picker?theme=<design id>&search=...`); "Link Layouts from Selected Design" links every layout of the chosen theme (endpoints in `19_XML_TEMPLATE_REFERENCE.md`). Check the panel first: the same theme can be linked twice. In bulk, take a fresh token from `#link-layouts-form` on each design page and keep a script to about six designs per run. Match layouts themes and designs by content, not by name: a layouts theme has rows under "Layouts", a design says "Design has no layouts". *Verified by query, 2026-12-16.*
- **Adding layouts to a layouts theme without an import.** The Layouts panel has no New button and the layout editor cannot add layouts. Use **Copy** on an existing layout row (`POST /site/<site>/admin/print_theme/copy_layout/<theme id>?page=<layout id>` with `authenticity_token`): it creates a real layout at the end of the list, untagged. Write its frames with `PUT /v1/themes/<theme id>/layouts.json?include_inherited=false&sitename=<site>`, form-encoded `book[pages][<layout id>]=<full page XML>` (the call the layout editor saves with; only the ids sent change), tag it with `add_layout_tag` (above; use the tag strings the theme already has) and read back `layouts.json` with no cache. Linked layouts are live references, so a copied blank layout shows in the Design Tool of every linking design at once: copy and fill in one go. Opening the layout editor on a layouts theme was once seen to add three template pages to the theme with no save clicked. *Verified by query, 2026-12-16.*
- **Snippet edits by script when the connector does not fit.** `PUT` or `PATCH /v1/admin/cms_snippets/<id>.json` with a JSON or form body answered 200 and saved nothing on 2026-12-16 (other observations: `61_PIXFIZZ_API.md` § CMS snippets). What saved, 10 of 10: the edit page's patch form (`/site/<site>/admin/snippets/<id>`, the form whose `_method` is patch), built by hand because the code editor adds the content in JS: `_method=patch`, `authenticity_token`, `snippet[name]`, `snippet[content]` and `snippet[description]` (or the description is wiped), posted with headers `HX-Request: true` and `HX-Boosted: true`. Read back with the GET JSON and compare after normalizing CRLF; the edit page shows `</script>` as `<\/script>`, so do not hash its string. Use this only for an exact-count find and replace across many sites with a backup kept; whole-snippet writes stay on the connector, which logs and can revert. *Verified by query, 2026-12-16.*
- **One text change on the same page across many sites.** Shopper pages are instances of each site's Pages custom type, whose id differs per site: list `/site/<site>/admin/custom_types`, take the "Pages" link, collect every `/custom_type_instances/<id>` link (all list pages), fetch each and test the raw HTML for a marker string (the edit form is built by JS, so there is no textarea to parse). Edit in the live tab: get the Ace editor value, require the old string exactly once, set the new value in the editor **and** in `textarea[name="custom_type_instance[custom][page_content]"]`, keep a backup, then click `input[name=commit]`. The first form on that page is the delete form. A connector or API write replaces the whole field, so for a one-line change on long pages this guarded replace is safer. Read back each instance and the storefront page. *Verified by query, 2026-12-14.*
- **Renaming an imported design.** Imported design names can get `-1` on one template and not on others. Rename from page JS: GET `print_theme/theme/<id>`, take the form that holds `theme[name]`, `FormData(form)`, set `theme[name]`, POST it to the form action. Codes are not touched. To check a design is in no collection, read `.theme-categories li` on the same page. "Error Query" in an admin HTML response is the nav link, not an error. *Verified by query, 2026-12-14.*
- **Collection custom fields: a partial post works.** On a collection whose custom data was empty, a PATCH with `_method=patch`, the token from the custom fields form and only the fields to change (snippet-type fields included) saved. Read back from a fresh fetch: checkboxes from the form, snippet fields from the page script (*Collection snippet-type fields load by script*, § More Admin Screens and Form Routes (2026-11)). *Verified by query, 2026-12-16.*

## Changelog
- 2026-03-30: Created from master platform documentation export.
- 2026-04-10: Added Published Products rename, Text Upgrade bulk action, inventory tracking with dynamic stock messaging, translation export/import upgrade, font palette tooltip gotcha, server-side GA4 via webhook pattern.
- 2026-04-22: Expanded Crawler entry with admin path, 404 reporting behaviour, and sitemap URL gotcha.
- 2026-05-19: Expanded Inventory Management into dedicated section with enable flow, stock reduction rules, negative stock behavior, Liquid properties (product.tracks_inventory, product.current_inventory), and out-of-stock CMS pattern. Expanded Translation Support into dedicated section with Super Admin enable flow, translatable objects list, Liquid auto-resolution, translate link location, and bulk export/import. Added inline price editing to Product Attributes.
- 2026-06-01: Added active carts on the dashboard.
- 2026-06-15: Documented admin-only visibility for Pages/blog (pre-publish staging gate) and the design custom-field column path for the orderline CSV export (custom:print_book:print_theme:<field>).
- 2026-08-05: Noted that the order detail page now shows a payment summary only, with individual money log entries reached through the Show details link into Super Admin.
- 2026-08-11: Documented the Enable AI Tokens Super Admin feature flag — off by default, activated per website by Pixfizz staff, formerly "Enable Perfectly Clear". Clarifies that it is a Super Admin setting and not a fulfillment template field. Source: internal correction.
- 2026-09-09: Added the full Extra Fees path with the per-fee Taxable checkbox, Name and Code; the variant price formula location on the variant type; the editor-namespace translation rule (enabling a language does not translate the editor); a new Custom Fields, Schema Order and Bulk Export/Import section covering Edit Schema autosave, the object-type-free definition archive, and price-variable / variant bulk export-import with the duplicate caveat; semi-inheritance of a parent lab's templates through the parent's Super Admin, with the editable auto-populated product code; and a warning that a staging-only change to admin hosting and paths will invalidate the admin URLs recorded here.
- 2026-08-14: Added Gift Vouchers under Marketing — the section `02_RETRIEVAL_MAP.md` already routed to but which did not exist in this file. Documented that a voucher's value can be updated after creation via the API, and that voucher codes can be printed into fulfillment output for in-store redemption tracking. Removed a stray closing code fence at end of file.
- 2026-09-16: Added the Settings → Custom Fields page (site-wide definition list with all-or-subset export/import) and custom type definition export/import from the Custom Types index (definitions only, not instances). Object-type handling in the new export pending confirmation.
- 2026-09-19: Added Automatic Discounts to the Marketing section, with the note that it is not under Promotions.
- 2026-09-24: Resolved the pending question on the Settings → Custom Fields site-wide export: it carries owner_type (mapping listed) and re-import is refused, never updating. Added Website Settings Worth Knowing (Crawler, robots.txt, Redirects JSON shape, Search CMS, super-admin password reset bug) and the Pixfizz Kiosk app idle timeout.
- 2026-09-29: Admin now on admin.pixfizz.com/site/<slug>/admin (site /admin 301s there); htmx conversion; API unchanged. Replaced the 'not shipped' warning. Users: API Keys section on each user page, and the user page section order. Published Products: 'Add Product' button renamed 'Publish Product'. Templates: custom_script is an Ace field saved by the Custom Fields Save button; stored with CRLF. Corrected the variant bundle re-import bullet (never updates in place); added Bulk Update Tools (copy variants, template options, design options across live templates) and the per-template edit routes. Added Admin Login: TOTP via login.pixfizz.com, passkeys (device-bound, required once registered unless an authenticator app is also registered), 30-minute impersonation timeout. Super Admin moved to admin.pixfizz.com/superadmin; old login.pixfizz.com/superadmin links are dead.
- 2026-10-06: Settings → Custom Fields: Variants (`VariantType`) and Variant Values (`VariantValue`) are custom field objects; `Page` rows do not import; the importer honors `owner_type`; the no-object-key archive note is limited to per-object archives. Products → Collections: show page is the edit page (`/edit` 500), collection image is `asset_name`, Design Products order resent whole. Variant Types: create routes. Super Admin: Template provider and Template consumers (whole-library template sharing). Bulk Update Tools per-template routes: read and write a design page's or layout's XML, design option edit, new, export and import routes, element substitution route (from group A spill). Import and publish routes (full template, design-only, product-only, per-product archive, add static products, add_themes.json) and an unconfirmed note on whether the template option custom fields form merges (from group D2 spill). From late spills: per-object export and import routes, snippet edit page DELETE-form trap and Ace `<\/script>` unescape (group B2); `/sitemap.xml` 404 until the first crawl (group C).
- 2026-10-09: Variant API line corrected (experimental `/v1/admin` writes since 2026-10-06). Import routes: copying a design to another site by design export and import; a design export does not carry linked layouts, the Copy button does.
- 2026-10-17: Templates: Versions page is a diff, no `/admin/templates/<id>` page. Collections: the first form is the DELETE form; DELETE-form trap generalized (snippets, template options, collections, assets; select by an edit-only field). Bulk Update Tools: renaming a design page does not rename its XML `name`; an option import with `print_theme_id` creates a design option. Import routes: design-only and product-only imports verified; `add_themes.json` corrected (404, adds nothing), wizard route by URL including the consumer `product_id=new` publish; large imports take over a minute. Super Admin: fulfillment template page route. Template provider: what a consumer gets on publish, provider design custom fields and linked assets apply on the consumer, design preview images (corrected same day, cause not verified), deleted design URL still answers, option prices run on provider price variables, template categories group Publish Products. Bulk Update Tools: the Template Options copy form ignored design options before 2026-10-13. Admin Login: 2FA enforced for all admins, super admin reset. Admin UI changes of 2026-10-12 (filterable dropdowns, manage products URL encoding).
- 2026-10-22: Users: New User form fields vs the user page (Category, Telephone, Admin, Send signup email, Log in as user); admin access is all-or-nothing. Product Attributes: show page is the edit page (`/edit` 500, five forms, fulfillment select or locked row), Import Variants and Export All. Templates: open the Templates list for Import Template, never link `import_print_product`; template page links its product; template delete is a soft delete. Collections: no create button on the index, create by form or Create and Tick, hide a sub-collection with `unpublished`, no product-to-collection field. Custom Types: add instances from the type page (`/new` 404). Bulk Update Tools: CORRECTED the template option edit page forms (three forms, not only DELETE) with the `custom_script` save, option unpublish and options JSON list; options import token; preview flag field names and the imported-design no-image rule; DELETE-form trap extended to custom type instances and product pages. Import and publish routes: CORRECTED the publish POST (`print_theme_ids[]` publishes nothing, seen from 2026-10-20, send `print_themes`); positions are 0-based with ranges and dot lists; the publish link per imported template; existing product and one more collection; Create and Tick; consumer Price prefill and "Price isn't valid"; collections read back on the admin host. Template provider: consumer add route and website form fields, Pixfizz-built templates held on the Pixfizz template provider, Publish Products tabs and sources (product-less provider templates listed), what puts a supplier on the Print on Demand tab (inference flagged), provider URL parameter applies on consumers. Template Provider and Template Consumers: Manage Products template dropdown grouped by source website, provider logos, 8 categories with + show more (commit titles only).
- 2026-10-29: Templates: Versions diff is not a source for the current XML (corrected; read the template page), Templates list paginates 20 per page and omits provider templates. Collections: remove products on the collection page. Snippets: an override gets a new id after revert and re-override. Publish routes: `print_themes=0` is the first design only; `product_id=new` is price 0, units 1. Website settings: default fulfillment can be Liquid; superadmin fulfillment list spans the super account. Template Provider: provider-only asset works as the consumer shop tile image (corrected). Collections: Ace custom fields are read from the page script.
- 2026-11-09: Users: super user API keys and the Service user checkbox. Marketing: Automatic Discounts and Promocodes admin routes. Settings → Webhooks: `order.fulfilled`, super account and global webhooks. Products: product partial PATCH and description location, product Copy behavior and template change, Options import is POST only. Collections: name and custom fields are separate forms, booleans saved as false, no custom fields form without a definition, per-row Published checkbox, collection export/import between sites by product and design codes, CRLF read-back. Crawler: storefront search reads the crawl product feed (leading-whitespace href fix). Custom Fields: duplicate definition answers 422. Bulk Update Tools: writing template XML needs Ace `setValue`. Import and publish routes: whole-template copy between sites from one tab, consumer cannot export a provider template, template list shows names not codes, import success and failure signals, JSON `__print_product.yml`, Create and Tick on a site with no collections, card ids, `/v1/theme_categories` lag. Website Management: Products inheritance shares records (same ids), CMS parent re-pointing needs the global website form, Custom CMS to Shopper in place. Template Provider: provider mounts must not hard-code site facts (read the rendering site's snippet), print on demand providers listed only on the Print on Demand tab. Also: `unpublished` hides only the collection tile, hide a studio-only collection after creating it, timed-out import can still land (no blind retry), same-super-account template offered only from the template provider (pending), Settings → General route and `website[title]`, shipping service formula route.
- 2026-11-13: CORRECTED add a static product to a collection: the GET add_products link is now 404; use the Add Static Product picker or POST add_products. New section More Admin Screens and Form Routes: email notification URLs and preview params (check the To field), Pages entry edit URL, design admin page, hidden template options as JSON, imported design names get -1, design names not unique in a template, publish adds without removing, export from the provider, collection export carries child collections, import timing, layout_id not remapped, import from a page script, Bulk Updates template options copy, variant forms, product copy, the product page is one form, collection Ace fields, page XML save, asset name taken, admin /v1 only on the admin origin, admin CSP.
- 2026-11-20: Pixfizz Kiosk: download moved to `my.pixfizz.com/kiosk`, new subsection on the 1.x app from the published staff guide (setup fields, staff menu keys and PIN recovery, reset defaults, USB file types, manual updates, unattended restart, log path). Admin Login: "Sign in expired" from a bookmarked hand-back link.
- 2026-11-21: Marketing: Gift Vouchers are issued by the Orderline Fulfilled email's `promocode` tag (gates, To field, product setup). Translations: new Translation forms by route (per-object Translate page, English override, add one key, enabled locales). Collections: renaming a collection path. Product Attributes: change a variant export as text. Website Settings: Redirects admin route. Bulk Update Tools: CORRECTED the CSRF meta note, add one option to a design, option value plus substitution by script. Import and publish routes: design import without a token and from a dropped folder, designs from a seed, design export galleries, export modal ids, `print_themes` encoding limits, list never-published templates. More Admin Screens: email Subject 512-byte cap, design name suffix and rename, retyped tar bytes import silently wrong, a browser save is verified only by a fresh load. Import routes: a JSON `__print_product.yml` with media maps fails (symbol keys). Website Settings: admin-saved snippets come back with CRLF line endings.
- 2026-11-26: Pixfizz Kiosk 1.0.7: external hard drives and PC folders (Photo sources, optional per-folder PIN) in the photo picker; 1.0.6 terminals get it via the update tab.
- 2026-11-27: Orders: default status email ticks, order history Fulfillment log. Users: category field, blank-password accounts can reset. Taxes screen route. Automatic Discount form fields. Editor translation key format and finding missing keys; collection name and description per language; translation form locale ids. Template option Import button. Template import onto a child that inherits templates. Site-to-site template copy carries px_rates; designs owned by the parent brand. Publish: positions per template, publish by plain fetch, design list shows names not codes, many products into one new collection. Show other sites' collections. Email settings and template routes, email domain CNAMEs and the unverified domain badge. Design name suffix per brand. Shared designs edited on the owning site, layout routes, Backgrounds upload. Asset replace. Large design imports, font upload, full CMS backup link, promo code delete, custom field type change, site holiday calendars, copied product keeps description, tax_exempt, Log in as user password.
- 2026-11-30: Custom Fields: new "Admin import screens (confirmed)" table (custom_field_schemas, custom_types, pages, print_theme/index) and the three URLs that are not import screens; Custom Types index URL confirmed; CMS tar import on the Website screen.
- 2026-12-11: New § Imports and exports became background tasks (Dec 2026): async ImportExportTask with a 15-minute stale cut-off and an `import_export` queue, import modes add/merge/replace, dry run, template options and variants importing into each other, invalid `cut_print` aborting the whole import, print product query scoped to the current website, past-exports list, drag-and-drop imports, CMS backups on the new export framework, YAML frontmatter with string keys. Read from the commit series, not verified live.
- 2026-12-11: New § More Admin Screens and Form Routes (2026-12): description 1024 limit, boolean fields on save, import 500 on taken asset names, importing a provider template twice, field definitions before a template copy, publish positions by id and ranges, Create and Tick description, collection order, template option values, variant value rename.
- 2026-12-21: Custom Fields: export chosen object types by URL (`custom_field_schemas/export_all?types[]=`) and import by script. Template export without designs. Website Management: Shopify + Pixfizz onto Shopper 24 in place (pointer to 13). More Admin Screens (2026-12): linking layouts themes (picker, bulk, match by content), adding layouts by Copy plus `layouts.json` PUT, snippet edits by the patch form when JSON PUT saves nothing, one text change on a Pages instance across many sites, renaming imported designs, partial collection custom field posts.
