# 13 — Template Responsibility Boundaries

**Authority Scope:** Defines CMS vs Shopper vs Custom vs Shopify responsibility.

_Last updated: 2026-12-21_

---

# 07 — Template Responsibility Boundaries

## Pixfizz CMS platform
- Objects, identity model, pricing engine, admin + custom fields.
- Applies to all deployment paths.

## Shopper template
- Cart UX and checkout policy engine (kiosk mode, shipping/pickup availability, film, digital-only logic).
- Only applies to sites using the Shopper template.

## Custom storefronts
- May reuse Pixfizz CMS but differ from Shopper behavior.

## Shopify deployment path
- Shopify owns the storefront, cart, checkout, and payment.
- Pixfizz owns personalization, project storage, and production orchestration.
- Cart and checkout rules from Shopper files (20/21) do not apply.
- Integration is handled via Shopify Liquid snippets, product metafields, and a JS API loaded from the Pixfizz subdomain.
- See **60_SHOPIFY_INTEGRATION.md** for all Shopify-specific implementation details.

## Where to implement changes

| Change type | Shopper sites | Shopify sites |
|---|---|---|
| Feature toggles / policy | Admin/Custom Admin checklist | Shopify product metafields |
| Cart/checkout rendering | Liquid snippets (Shopper) | Shopify theme snippets |
| Personalization launch | Pixfizz CMS product pages | Shopify product template + `pixfizz-launch-product-handler` |
| JS interaction | Interaction only — do not replace pricing/object truth | Pixfizz JS API (`Pixfizz.Shopify.*`) |
| Pricing | Pixfizz pricing formulas (Ruby) | Shopify product/variant prices + Pixfizz addon products |
| Order confirmation | Pixfizz checkout flow | Shopify payment webhook → Pixfizz |

## Custom Fields — No Parent→Child Inheritance

Custom fields are **site-specific**. A custom field created on the parent template site (e.g. `shopper24.pixfizz.com`) does **not** automatically appear on child sites.

Each site manages its own custom fields independently. If a new layout feature depends on a custom field (e.g. `product.custom.hide_gallery`), that field must be created manually on each child site that needs it.

This applies to all custom field object types: product, collection, design, user, order, and orderline.

Why: Confirmed during a client hide_gallery implementation — field created on parent was not present on child.

## Site Assets — Inherited Parent→Child

Site assets (files uploaded under **Main Admin > Website > Assets**: JS, CSS, images, fonts) **are** inherited parent→child, the same way snippets are. An asset uploaded to the parent template site resolves on every child site without being re-uploaded.

This corrects the entry previously held in this section, which stated the opposite. It was confirmed on a new child-site deployment of a custom design tool: the asset resolved correctly and the real fault was elsewhere.

**The failure mode is the include, not the asset.** A script asset is normally referenced from `integrations/custom-body-scripts`. That snippet is routinely overridden on child sites to carry their own analytics and third-party tags, so a `<script>` include added to the parent copy is invisible on any child that has an override. The symptom is identical to a missing asset — the page renders, the script never loads, no error.

Two rules follow:

- Where a tool depends on a script asset, have the tool's own product snippet load its dependencies rather than relying on a shared include snippet that child sites override. See **41_IMPLEMENTATION_PATTERNS_UPDATED.md § Custom Tool Dependency Loading**.
- Assets are aggressively browser-cached. When a JS asset is re-uploaded, expose a version marker on the script's public namespace (e.g. `MyTool.version`) so the deployed build can be confirmed from the browser console in one step, rather than guessing whether a change failed or is simply cached.

Note the asymmetry with custom fields: snippets and assets **are** inherited parent→child; custom fields are **not**. Do not generalise from one to the other.

## Parent-First Rule — What It Does Not Cover

Child sites can only override snippets that already exist on the parent; they cannot create net-new snippets. See **01_CODE_GOVERNANCE**.

That constraint applies to **snippets only**. It does not apply to:

- **Product template options and variants** — these are product data, created directly on whichever site owns the product. There is no parent equivalent to create first.
- **Custom fields** — created per site (see above).
- **Site assets** — uploaded on the parent and inherited.

Treating template options and variants as parent-first produces unnecessary edits on `shopper24.pixfizz.com`, which carry blast radius across every child site for no benefit.

Before sending any install instructions for a child site, run the Install-Step Gate in `01_CODE_GOVERNANCE_UPDATED.md`. It exists because this rule was known and still broken in a delivered instruction (2026-09-24).

## Pages Are Parent-Only — a Child Cannot Override a Page

A Shopper child site overrides **snippets and assets** only. It cannot override a **page**: `pages/checkout` and every other page always renders from the parent, on every child. A page-level fault on a child is therefore a parent fault, or a fault in a snippet or asset override the page calls, never a page override. *Confirmed by Pixfizz, 2026-09-22.*

**Open, needs confirmation:** `50_SHOPPER_TEMPLATE_REFERENCE.md` § 21.5 describes a child overriding `pages/custom.css`. Either `custom.css` is a special case or § 21.5 is describing the `style/custom.css` snippet override. Do not rely on either reading until confirmed.

## Custom Types Are Per Site: Export and Import Them

Like custom fields, a **Custom Type** (its definition and its instances) belongs to one site and is not inherited parent to child. Where a parent page reads a Custom Type, a child needs that type on its own site before the page can work there: for example `/site/services/<path>` needs the Service Custom Type and one record per page (`50_SHOPPER_TEMPLATE_REFERENCE.md` § 14).

Moving a type between sites (platform-level, admin routes, *verified by query, 2026-10-04*):

- **Export:** `GET /site/<slug>/admin/custom_types/export_all?custom_type_ids[]=<id>` returns a `.tar.gz` holding `__custom_types.yml`. Repeat `custom_type_ids[]` for several types. Without it the export is not "all types": the file holds `custom_types: []`, and `ids[]`, `id` and `ids` are ignored. The export carries the type name, code and field definitions only, no instances. *Verified by query, 2026-12-16.*
- **Import:** `POST /site/<slug>/admin/custom_types/import`, multipart field `exported_file`. No CSRF token is needed with an admin session. A Pages type was imported from shopper24 onto a child this way. The import URL is a form target, not a page: opened as a link, `custom_types/import` answers 404. By hand, import on the Custom Types index, `https://admin.pixfizz.com/site/<site>/admin/custom_types` (`18_ADMIN_NAVIGATION.md` § Admin import screens). *Confirmed by Pixfizz, 2026-11-30.*

Importing a type onto a child changes that child's data model: treat it as a deliberate change that needs the site owner's sign-off, and never import in the other direction, from a child onto the parent.

**Products inheritance shares records; it brings no CMS content.** A site set to inherit Products from another returns the same collections and products with the same ids, so a change through either site changes both. It brings no snippet overrides, custom types or Pages instances: those follow the Design (CMS) parent and the per-site rules in this file. Re-pointing a site's Design parent (for example making a Custom CMS site a Shopper 24 child) needs the global super admin website form; the site-scoped form lists only related sites. Detail and the dedicated catalog parent pattern: `18_ADMIN_NAVIGATION.md` § Website Management (Super Admin). *Verified by query, 2026-11-03 and 2026-11-05.*

## Moving a Shopper Child Onto Another Admin: What the CMS Tar Does Not Carry

Platform-level. *Verified by query on one child moved onto an existing admin, 2026-11-06.*

**A Shopper CMS tar carries snippets and assets only.** Moving a finished child onto another (for example an older, existing) admin also needs these copied separately, each read back on the destination:

1. **Custom type definitions:** export and import as in the section above (definitions only; the destination assigns new ids).
2. **Custom type instances** (Pages, Services and the like): `GET /v1/admin/custom_types/<source type id>/custom_type_instances.json?sitename=<source>`, then `POST {custom_type_instance:{custom:{...}}}` to `/v1/admin/custom_types/<destination type id>/custom_type_instances.json?sitename=<destination>` (`61_PIXFIZZ_API.md`). Replace site-specific ids inside the content first: a tool configuration that names a holiday calendar id points at the source site's calendar.
3. **Website redirects:** read `website_redirect_config[json_redirects]` on the source and post it, with the destination form's `authenticity_token`, to `/site/<destination>/admin/pages/update_redirects` (`50_LIQUID_REFERENCE.md` § Website Redirects).
4. **Holiday calendars and their dates:** read each date from the source's calendar edit forms, create the calendar on the destination, then post each date (admin calendar forms, `61_PIXFIZZ_API.md`). A tool that reads a holiday calendar reads the **storefront site's** calendar, while the products come from the products parent, so the calendar belongs on the storefront site.

**Check after the switch:**
- An older admin keeps its **own** `website[default_fulfillment]`: confirm it is the code the new storefront should route to (one moved child still carried an unrelated old code).
- **Shipping services follow the products parent** (shown as "inherited from <parent>"). A new products parent with no shipping services leaves checkout with nothing to offer (`21_SHOPPER_CHECKOUT_POLICY.md` § A Bare Child Site).

## Moving a Shopify + Pixfizz Site onto Shopper 24 in Place

A Shopify + Pixfizz site can become a Shopper 24 child without a new site: Pixfizz re-points its Design parent from the Shopify master to the Shopper 24 parent on the global super admin website form (`18_ADMIN_NAVIGATION.md` § Website Management). Products, templates, collections, field definitions and the custom host stay, and the storefront at the custom host serves Shopper at once. Platform-level. *Verified by query, 2026-12-16.*

What the site does not have yet, because it started on Shopify:
- **No Pages custom type.** No Shopper custom page (for example a studio entry page or a contact page) can exist until the Pages type is imported (§ Custom Types Are Per Site).
- **No Collection, Order, User, Order Line, Address or Project field definitions.** Until the Collection definitions exist and their fields are set, collection pages render the plain grid (no size picker, no Live Finish). Import them from a Shopper site per object type (`18_ADMIN_NAVIGATION.md` § Settings → Custom Fields).

Side effects to clean up:
- `/site/shopify/api.js` on that host answers 404 from then on, so a Shopify theme still loading it throws "Pixfizz is not defined". Remove the Pixfizz setup render from the Shopify theme and draft the Pixfizz-linked Shopify products.
- Child `shopify/*` snippet overrides stay but are unused.
- A child asset with the same name as a parent asset keeps overriding the parent's file (`50_SHOPPER_TEMPLATE_REFERENCE.md` § 21).

Re-parent checklist: Pages type, the field definitions above, collection fields, then check a collection page, a product page and a studio page on the live host.

## Email Notification Templates Are Per Site

The 14 notification email templates (Settings > Email Notifications) are **not inherited** from the Shopper parent. A child site starts with 14 empty templates, and a parent change reaches a child's emails only through snippets the child's template bodies call at send time. That is why the Shopper email kit keeps each template body to one line that calls parent snippets. *Verified by query, 2026-10-03.* See `32_ORDER_LIFECYCLE.md`.

## A Child Site's Snippet List Shows Only Its Overrides

On a child site, **Website → Snippets lists only the snippets that site has overridden**, not the roughly one thousand it inherits from the parent. A snippet that "does not exist" in a child's list usually exists on the parent. Use `52_SNIPPET_INVENTORY.md`, or the **Search CMS** box on the Snippets toolbar (full-text search of snippet content), to find it. *Stated on a client call, 2026-09-24.*

**Checking whether a child overrides a given snippet:** open `/admin/snippets/edit_by_name?name=<snippet name>` on the child. It redirects to `/snippets/<id>/edit` when the child has its own copy, and stays on `edit_by_name` when it does not (the snippet is then inherited from the parent). A quick way to list which shared snippets a child overrides. Platform-level. *Verified by query, 2026-10-19.*

## Changelog
- 2026-03-13: Added Shopify deployment path as a distinct boundary layer.
- 2026-07-25: Added Site Assets — No Parent→Child Inheritance, including the silent-failure mode for JS assets and the version-marker practice for confirming a deployed build past browser cache.
- 2026-07-28: Corrected Site Assets section — assets ARE inherited parent to child; the silent failure previously attributed to asset inheritance is a child override of `integrations/custom-body-scripts`. Added Parent-First Rule scope note (snippets only, not template options or variants).
- 2026-09-24: Pointed the Parent-First Rule at the new Install-Step Gate. Added "Pages Are Parent-Only" (with the open § 21.5 question) and "A Child Site's Snippet List Shows Only Its Overrides".
- 2026-10-06: Added Custom Types Are Per Site (export and import routes, never child to parent) and Email Notification Templates Are Per Site.
- 2026-10-22: A Child Site's Snippet List Shows Only Its Overrides: `snippets/edit_by_name` redirects only when the child has its own copy.
- 2026-11-09: Custom Types Are Per Site: Products inheritance shares records but brings no CMS content; re-pointing the Design parent needs the global super admin form. New section: Moving a Shopper Child Onto Another Admin (the CMS tar carries snippets and assets only; copy custom type definitions, instances, redirects and holiday calendars; check the old admin's default fulfillment and the products parent's shipping services).
- 2026-11-30: Custom Types: `custom_types/import` is a form target (404 as a page); import by hand on the Custom Types index.
- 2026-12-21: Custom Types export needs `custom_type_ids[]` (without it the file is empty) and carries no instances. New section: Moving a Shopify + Pixfizz Site onto Shopper 24 in Place (what stays, missing Pages type and field definitions, `api.js` 404, re-parent checklist).
