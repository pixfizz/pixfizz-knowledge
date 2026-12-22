# 02 — Retrieval Map (Use this to pick the right source file fast)

**Authority Scope:** Navigation + retrieval guidance only. This file does not introduce new platform or template rules.

_Last updated: 2026-12-21_

---

## Quick decision tree

### "Who is the user / login / guest / anonymous / merge?"
→ **11_USER_IDENTITY_MODEL.md**

### "What owns what (cart, orderlines, projects, galleries)?"
→ **12_OBJECTS_AND_OWNERSHIP.md**

### "Is this v1 or v2 / which Shopper version does this apply to / version scope convention?"
→ **03_VERSION_SCOPE.md**

### "Is this platform vs Shopper vs custom — where should we implement?"
→ **13_TEMPLATE_BOUNDARIES.md**

### "Cart behavior (editability, option visibility, photo prints quantity, cart UX rules)?"
→ **20_SHOPPER_CART_RULES.md**

### "Checkout behavior (kiosk mode, shipping/pickup unavailable, film, digital-only checkout)?"
→ **21_SHOPPER_CHECKOUT_POLICY.md**

### "How options/variants render (type/selector/multi-upload/triggers)?"
→ **22_OPTION_VARIANT_RENDERING.md**

### "Pricing formulas / price variables / tiering / cut_print_quantity rule?"
→ **30_PRICING_ENGINE.md**

### "Price card / px_rates / pricing.js / booklet, document, NCR, sticker or custom size rates / will it price in OrderHub?"
→ **33_PX_RATES_PRICE_CARDS.md**

### "Fulfillment templates / job tickets / generated_files / filename templates?"
→ **31_FULFILLMENT_ENGINE.md**

### "High-level mental model of the whole system?"
→ **10_CORE_MENTAL_MODEL.md**

### "Four platform layers / deployment models / Shopify vs Full Pixfizz vs API vs Marketplace?"
→ **15_PLATFORM_ARCHITECTURE.md**

### "Product Attributes / Templates / Designs / Collections / product hierarchy / design vs static product?"
→ **16_PRODUCT_HIERARCHY.md**

### "Can I have the same option code on design and template? / Design option template option conflict / option same-code error?"
→ **16_PRODUCT_HIERARCHY.md** § Variants vs Options

### "Design tool features / feature toggles / design tool configuration / branding / Custom JS/CSS?"
→ **17_DESIGN_TOOL.md**

### "Blend modes / Multiply / Screen / Overlay / element blend mode / group blending context?"
→ **17_DESIGN_TOOL.md** § Blend Modes

### "How do mapped previews work? / Can I get a mapped preview via API? / Mapped preview coordinates / mapped preview page indexing?"
→ **17_DESIGN_TOOL.md** § Mapped Preview Behavior

### "Are page masks included in production output? / Page mask fulfillment / mask presentation only?"
→ **17_DESIGN_TOOL.md** § Page Masks

### "Admin sections / admin sidebar / where is X in admin / settings / super admin?"
→ **18_ADMIN_NAVIGATION.md**

### "XML template syntax / page parameters / bleed / safe area / margin / snap points / hinge / gutter / growing spine / layflat spread / output-name?"
→ **19_XML_TEMPLATE_REFERENCE.md**

### "Can I translate captions? / Caption lang attribute / Multilingual captions / Layout tag translation / Background tag translation?"
→ **19_XML_TEMPLATE_REFERENCE.md** § Caption Translation Limitations

### "Calendar XML / planner XML / date sequences / foreachdate / dategen / dateshift / defdate?"
→ **23_XML_CALENDAR_REFERENCE.md**

### "Order lifecycle / order statuses / production pipeline / OrderHub / OHD / fulfillment destinations?"
→ **32_ORDER_LIFECYCLE.md**

### "OrderHub how-to / OrderHub help article / how do I set up X in OrderHub (POS, tills, film developing, OrderHub Desktop, Ship Desk, accounts, staff, Conversations)?"
→ **orderhub/README.md** (index), then the article under `orderhub/<category>/`. These are the OrderHub help articles, mirrored nightly from OrderHub. For platform rules that only live in calls and Slack, also check **45_ORDERHUB.md**.

### "OrderHub Jobs / job statuses / custom job statuses / job cascade to order status?"
→ **45_ORDERHUB.md** § Jobs

### "Production Board / Kanban / Timeline view / Status view / drag-and-drop jobs?"
→ **45_ORDERHUB.md** § Production Board

### "Processes / production workflow config / process colour / process categories / lead time?"
→ **45_ORDERHUB.md** § Processes

### "Locations / payment terminals / Stripe Helcim Gravity in OrderHub / printer mappings per location?"
→ **45_ORDERHUB.md** § Locations

### "PDF Layout Studio / PDF ticket designer / production tickets / packing slips / shipping labels / QC checklists / AI layout editor?"
→ **45_ORDERHUB.md** § PDF Layout Studio

### "PrintNode / auto-print / Named Printers / PrintNode setup / printing PDF tickets automatically?"
→ **45_ORDERHUB.md** § PrintNode Integration

### "Film Scans / film scan workflow / scan status / Twin Check Number / S3 auto-sync / gallery pending?"
→ **45_ORDERHUB.md** § Film Scans Module

### "OHD details / OrderHub Downloader / DPOF / AI upscaling / first-come-first-served job polling / OHD multi-instance?"
→ **45_ORDERHUB.md** § OrderHub Downloader

### "EasyPost / shipping labels / OrderHub shipping integration?"
→ **45_ORDERHUB.md** § EasyPost Shipping Integration

### "POS category filter / Lightspeed Square category import / which categories get imported from POS?"
→ **45_ORDERHUB.md** § POS Integration

### "Unassigned categories alert / assigning Pixfizz categories to processes / amber banner on Orders page?"
→ **45_ORDERHUB.md** § Assigning Pixfizz Categories to Production Processes

### "OrderHub email notifications / SMS notifications / RCS / Twilio / customer notify on ship or complete / notification suppression / sendNotifications false / two-way SMS / keyword auto-reply?"
→ **45_ORDERHUB.md** § Email & SMS/RCS Notifications

### "Job thumbnails / thumbnail in Jobs interface / photo print thumbnail / static product no thumbnail?"
→ **45_ORDERHUB.md** § Jobs § Job Thumbnails

### "Onboarding phases / setup process / email notification templates?"
→ **80_ONBOARDING.md**

### "Customer FAQ / store owner question / how do I do X on my Pixfizz site / common operator questions?"
→ **90_FAQ.md**

### "Definitions of terms?"
→ **14_GLOSSARY.md**

### "Troubleshooting mindset + common pitfalls?"
→ **40_PLAYBOOK_UPDATED.md**

### "How do I regenerate a production file? / Delete before regeneration / production file already exists?"
→ **40_PLAYBOOK_UPDATED.md** § Production File Regeneration

### "Font rendering issues / Tofu rectangles in editor / embedded font error in PDF / Transfonter?"
→ **40_PLAYBOOK_UPDATED.md** § Font Stability

### "Code formatting / boundaries / full-block replacement / conventions?"
→ **01_CODE_GOVERNANCE_UPDATED.md**

### "Liquid object properties / filters / tags (what properties exist on cart, orderline, product, user, etc.)?"
→ **50_LIQUID_REFERENCE.md**

### "What custom fields exist on product / collection / design / post / option / cart / user / order (or any other CMS object)?"
→ **51_CUSTOM_FIELDS_REFERENCE.md**

### "What does product.custom.X / collection.custom.X / design.custom.X do?"
→ **51_CUSTOM_FIELDS_REFERENCE.md**

### "Which files use a specific custom field?"
→ **51_CUSTOM_FIELDS_REFERENCE.md**

### "Navigation styles / megamenu structure / nav checklist key?"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md**

### "Checklist key name / what value does it take?"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md**

### "Style snippet token names / CSS delivery / theming system?"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md**

### "Layout structure / page inventory / snippet namespaces?"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md**

### "How do I create a new page on a child site of Shopper?"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 14 (Custom Type wildcard pattern)
---
### "AI search / GEO / answer engine optimization / how to get cited by AI / AI Overviews / how AI search works?"
→ **81_SEO_AND_GEO_REFERENCE.md**

### "Pixfizz structured data / product schema / LocalBusiness schema / review schema / sitemap / product feed for AI visibility?"
→ **81_SEO_AND_GEO_REFERENCE.md** § Part D, then **50_SHOPPER_TEMPLATE_REFERENCE.md** § SEO & Metadata

---
### "Mobile UX principles / mobile conversion gap / mobile homepage patterns / mobile checkout patterns / mobile audit checklist?"
→ **82_MOBILE_UX_REFERENCE.md**

### "Which mobile is this — storefront, design tool, or kiosk?"
→ **82_MOBILE_UX_REFERENCE.md** § 1. They are three different surfaces and a design does not carry between them.

### "Mobile editor page navigation / show page thumbnails on mobile / px-mobile-page-list / the editor looks wrong until I rotate the phone?"
→ **17_DESIGN_TOOL.md** § Mobile Editor CSS

### "Logo too big on mobile / variant options wrong width on a phone?"
→ **82_MOBILE_UX_REFERENCE.md** § 2 (`header/logo-height-mobile`, `variant_columns_mobile`)

_Note: `83_MOBILE_UX_AUDIT.md` was routed here from before 2026-05-21 and never existed. The audit checklist lives in **82_MOBILE_UX_REFERENCE.md** § 6; 83 is AI imagery production._

### "Cross-cutting implementation patterns / style onload re-injection / once-per-load guard / canvas and form patterns / skip cart redirect / collection filters / measured platform behaviour?"
→ **41_IMPLEMENTATION_PATTERNS_UPDATED.md**

### "Which snippet renders this / what is the snippet called / does the parent ship a snippet for X?"
→ **52_SNIPPET_INVENTORY.md**

---

## Pixfizz API

Use **61_PIXFIZZ_API.md** for all questions about the Pixfizz REST API, JS API, and custom eCommerce integration.

### "What REST endpoints exist / what objects can the API manage?"
→ **61_PIXFIZZ_API.md** § 1 (Overview)

### "Can I read or write snippets, pages, layouts or price variables through the API?"
→ **61_PIXFIZZ_API.md** § 13f (Experimental Admin API — staging only as of 2026-09-16)

### "My script calls /admin/custom_types or /admin/assets — will it keep working?"
→ **61_PIXFIZZ_API.md** § 13c (the `/admin` → `/v1/admin` retirement)

### "Where do I export or import all custom field or custom type definitions at once?"
→ **18_ADMIN_NAVIGATION.md** § Custom Fields, Schema Order and Bulk Export/Import

### "Can customers log in from the upload dialog?"
→ **17_DESIGN_TOOL.md** § Login inside the upload dialog

### "How do I authenticate with the API?"
→ **61_PIXFIZZ_API.md** § 2 (Authentication: basic auth, cookie, OAuth)

### "How do I create a project / book via the API?"
→ **61_PIXFIZZ_API.md** § 4 (Projects)

### "How do I trigger PDF generation for a project?"
→ **61_PIXFIZZ_API.md** § 5 (Book Files)

### "How do I push an external order into Pixfizz to trigger fulfillment?"
→ **61_PIXFIZZ_API.md** § 8 (Order Fulfillment)

### "How do I integrate Pixfizz into a non-Shopify external storefront?"
→ **61_PIXFIZZ_API.md** § 7 (Custom eCommerce Integration)

### "How do I pass a user from my site into Pixfizz (user handoff)?"
→ **61_PIXFIZZ_API.md** § 7 (User Handoff)

### "How do I show a preview of a design without creating a project?"
→ **61_PIXFIZZ_API.md** § 9 (Dynamic Design Previews)

### "What JS API functions are available / how do I use Pixfizz.setup / createProject / openProject?"
→ **61_PIXFIZZ_API.md** § 10 (JS API)

### "What does the Shopify JS API (Pixfizz.Shopify.*) do?"
→ **60_SHOPIFY_INTEGRATION.md** (not the general JS API)

### "How does Pixfizz receive status callbacks from a fulfillment partner (Advertek, Navitor, etc.)?"
→ **61_PIXFIZZ_API.md** § 13 (Fulfillment Partner Callbacks)

---

## Shopify Integration

Use **60_SHOPIFY_INTEGRATION.md** for all questions relating to the Shopify + Pixfizz deployment path.

### "What Shopify metafields do I need to set up?"
→ **60_SHOPIFY_INTEGRATION.md** § 2

### "Which integration type should I use for this product?"
→ **60_SHOPIFY_INTEGRATION.md** § 3

### "What do _pixfizz_project_id / _pixfizz_addon / _pixfizz_unit_quantity do?"
→ **60_SHOPIFY_INTEGRATION.md** § 4

### "What does each Pixfizz Shopify snippet do / how do I use it?"
→ **60_SHOPIFY_INTEGRATION.md** § 5

### "How do I set up the Shopify cart page for Pixfizz?"
→ **60_SHOPIFY_INTEGRATION.md** § 7

### "How do addon products / extra pages work in Shopify?"
→ **60_SHOPIFY_INTEGRATION.md** § 8

### "How do I set up the order sync webhook?"
→ **60_SHOPIFY_INTEGRATION.md** § 9

### "How do I link a product in Shopify to Pixfizz?"
→ **60_SHOPIFY_INTEGRATION.md** § 10

### "Why isn't the preview showing / addon not updating / quantity not locking / order not confirming?"
→ **60_SHOPIFY_INTEGRATION.md** § 11

### "What is Buy Now, Personalize Later / how does the draft order flow work?"
→ **62_SHOPIFY_BUY_NOW_PERSONALIZE_LATER.md**

### "How does the draft button work / what does draft: true do in the launch handler?"
→ **62_SHOPIFY_BUY_NOW_PERSONALIZE_LATER.md** § 2–3

### "How does the customer approve their draft order / what is orderline_commit?"
→ **62_SHOPIFY_BUY_NOW_PERSONALIZE_LATER.md** § 7

### "How does the magic link email work for draft orders / what is signin_token?"
→ **62_SHOPIFY_BUY_NOW_PERSONALIZE_LATER.md** § 6

### "When does fulfillment trigger for a draft order / what is order status W?"
→ **62_SHOPIFY_BUY_NOW_PERSONALIZE_LATER.md** § 5 + 7

### "Which integration types support Buy Now, Personalize Later?"
→ **62_SHOPIFY_BUY_NOW_PERSONALIZE_LATER.md** § 1

### "What CMS pages make up the Shopify CMS site (the non-Shopper Pixfizz CMS backing the Shopify integration)?"
→ **62_SHOPIFY_BUY_NOW_PERSONALIZE_LATER.md** § 9

### "How do I add a Saved Projects or My Galleries page to a Shopify store?"
→ **60_SHOPIFY_INTEGRATION.md** § 13

### "How does the Pixfizz session work on a Shopify page / can I call the Pixfizz API from Shopify JS?"
→ **60_SHOPIFY_INTEGRATION.md** § 13

### "What methods does Pixfizz.Shopify expose / what is Pixfizz.Shopify._user / pixfizz_origin?"
→ **60_SHOPIFY_INTEGRATION.md** § 13

### "How do I get a gallery thumbnail at a higher resolution / thumbnail URL size parameter?"
→ **60_SHOPIFY_INTEGRATION.md** § 13

### "How do I configure local pickup so Shopify orders route to the right address in Pixfizz?"
→ **60_SHOPIFY_INTEGRATION.md** § 12

### "Shopify pickup order has no address in Pixfizz / webhook has no shipping address?"
→ **60_SHOPIFY_INTEGRATION.md** § 12

---

## Scope warning addition

Under "If a site is using the Shopify deployment path" add:

- 62_SHOPIFY_BUY_NOW_PERSONALIZE_LATER.md (draft order / Buy Now, Personalize Later flow)

---

## MyPixfizz (my.pixfizz.com)

MyPixfizz is a separate product from the Pixfizz CMS platform — it is the Pixfizz customer portal. Use the 70-series files for all MyPixfizz questions.

### "What is MyPixfizz / what does it do / who uses it?"
→ **70_MYPIXFIZZ_OVERVIEW.md**

### "What routes/pages exist / what does a specific feature do?"
→ **70_MYPIXFIZZ_OVERVIEW.md**

### "Set up Claude / AI assistant for my store, Pixfizz connector setup, Pixfizz Skills plugin (was Pixfizz Storefront), aisetup.pixfizz.com, project instructions, SITE_CONTEXT.md"
→ **75_AI_ASSISTANT_SETUP.md**; what the connector can do in detail: **61_PIXFIZZ_API.md** § Pixfizz MCP connector

> **Scope note:** The MyPixfizz file (70) is entirely separate from Pixfizz CMS files (10–61). Do not apply Shopper, Liquid, or pricing rules to MyPixfizz questions.

---

## Retrieval preference rules (for best answers)

- Prefer **the narrowest file** that matches the question (prevents concept bleed).
- If a question spans layers (e.g., cart + pricing), answer in this order:
	1) Template behavior (Shopper) or integration layer (Shopify / custom)
	2) Platform truth
	3) Pricing/Fulfillment (commercial engine)
- When uncertain whether a behavior is template-level or platform-level:
	→ consult **13_TEMPLATE_BOUNDARIES.md** first.

---

## Scope warning

If a site is not using the Shopper template, treat Shopper files as **non-authoritative** and fall back to:
- 10_CORE_MENTAL_MODEL.md
- 11_USER_IDENTITY_MODEL.md
- 12_OBJECTS_AND_OWNERSHIP.md
- 30_PRICING_ENGINE.md
- 31_FULFILLMENT_ENGINE.md
- 50_SHOPPER_TEMPLATE_REFERENCE.md (Shopper structural anatomy — layouts, nav, theming, checklist keys)

If a site is using the **Shopify deployment path**, Shopper files are non-authoritative for cart/checkout. Use:
- 60_SHOPIFY_INTEGRATION.md (Shopify-specific cart, snippets, metafields, order sync)
- 10/11/12/30/31 (platform truth — still applies)

### "Automatic discounts / cart-level discounts without promo code / auto discount formula?"
→ **30_PRICING_ENGINE.md** § Automatic Discounts

### "Static product importer / CSV product import / bulk product upload?"
→ **18_ADMIN_NAVIGATION.md** § Products (Static Product Importer)

### "Inventory tracking / stock levels / out of stock / product availability?"
→ **18_ADMIN_NAVIGATION.md** § Inventory Management (where the count is set and when it is deducted)
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** (only the Static Product Importer CSV columns `track_inventory` / `current_inventory`)

### "Login modal / sign in from editor / design tool login?"
→ **17_DESIGN_TOOL.md** § Login Modal

### "myPixfizz / customer portal / hub / Meltingspot replacement?"
→ **15_PLATFORM_ARCHITECTURE.md** § myPixfizz Hub

### "Gift vouchers / voucher code tracking / gift card?"
→ **18_ADMIN_NAVIGATION.md** § Marketing (Gift Vouchers)

### "Infrastructure / Rails version / Ruby version / Prawn / PDF library?"
→ **15_PLATFORM_ARCHITECTURE.md** § Infrastructure Versions

### "AI generated images / AI video / Higgsfield / marketing imagery / lifestyle shots / can I use AI product photos?"
→ **83_AI_IMAGERY_PRODUCTION.md**

### "Can AI generate my product images? / AI product photography / is AI imagery allowed on product pages?"
→ **83_AI_IMAGERY_PRODUCTION.md** § Part A (answer is no for the product itself)

### "Customer training / AI setup / webinar schedule / support channels?"
→ **90_FAQ.md** § Section 1 (support channels and training)
→ *Note: `80_ONBOARDING.md` has no "Customer Training and Support Resources" section. This route was recorded in the 2026-05-21 sync against content that was never added. Corrected 2026-08-14.*

### "Communication preferences / email opt-in / SMS opt-in / marketing consent?"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § Account Page Redesign (Communication Preferences)
→ **51_CUSTOM_FIELDS_REFERENCE.md** § User fields

If a site is using a **custom eCommerce integration** (external storefront, not Shopify):
- 61_PIXFIZZ_API.md § 7 (user handoff, project workflow, fulfillment)
- 10/11/12/30/31 (platform truth — still applies)
- Shopper and Shopify files are non-authoritative

## Routes added 2026-08-29

### "Style clipart folders / a different image per clipart tag / px-gallery-item / data-gallery-id / the folder icon in the editor?"
→ **17_DESIGN_TOOL.md** § Editor Gallery Folders — Per-Tag Theming

### "My custom colour is in style/custom.css but the live page ignores it / nav links are the wrong colour / why does !important not work?"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 18 Generated CSS Is Appended After `style/custom.css`

### "Theming the account area / acv2 / the account pages ignore my CSS / the active sidebar item has no highlight?"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 19 Account v2 (`acv2`) Theming

### "GA4 numbers look doubled / purchase fires twice / which Google snippet do I put the measurement id in?"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 20 Analytics — GA4 Tagging Defects on the Parent

### "The tar imported but the homepage / promotion bar / logo position is still the template's?"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 17, *A trailing newline in a value snippet silently breaks every flag*, and **01_CODE_GOVERNANCE_UPDATED.md** § Value Snippets in a CMS Tar Must Be Byte-Exact

### "How do I preselect in-store pickup or delivery on checkout?"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 17, *`default-delivery-option` values are `public` / `private`*

### "Setting pixfizz.product_sku on hundreds of Shopify variants / bulk metafield import?"
→ **60_SHOPIFY_INTEGRATION.md** § 2 Setting variant metafields in bulk

### "414 Request-URI Too Large when clicking Personalize on a photo prints product?"
→ **60_SHOPIFY_INTEGRATION.md** § 11

### "Canvas wrap depth / borderwrap / gallery vs mirror vs colour wrap / what is ipage zoom?"
→ **19_XML_TEMPLATE_REFERENCE.md** § Canvas Wrap Geometry

### "Template import failed with Price can't be blank?"
→ **19_XML_TEMPLATE_REFERENCE.md** § Template Import — `products[].price` Validates Presence

### "Translations / the t filter / my translation file imported and nothing changed?"
→ **50_LIQUID_REFERENCE.md** § Translation Keys

### "Currency switcher on the storefront / showing prices in another currency?"
→ **50_LIQUID_REFERENCE.md** § Display Currency Switching on Shopper 24

### "A variant type with one value renders as a big dark button?"
→ **22_OPTION_VARIANT_RENDERING.md** § A Single-Value Variant Type Renders as a Selected Button

### "Where does postage or a flat fee go / my postage multiplied by the item count?"
→ **30_PRICING_ENGINE.md** § Per-Order Charges Must Never Sit on a Variant

### "Collections export format / what a collections export can and cannot tell me about inheritance?"
→ **01_CODE_GOVERNANCE_UPDATED.md** § The Collections Export Format

### "Spin GIFs are huge / optimising 360 product animations?"
→ **40_PLAYBOOK_UPDATED.md** § Optimising 360-Degree Product Spin GIFs

---

## Added 2026-09-09

### "Server-side purchase / GA4 Measurement Protocol / why is revenue double counted / why do purchases land as Direct?"
→ **85_GA4_SERVER_SIDE_PURCHASE.md**

### "Analytics is connected but I see nothing / GTM container but no revenue?"
→ **81_SEO_AND_GEO_REFERENCE.md** § The half-a-chain trap, and **40_PLAYBOOK_UPDATED.md**

### "Do I set the GTM container or the GA4 tag id / both / Google Ads conversions?"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § The technical standard: GTM only, and **80_ONBOARDING.md** § Google Account Ownership and Analytics Setup

### "Who owns the customer's Google accounts / can we hold their login?"
→ **80_ONBOARDING.md** § The ownership standard

### "Add to Cart does nothing / dead button / no network request?"
→ **40_PLAYBOOK_UPDATED.md**, then **22_OPTION_VARIANT_RENDERING.md** § A Required File-Upload Option Behind a Trigger Silently Kills Add to Cart

### "Does `disable_required_form` unblock Add to Cart?"
→ **22_OPTION_VARIANT_RENDERING.md** § `disable_required_form` does NOT fix this

### "The editor says Not Found on one variant and works on another?"
→ **60_SHOPIFY_INTEGRATION.md** § Editor "Not Found" on one variant, and **40_PLAYBOOK_UPDATED.md**

### "A Shopify variant does not reach the editor / cart shows two different values for the same option?"
→ **60_SHOPIFY_INTEGRATION.md** § 10b

### "Custom Type instances list as 1, 10, 11, 2, 3?"
→ **16_PRODUCT_HIERARCHY.md** § Custom Type Instances Sort by the Custom Field's Declared Type

### "A product is in no collection but people are still ordering it?"
→ **16_PRODUCT_HIERARCHY.md** § Unpublishing Does Not Make a Product Unreachable

### "Error saving: Price isn't valid / what can a variant price formula contain?"
→ **30_PRICING_ENGINE.md** § Variant Price Formula Validator — Narrower Than Ruby

### "Can a variant formula read `value` and `quantity` together / tier on pages x copies?"
→ **30_PRICING_ENGINE.md** § `value` and `quantity` Are Both In Scope in a Variant Price Formula

### "One more unit costs less / the price ladder goes backwards at a boundary?"
→ **30_PRICING_ENGINE.md** § Whole-order stepped ladders are not monotonic

### "Can an Extra Fee read a cart custom field / how is an Extra Fee formula written / is a fee taxable?"
→ **30_PRICING_ENGINE.md** § Extra Fees, and **21_SHOPPER_CHECKOUT_POLICY.md** § Extra fees and the VAT tax base

### "A 100%-off promo code still leaves a fee on the order?"
→ **30_PRICING_ENGINE.md** § A minimum-order fee survives a 100%-off promo code

### "My page-count pricing formula prices the wrong number of pages on an upload product?"
→ **30_PRICING_ENGINE.md** § `pages` on a product whose artwork is uploaded, not designed

### "Catalogue and category pages show $0 / how do I show a From price?"
→ **30_PRICING_ENGINE.md** § Catalogue and Category Pages Show $0 for Variant-Driven Prices

### "The custom design tool does not appear on this site?"
→ **26_CUSTOM_DESIGN_TOOLS.md** § 5 (install order) and § 4 (the mount), **51_CUSTOM_FIELDS_REFERENCE.md** (`custom_script` is a template-option custom field), and **90_FAQ.md** § Section 11 — Silent Failures (symptom first)

### "Which object does a custom field definition archive land on?"
→ **51_CUSTOM_FIELDS_REFERENCE.md**, and **18_ADMIN_NAVIGATION.md** § A custom field definition archive has no object type in it

### "Can I re-import an archive to update a product / why did I get a duplicate with a -1 suffix?"
→ **16_PRODUCT_HIERARCHY.md** § Import Behavior, **51_CUSTOM_FIELDS_REFERENCE.md**, and **01_CODE_GOVERNANCE_UPDATED.md** § Never Re-Import to Update

### "Reusing a template-options export from another site?"
→ **51_CUSTOM_FIELDS_REFERENCE.md** § The Standalone `__template_options.yml` Archive

### "How do I add a feature to a parent snippet without changing every site?"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 21. Parent-Safe Changes to Shopper 24, and **41_IMPLEMENTATION_PATTERNS_UPDATED.md**

### "How do I create a new checklist snippet on a child site?"
→ **52_SNIPPET_INVENTORY.md** § Creating a New Snippet — Parent First, Always, and **01_CODE_GOVERNANCE_UPDATED.md** § Parent first, stated at the point of use

### "collection_filters fields / five-field syntax / snippet args / asset_images?"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 21.1, and **22_OPTION_VARIANT_RENDERING.md** § `collection_filters` Has Two Syntaxes

### "Nav links work from the homepage and fail between sub-categories?"
→ **50_LIQUID_REFERENCE.md** § 5. Navigation hrefs must be root-relative

### "Why does `{% if x | strip == 'TRUE' %}` break the page?"
→ **50_LIQUID_REFERENCE.md** § 1. Filters are not allowed inside an `{% if %}` condition

### "Free option values render as +$0.00?"
→ **22_OPTION_VARIANT_RENDERING.md** § `value.price` Exports Blank, Not Zero

### "Changing a size filter opens the tool at the old size until I refresh?"
→ **17_DESIGN_TOOL.md** § A dialog reparented to `<body>` survives an AJAX partial re-render

### "The editor opens in the wrong language even though the locale is passed?"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § Editor locale needs editor-namespace translations imported, and **18_ADMIN_NAVIGATION.md**

### "Which kiosk checklist keys does a kiosk storefront need?"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § Kiosk mode is not touchscreen mode, and **80_ONBOARDING.md** § Kiosk Storefront Prerequisites

### "An outsourced print-on-demand line invoiced at zero?"
→ **32_ORDER_LIFECYCLE.md** § Print-on-Demand Parent/Child Routing, and **45_ORDERHUB.md**

### "How long do files stay on the FTP drop?"
→ **45_ORDERHUB.md** § Files Left on the Pixfizz FTP Drop Are Auto-Deleted After a Week

### "Failed generating files: unexpected token at ']' / invalid _additional_files.json?"
→ **31_FULFILLMENT_ENGINE.md** § The trailing-comma failure

### "Which files must _additional_files.json carry for a tool-driven product?"
→ **31_FULFILLMENT_ENGINE.md** § The four source buckets

### "My regex edit to an exported template definition matched nothing?"
→ **19_XML_TEMPLATE_REFERENCE.md** § Editing an Exported Template Definition — Attribute Order Is Alphabetical

### "Where is a photobook's page count set?"
→ **19_XML_TEMPLATE_REFERENCE.md** § Page Count and `minimum-dpi` Are Definition-Level Decisions

### "Can an AI-generated scene go in a preview page?"
→ **83_AI_IMAGERY_PRODUCTION.md** § A5, and **19_XML_TEMPLATE_REFERENCE.md** § Preview Sets

### "Can I read or write Price Variables through the API / is there a template import endpoint?"
→ **61_PIXFIZZ_API.md** § 13e. What Is Not Possible Today

### "Where do support tickets go now?"
→ **70_MYPIXFIZZ_OVERVIEW.md** § Support, **80_ONBOARDING.md**, and **90_FAQ.md** § Section 1

### "It fails silently and there is nothing in the console — what class of fault is this?"
→ **90_FAQ.md** § Section 11 — Silent Failures (symptom first)


## Routes added 2026-09-19 — custom design tools

### "Which custom design tools exist / what is the current version of one / is X ready to sell?"
→ **26_CUSTOM_DESIGN_TOOLS.md** § 2 — the registry. A tool absent from that table does not exist.

### "What does the Sticker Designer / Gang Up / Business Cards / Cover Studio / Publication Upload / Document Uploader / Booklet Uploader / Fan Face / Flyer Fold / Design Brief / Film Builder do, and what does it write to the orderline?"
→ **26_CUSTOM_DESIGN_TOOLS.md** § 7 — per-tool reference

### "Where does a custom design tool read its settings from / can I put this in a product custom field?"
→ **26_CUSTOM_DESIGN_TOOLS.md** § 4 — the mount argument list, and nothing else. Supersedes the settings cascade in every spec written before 11 Sep 2026.

### "What settings can I change on my studio / design tool / mount? What does `<prefix>_<setting>` do? Which values does it accept? Is it safe to change?"
→ **28_TOOL_SETTINGS_REFERENCE.md** § 6 (index) and **tool-settings/<tool>.md** — every setting per tool, one page each (current version, changes since 3 Nov 2026), rated Yes / With care / No. How to edit a mount safely: § 3.

### "Can my studio use AI (cut out, cartoon, color correction)? How do I turn it on or off?"
→ **tool-settings/ai-switches.md** — every AI feature is a mount switch, off by default; needs a signed-in shopper and AI tokens.

### "AI tools in the crop window / on photo prints / run an AI tool automatically on upload? `image-adjust-tool-ai-tools`, `ai_tools`, `ai-tool`?"
→ **17_DESIGN_TOOL.md** § AI tools outside the design tool — three snippet settings, same tool names as the design tool AI configuration; needs a signed-in customer and AI tokens.

### "Is there an API for the AI image tools? Run an AI tool (cartoon, background removal, enhance) from my own custom tool or page? `ai_tool_url`?"
→ **61_PIXFIZZ_API.md** § 13j AI Image Tool Endpoint — storefront session endpoint, returns a signed URL; tokens are spent on download.

### "Cut spot color name / CutContour / CutPath / cut line prints instead of cutting?"
→ **28_TOOL_SETTINGS_REFERENCE.md** § 6.2 (`stk_cut_spot`, `gu_cut_spot`): the name must match the RIP's cut spot letter for letter.

### "The console says a mount setting is missing / data-config-missing?"
→ **28_TOOL_SETTINGS_REFERENCE.md** § 3 (pass every setting, every time) and the tool's table in § 6.

### "How do I install a custom design tool on a new site?"
→ **26_CUSTOM_DESIGN_TOOLS.md** § 5. Two steps, not four — `41_IMPLEMENTATION_PATTERNS_UPDATED.md` and `51_CUSTOM_FIELDS_REFERENCE.md` carry the same order.

### "Should this product be a custom design tool or a template with options?"
→ **26_CUSTOM_DESIGN_TOOLS.md** § 1 — three tests, all of which must be true

### "The tool's preview does not show in the cart / saved projects / the order email?"
→ **26_CUSTOM_DESIGN_TOOLS.md** § 6 — the six surfaces, the two variable spellings, and the two live defects

### "What has to be true before a custom design tool is finished?"
→ **26_CUSTOM_DESIGN_TOOLS.md** § 8 — definition of done

### "Why can't the pricing formula see the paper / colour / binding the customer chose?"
→ **26_CUSTOM_DESIGN_TOOLS.md** § 1, and **30_PRICING_ENGINE.md**. The tool resolves the rate card in the browser and writes one number to a variant whose formula is `value`.

---

## Routes added 2026-09-24

### "I'm writing install / setup steps for a Shopper site — can I tell them to create a snippet?"
→ **01_CODE_GOVERNANCE_UPDATED.md** § Install-Step Gate. Run it on every set of install instructions. Only shopper24 can create snippets; for a customer the answer is "contact Pixfizz support".

### "Why can't I find this snippet in the child site's admin?"
→ **13_TEMPLATE_BOUNDARIES.md** § A Child Site's Snippet List Shows Only Its Overrides

### "How do PDF layers work / how do I hide something from the customer but print it / split foil or white ink into its own file?"
→ **19_XML_TEMPLATE_REFERENCE.md** § PDF Layers in Practice

### "How do I show something in the editor that must never print?" / "Why did part of the design not print?"
→ **17_DESIGN_TOOL.md** § Show in the Editor, Never Print — the Uneditable Placeholder

### "I can't click an element because another one is on top"
→ **17_DESIGN_TOOL.md** § Grouping Elements to Hide Them While Editing — View Settings

### "Does a template export carry its layouts?"
→ **19_XML_TEMPLATE_REFERENCE.md** § Layouts Travel With a Template Export (corrected 2026-09-24)

### "Layout swap stacks two placeholders" / "Duplicate filename when fulfilling project on JPEG output"
→ **19_XML_TEMPLATE_REFERENCE.md** § Layout Content Requires `layout="true"`; § Parameter Reference (`output-name`)

### "Are variant types shared between products?" / "Should this choice be a variant or a template option?"
→ **22_OPTION_VARIANT_RENDERING.md** § Variant Type Exports (corrected) and § Pricing and POS-Relevant Choices Belong on Variants

### "Kiosk customer's session carried over / order never placed / recover a guest's photos"
→ **21_SHOPPER_CHECKOUT_POLICY.md** § Kiosk Sessions

### "Is staging safe for testing a data change?"
→ **80_ONBOARDING.md** § Staging and Production Share One Database. No: one database.

### "Admin API calls return 401 since 23 Sep" / "Products API fields, page size, inventory writes"
→ **61_PIXFIZZ_API.md** § 13c (retirement is live), § 1 (page size), § 13g (Products API)

### "Child CSS does nothing" / "where does CSS go on the parent?"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § CSS delivery and § 18.1

### "Static Product Importer hung / products in no collection" / "filter a static collection by category"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 15 importer notes and § 23

### "Product save silently does nothing" / "text custom field truncated"
→ **51_CUSTOM_FIELDS_REFERENCE.md** (1,024-character description limit; 256-character text fields)

## Routes added 2026-09-29

### "Roll a template option, a mount or a variant set across many live templates" / "bulk update templates"
→ **18_ADMIN_NAVIGATION.md** § Bulk Update Tools: Rolling a Change Across Live Templates. Never hand-edit each template, never delete and re-import. Pointers in 22 and 26.

### "API key" / "Basic auth" / "how should an integration authenticate?"
→ **61_PIXFIZZ_API.md** § API keys (recommended for every Basic-auth call), then § Admin UI host vs API host

### "Admin login / 2FA / TOTP / passkey / super admin URL / impersonation timeout?"
→ **18_ADMIN_NAVIGATION.md** § Admin Login: Two-Factor and Passkeys

### "Is Pixfizz secure / security overview / firewall / session timeout / account security page / affected by a vulnerability (PHP etc.)?"
→ **64_PLATFORM_SECURITY.md**

### "Which order notification email fires when? / BCC on confirmation / Fulfilled vs Shipped email?"
→ **32_ORDER_LIFECYCLE.md** § Which notification email fires when

### "Where do I edit stock? / OrderHub site stock / inventory overwritten?"
Decide who owns the count first.
→ Stock managed in Pixfizz (the default): **18_ADMIN_NAVIGATION.md** § Inventory Management (one product, on the Product Attribute) and **70_MYPIXFIZZ_OVERVIEW.md** Catalog Manager (bulk)
→ Stock managed in OrderHub: **45_ORDERHUB.md** § Stock on OrderHub Sites: OrderHub Owns the Count

### "Changed a template but existing projects still have the old size / refulfill uses old geometry?"
→ **19_XML_TEMPLATE_REFERENCE.md** § Template Changes Do Not Reach Existing Projects

### "Rotate an element in page XML / landscape layout on a portrait page?"
→ **19_XML_TEMPLATE_REFERENCE.md** § Element Rotation in Page XML: `rotate`

### "A PDP swap left my custom tool showing the previous product's settings?"
→ **26_CUSTOM_DESIGN_TOOLS.md** (PDP swap keeps the `custom_script` root and rewrites its attributes)

### "myPixfizz Google Reviews / brand connections / Catalog Manager?"
→ **70_MYPIXFIZZ_OVERVIEW.md** § Storefront Pages, § Tools

## Routes added 2026-10-06

### "Live Finish / lf_mount / metal or acrylic finish preview / tilt / room view?"
→ **27_LIVE_FINISH_AND_3D_PREVIEWS.md** § 2 The Live Finish standard. New file: product previews are not custom design tools.

### "Live Finish shows blank, 0 px, or not at all" / "which page is the print page (lf_page)?"
→ **27_LIVE_FINISH_AND_3D_PREVIEWS.md** § 2.6 Gating and § 2.4 Geometry comes from the template; dark sites § 2.7

### "3D preview / p3d_mount / mug preview / View in 3D / Blender / GLB model?"
→ **27_LIVE_FINISH_AND_3D_PREVIEWS.md** § 3 The 3D Preview standard (§ 3.3 models built in Blender)

### "Which product families have Live Finish or 3D today / known preview bugs / install a preview on a site?"
→ **27_LIVE_FINISH_AND_3D_PREVIEWS.md** § 5 Status by product family, § 6 Known defects, § 7 Installing on a site

### "Which custom design tools exist now / Uploader 2.0 / NCR forms / Wall Designer / Board Engraver / Gang Up trim and cut path?"
→ **26_CUSTOM_DESIGN_TOOLS.md** § 2 registry and § 7 per-tool reference (updated 2026-10-06)

### "Which option codes does a tool write for fulfillment / px_print_file / px_preview / legacy codes / FTP artwork paths?"
→ **26_CUSTOM_DESIGN_TOOLS.md** § 3 The fulfillment contract, then **31_FULFILLMENT_ENGINE.md** § Custom Tool Fulfillment Standard

### "Tool price ladder / price_forecast / cent rounding / tool on a store that prices with template options?"
→ **26_CUSTOM_DESIGN_TOOLS.md** § 1 Price ladders read the platform price, § 4 Stores that price with template options; **30_PRICING_ENGINE.md** § Platform Price per Quantity and Cart Rounding

### "Tool looks wrong on a dark site / pxt tokens / inline tool page layout / inches or mm?"
→ **26_CUSTOM_DESIGN_TOOLS.md** § 3 The shared look, § 3 Page layout, § 4 Lengths accept inches and millimeters

### "Every customer choice on a variant / pos_hidden / recall plan?"
→ **26_CUSTOM_DESIGN_TOOLS.md** § 4 Every customer choice on a variant; **22_OPTION_VARIANT_RENDERING.md** § Pricing and POS-Relevant Choices Belong on Variants

### "Tool's cart or checkout image is wrong?"
→ **26_CUSTOM_DESIGN_TOOLS.md** § 6 The tool chooses its own cart image

### "Open the upload dialog from a tool / photo prints intercept hooks (goToCropOptions)?"
→ **26_CUSTOM_DESIGN_TOOLS.md** § 3 Open the platform upload dialog standalone; **41_IMPLEMENTATION_PATTERNS_UPDATED.md** § PhotoPrintsComponent hooks

### "myPixfizz Marketing / Campaign Manager / Shopper Configure / kiosk staff / Shopify Style / Launch Plan / Blog / Shopper tools and upgrades?"
→ **70_MYPIXFIZZ_OVERVIEW.md** § Marketing, § Storefront Pages, § Tools

### "myPixfizz support: urgent ticket / order error form / awaiting customer auto-resolve?"
→ **70_MYPIXFIZZ_OVERVIEW.md** § Support

### "Spine insertion into a cover / design import (__print_theme.yml) / linked layouts / edit page XML in place?"
→ **19_XML_TEMPLATE_REFERENCE.md** § Growing Spine, § Design Import, § Linked Layouts drive the layout picker, § Editing Design Pages and Layouts in Place

### "shrink / valign / fontsize unit / crop=\"false\" / edit=\"false\" / lock a shape?"
→ **19_XML_TEMPLATE_REFERENCE.md** § Text Elements, § Image elements, § Element Permission Flags; **17_DESIGN_TOOL.md** § Locking an Element

### "Logo cropped / image_crop_flag / substitution tags / target element 255 characters / color option?"
→ **17_DESIGN_TOOL.md** § Element Substitution Types and § Image crop flag; **22_OPTION_VARIANT_RENDERING.md** § Template Option Substitutions

### "Editor Custom CSS field / editor.css not loading / editor CSS variables / unedited placeholders gate?"
→ **17_DESIGN_TOOL.md** § Editor CSS Customization (corrected 2026-10-06)

### "Drive the editor from a script / autofill / iframe editor / images missing from the editor tray?"
→ **17_DESIGN_TOOL.md** § Driving the Editor From a Script; **61_PIXFIZZ_API.md** § 6 (`/upload/image?gallery_id=`)

### "Upload image endpoint / project gallery / user by external id / delete a gallery?"
→ **61_PIXFIZZ_API.md** § 4, § 6 Add an image (corrected), § 7 Look up a user by external ID

### "Custom type instance PUT or DELETE / asset replace or delete / child snippet override by API / cms_snippets write?"
→ **61_PIXFIZZ_API.md** § 13c Custom types, § 13c Assets, § 13f CMS snippets

### "Admin form writes / collection image, order or custom fields / variant create / add_themes / design custom fields?"
→ **61_PIXFIZZ_API.md** § 13h Admin Form Writes From a Browser Session

### "Template import routes / export_all / template provider and consumers / snippet edit page DELETE trap?"
→ **18_ADMIN_NAVIGATION.md** § Bulk Update Tools (Import and publish routes) and § Template Provider and Template Consumers

### "Partial template import / -1 after a failed import / Error Query / font remap / Price isn't valid at quantity 1?"
→ **16_PRODUCT_HIERARCHY.md** § Import Behavior; **40_PLAYBOOK_UPDATED.md** § Error saving: Price isn't valid

### "Imported option only shows in kiosk mode / string false from another site's export?"
→ **22_OPTION_VARIANT_RENDERING.md** § 3.1 (amended 2026-10-06)

### "Variant type export flags (hidden / read_only / hide_from_cart) / child variant types / hide_value_labels?"
→ **22_OPTION_VARIANT_RENDERING.md** § Variant Type Exports (corrected 2026-10-06) and § 4.9

### "Custom fields on variants / owner_type / false custom values stored as strings / multitext by API?"
→ **51_CUSTOM_FIELDS_REFERENCE.md** Key Notes (amended 2026-10-06)

### "Cut prints: variant value price per copy?"
→ **30_PRICING_ENGINE.md** § Cut prints: a variant value price is not per copy unless the formula says so

### "manage/* radio values / checklist token vs label / wrong value stored?"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 5; **01_CODE_GOVERNANCE_UPDATED.md** § A checklist value is the exact token, never the label

### "Dark child site cart and checkout / form-control colors / ship.svg?"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 4 and § 18.2. Checkout is high risk: double-check every change.

### "show_prices on size tiles / size tile order / homepage delivery rules / services/ 404 / Liquid inside page_content?"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 21.1, § 13, § 14; tile order follows collection order (**61_PIXFIZZ_API.md** § 13h)

### "Klaviyo signup consent / free shipping bar / promotions fly-out / blog section?"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 20.1, § 12; **20_SHOPPER_CART_RULES.md**; **81_SEO_AND_GEO_REFERENCE.md** Part G

### "Liquid json filter / escape_json / website.* list cut off at 20 / snippet variable scope?"
→ **50_LIQUID_REFERENCE.md** (quirks, § Paginate)

### "Kiosk associate tip / Pay in Store limit / carts per domain?"
→ **21_SHOPPER_CHECKOUT_POLICY.md** (Kiosk associate tip; Pay in Store limit)

### "Cart custom field missing on the order / Order custom field definition / add_print_product cart links?"
→ **20_SHOPPER_CART_RULES.md**; **80_ONBOARDING.md** § Create Order custom field definitions for every cart field

### "Email templates not inherited / email kit / cart reminders / SendGrid pxemail domain?"
→ **32_ORDER_LIFECYCLE.md**; **80_ONBOARDING.md** § Email Notification Templates and § Phase 3; the kit itself (templates, setup, customizing): **email-kit/README.md**

### "Launch check: empty collections, zero-price products orderable / migrating a catalog from another platform / what not to ask a lab?"
→ **80_ONBOARDING.md** § Launch Check: Empty Collections and Unpriced Products, § Phase 2, § Questions to put to the customer

### "Shopify My Projects click does nothing / gallery create error?"
→ **60_SHOPIFY_INTEGRATION.md** § 15 Troubleshooting My Projects and My Galleries

### "Asset or snippet YAML import fails / folded long scalars / line_width?"
→ **01_CODE_GOVERNANCE_UPDATED.md** § CMS Backup Tar Packaging Rule (Asset and snippet YAML must parse; Long plain scalars fold)

### "Number variant price formula / multiplied by quantity / decimal step blocks the form / area tiers?"
→ **30_PRICING_ENGINE.md** § Number Variant Price Formulas; import default: **22_OPTION_VARIANT_RENDERING.md** § Variant Type Exports

### "Write variant prices by API / unit_intervals or min and max units by API?"
→ **61_PIXFIZZ_API.md** § 13g Variant writes and Quantity limits

### "Add to cart from a script / editor=add-to-cart / one tool action, several cart lines / book[pages] on create?"
→ **61_PIXFIZZ_API.md** § 4 Create a project and Add to the cart from a script

### "Project preview of a given page / unsaved options in a project preview / px-project-preview page-number?"
→ **61_PIXFIZZ_API.md** § 9 Project previews

### "SiteFlow status callback / siteflow_update / print-on-demand callbacks across accounts?"
→ **61_PIXFIZZ_API.md** § 13 SiteFlow status callbacks

### "Snippet content will not save from a script / override a parent snippet from the admin form / admin login but storefront says not admin?"
→ **61_PIXFIZZ_API.md** § 13h Snippet content and § 2 Admin UI host vs API host; **50_SHOPPER_TEMPLATE_REFERENCE.md** § 17

### "Editor crop zoom, left, top / text labels on the editor toolbar / tag-only substitutions?"
→ **17_DESIGN_TOOL.md** § Image crop state, § Editor Buttons and Per-Site CSS, § Substitutions bind by element name

### "Custom tool label layout broken / options written into the URL by a tool / tool vanishes after closing a modal / pxt-step collapses?"
→ **17_DESIGN_TOOL.md** § A tool mounted by `custom_script` lives inside the variant selector; **26_CUSTOM_DESIGN_TOOLS.md** § The shared look

### "Replace /site/photo-prints on a child / photo-prints-landing?"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 14 Creating Pages on Child Sites

### "Reorder of a custom tool line has no artwork / tool line shows the catalog photo in emails / cut print sideways in the cart?"
→ **20_SHOPPER_CART_RULES.md** § Reorder, order details and emails for a custom tool line, § Cut prints with autorotate

### "One cart line, many supplier items in an HTTP fulfillment?"
→ **31_FULFILLMENT_ENGINE.md** § Custom Tool Fulfillment Standard (HTTP push payload)

### "Copy a design to another site / design export loses linked layouts / copy design options between sites?"
→ **18_ADMIN_NAVIGATION.md** § Import and publish routes; **22_OPTION_VARIANT_RENDERING.md** § Template Option Substitutions

### "Design preview cards blank in a collection grid / Live Finish wall view too big / MSP template mount reaches other sites?"
→ **27_LIVE_FINISH_AND_3D_PREVIEWS.md** § 6 Known defects, § 7 Installing on a site

## Routes added 2026-10-17

### "GA4 bridge, gtag-only sites, ga4-server-side-purchase, pf_ga4_debug"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 20 GA4 bridge for gtag-only sites

### "modalLogin, modal target ids, sign-in link does nothing"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 1 The sign-in modal on every page

### "page width, header frame, alignment check, wrapper max-width"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 14 Page content uses the header's frame

### "widen header, catalog homepage nav, navbar container override"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 2 When a child page needs a wider frame

### "megamenu hover not opening, data-toggle dropdown"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 3 How megamenus work

### "Services v2, services hub, svc-page, services-hub-v2"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 14 Services v2

### "admin_only Pages, park a page, hidden page still renders"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 14 Constraints

### "favicon inherited default, sitewide fonts, head tags on child, custom-links"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 9 HTML Head

### "payment heading no methods, CRLF split, captured newline, production time 1 day wrong"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 17

### "collection_filters empty sidebar, LF line endings, only first filter parses"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 21.1 `collection_filters` and line endings

### "Px.CMS.ThemeFilters, change two filters, pushFilterChange"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 21.1 Driving filters from script

### "url_path redirect, clean URL 404, theme parameter required"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 24

### "nested snippet clears params, snippet scope collection"
→ **50_LIQUID_REFERENCE.md** § snippet

### "redirect query string, fbclid 404, redirect regex"
→ **50_LIQUID_REFERENCE.md** § Website Redirects (config shape); 80_ONBOARDING.md § SEO Migration: Sitemap and 301 Redirects

### "asset_url child asset override, replace parent logo"
→ **50_LIQUID_REFERENCE.md** § asset_url

### "pickup phone required, autofill pickup phone"
→ **21_SHOPPER_CHECKOUT_POLICY.md** § Pickup contact phone

### "rush radio loses choice, checkout-rush-style"
→ **21_SHOPPER_CHECKOUT_POLICY.md** § Pay in Store maximum cart total (rush notes)

### "static product no cart thumbnail"
→ **20_SHOPPER_CART_RULES.md** § A static product with no image shows no thumbnail anywhere

### "text variant not in cart, hide_edit_in_cart"
→ **20_SHOPPER_CART_RULES.md** § Hiding options and variants from the cart line

### "Google product feed, feed/products.xml, Merchant Center gaps"
→ **81_SEO_AND_GEO_REFERENCE.md** § Trust and local

### "duplicate titles theme URLs, canonical utm"
→ **81_SEO_AND_GEO_REFERENCE.md** § Part G

### "icon glyph off center iPhone"
→ **82_MOBILE_UX_REFERENCE.md** § 4a

### "template versions page diff, current template XML"
→ **18_ADMIN_NAVIGATION.md** § Products

### "admin DELETE form same action URL, bulk template option copy design options ignored"
→ **18_ADMIN_NAVIGATION.md** § Bulk Update Tools: Rolling a Change Across Live Templates

### "publish designs to collection, add_themes.json 404, manage_products wizard route"
→ **18_ADMIN_NAVIGATION.md** § Import and publish routes (admin tab, logged in); 61_PIXFIZZ_API.md § 13h Collections

### "consumer publishes provider design, provider preview image on consumer, provider price variables, template categories"
→ **18_ADMIN_NAVIGATION.md** § Template Provider and Template Consumers

### "2FA enforced, super admin reset 2FA"
→ **18_ADMIN_NAVIGATION.md** § Admin Login: Two-Factor and Passkeys

### "fulfillment template route super admin"
→ **18_ADMIN_NAVIGATION.md** § Customer Super User Access

### "unpublished design skipped on import, Price isn't valid import, fulfillment_setting_id, option inside template export"
→ **16_PRODUCT_HIERARCHY.md** § Import Behavior: Ids in an Import Tar Are Not Honored

### "template says no options but designs have options"
→ **16_PRODUCT_HIERARCHY.md** § Variants vs Options

### "unpublish design from one collection, publish_theme"
→ **16_PRODUCT_HIERARCHY.md** § Unpublishing Does Not Make a Product Unreachable

### "foil layer empty, ipage separate-file, pdf_layer, spot color, PMS, white ink, RGB only"
→ **19_XML_TEMPLATE_REFERENCE.md** § PDF Layers in Practice

### "print PDF downsampling dpi"
→ **19_XML_TEMPLATE_REFERENCE.md** § `<definition>` Attributes; 31_FULFILLMENT_ENGINE.md § 1) Asset generation (files)

### "kerning unit, Unknown type of color, unsupported characters"
→ **19_XML_TEMPLATE_REFERENCE.md** § Text Elements: `shrink`, `valign` and Font Size

### "layflat page count spreads"
→ **19_XML_TEMPLATE_REFERENCE.md** § Multi-Page Product Page-Count Rules

### "layout name length 32 import 500"
→ **19_XML_TEMPLATE_REFERENCE.md** § What an import does

### "folded top-fold card, shaped photo window"
→ **19_XML_TEMPLATE_REFERENCE.md** § Greeting Card

### "closed book preview spine"
→ **19_XML_TEMPLATE_REFERENCE.md** § How the spine is inserted into a cover at render

### "calendar element tags idx fill, calendar_transformations, website-calendar captions"
→ **23_XML_CALENDAR_REFERENCE.md** § Calendar Element Tags, Fills and Transformations

### "weekday defdate dateshift grid start"
→ **23_XML_CALENDAR_REFERENCE.md** § 4. Dates Vocabulary (`<defdate>`)

### "img src empty fires onerror"
→ **17_DESIGN_TOOL.md** § Custom Design Tools — Browser-Side Rules

### "collection_footer product page full width"
→ **51_CUSTOM_FIELDS_REFERENCE.md** § Collection

### "kiosk_id order_source kiosk-N, location_id, uploaded file URL on orderline"
→ **32_ORDER_LIFECYCLE.md** § Kiosk Terminal Tracking; § What scripts can do

### "production file without an order, design page stale after attribute save, auto-submit fires twice"
→ **40_PLAYBOOK_UPDATED.md** § Production File Regeneration; § The Editor Returns "Not Found" on One Variant and Works on Another; § `style onload` Firing Once Then Stopping

### "lorem ipsum terms page, placeholder phone, blank 200 subdomain, static product image check"
→ **80_ONBOARDING.md** § Content Completeness Before Launch; § Launch Check: Empty Collections and Unpriced Products

### "widen image outpaint, ping-pong reveal loop"
→ **83_AI_IMAGERY_PRODUCTION.md** § B8; § B11

### "px_rates, price card, pricing.js, PxPricing, OrderHub pricing engine"
→ **26_CUSTOM_DESIGN_TOOLS.md** § When the tool computes the price

### "tool asset naming, asset overwrite"
→ **26_CUSTOM_DESIGN_TOOLS.md** § 3. Anatomy of a tool

### "px-upload-dialog button classes, unstyled dialog, preview 250 px"
→ **26_CUSTOM_DESIGN_TOOLS.md** § Open the platform upload dialog standalone

### "px-image-adjust-tool, standalone crop"
→ **26_CUSTOM_DESIGN_TOOLS.md** § Using the platform crop tool standalone

### "tool dark mode tokens, :where reset, design tool wording"
→ **26_CUSTOM_DESIGN_TOOLS.md** § The shared look: `style/px-tool-theme`

### "px_mount, filter-switched sibling products, one template one mount"
→ **26_CUSTOM_DESIGN_TOOLS.md** § The mount gets its own hidden option; § Rules for a mount block

### "project edit page no price, tool reopen saved state"
→ **26_CUSTOM_DESIGN_TOOLS.md** § The project edit page has no price

### "canvas size limit, long gang sheet dpi loss"
→ **26_CUSTOM_DESIGN_TOOLS.md** § Gang Up: live

### "Live Finish ornament-only bases, room plate 4:5, supplier spec before modelling"
→ **27_LIVE_FINISH_AND_3D_PREVIEWS.md** § 2.3; § 2.4

### "View in 3D fallback button, wrong p3d_page, preserve-3d hit testing, brushed metal"
→ **27_LIVE_FINISH_AND_3D_PREVIEWS.md** § 3.2; § Engineering lessons

### "copied mount site ids, lf_backdrop, lf_material_filter after import"
→ **27_LIVE_FINISH_AND_3D_PREVIEWS.md** § 7. Installing on a site

### "hide_design_options "false", no design options render"
→ **22_OPTION_VARIANT_RENDERING.md** § 3.1 Kiosk-only options

### "file_upload accept, px-file-upload required, project-edit form"
→ **22_OPTION_VARIANT_RENDERING.md** § 5.2 `file_upload`; § 5.2c

### "finish x size price matrix, combined variant codes"
→ **22_OPTION_VARIANT_RENDERING.md** § A Non-Additive Finish x Size Price Matrix Is One Variant With Combined Codes

### "price_forecast pages parameter, wrong option code, round(2), round total to .95"
→ **30_PRICING_ENGINE.md** § Platform Price per Quantity and Cart Rounding; § Canonical patterns

### "shipping rate by product category"
→ **30_PRICING_ENGINE.md** § Shipping Rate by Cart Content Inside One Shipping Service

### "global fulfillment code, website default fulfillment, barcode counter"
→ **31_FULFILLMENT_ENGINE.md** § Fulfillment Code Resolution and Precedence

### "job ticket option codes per template, stale print file after project edit"
→ **31_FULFILLMENT_ENGINE.md** § `options[]`; § Custom Tool Print Files

### "admin users list paging, user addresses, telephone-only PUT, users per page"
→ **61_PIXFIZZ_API.md** § 3 List all users (admin)

### "user calendar create, calendar dates recurring, book[calendars][], user-calendar captions"
→ **61_PIXFIZZ_API.md** § 11 Calendars

### "projects cannot be deleted, test projects"
→ **61_PIXFIZZ_API.md** § 4 Update a project

### "custom field size limit, "are too large" 422, page_content too large"
→ **61_PIXFIZZ_API.md** § 13c Custom types

### "custom field definition create by script, custom_field_definitions admin form"
→ **61_PIXFIZZ_API.md** § 13c Custom types

### "asset upload 413, large PDF asset, ?sitename ignored on storefront origin, /fz/ signed URL host"
→ **61_PIXFIZZ_API.md** § 13c Assets

### "API key add product to collection, add_products with API key"
→ **61_PIXFIZZ_API.md** § 13c Updating custom fields on existing objects

### "file upload option db: id, uploaded file URL, webhook production files, order_source, created_at time zone"
→ **61_PIXFIZZ_API.md** § 13d Order Webhook

### "theme_categories read, sub_categories, find designs from storefront, subcollection name, signed-out price_forecast"
→ **61_PIXFIZZ_API.md** § 13g Public catalog reads (no login)

### "create design product by API, print_product_id create"
→ **61_PIXFIZZ_API.md** § 13g Create

### "admin CSP connect-src, admin page fetch blocked"
→ **61_PIXFIZZ_API.md** § 13h General rules

### "extra fee create by script"
→ **61_PIXFIZZ_API.md** § 13h Extra Fees

### "photo-prints add to cart hangs 0%, getShopifyVariantId, sku map mismatch"
→ **60_SHOPIFY_INTEGRATION.md** § 11 Troubleshooting Guide

### "photo-prints hide variant picker, alternate product template ?view="
→ **60_SHOPIFY_INTEGRATION.md** § 6 Product Page Template

### "master snippet fix not on override, px-option required variant"
→ **60_SHOPIFY_INTEGRATION.md** § 1 Master Shopify CMS

### "own S3 bucket CORS, uploads fail, trailing slash origin"
→ **45_ORDERHUB.md** § Own Amazon S3 Storage: No Trailing Slash in a CORS Origin

### "dynamic block variables empty, snippet params inside dynamic"
→ **01_CODE_GOVERNANCE_UPDATED.md** § Scoping Rule — Keep `{% dynamic %}` Blocks Narrow

## Routes added 2026-10-22

### "Publish Products wizard, print_themes positions, 0-based, dot list, publish publishes nothing, print_theme_ids ignored"
→ **18_ADMIN_NAVIGATION.md** § Import and publish routes (admin tab, logged in)

### "publish link after template import, product to collection, Collections step, Create and Tick, create_theme_category, new collection in wizard"
→ **18_ADMIN_NAVIGATION.md** § Import and publish routes (admin tab, logged in)

### "Price isn't valid, publish wizard price prefill, consumer price variable missing"
→ **18_ADMIN_NAVIGATION.md** § Import and publish routes (admin tab, logged in)

### "Import Template button, import_print_product Application error, template soft delete, This template has been deleted"
→ **18_ADMIN_NAVIGATION.md** § Products / Templates

### "product edit 500, products/<id>/edit, Import Variants, Export All variants"
→ **18_ADMIN_NAVIGATION.md** § Products / Product Attributes

### "create collection, no create button, hide sub-collection, unpublished collection, which collections hold a product"
→ **18_ADMIN_NAVIGATION.md** § Products / Collections

### "template option edit forms, custom_script save, unpublish option, options JSON, options import token"
→ **18_ADMIN_NAVIGATION.md** § Bulk Update Tools: Rolling a Change Across Live Templates

### "add template consumer, Print on Demand tab, POD tab sources, pxtemplates, Pixfizz-built templates, source_website_id"
→ **18_ADMIN_NAVIGATION.md** § Template Provider and Template Consumers

### "New User form fields, set user category, Log in as user, admin roles, restricted admin, projects only admin"
→ **11_USER_IDENTITY_MODEL.md** § Admin / Super Admin

### "POD publish no variants, POD product no custom fields, supplier code -2, OLD- code rename, swap local copies"
→ **16_PRODUCT_HIERARCHY.md** § Publishing Another Site's Template: What the Lab Product Gets

### "Psych BadAlias, Unknown alias, zone anchor, TimeWithZone, folded YAML, edit template export, linked_assets in export"
→ **16_PRODUCT_HIERARCHY.md** § Template Export and Import Format

### "import 500 variant type keys, element_substitutions translations children, image null, preview_img null, duplicate url_path after import"
→ **16_PRODUCT_HIERARCHY.md** § Import Behavior: Ids in an Import Tar Are Not Honored

### "fulfillment code disabled on product, POD fulfillment prefill, QA destination demo site"
→ **31_FULFILLMENT_ENGINE.md** § Fulfillment Code Resolution and Precedence

### "auto_confirm_orders, test order reached print partner, no Pending window"
→ **32_ORDER_LIFECYCLE.md** § Order Lifecycle Statuses / `auto_confirm_orders`: no Pending window, so check it before any test order

### "Generate new file refused, cannot generate until existing deleted, re-render project"
→ **32_ORDER_LIFECYCLE.md** § Other Admin Order Sections

### "does the child override this snippet, edit_by_name"
→ **13_TEMPLATE_BOUNDARIES.md** § A Child Site's Snippet List Shows Only Its Overrides

### "saved project ordered false, did the design convert, source_book_id, saved vs ordered book"
→ **61_PIXFIZZ_API.md** § 4. Projects (Books) / A saved project and its ordered project are two books

### "list projects across users, unfinished designs, abandoned designs, admin books list"
→ **61_PIXFIZZ_API.md** § 4. Projects (Books) / List user's projects

### "preview request changes updated_at, preview bumps activity date"
→ **61_PIXFIZZ_API.md** § 4. Projects (Books) / Preview a project (JPEG, free)

### "upload done never fires, same file re-uploaded hangs, file-url unchanged, content addressed upload"
→ **61_PIXFIZZ_API.md** § 6. Galleries and Images / File uploads are content addressed

### "hide_placeholders, placeholder text missing in preview, preview.webp 150 px, blank design tile, empty placeholder grey"
→ **61_PIXFIZZ_API.md** § 9. Dynamic Design Previews / Query parameters

### "layouts.json, design layouts list, auto-fill needs layouts, photo count tags"
→ **61_PIXFIZZ_API.md** § 9. Dynamic Design Previews / A design's layouts

### "print render 500, stale mask id, fulfillment render missing placeholder text, check every page without an order"
→ **61_PIXFIZZ_API.md** § 9. Dynamic Design Previews / Preview resolution and production-quality output

### "glb has incorrect filetype, json asset, import js asset from cdn, C2PA chunk, asset file size differs"
→ **61_PIXFIZZ_API.md** § 13c. Admin Content API / Assets

### "products.json exposes custom fields, formula readable publicly, secrets in product custom fields"
→ **61_PIXFIZZ_API.md** § 13g. Admin Products API / Public catalog reads (no login)

### "admin page cannot fetch site host, eval blocked admin, strict-dynamic nonce, inject script admin tab"
→ **61_PIXFIZZ_API.md** § 13h. Admin Form Writes From a Browser Session / General rules; § Admin UI host vs API host: never interchangeable

### "publish wizard publishes nothing, print_themes positions, print_theme_ids ignored, Create and Tick collection, hide sub-collection unpublished"
→ **61_PIXFIZZ_API.md** § 13h. Admin Form Writes From a Browser Session / Collections

### "three ways a product is priced, px_rates mode area, px_width_in px_price codes, OrderHub cannot evaluate Ruby"
→ **30_PRICING_ENGINE.md** § The Three Ways a Product Is Priced

### "price_forecast missing variant price, default variant not included, forecast lower than cart, spreads_as_pages pages parameter"
→ **30_PRICING_ENGINE.md** § Platform Price per Quantity and Cart Rounding

### "flat setup fee on a variant charged per piece, rounded corners per order, amount divided by quantity"
→ **30_PRICING_ENGINE.md** § Per-Order Charges Must Never Sit on a Variant / A flat charge per order line on a variant value is `amount / quantity`

### "weight based shipping formula, dimensional weight, packing class by product code"
→ **30_PRICING_ENGINE.md** § Shipping Rate by Cart Content Inside One Shipping Service / A per-cart weight estimate by product code

### "text font size locked, efontsize, ecolor, customer changes text size, hide size control"
→ **19_XML_TEMPLATE_REFERENCE.md** § Element Permission Flags; **17_DESIGN_TOOL.md** § Locking an Element

### "QR code button, add-qrcode, hideAddQrCodeBoxButton, hide QR button in editor"
→ **17_DESIGN_TOOL.md** § Editor Buttons and Per-Site CSS

### "editor script text font, pointsize, fontsize MobX error, fillPlaceholder, setLayout, removeElement"
→ **17_DESIGN_TOOL.md** § Text, image and layout calls

### "editor add_to_cart tracking, px-cart-button, editor GTM, dataLayer empty in editor"
→ **17_DESIGN_TOOL.md** § Tracking hooks; § Integrations

### "autofill throws, image factory error, project unsaveable, db: id"
→ **17_DESIGN_TOOL.md** § Autofill in a chosen order

### "image border substitution width, border half inside, image_border_width"
→ **17_DESIGN_TOOL.md** § Image border substitutions

### "negative z, element covers photo, g group, score element, show_on_preview, cmyk color in XML"
→ **19_XML_TEMPLATE_REFERENCE.md** § Drawing Order, Groups and Other Elements Seen in Design Exports

### "display text prints lower than prototype, Oswald offset, Playfair offset"
→ **19_XML_TEMPLATE_REFERENCE.md** § Text Elements: `shrink`, `valign` and Font Size

### "calendar layout prints Month placeholder, cal tags in layout not resolved, per-month photo layouts"
→ **23_XML_CALENDAR_REFERENCE.md** § Per-Page Photo Layouts on Calendar Templates

### "calendar week start Monday Sunday switch, twin template"
→ **23_XML_CALENDAR_REFERENCE.md** § Week start is in the date rule, not a setting

### "calendar Colors option, set-color overrides color option, render order"
→ **23_XML_CALENDAR_REFERENCE.md** § Calendar Element Tags, Fills and Transformations / Order of operations at render

### "uploaded photo not in preview, image upload option shows empty design, target element name"
→ **22_OPTION_VARIANT_RENDERING.md** § Template Option Substitutions: Target Elements, Types and Limits

### "copy variants to another site, POD product has no variants, variant_types export_all import"
→ **22_OPTION_VARIANT_RENDERING.md** § Variant Type Exports

### "upload dialog must, tool file picker, px-upload-dialog sources, only This Device shows, a tool opens calm"
→ **26_CUSTOM_DESIGN_TOOLS.md** § Open the platform upload dialog standalone

### "upload dialog grey buttons, unstyled This Device button, button-class after appendChild, local-source-button-class"
→ **26_CUSTOM_DESIGN_TOOLS.md** § Open the platform upload dialog standalone

### "SUPPORTED_FILE_TYPES, upload dialog accept, PDF in upload dialog, Upload Photos wording on a print tool"
→ **26_CUSTOM_DESIGN_TOOLS.md** § Open the platform upload dialog standalone

### "file-url unchanged, upload hangs on same file, froze in review, content addressed upload, edit from cart restore"
→ **26_CUSTOM_DESIGN_TOOLS.md** § Attaching a file to an option: `file-url` is content addressed

### "site custom.css breaks tool, white text on white button, img hover zoom, generic class leak, contrast check"
→ **26_CUSTOM_DESIGN_TOOLS.md** § The shared look: `style/px-tool-theme`

### "plain product page flashes before tool, owns-page flash, :has takeover"
→ **26_CUSTOM_DESIGN_TOOLS.md** § Page layout: an inline tool owns its page

### "tool stuck on Adding to cart, step number input blocks submit, trying to be set with invalid value, retired option"
→ **26_CUSTOM_DESIGN_TOOLS.md** § The product form refuses silently

### "design picker tiles blank, preview.webp blank, layouts.json, template nil in mount, template.width empty"
→ **26_CUSTOM_DESIGN_TOOLS.md** § Tools that show a design gallery

### "SVG canvas wrong font, fillText document.fonts, preview from page XML, cmyk colors in design XML, pdf.js worker"
→ **26_CUSTOM_DESIGN_TOOLS.md** § Drawing a design in the browser

### "prototype of an existing tool, standalone mock rejected, preview corner standard"
→ **26_CUSTOM_DESIGN_TOOLS.md** § Design first: a prototype of an existing tool starts from the live tool

### "tool harness passes but live misaligned, Bootstrap label margin, test page host CSS"
→ **26_CUSTOM_DESIGN_TOOLS.md** § Testing a tool before the live check

### "artwork_top seam, artwork_base, card art layers, motif keying, pattern scale landscape, card back rules"
→ **26_CUSTOM_DESIGN_TOOLS.md** § Generated template art

### "custom_script prints as raw text, TemplateOptionType definitions, tool kit on older child"
→ **26_CUSTOM_DESIGN_TOOLS.md** § 5. Install order on a new site

### "spreads_as_pages pricing, printed pages vs system pages, price_forecast pages"
→ **26_CUSTOM_DESIGN_TOOLS.md** § Price ladders read the platform price

### "px_rates mode area, priced by size, px_width_in, counter-only product OrderHub"
→ **26_CUSTOM_DESIGN_TOOLS.md** § When the tool computes the price

### "tool config on a Pages page, page_content JSON config, parent asset in child page_content"
→ **26_CUSTOM_DESIGN_TOOLS.md** § A tool mounted on a Pages page

### "Live Finish Plates, green box plate, one plate many sizes, object on the print, cylinder mapping, plate weight"
→ **27_LIVE_FINISH_AND_3D_PREVIEWS.md** § 2.10 Photo plates (Live Finish Plates)

### "room scene scale wrong, wall plane calibration, piece too big in room, keep-out, outpaint taller wall"
→ **27_LIVE_FINISH_AND_3D_PREVIEWS.md** § 2.11 Room scenes at true scale

### "lf_mats @flat, printed border, lf_wrap_color_variant, color wrap design option"
→ **27_LIVE_FINISH_AND_3D_PREVIEWS.md** § 2.2 Mount keys

### "GLB preview in a tool, gltfpack, bpy headless, never replace approved preview"
→ **27_LIVE_FINISH_AND_3D_PREVIEWS.md** § 3.3 Models are built in Blender

### "CDN image WebGL texture CORS, tainted canvas, TextureLoader fails, import asset_url ES module"
→ **27_LIVE_FINISH_AND_3D_PREVIEWS.md** § 4. Platform facts both engines rely on

### "Nano Banana product plate, print design on product mockup, paper stack too thick, bevel edges, exact design gibberish"
→ **83_AI_IMAGERY_PRODUCTION.md** § B12. Product plates and preview scenes with the Nano Banana family

### "cart remove confirm, px-rm-line, remove-line-confirm, child cart override instant remove"
→ **20_SHOPPER_CART_RULES.md** § Removing a cart line asks for confirmation (parent, 2026-10-22)

### "approved users only checkout, trade catalog site, disable-user-registration does not block, user.category gate"
→ **21_SHOPPER_CHECKOUT_POLICY.md** § Restricting checkout to approved users on a child site

### "multi-store pickup wrong store, first public address, cart[location_id], checkout auto-click race"
→ **21_SHOPPER_CHECKOUT_POLICY.md** § Multi-store pickup: the checkout posts the first public address

### "guest checkout no email, guest phone not required, film order no guest checkout"
→ **21_SHOPPER_CHECKOUT_POLICY.md** § Guest checkout: configurable fields

### "Stripe payment form light on dark site, Stripe appearance night, dark labels card field"
→ **21_SHOPPER_CHECKOUT_POLICY.md** § Payment Gateway Notes

### "grayscale filter on product preview does nothing, px-design-preview display contents, request.path in custom.css"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 17. Known Gotchas / CSS filters on the product preview must target the parent of `px-design-preview`

### "label pill ignores padding, label display contents, page content label styling"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 17. Known Gotchas / A theme stylesheet gives `<label>` `display: contents` in page content

### "CSS radio filter jumps to top, page scrolls on label click, hidden radio focus scroll"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 17. Known Gotchas / CSS-only filters built from radios jump the page to the top

### "order email prints every option, empty print file rows, email kit filters options"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 11. Email Templates

### "read Pages instance back, custom_type_instances export, page_content hash before edit"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 14. Creating Pages on Child Sites

### "design product no image, imported designs no preview, preview_img and Use as preview"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 24. Product URLs, Titles, Shop Tiles and Card Prices for Design Products

### "studio product URL 404, url_path blank, unpublished design redirect 404"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 24. Product URLs, Titles, Shop Tiles and Card Prices for Design Products

### "collection_filters only first line after parent fix, LF config, CRLF re-post"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 21.1 `collection_filters` has two syntaxes / `collection_filters` and line endings

### "editor-scripts.js fbq is not defined, design tool add_to_cart tracking, ga4-server-side-purchase GTM site double purchase"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 20. Analytics

### "asset_url parent fallback, parent asset on child site, image missing src empty, asset not uploaded"
→ **50_LIQUID_REFERENCE.md** § asset_url

### "apostrophe in Liquid string, Season's Greetings, typographic apostrophe"
→ **50_LIQUID_REFERENCE.md** § String Quoting Rules

### "custom_script prints raw Liquid, tool mount shows code as text, TemplateOptionType definitions"
→ **51_CUSTOM_FIELDS_REFERENCE.md** § Key Notes

### "products.json custom fields public, secrets in custom fields, pricing formula visible"
→ **51_CUSTOM_FIELDS_REFERENCE.md** § Key Notes

### "Stripe form dark site, card form unreadable, Payment Element appearance"
→ **40_PLAYBOOK_UPDATED.md** § Stripe: Payment Form Unreadable on a Dark Site

### "page edits do nothing, layout without page.content, stale page copy"
→ **40_PLAYBOOK_UPDATED.md** § Edits to a Page Do Nothing: The Layout Has No `page.content`

### "custom.css leaks into component, invisible button text, zooms on hover, img:hover transform"
→ **40_PLAYBOOK_UPDATED.md** § A Component Looks Wrong on One Site Only: The Site's Own CSS Is Leaking In

### "test order on live site, auto_confirm_orders, order sent to printer immediately"
→ **40_PLAYBOOK_UPDATED.md** § Before Any Test Order on a Live Site, Check Whether Orders Auto-Confirm

### "scripted admin write deleted record, select admin form, FormData delete form"
→ **41_IMPLEMENTATION_PATTERNS_UPDATED.md** § Scripted Admin Writes: Pick the Form by a Field, Never by Its Action URL

### "GA4 duplicate purchase, server backfill 48 72 hours, ga4_server_purchases no_browser, blank hostName"
→ **85_GA4_SERVER_SIDE_PURCHASE.md** § 3. How the Webhook Function Decides / Browser first, server backfill

### "GA4 order source, transactionId sessionSourceMedium, GA4 revenue lower than Pixfizz"
→ **85_GA4_SERVER_SIDE_PURCHASE.md** § 10. Order Source and Revenue: Joining Pixfizz Orders to GA4

### "OrderHub reprice px_ variants, counter-only product px_rates"
→ **45_ORDERHUB.md** § Repricing Custom Tool Lines from Generic `px_` Variant Values

### "AI upscaling at fulfillment, Perfectly Clear upscale, low resolution image enlarged, output-perfectly-clear-upscale"
→ **31_FULFILLMENT_ENGINE.md** § AI Upscaling at Fulfillment (Perfectly Clear)

### "output-perfectly-clear-upscale-dpi, upscale per template"
→ **19_XML_TEMPLATE_REFERENCE.md** § `<definition>` Attributes

### "myPixfizz SSO, login.pixfizz.com, sso/start site parameter, same email on two sites"
→ **70_MYPIXFIZZ_OVERVIEW.md** § Sign-in

### "webhook deactivated, 20 consecutive failures, WebhookDeactivated email, webhook stopped firing"
→ **61_PIXFIZZ_API.md** § 13d. Order Webhook

### "merge users imsure, merge warning, merge 403, merge direction"
→ **61_PIXFIZZ_API.md** § User Handoff

### "orderline draft, is_draft, (Draft) label, draft boolean"
→ **61_PIXFIZZ_API.md** § Draft orderlines

### "Shopify order status P, order.created always P, listen to order.status_changed"
→ **60_SHOPIFY_INTEGRATION.md** § 9. Order Sync

### "Shopify order missing in Pixfizz, duplicate users, external_source, duplicate and confirm in Shopify"
→ **60_SHOPIFY_INTEGRATION.md** § Order missing in Pixfizz: duplicate users

### "Shopify add to cart empty cart, shopify_product_id missing, shopify_variant_id missing"
→ **60_SHOPIFY_INTEGRATION.md** § Add to Cart lands on an empty Shopify cart

### "fulfillment folder space, illegal characters in filename, transfer stalled, replace space with underscore"
→ **31_FULFILLMENT_ENGINE.md** § Filename Templates (default vs customized)

### "capture website, website.hostname empty in email, global variable redefined"
→ **50_LIQUID_REFERENCE.md** § KNOWN CMS LIQUID QUIRKS

### "collection filter matches nothing, portrait landscape vs vertical horizontal, filter values must match"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 21.1 `collection_filters` has two syntaxes

### "Authorize.net AVS, address verification rejects card"
→ **21_SHOPPER_CHECKOUT_POLICY.md** § Payment Gateway Notes

### "enable Etsy, Etsy integration per site"
→ **80_ONBOARDING.md** § Marketplace (Etsy, etc.)

### "sitemap stale, product feed not updated, sitemap cache one minute"
→ **81_SEO_AND_GEO_REFERENCE.md** § Crawlable

### "canvas format px-preview, experimental canvas renderer, preview JSON"
→ **27_LIVE_FINISH_AND_3D_PREVIEWS.md** § 4. Platform facts both engines rely on

### "photo prints image selection reset, quantity update, like Photo Finale"
→ **20_SHOPPER_CART_RULES.md** § Photo prints

### "manage products template dropdown, grouped by source website, show more categories, provider logo"
→ **18_ADMIN_NAVIGATION.md** § Template Provider and Template Consumers

### "order fulfillment page all codes, POD supplier callback any site"
→ **31_FULFILLMENT_ENGINE.md** § Fulfillment Code Resolution and Precedence

### "Darkroom hot folder on NAS, files not picked up, OHD output folder"
→ **45_ORDERHUB.md** § Print controller hot folder on a NAS: files picked up late

### "EasyPost tracking every six hours, 21 days tracking"
→ **45_ORDERHUB.md** § EasyPost Shipping Integration

### "spreads_as_pages label, printed pages vs system pages, page selector doubled"
→ **51_CUSTOM_FIELDS_REFERENCE.md** § Product (81 total)

## Routes added 2026-10-29

### "Members-only / closed store / forced login, password reset broken behind the gate"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 14 Whole-site login gate

### "Liquid or asset_url inside product-landing/config, landing page frame width"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 14 Product landing pages

### "Mega menu panel squeezed, menu row off the frame, menu images all load"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 3 Mega menu panels

### "Brand color in JavaScript, --primary wrong"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 4 Reading the brand color

### "Add-to-cart loader hidden behind layout, /add-to-cart 404"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 10

### "Edit-from-cart page layout for tools, px_mount marker"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 10 project-edit

### "Email header shows store name instead of logo"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 11 Email kit logo

### "Slow photo prints page, x-cms-cache-hit, page not updated after snippet write"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 17

### "Animated GIF product image heavy"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 17

### "POD products not showing in collection / no Add to cart"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 21.7

### "POD supplier design tile grey or wrong"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 24

### "Design name in cart line"
→ **20_SHOPPER_CART_RULES.md** The cart line name

### "Add content to the cart page on one site"
→ **20_SHOPPER_CART_RULES.md** checkout/extra-cart-code

### "Script on pickup/delivery switch, slow switch"
→ **21_SHOPPER_CHECKOUT_POLICY.md** Switching between pickup and delivery

### "Cut print shows 0 or +$x before options, base plus delta conversion"
→ **30_PRICING_ENGINE.md** Photo Prints, Converting variant-only print prices

### "Boolean field loses "No""
→ **51_CUSTOM_FIELDS_REFERENCE.md** Key Notes

### "Canvas clicks offset in a tool"
→ **41_IMPLEMENTATION_PATTERNS_UPDATED.md** Hit tests on a canvas with object-fit

### "Greeting Card Studio, gcs_ mount, envelopes, store designs"
→ **26_CUSTOM_DESIGN_TOOLS.md** § 7 Greeting Card Studio

### "Photo Book Studio cm sizes, rotated spine text"
→ **26_CUSTOM_DESIGN_TOOLS.md** § 7 Photo Book Studio

### "Wall Design Studio landscape panels, wds_products"
→ **26_CUSTOM_DESIGN_TOOLS.md** § 7 Wall Design Studio

### "Back button repaints page, popstate morph, data-px-no-rerender, px.fragmentsReloaded"
→ **26_CUSTOM_DESIGN_TOOLS.md** § 3 Page layout

### "position sticky not working, overflow-x hidden, kiosk-sticky-bar over tool"
→ **26_CUSTOM_DESIGN_TOOLS.md** § 3 Page layout

### "data-pxt-takeover / data-pxt-ready flash standard"
→ **26_CUSTOM_DESIGN_TOOLS.md** § 3 Page layout

### "pdf.js pink gradient, ShadingType 1, pdf.js 6 boot"
→ **26_CUSTOM_DESIGN_TOOLS.md** § 3 Drawing a design in the browser

### "/upload/image Filedata, upload a canvas image to a project gallery"
→ **26_CUSTOM_DESIGN_TOOLS.md** § 3 Open the platform upload dialog standalone; **61_PIXFIZZ_API.md**

### "upload size limit, 150 MB, 300 megapixels, max-size, pu_max_file_mb"
→ **26_CUSTOM_DESIGN_TOOLS.md** § 3 Upload size limits; § 7 Publication Upload

### "slow photo uploads, upload throughput"
→ **26_CUSTOM_DESIGN_TOOLS.md** § 3 Open the platform upload dialog standalone

### "muted text unreadable, pxt_font_colour_2"
→ **26_CUSTOM_DESIGN_TOOLS.md** § 3 The shared look

### "Live Finish label keys missing"
→ **27_LIVE_FINISH_AND_3D_PREVIEWS.md** § 2.2

### "board@depth#color mounting syntax"
→ **27_LIVE_FINISH_AND_3D_PREVIEWS.md** § 2.3

### "preview border double, variants[border] render"
→ **27_LIVE_FINISH_AND_3D_PREVIEWS.md** § 4

### "flat product preview from photo, binding sprites"
→ **27_LIVE_FINISH_AND_3D_PREVIEWS.md** § 2.10

### "Nano Banana empty area box, move lettering"
→ **83_AI_IMAGERY_PRODUCTION.md** B12

### "AI art in templates allowed"
→ **83_AI_IMAGERY_PRODUCTION.md** A5

### "current template XML / Versions page missing sets"
→ **18_ADMIN_NAVIGATION.md** § Products (Templates, Versions page bullet)

### "snippet link 404 after revert / override id changed"
→ **18_ADMIN_NAVIGATION.md** § Website (CMS), Snippets

### "remove product from collection / unpublish"
→ **18_ADMIN_NAVIGATION.md** § Products (Collections)

### "print_themes=0 published one design / product_id=new price 0"
→ **18_ADMIN_NAVIGATION.md** § Import and publish routes

### "default_fulfillment Liquid / which fulfillment destination is the site's"
→ **18_ADMIN_NAVIGATION.md** § Website Settings Worth Knowing

### "color filters on image upload / crop value l t z r / no upload event"
→ **22_OPTION_VARIANT_RENDERING.md** § 5.1

### "file option bare id / uploaded_file empty / db: prefix"
→ **22_OPTION_VARIANT_RENDERING.md** § 5.2

### "multi_upload_group label lowercase / upload progress styling"
→ **22_OPTION_VARIANT_RENDERING.md** § 5.3

### "Back button steps through same page / pushState custom domain"
→ **22_OPTION_VARIANT_RENDERING.md** § 6.2

### "filter on array custom field / style[]"
→ **22_OPTION_VARIANT_RENDERING.md** § `collection_filters` Has Two Syntaxes

### "pdf_layer / hide a layer in preview / SVG group order"
→ **19_XML_TEMPLATE_REFERENCE.md** § Assigning Elements to a Layer, and Layers in Renders

### "radius circle / mask hides photo / fontsize too big"
→ **19_XML_TEMPLATE_REFERENCE.md** § Element Permission Flags, § Drawing Order, § Text Elements

### "folded card photo past fold / generated template tar outside admin"
→ **19_XML_TEMPLATE_REFERENCE.md** § Greeting Card, § Design Import (Workflow)

### "provider design tile image blank / parent asset copy"
→ **18_ADMIN_NAVIGATION.md** § Template Provider and Template Consumers; **50_SHOPPER_TEMPLATE_REFERENCE.md** § 24


## Routes added 2026-11-09

### "asset before snippet release order designs file format install order"
→ **26_CUSTOM_DESIGN_TOOLS.md** § 3. Anatomy of a tool

### "tool on a design product px_print_file project route add_print_product, custom tool on a design product, px_print_file or project"
→ **26_CUSTOM_DESIGN_TOOLS.md** § The fulfillment contract: one set of `px_` codes (decided 4 Oct 2026); **31_FULFILLMENT_ENGINE.md** § The tool side

### "upload dialog reopens progress gallery-id late ignored project before upload"
→ **26_CUSTOM_DESIGN_TOOLS.md** § Open the platform upload dialog standalone

### "upload window This Device button low contrast, site button tokens"
→ **26_CUSTOM_DESIGN_TOOLS.md** § Open the platform upload dialog standalone; **50_SHOPPER_TEMPLATE_REFERENCE.md** § 4. Theming System

### "photo previews slow createImageBitmap main thread many photos"
→ **26_CUSTOM_DESIGN_TOOLS.md** § Open the platform upload dialog standalone

### "studio one photo minimum loader from-price before upload calm"
→ **26_CUSTOM_DESIGN_TOOLS.md** § Open the platform upload dialog standalone

### "selector list px-image-upload wrong option inject-failed"
→ **26_CUSTOM_DESIGN_TOOLS.md** § Attaching a file to an option: `file-url` is content addressed

### "tool slow to be ready sibling sizes theme_categories"
→ **26_CUSTOM_DESIGN_TOOLS.md** § Page layout: an inline tool owns its page

### "scrollIntoView null matches storeOptionSelectionIntoURL console error tool page"
→ **26_CUSTOM_DESIGN_TOOLS.md** § Page layout: an inline tool owns its page

### "round product ball drag rotation turntable yaw"
→ **26_CUSTOM_DESIGN_TOOLS.md** § The shared look: `style/px-tool-theme`

### "Safari canvas filter grayscale blur not working"
→ **26_CUSTOM_DESIGN_TOOLS.md** § Drawing a design in the browser

### "SVG in canvas external image sprite die-cut preview shadow"
→ **26_CUSTOM_DESIGN_TOOLS.md** § Drawing a design in the browser

### "metric area pricing sq_m engine 2 px_width_mm, metric area pricing sq_m engine 2"
→ **26_CUSTOM_DESIGN_TOOLS.md** § When the tool computes the price; **30_PRICING_ENGINE.md** § The Three Ways a Product Is Priced

### "per size default variant value Default flag studio size change"
→ **26_CUSTOM_DESIGN_TOOLS.md** § Configuration is not choice

### "asset_url inside snippet argument quotes capture, asset_url inside snippet argument breaks"
→ **26_CUSTOM_DESIGN_TOOLS.md** § Rules for a mount block; **50_LIQUID_REFERENCE.md** § KNOWN CMS LIQUID QUIRKS

### "new mount argument parent snippet widen existing value"
→ **26_CUSTOM_DESIGN_TOOLS.md** § Rules for a mount block

### "theme filter size switch tool stuck size picker clears photo remount"
→ **26_CUSTOM_DESIGN_TOOLS.md** § Rules for a mount block

### "upload and design product same template twin template Import Template tool product"
→ **26_CUSTOM_DESIGN_TOOLS.md** § Installing from another site's live template

### "calendar project change start date holidays PUT, change calendar start date on an existing project / calendar PUT ignored"
→ **26_CUSTOM_DESIGN_TOOLS.md** § Hand-off through a project: details; **61_PIXFIZZ_API.md** § Create a project

### "add_print_product fetch redirect cart page"
→ **26_CUSTOM_DESIGN_TOOLS.md** § Hand-off through a project: details

### "photo book studio could not load pbs-config 3.4 collections hero 3D, photo book studio pbs-config settings ignored hero animation"
→ **26_CUSTOM_DESIGN_TOOLS.md** § Photo Book Studio: live; **28_TOOL_SETTINGS_REFERENCE.md** § Photo Book Studio

### "golf ball sphere print projection dimples environment black"
→ **27_LIVE_FINISH_AND_3D_PREVIEWS.md** § 3.6 Round products (spheres, golf balls)

### "tool own 3D mug look preview-3d"
→ **27_LIVE_FINISH_AND_3D_PREVIEWS.md** § 3.3 Models are built in Blender

### "fleece blanket plate mask stitches map size"
→ **27_LIVE_FINISH_AND_3D_PREVIEWS.md** § 2.10 Photo plates (Live Finish Plates)

### "LiveFinish.face race empty template tool face covered"
→ **27_LIVE_FINISH_AND_3D_PREVIEWS.md** § 6. Known defects and open issues

### "px-project-preview lazy loading"
→ **27_LIVE_FINISH_AND_3D_PREVIEWS.md** § 6. Known defects and open issues

### "three.js canvas Retina off center explicit CSS size, WebGL canvas blurry or wrong size, canvas CSS size"
→ **27_LIVE_FINISH_AND_3D_PREVIEWS.md** § Engineering lessons (CSS 3D and three.js); **41_IMPLEMENTATION_PATTERNS_UPDATED.md** § Canvas and Form Patterns (customer-facing tools)

### "Live Finish shared template two designs design code gate lf_finish_variant none error"
→ **27_LIVE_FINISH_AND_3D_PREVIEWS.md** § 7. Installing on a site

### "collage studio wider than header hide collection"
→ **28_TOOL_SETTINGS_REFERENCE.md** § Collage Studio

### "flyer brochure 1.0 child variant paper tree extra file upload box"
→ **28_TOOL_SETTINGS_REFERENCE.md** § Flyer / Brochure

### "business cards designs file wrong size refused"
→ **28_TOOL_SETTINGS_REFERENCE.md** § Business Cards

### "ks_photo_option design option ks_front template option"
→ **28_TOOL_SETTINGS_REFERENCE.md** § Keepsake Studio

### "uploader px_rates product field mount card order"
→ **28_TOOL_SETTINGS_REFERENCE.md** § Uploader 2.0 (documents, booklets, forms, flat prints)

### "Nano Banana 1024 output reference twice 2K magenta background key"
→ **83_AI_IMAGERY_PRODUCTION.md** § B12. Product plates and preview scenes with the Nano Banana family `[GENERAL]` `[PIXFIZZ]`

### "phone product gallery thumbnails preview width"
→ **82_MOBILE_UX_REFERENCE.md** § A preview over the product gallery can drop the thumbnail column on a phone

### "tool hidden faded during collection filter swap opacity, filter swap fades product area, tool stays visible, px-live-fragment-loading opacity"
→ **26_CUSTOM_DESIGN_TOOLS.md** § Rules for a mount block; **50_SHOPPER_TEMPLATE_REFERENCE.md** § 21.1 `collection_filters` has two syntaxes

### "provider template mount store address consumer site, provider mount shows wrong address, hard-coded store facts on consumer"
→ **26_CUSTOM_DESIGN_TOOLS.md** § Rules for a mount block; **18_ADMIN_NAVIGATION.md** § Template Provider and Template Consumers

### "rotated art sideways cart preview books PUT option missing, rotated tool art sideways in cart, PUT books echoes option"
→ **26_CUSTOM_DESIGN_TOOLS.md** § The tool chooses its own cart image; **20_SHOPPER_CART_RULES.md** § The method lesson

### "hand-off fills preview page instead of print page autofill"
→ **26_CUSTOM_DESIGN_TOOLS.md** § Hand-off through a project: details

### "max-size bytes px-upload-dialog file too large admin 50 MB large_format"
→ **26_CUSTOM_DESIGN_TOOLS.md** § Open the platform upload dialog standalone

### "fonts.json child products parent; definition no unit mm, fonts.json empty on a child / products parent fonts / copy a font between sites"
→ **26_CUSTOM_DESIGN_TOOLS.md** § Drawing a design in the browser; **61_PIXFIZZ_API.md** § 12. Colors and Fonts (read-only)

### "preview.webp height landing card image"
→ **26_CUSTOM_DESIGN_TOOLS.md** § Tools that show a design gallery

### "px-notify toast action ttl stays"
→ **26_CUSTOM_DESIGN_TOOLS.md** § 3. Anatomy of a tool

### "ipage zoom 0 wall triptych crop, ipage panels from wall page, zoom 0 non-square"
→ **26_CUSTOM_DESIGN_TOOLS.md** § Wall Designer: prototype; **19_XML_TEMPLATE_REFERENCE.md** § `<ipage> zoom` is derived, and `crop="true"` means cover, not fit

### "ks_sample_page none placeholder grey"
→ **28_TOOL_SETTINGS_REFERENCE.md** § Keepsake Studio

### "switch site to account v2, account-v2 sub-flags, v1 account overrides"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § Switching a site to account v2 (2026-11-06)

### "og:image, link preview shows camera photo, og-preview-image.jpg"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 9. HTML Head (`html.head`)

### "/site/photo-prints landing empty, starting_at pricing features"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 14. Creating Pages on Child Sites

### "Kiosk UI checkout button not centered, body.kiosk-ui class late"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § Kiosk UI skin: cart and checkout overrides (2026-11-04)

### "px-design-preview image to canvas, preview empty logged out 403"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § CSS filters on the product preview must target the parent of `px-design-preview` (2026-10-21)

### "checkout order summary thumbnail size, compact summary rows"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § Styling the checkout Order Summary rows and thumbnails (2026-11-02)

### "gallery data-selected-idx not updating, IntersectionObserver"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § Gallery arrows and driving the platform gallery (2026-09-09)

### "new checkout UI dark site white store row, ncu-assets, pxn"
→ **21_SHOPPER_CHECKOUT_POLICY.md** § New checkout UI on dark sites (`checkout/ncu-assets`); **50_SHOPPER_TEMPLATE_REFERENCE.md** § 18.2 Dark child themes: the parent styles the tokens do not reach

### "collection_pdp_filters without pdp_layout, orientation not on product page, dependent filter rows"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 21.1 `collection_filters` has two syntaxes

### "script in collection description, pdp_layout description replaced by product description"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 21.1 `collection_filters` has two syntaxes

### "filters vanished on one site, filter snippet override"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 21.1 `collection_filters` has two syntaxes

### "parent CSS broke photo print cropping, px-image-adjust-tool, parent regression set"
→ **01_CODE_GOVERNANCE_UPDATED.md** § Parent CSS Must Scope Platform Components (MANDATORY); **50_SHOPPER_TEMPLATE_REFERENCE.md** § 21.8 Parent CSS must never target a platform component bare (2026-11-03)

### "deep link loses ?design= parameter, product/c redirect drops query"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 24. Product URLs, Titles, Shop Tiles and Card Prices for Design Products

### "breadcrumb back to landing page, collection url_path crumb, custom-breadcrumb not called"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 24. Product URLs, Titles, Shop Tiles and Card Prices for Design Products

### "store name twice in page title, meta_title"
→ **81_SEO_AND_GEO_REFERENCE.md** § Part D — Pixfizz and Shopper: What's Provided Today

### "prints page shows no sizes, /site/prints?collection, cut print collection, prints grouped by sub-collection, print options per size, prints only through flow"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 25. Photo Prints Flow (`/site/prints`): Collection Setup Rules; **41_IMPLEMENTATION_PATTERNS_UPDATED.md** § PhotoPrintsComponent hooks (client-side intercept points in the photo prints flow)

### "redirect on /site path, redirect collection and sub-collections, redirect a single product"
→ **50_LIQUID_REFERENCE.md** § Website Redirects — config shape

### "redirect_to tag variable target"
→ **50_LIQUID_REFERENCE.md** § redirect_to

### "set-selling tool cart lines edit link, px_wall_line, tool discount rounding cent off"
→ **20_SHOPPER_CART_RULES.md** § Hiding options and variants from the cart line

### "kiosk reset prints state, sessionStorage, kiosk checkout location_id, signed-out summary kiosk"
→ **21_SHOPPER_CHECKOUT_POLICY.md** § Kiosk mode

### "checkout reload detection, extra-checkout-code script host, one shipping method no picker"
→ **21_SHOPPER_CHECKOUT_POLICY.md** § Switching between pickup and delivery

### "move child to another admin, cutover, what the CMS tar does not carry"
→ **13_TEMPLATE_BOUNDARIES.md** § Moving a Shopper Child Onto Another Admin: What the CMS Tar Does Not Carry

### "collections import custom fields, hand-written theme_categories yml 500"
→ **01_CODE_GOVERNANCE_UPDATED.md** § The Collections Export Format

### "collection url_path field, collection options fallback, collection_pdp_filters field"
→ **51_CUSTOM_FIELDS_REFERENCE.md** § Collection (53 fields)

### "Products inheritance shared records, same collection ids, re-point CMS or Design parent, Custom CMS to Shopper in place"
→ **18_ADMIN_NAVIGATION.md** § Website Management (Super Admin); **13_TEMPLATE_BOUNDARIES.md** § Custom Types Are Per Site: Export and Import Them

### "cart page reloads on first view, cart JSON for pop-up"
→ **20_SHOPPER_CART_RULES.md** § Cart links and adding to the cart from outside the product page

### "Terms page shows wrong company name, website title, company name blank on terms page / website title / shipping free by mistake"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 7. Website Contact & Data Snippets; **80_ONBOARDING.md** § Post-Import Checks a Tar Cannot Cover

### "account gallery page URL"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 10. Key Page Inventory

### "collection unpublished Shop All tile, Coming soon"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § Shop All page

### "test page on child 404"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 14. Creating Pages on Child Sites

### "snippet change not showing, served .js old version"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § The photo prints page renders the whole catalog on the server (2026-10-26)

### "prints of selected photos only, gallery_id on prints page"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 25. Photo Prints Flow (`/site/prints`): Collection Setup Rules

### "every size opens the first one, shared url_path"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 24. Product URLs, Titles, Shop Tiles and Card Prices for Design Products

### "API key for several sites / super user API key / service user, service user, API-only user, super user API key, cannot log in"
→ **61_PIXFIZZ_API.md** § API keys (recommended for every Basic-auth call); **11_USER_IDENTITY_MODEL.md** § Service user; **18_ADMIN_NAVIGATION.md** § Users

### "Pixfizz MCP connector, what it does"
→ **61_PIXFIZZ_API.md** § Pixfizz MCP connector

### "gallery custom field write / favorites on a gallery / prints of a subset of photos"
→ **61_PIXFIZZ_API.md** § Read / update a gallery

### "copy image by URL keeps transparency / copy from another site's asset"
→ **61_PIXFIZZ_API.md** § Add an image

### "/upload/file copy by url / fill file option from an upload url"
→ **61_PIXFIZZ_API.md** § Upload a file (not an image)

### "/v1/images read as a shopper"
→ **61_PIXFIZZ_API.md** § Read a single image

### "preview render slow, png vs webp vs jpg timing"
→ **61_PIXFIZZ_API.md** § Render speed: WebP is the fast format

### "user calendar date_type length, birth year, delete date, recurring past year prints"
→ **61_PIXFIZZ_API.md** § Calendar dates

### "copy custom field definitions between sites / new child has no definitions"
→ **61_PIXFIZZ_API.md** § Custom types

### ".html asset refused / prototype page as a js asset / admin upload 50 MB large_format"
→ **61_PIXFIZZ_API.md** § Assets

### "order.fulfilled webhook / super account webhook / global webhook payload, super account webhook, global webhook, order.fulfilled"
→ **61_PIXFIZZ_API.md** § 13d. Order Webhook — Registration and Payload; **18_ADMIN_NAVIGATION.md** § Settings

### "price_forecast with variants / variants_applied"
→ **61_PIXFIZZ_API.md** § Public catalog reads (no login)

### "change cart line quantity by script / orderline_update fetch"
→ **61_PIXFIZZ_API.md** § A cart line from template options only (no editor)

### "variant value reorder / layout substitution on a variant value / website title setting / shipping formula 0 free / slash in Create and Tick / override create ignores content"
→ **61_PIXFIZZ_API.md** § 13h. Admin Form Writes From a Browser Session

### "fulfillment HTTP headers / x-api-key header / Danger Area / Split By Orderline"
→ **31_FULFILLMENT_ENGINE.md** § 2) Transport + auth (delivery)

### "inherited product routes to site default fulfillment / no child product"
→ **31_FULFILLMENT_ENGINE.md** § Fulfillment Code Resolution and Precedence

### "Description in Dir reads unticked / read fulfillment template body / ace.edit junk"
→ **31_FULFILLMENT_ENGINE.md** § One file set per route, chosen once per site

### "OrderHub chat bubble covers sticky bar"
→ **45_ORDERHUB.md** § Website Chat (Twilio Conversations)

### "metafield shows custom. namespace in Shopify admin"
→ **60_SHOPIFY_INTEGRATION.md** § Variant Metafields (`pixfizz.*` namespace)

### "photo-prints product opens single photo editor on Shopify"
→ **60_SHOPIFY_INTEGRATION.md** § `pixfizz-launch-product-handler.liquid`

### "Shopify collaborator cannot save theme asset 403"
→ **60_SHOPIFY_INTEGRATION.md** § Installing the snippets as a Shopify collaborator

### "custom design tool in the Shopify personalize window / openModal fullscreen close"
→ **60_SHOPIFY_INTEGRATION.md** § A custom design tool inside the Personalize window (no `api.js` change)

### "Shopify window empty options form after template import"
→ **60_SHOPIFY_INTEGRATION.md** § General rules

### "option price doubled in cart / extra_pages preview page"
→ **30_PRICING_ENGINE.md** § Never use `extra_pages` in an option value price on a single-page product with a preview page

### "discount by number of items / tiered percent by item count"
→ **30_PRICING_ENGINE.md** § Canonical patterns

### "phone shows two columns / :has specificity"
→ **40_PLAYBOOK_UPDATED.md** § Phones Show the Tablet Layout: a `:has()` Rule Outweighs the Later Phone Rule

### "product missing from storefront search / website crawl, product missing from storefront search, search reads crawl feed"
→ **40_PLAYBOOK_UPDATED.md** § A Product Is Missing From Storefront Search: Check the Website Crawl; **18_ADMIN_NAVIGATION.md** § Website (CMS)

### "design gallery link, link_tag, share backgrounds clipart masks, image tags"
→ **16_PRODUCT_HIERARCHY.md** § Designs

### "template import Application error, long product name, import hangs, product attribute -1 suffix, design rename fields, meta_title store name doubled"
→ **16_PRODUCT_HIERARCHY.md** § Import Behavior

### "Custom CSS field missing, editor_custom_css, Shopify editor.css, editor CSS specificity, px-mobile-cart-button, editor theming variables"
→ **17_DESIGN_TOOL.md** § Integrations; § Editor CSS Customization; § Theming variables and selectors

### "fillPlaceholder not filling, locked placeholder edit=false"
→ **17_DESIGN_TOOL.md** § Text, image and layout calls

### "autosave, Quicksave Prompt Delay, saveProject, PUT /v1/books, guest project"
→ **17_DESIGN_TOOL.md** § Saving, autosave and guest projects

### "page without type, art offset photo card, art not in bleed, cut mask hairline, left top versus x y, background below minimum-dpi"
→ **19_XML_TEMPLATE_REFERENCE.md** § Page Parameters; § Greeting Card; § Drawing Order; § Page Count and `minimum-dpi`

### "bulk design import script, design code clash, export-design file name, batch from seed design"
→ **19_XML_TEMPLATE_REFERENCE.md** § Design Import (`__print_theme.yml`)

### "canvas print file standard, full wrap printed, white band canvas proof, stretched prints white"
→ **19_XML_TEMPLATE_REFERENCE.md** § Canvas Wrap Geometry; **27_LIVE_FINISH_AND_3D_PREVIEWS.md** § 6

### "month-name language, sheet calendar versus spread, lab bleed is safe zone"
→ **23_XML_CALENDAR_REFERENCE.md** § Calendar Element Tags; § Read the Lab's Production File Before Building a Calendar

### "automatic discount not on product page, sale price strike, auto_discounts _mine.json, px-sale"
→ **30_PRICING_ENGINE.md** § Automatic Discounts; **52_SNIPPET_INVENTORY.md** § Annotations (2026-11-21)

### "cart tier strike markup, pop-up line markup, per-shopper URL in static HTML"
→ **20_SHOPPER_CART_RULES.md** § The light cart pop-up

### "do_not_save, book[saved], saved project add to cart"
→ **20_SHOPPER_CART_RULES.md** § Reorder, order details and emails for a custom tool line; **51_CUSTOM_FIELDS_REFERENCE.md** § Product

### "walk-in checkout, kiosk-guest-email, Captcha invalid, kiosk-remove-captcha, reCAPTCHA"
→ **21_SHOPPER_CHECKOUT_POLICY.md** § Walk-in kiosk checkout

### "shipping_unavailable string false, delivery greyed out, missing Product definition"
→ **21_SHOPPER_CHECKOUT_POLICY.md** § Shipping unavailable; **51_CUSTOM_FIELDS_REFERENCE.md** § Key Notes

### "payment gateway list, website[gateway], payment-gateway lowercase, Stripe no card form, other cart_payment, missing payment button"
→ **21_SHOPPER_CHECKOUT_POLICY.md** § Payment Gateway Notes; **50_SHOPPER_TEMPLATE_REFERENCE.md** § 5

### "cut print layout option, element substitution border, finish border variants channel"
→ **22_OPTION_VARIANT_RENDERING.md** § 2.1

### "size switch clears photo, pdp_layout orientation upload lost, pxNoRerender children"
→ **22_OPTION_VARIANT_RENDERING.md** § 5.1; **26_CUSTOM_DESIGN_TOOLS.md** § 4 Rules for a mount block

### "variant import reuses asset, image_upload option target element"
→ **22_OPTION_VARIANT_RENDERING.md** § Variant Type Exports

### "pricing.js missing mode, OrderHub till custom order no price, px_price fallback"
→ **30_PRICING_ENGINE.md** § Uploader Price Cards; **45_ORDERHUB.md** § Repricing Custom Tool Lines

### "Ghostscript spot color CMYK, Advertek Phoenix API field limits, customer_item_number 20"
→ **31_FULFILLMENT_ENGINE.md** § Server-Side PDF Color Conversion: Ghostscript Keeps Spot Colors; § Advertek Phoenix API (v2): Field Limits

### "gift voucher issued, promocode tag, Orderline Fulfilled email, recipient email"
→ **32_ORDER_LIFECYCLE.md** § Which notification email fires when; **18_ADMIN_NAVIGATION.md** § Marketing; **61_PIXFIZZ_API.md** § 13a. Promocodes and Gift Vouchers

### "Shopify editor.css, enable buy now personalize later, Order Draft email, DMARC SendGrid DKIM, draft order language, _pixfizz_locale"
→ **60_SHOPIFY_INTEGRATION.md** § 6; **62_SHOPIFY_BUY_NOW_PERSONALIZE_LATER.md** § 13, § 14; **80_ONBOARDING.md** § Email Notification Templates

### "tool version live site, ready version console"
→ **26_CUSTOM_DESIGN_TOOLS.md** § 2 (Checking which version a live site runs)

### "px-image-upload thumbnail uncropped, shrink to fit loop overflow, load fonts by name per site"
→ **26_CUSTOM_DESIGN_TOOLS.md** § 3

### "tool on a Pages page, project_create missing, closest data attribute root, every click opens upload"
→ **26_CUSTOM_DESIGN_TOOLS.md** § 4

### "add to cart from script, /v1/books editor=add-to-cart no cart line"
→ **26_CUSTOM_DESIGN_TOOLS.md** § 6

### "Greeting Card Studio gcs_diy missing, gallery width, gcs-type-price, live front, translation, Cyrillic fonts"
→ **26_CUSTOM_DESIGN_TOOLS.md** § 7 Greeting Card Studio; **28_TOOL_SETTINGS_REFERENCE.md** § Greeting Card Studio

### "Photo Book Studio layflat false, page book, layflat layout library, heroPlate"
→ **26_CUSTOM_DESIGN_TOOLS.md** § 7 Photo Book Studio; **28_TOOL_SETTINGS_REFERENCE.md** § Photo Book Studio

### "price flashes while typing, optional layer is not a function, touch adjustment Android, shared block CSS reverted, setT hook, z-order handles, money format no decimals, calendar_transformations, Sticker loadFile"
→ **26_CUSTOM_DESIGN_TOOLS.md** § 7 Cross-tool rules added 2026-11

### "studio install done check language currency"
→ **26_CUSTOM_DESIGN_TOOLS.md** § 8 Definition of done

### "uploader size link, ?size= uploader"
→ **28_TOOL_SETTINGS_REFERENCE.md** § Uploader 2.0

### "color wrap sides white, lf_wraps color, desk room no top face, photo slate coated, faux leather, LiveFinishPlate.face"
→ **27_LIVE_FINISH_AND_3D_PREVIEWS.md** § 2.2, § 2.3, § 2.10

### "box shot name patch, card replacement flat art, prototype preview engines, .pl img live finish, borrow page backdrop"
→ **27_LIVE_FINISH_AND_3D_PREVIEWS.md** § 6

### "Template Options Copy many targets, custom_script by post, lf_corner_variant shared template, LiveFinish.init no argument"
→ **27_LIVE_FINISH_AND_3D_PREVIEWS.md** § 7

### "Nano Banana 4K reference, transparent PNG art matte, recolor plates, AI art border edge check"
→ **83_AI_IMAGERY_PRODUCTION.md** § B12

### "admin asset upload 250 MB, copy asset to another site"
→ **61_PIXFIZZ_API.md** § 13c Assets

### "connector plan expired, connector unicode escape, large snippet in parts, Ruby price sets price_formula"
→ **61_PIXFIZZ_API.md** § 2 Pixfizz MCP connector

### "snippet /v1 put saves nothing"
→ **61_PIXFIZZ_API.md** § 13i

### "translation forms, model_translations, add translation key, email subject 512 bytes"
→ **18_ADMIN_NAVIGATION.md** § Translation forms by route; § More Admin Screens and Form Routes

### "rename collection path, variant export rewrite, website redirects json_redirects, CRLF snippet save"
→ **18_ADMIN_NAVIGATION.md** § Products; § Website Settings Worth Knowing

### "design import from folder, print_themes positions gaps, missing sizes never published, export modal product ids, JSON print_product media maps 500"
→ **18_ADMIN_NAVIGATION.md** § Import and publish routes

### "admin save not saved read back, template imported with wrong values, design name suffix"
→ **18_ADMIN_NAVIGATION.md** § More Admin Screens and Form Routes

### "products disappear when filter ticked, width height dropdown cascade, help_video slot"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 21.1; **40_PLAYBOOK_UPDATED.md** § Products Vanish When a Customer Ticks a Collection Filter

### "hardcoded cdn.pixfizz.com /fz/, currency filter format varies, currency switcher shadow root, request.params, slice array"
→ **50_LIQUID_REFERENCE.md** § asset_url; § currency; § Display Currency Switching; § Request

### "translation import loads nothing, supported languages, set_locale, ?locale= ignored"
→ **50_LIQUID_REFERENCE.md** § Translation Keys

### "Pages instance not showing, faq shows parent page, page titles, /site/register 404"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 14, § 10

### "site search returns nothing, search worker, inline-flex button gap, nav-tabs underline"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 17

### "menu sideways scroll 992px, custom navbar misaligned, shop card hover image, clone school store colors"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 2, § 26, § 24, § 4

### "Klaviyo custom catalog feed, kiosk create account error hidden, custom size product in cut print collection, delivery-box-style"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 20.1, § 16, § 25, § The Add to Cart control

### "hide_pricing static products As low as"
→ **52_SNIPPET_INVENTORY.md** § "As low as" pricing on collection cards

### "turn noindex off at launch"
→ **81_SEO_AND_GEO_REFERENCE.md** § Part D, Crawlable

### "Upsell Studio / cart cross-sell offer / us_test / upsell-studio rules"
→ **26_CUSTOM_DESIGN_TOOLS.md** § 7 Upsell Studio; full reference `pixfizz-design-tools/platform-extensions/upsell-studio/docs/RULES.md`

### "Pixfizz Kiosk app / kiosk PIN / staff menu / kiosk update / USB stick looks empty / kiosk log"
→ **18_ADMIN_NAVIGATION.md** § Pixfizz Kiosk app 1.x; customer guide `my.pixfizz.com/kiosk/guide`

### "Order under the minimum went through / cart-performance / cart-popup-light / 1 uncacheable page /site/checkout"
→ **20_SHOPPER_CART_RULES.md** § The light cart pop-up

### "Minimum order amount, where to change it"
→ **30_PRICING_ENGINE.md** § Extra Fees, Canonical use cases

### "Tax rate decimals / tax rounding / penny difference with LabWorks or POS"
→ **21_SHOPPER_CHECKOUT_POLICY.md** § Tax model (up to 6 decimals)

### "PayFast signature required / PayFast bad request"
→ **21_SHOPPER_CHECKOUT_POLICY.md** § Payment Gateway Notes

### "Sign in expired on admin login"
→ **18_ADMIN_NAVIGATION.md** § Admin Login

### "Debug box on checkout / do not require details FALSE"
→ **40_PLAYBOOK_UPDATED.md** § Debug Output on the Live Checkout

### "Edit print in cart shows one size only"
→ **20_SHOPPER_CART_RULES.md** § Editing a photo prints cart line

### "Etsy create_order payload / Etsy quantity 500 error / Etsy variations template option, Etsy option looks empty / variation value name vs code"
→ **80_ONBOARDING.md** § Phase 3: Order Workflow Setup

### "holiday calendar admin form / create_date / copy calendar between sites"
→ **61_PIXFIZZ_API.md** § 11. Calendars

### "production PDF without an order from admin"
→ **61_PIXFIZZ_API.md** § Create (initiate PDF generation)

### "product custom field value without definition"
→ **61_PIXFIZZ_API.md** § Write

### "automatic discount one cent off / rounding of saving"
→ **30_PRICING_ENGINE.md** § Automatic Discounts (Liquid-Based Cart Discounts) / Key rules

### "og-preview-image / launch checklist photo prints / move child to another admin"
→ **80_ONBOARDING.md** § Pre-Launch Handoff Checklist

### "automatic discounts admin URL, auto_discounts, promocodes admin page"
→ **18_ADMIN_NAVIGATION.md** § Marketing

### "copy templates between sites, export_print_product to import_print_product, one tab"
→ **18_ADMIN_NAVIGATION.md** § Import and publish routes (admin tab, logged in)

### "consumer export of provider template empty, no __print_product.yml"
→ **18_ADMIN_NAVIGATION.md** § Import and publish routes (admin tab, logged in)

### "Template successfully imported, Failed to import template, import JSON yml"
→ **18_ADMIN_NAVIGATION.md** § Import and publish routes (admin tab, logged in)

### "import timed out, retry duplicate -1"
→ **18_ADMIN_NAVIGATION.md** § Import and publish routes (admin tab, logged in)

### "copy collection to another site, theme_categories export import"
→ **18_ADMIN_NAVIGATION.md** § Products

### "collection custom fields form booleans false, product-theme checkbox"
→ **18_ADMIN_NAVIGATION.md** § Products

### "Field name has already been taken 422, custom field definition exists"
→ **18_ADMIN_NAVIGATION.md** § Settings → Custom Fields — one page for every definition

### "product Copy clone, change product template print_product_id"
→ **18_ADMIN_NAVIGATION.md** § Products

### "template XML textarea wiped on save, ace setValue"
→ **18_ADMIN_NAVIGATION.md** § Bulk Update Tools: Rolling a Change Across Live Templates

### "POD provider not in Template provider filter, 3rd Party Templates"
→ **18_ADMIN_NAVIGATION.md** § Template Provider and Template Consumers

### "BigDecimal export, Min is not a number"
→ **16_PRODUCT_HIERARCHY.md** § Template Export and Import Format

### "template category vs product category in yml"
→ **16_PRODUCT_HIERARCHY.md** § Template Export and Import Format

### "imported product has no fulfillment, stale custom values after import, design custom fields dropped"
→ **16_PRODUCT_HIERARCHY.md** § Import Behavior: Ids in an Import Tar Are Not Honored

### "editor Custom JS field missing, editor_custom_js"
→ **17_DESIGN_TOOL.md** § Integrations

### "editor phone mode button display block"
→ **17_DESIGN_TOOL.md** § Editor Buttons and Per-Site CSS

### "store.layouts.layouts cover layouts, layflat page count"
→ **17_DESIGN_TOOL.md** § Store paths

### "add photo frames by script, addElement clone, production file without order, beginWithUndo, price for extra pages"
→ **17_DESIGN_TOOL.md** § Text, image and layout calls

### "border added by print driver, full bleed with border option"
→ **17_DESIGN_TOOL.md** § Known issue: element substitutions on the photo prints interface

### "definition without unit, unit default mm"
→ **19_XML_TEMPLATE_REFERENCE.md** § `<definition>` Attributes

### "preview set first, read print size from definition"
→ **19_XML_TEMPLATE_REFERENCE.md** § Set Parameters

### "shrink one step smaller, text baseline position, uppercase font, kerning in points"
→ **19_XML_TEMPLATE_REFERENCE.md** § Text Elements: `shrink`, `valign` and Font Size

### "old project missing page 1, last page double side, preview set added later"
→ **19_XML_TEMPLATE_REFERENCE.md** § Template Changes Do Not Reach Existing Projects

### "overlay card art over photos, page without bgcolor"
→ **19_XML_TEMPLATE_REFERENCE.md** § Drawing Order, Groups and Other Elements Seen in Design Exports

### "font name too long import fails 32 characters"
→ **19_XML_TEMPLATE_REFERENCE.md** § What an import does

### "restore photo px-image-upload script, thumbnail attribute"
→ **22_OPTION_VARIANT_RENDERING.md** § 5.1 `image_upload` (`option.type == 'image_upload'`)

### "reorder variant values"
→ **22_OPTION_VARIANT_RENDERING.md** § A Non-Additive Finish x Size Price Matrix Is One Variant With Combined Codes

### "calendar grid page add image by script"
→ **23_XML_CALENDAR_REFERENCE.md** § Per-Page Photo Layouts on Calendar Templates

### "photo prints options, hidden variant shows in prints flow, Cropping & Options"
→ **22_OPTION_VARIANT_RENDERING.md** § 2.1 Options in the photo prints flow

### "add static product to collection, add_products 404, static products picker"
→ **18_ADMIN_NAVIGATION.md** § Import and publish routes (Add a static product, corrected 2026-11-13)

### "email notification admin URL, email preview abandoned cart, To field on customer emails"
→ **18_ADMIN_NAVIGATION.md** § More Admin Screens and Form Routes (2026-11)

### "design admin page, rename design, design -1 after import, preview_img"
→ **18_ADMIN_NAVIGATION.md** § More Admin Screens and Form Routes (2026-11)

### "hidden template option not listed, options.json, edit lf_mount option"
→ **18_ADMIN_NAVIGATION.md** § More Admin Screens and Form Routes (2026-11)

### "export from consumer site returns HTML, collection export child collections, import 500 missing product"
→ **18_ADMIN_NAVIGATION.md** § More Admin Screens and Form Routes (2026-11)

### "template import timeout, never re-submit import, layout_id not remapped"
→ **18_ADMIN_NAVIGATION.md** § More Admin Screens and Form Routes (2026-11)

### "bulk copy template options to many templates"
→ **18_ADMIN_NAVIGATION.md** § More Admin Screens and Form Routes (2026-11)

### "create variant type by form, child trigger value, reorder variant types, copy product with variants"
→ **18_ADMIN_NAVIGATION.md** § More Admin Screens and Form Routes (2026-11)

### "collection Ace fields blanked, write collection_filters by form"
→ **18_ADMIN_NAVIGATION.md** § More Admin Screens and Form Routes (2026-11)

### "asset name already taken, admin /v1 from storefront returns nothing, admin CSP eval"
→ **18_ADMIN_NAVIGATION.md** § More Admin Screens and Form Routes (2026-11)

### "photo prints group order, sub-collection order, bare /site/prints empty, size panel off screen 1024"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 25. Photo Prints Flow

### "/site/shop/c/ shows all collections, collection URL"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 26. Collection Pages, Product Pages and the Page Frame (2026-11)

### "studio collection on Shop All, kiosk browse all products, url_path studio, unpublished feed collection"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 26 (Shop All)

### "collection_footer prints raw, placeholder product tabs"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 26 (Collection fields that print)

### "canvas range one page, wall art pdp_layout, orientation size link"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 26 (A wall art range is one product page)

### "uploaded photo lost on size change, filter swap morph, script node removed from main"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 26 (A size or orientation swap replaces main)

### "size filter shows dash for $0, show_prices zero"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 26 (Size filter prices at $0)

### "delivery box no ready-by date, shipping-available collection param, Pro Portal link, design-now exit_target"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 26 (Product page fixes on the parent)

### "doubled page title, design meta_title"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 26 (Design meta_title)

### "translate Add to cart label, product namespace translations"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 26 (Product page labels in another language)

### "checklist accepted values, payment-gateway values, prints-thumbnails, header-logo-position CENTER"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 26 (Where checklist values and labels come from)

### "logo offset 16px, navbar padding, page frame container, account dropdown sideways scroll, roll-builder frame"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 26 (The page frame)

### "card-img stretched image"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 26 (.card-img)

### "store audit false positives, empty collection that is a PDP, price 0 priced by options"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 26 (Data shapes that fool automated store checks)

### "redirect broke add to cart, redirect caught /cart"
→ **50_LIQUID_REFERENCE.md** § Website Redirects (Never let a rule catch a platform route)

### "Expected end_of_string but found pipe, filter in for tag, asset_url empty src"
→ **50_LIQUID_REFERENCE.md** § Two Silent Liquid Failures (2026-11)

### "pack price per unit, min_units intervals"
→ **30_PRICING_ENGINE.md** § Pack Prices Are Entered Per Unit

### "px_rates engine refused, product is not set up yet, Flat Prints pricing"
→ **30_PRICING_ENGINE.md** § Uploader Price Cards (px_rates): Engine Version and Flat Prints

### "template output DPI, bleed on definition, 600 dpi for one lab, first page read as print page, orientation twin transpose"
→ **19_XML_TEMPLATE_REFERENCE.md** § Output DPI, Bleed and the First <page>

### "design tool close button goes to home page, exit_target"
→ **17_DESIGN_TOOL.md** § Where the Editor's Close Button Goes

### "px-design-preview option-selector, preview.svg loses images, slow preview slide"
→ **17_DESIGN_TOOL.md** § px-design-preview Notes (2026-11)

### "variant value custom fields in export, imports append, unpublished variant not on PDP"
→ **22_OPTION_VARIANT_RENDERING.md** § More export and rendering behavior (2026-11)

### "WebGL context lost blank preview, upload window opens late, project-edit wrong size, product-schema sku, Collage Studio mount, envelope look"
→ **26_CUSTOM_DESIGN_TOOLS.md** § 7 Per-tool reference (Cross-tool rules added 2026-11)

### "Live Finish stays on default look, ornament ribbon, Live Finish labels English, Live Finish on a Pages page"
→ **27_LIVE_FINISH_AND_3D_PREVIEWS.md** § 6 Known defects and open issues (Findings 2026-11)

### "FTP account missing, fulfillment destination test"
→ **31_FULFILLMENT_ENGINE.md** § A Destination Record Does Not Prove the FTP Account Exists

### "Shopify addon double billing, addon lines per unit quantity, child page cannot override master"
→ **60_SHOPIFY_INTEGRATION.md** § Cart handling (addon lines)

### "update large snippet by API, child override by form, create Pages entry, design placeholder image upload, asset URL invalid security key"
→ **61_PIXFIZZ_API.md** § 13i. Snippets, Pages Entries and Resources From an Admin Session

### "new child shares catalog with old site, missing language or currency, admin slug differs"
→ **80_ONBOARDING.md** § New Shopper Children: Check Before Writing (2026-11)

### "llms.txt empty 200"
→ **81_SEO_AND_GEO_REFERENCE.md** § Part H — Findings 2026-11

### "generated product image wrong shape or scale"
→ **83_AI_IMAGERY_PRODUCTION.md** § Part F (Start from the real product, at the real scale)

---

## Routes added 2026-11-27

### "captcha required, cannot turn off captcha, reCAPTCHA domains, hCaptcha fallback, nobody can register or check out as guest after domain change"
→ **21_SHOPPER_CHECKOUT_POLICY.md** § Captcha on registration and guest checkout (required); **40_PLAYBOOK_UPDATED.md** § Nobody Can Register or Check Out as a Guest After a Domain Change: Check the reCAPTCHA Domains; **80_ONBOARDING.md** § Pre-Launch Handoff Checklist; **50_LIQUID_REFERENCE.md** § Form (`form.recaptcha`)

### "kiosk hard drive, kiosk PC folder, Photo sources, folder PIN, kiosk 1.0.7"
→ **18_ADMIN_NAVIGATION.md** § Pixfizz Kiosk app 1.x: what staff need to know; **70_MYPIXFIZZ_OVERVIEW.md** § Support

### "guest user by API, create user without email, convert guest user"
→ **61_PIXFIZZ_API.md** § Create a guest user (no email)

### "multitext number boolean user custom field by API, bulk user create network failure"
→ **61_PIXFIZZ_API.md** § Create users in bulk (no CSV import)

### "open the design tool by POST, POST /v1/books, no GET link to the editor, fixed page count"
→ **61_PIXFIZZ_API.md** § Create a project

### "tool state on a project without a custom field, page data attribute"
→ **61_PIXFIZZ_API.md** § Update a project

### "cover spread vs single cover, px-project-preview attributes, guest calendar dates"
→ **61_PIXFIZZ_API.md** § Read a project's pages

### "re-add project already in cart sums quantity, orderline quantity"
→ **61_PIXFIZZ_API.md** § A cart line from template options only (no editor); **20_SHOPPER_CART_RULES.md** § Cart links and adding to the cart from outside the product page

### "upload image field file 400, Filedata field name"
→ **61_PIXFIZZ_API.md** § Add an image

### "plain page render size cap hide_placeholders trim, theme preview 150 px"
→ **61_PIXFIZZ_API.md** § Preview resolution and production-quality output

### "theme JSON calendar transformations missing, layouts.json images"
→ **61_PIXFIZZ_API.md** § Reading a design and a font

### "AI tool timing, AI result cache, AI token use, AI tool ids auto_enhance oil_painting, no AI availability probe"
→ **61_PIXFIZZ_API.md** § 13j; **26_CUSTOM_DESIGN_TOOLS.md** § AI image tools in a studio; **17_DESIGN_TOOL.md** § AI tools outside the design tool (crop window, photo prints, auto-run)

### "AI faces group photo, one person from a group, cartoon cleanup, hide AI after refusal"
→ **26_CUSTOM_DESIGN_TOOLS.md** § AI image tools in a studio

### "admin script policy, do not reuse the admin nonce, scripts outside the admin page"
→ **61_PIXFIZZ_API.md** § 13h

### "super account webhook form, webhook secret and events"
→ **61_PIXFIZZ_API.md** § 13d. Order Webhook — Registration and Payload

### "gallery Link one tag per gallery, Link did not bring another design's images, admin Copy carries the library"
→ **16_PRODUCT_HIERARCHY.md** § Designs; **17_DESIGN_TOOL.md** § Design Pages, Backgrounds and Layouts (2026-11)

### "check design content before publish, design page render, SHA-256 batch proof, unpublished designs hidden"
→ **16_PRODUCT_HIERARCHY.md** § Designs (Checking a design's content without the editor)

### "layout names break import, 50 character design code, image ids remapped, one export as a size range"
→ **16_PRODUCT_HIERARCHY.md** § Import Behavior: Ids in an Import Tar Are Not Honored (More import facts)

### "blank default fulfillment code errors every order, fulfillment code typo misroutes, codes case sensitive"
→ **31_FULFILLMENT_ENGINE.md** § Fulfillment Code Resolution and Precedence

### "filename tags lost on OrderHub HTTP, option custom fields in file name"
→ **31_FULFILLMENT_ENGINE.md** § Option choices in the file name (filename tags)

### "blank render beside print file, OrderHub HTTP sends renders and uploads, fulfillment false"
→ **31_FULFILLMENT_ENGINE.md** § Where No Production File Is Rendered At All

### "CraftMyPDF order summary field names, clone template before changing"
→ **31_FULFILLMENT_ENGINE.md** § Pattern 1: PDF Job Ticket via CraftMyPDF

### "OrderHub HTTP artwork delivery, partner labs, order JSON before image in hot folder"
→ **45_ORDERHUB.md** § HTTP Artwork Delivery and Partner Labs; **45_ORDERHUB.md** § OrderHub Downloader (OHD)

### "Shopify pickup address not assigned, shopify_shipping_service, assign and refulfill"
→ **60_SHOPIFY_INTEGRATION.md** § 13. Pickup Orders — Webhook Address Handling

### "Live Finish cut short in Shopify Personalize window, card img max-height"
→ **60_SHOPIFY_INTEGRATION.md** § 19. Image Swatches in the Personalization Modal Render at Source Size; **27_LIVE_FINISH_AND_3D_PREVIEWS.md** § 2.9 Live Finish outside Shopper

### "move Life Event List to another account, life event transfer"
→ **90_FAQ.md** § Section 8 — Storefront & Site Management (Full Pixfizz / Shopper)

### "tall product art, growth chart art, outpaint taller"
→ **83_AI_IMAGERY_PRODUCTION.md** § B12. Product plates and preview scenes with the Nano Banana family

### "phone gestures pinch zoom, real touch test on a phone"
→ **82_MOBILE_UX_REFERENCE.md** § 4a. Touch and form implementation rules

### "product JSON-LD image empty, schema image fallback, static product image"
→ **81_SEO_AND_GEO_REFERENCE.md** § Part F — Product Schema: High-Fidelity Attributes (Reference)

### "design not indexed, design without url_path noindex, not in sitemap"
→ **81_SEO_AND_GEO_REFERENCE.md** § Part D — Pixfizz and Shopper: What's Provided Today

### "wrong page title in browser, GTM SEO plugin rewrites title"
→ **81_SEO_AND_GEO_REFERENCE.md** § Part H — Findings 2026-11

### "site moved to Shopper inherits no-index, connector refuses snippets after switch"
→ **80_ONBOARDING.md** § Post-Import Checks a Tar Cannot Cover

### "unverified email domain badge, sending domain CNAME records"
→ **80_ONBOARDING.md** § Phase 3: Checkout Configuration; **18_ADMIN_NAVIGATION.md** § More Admin Screens and Form Routes (2026-11)

### "redirect_to 302 not 301, redirect_to inside a snippet"
→ **50_LIQUID_REFERENCE.md** § redirect_to

### "forwarded domain keeps language, set_locale"
→ **50_LIQUID_REFERENCE.md** § Translation Keys — How the `t` Filter Actually Behaves

### "cart Edit on studio line, options run together on cart line"
→ **20_SHOPPER_CART_RULES.md** § Hiding options and variants from the cart line

### "remove confirm translation keys, remove cart line by script"
→ **20_SHOPPER_CART_RULES.md** § Removing a cart line asks for confirmation (parent, 2026-10-22)

### "no Order Confirmed email after manual confirm, status email ticks"
→ **32_ORDER_LIFECYCLE.md** § Which notification email fires when; **18_ADMIN_NAVIGATION.md** § Orders

### "order email sender address, Orders Email, Order Pending for every order, pay in store email"
→ **32_ORDER_LIFECYCLE.md** § How notification email templates behave; **email-kit/README.md**

### "production PDF on pending order, kiosk pay in store order has no files"
→ **32_ORDER_LIFECYCLE.md** § Other Admin Order Sections

### "translate the email kit, email in another language"
→ **email-kit/README.md** § Another language

### "add a payment method row, bank transfer for every customer"
→ **21_SHOPPER_CHECKOUT_POLICY.md** § Payment method selection and labels

### "Taxes admin screen, tax CSV import"
→ **21_SHOPPER_CHECKOUT_POLICY.md** § Tax CSV format; **18_ADMIN_NAVIGATION.md** § Shipping

### "preview a new header on the live site behind a switch"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 2. Navigation System

### "brand color in JS from btn-primary, one corner radius across site studios Live Finish"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 4. Theming System

### "password reset page language, served editor-scripts.js"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 10. Key Page Inventory

### "breadcrumbs Wildcard Page, FAQ page entries"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 14. Creating Pages on Child Sites

### "Shrink to fit icon missing on kiosk, photo print tile hover icons"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 16. Kiosk Touchscreen Mode

### "country list order and default, address form country filter, VAT line in checkout"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 17. Known Gotchas

### "saved project card shows back cover, book cover on project cards"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 19. Account v2 (`acv2`) Theming

### "ship a tool version to one child, child asset with parent name overrides"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 21. Parent-Safe Changes to Shopper 24

### "/site/shop/c/ shows Shop All, translate photo prints flow, collection page translations"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 26. Collection Pages, Product Pages and the Page Frame (2026-11)

### "tool price call sends every variant it sets"
→ **26_CUSTOM_DESIGN_TOOLS.md** § When the tool computes the price

### "reference image as file option, POST /upload/file url"
→ **26_CUSTOM_DESIGN_TOOLS.md** § Attaching a file to an option: `file-url` is content addressed

### "crop on a local image, PDF page crop to fill, PxPhotoSlot set restores crop"
→ **26_CUSTOM_DESIGN_TOOLS.md** § Using the platform crop tool standalone

### "phone QR upload source always, upload max-size also feeds QR"
→ **26_CUSTOM_DESIGN_TOOLS.md** § Open the platform upload dialog standalone

### "price forecast panel jump, two theme pairs collide"
→ **26_CUSTOM_DESIGN_TOOLS.md** § The shared look: `style/px-tool-theme`

### "nested form in a tool dropped, tool draws no form"
→ **26_CUSTOM_DESIGN_TOOLS.md** § The product form refuses silently

### "crossOrigin on every canvas image, CDN CORS, test on a second origin, chat widget over phone price bar"
→ **26_CUSTOM_DESIGN_TOOLS.md** § Drawing a design in the browser; **41_IMPLEMENTATION_PATTERNS_UPDATED.md** § Canvas Export Requires `crossOrigin = 'anonymous'`

### "test photos must differ, Similar photos warning"
→ **26_CUSTOM_DESIGN_TOOLS.md** § Testing a tool before the live check

### "generated art over a later photo, top layer stops at trim"
→ **26_CUSTOM_DESIGN_TOOLS.md** § Generated template art

### "studio in an iframe alignment, iframe takes brand"
→ **26_CUSTOM_DESIGN_TOOLS.md** § A studio in an iframe lines up with the store and takes its brand

### "uploader flip edge from page shape, fold duplex turn edge, fold preview"
→ **26_CUSTOM_DESIGN_TOOLS.md** § Uploader 2.0 (documents, booklets, forms): prototype; **26_CUSTOM_DESIGN_TOOLS.md** § Flyer / Brochure (flyer-fold): live on one site

### "studios ignore Published tick, studio tiles from design, Calendar Studio code suffix, MSP spiral calendar coil"
→ **26_CUSTOM_DESIGN_TOOLS.md** § Cross-tool rules added 2026-11; **tool-settings/calendar-studio.md**

### "own calendar designs self-serve, own photo book designs self-serve, include allow-list"
→ **tool-settings/calendar-studio.md**; **tool-settings/photo-book-studio.md**

### "vertical business cards, size switch"
→ **tool-settings/business-cards.md**

### "jewelry box print file, jewelry box sets"
→ **tool-settings/jewelry-box.md**

### "triggered child variant server render"
→ **22_OPTION_VARIANT_RENDERING.md** § 3.2 Triggered / child options (conditional logic)

### "substitution opacity attribute, text font substitution, control_type dropdown"
→ **22_OPTION_VARIANT_RENDERING.md** § Template Option Substitutions: Target Elements, Types and Limits

### "option shows description popup, null option description"
→ **22_OPTION_VARIANT_RENDERING.md** § Template-Options Import: Blank Ids Create New Records

### "read-only variant blocks Add to cart, use Hidden instead"
→ **22_OPTION_VARIANT_RENDERING.md** § More export and rendering behavior (2026-11)

### "line.price is the line total in automatic discount, promo code guard blocks voucher"
→ **30_PRICING_ENGINE.md** § Automatic Discounts (Liquid-Based Cart Discounts)

### "gift voucher amount from face value, issue voucher at fulfillment"
→ **30_PRICING_ENGINE.md** § Test Orders with 100% Voucher

### "pricing.js 5.1, px_fold folded brochure codes, swap pricing.js in OrderHub and POS together"
→ **33_PX_RATES_PRICE_CARDS.md** § 2. One engine, three places

### "per-size lab price list vs area card, area has no quantity tiers"
→ **33_PX_RATES_PRICE_CARDS.md** § 3. Modes at a glance

### "big tool page as JS asset, small snippet"
→ **41_IMPLEMENTATION_PATTERNS_UPDATED.md** § Large tool pages: ship the page as a JS asset, keep the snippet small

### "currency switcher wraps prices after insertion"
→ **41_IMPLEMENTATION_PATTERNS_UPDATED.md** § The currency switcher wraps prices after insertion

### "user category field, admin-created account blank password"
→ **18_ADMIN_NAVIGATION.md** § Users

### "Automatic Discount form fields"
→ **18_ADMIN_NAVIGATION.md** § Marketing

### "editor translation keys, missing editor strings, translations import confirm"
→ **18_ADMIN_NAVIGATION.md** § Editor translations are a separate namespace, and enabling a language does not create them

### "collection name and description per language, locale ids"
→ **18_ADMIN_NAVIGATION.md** § Translation forms by route

### "template option Import button"
→ **18_ADMIN_NAVIGATION.md** § Bulk Update Tools: Rolling a Change Across Live Templates

### "template import onto inheriting child, publish by plain fetch, design list shows names not codes, positions per template"
→ **18_ADMIN_NAVIGATION.md** § Import and publish routes (admin tab, logged in)

### "Show other sites' collections"
→ **18_ADMIN_NAVIGATION.md** § Template Provider and Template Consumers

### "design layout routes, Backgrounds upload, font upload, full CMS backup link, site holiday calendars admin, promo code delete"
→ **18_ADMIN_NAVIGATION.md** § More Admin Screens and Form Routes (2026-11)

### "masks where customers find them, mask styling"
→ **17_DESIGN_TOOL.md** § Masks in the design tool: where customers find them

### "two-page spread neighbor elements, replace true on every image"
→ **17_DESIGN_TOOL.md** § Store paths

### "text placeholder flag does not print, image border in mm"
→ **17_DESIGN_TOOL.md** § Text, image and layout calls

### "book page types cycle, Add Missing blank pages, design-owned layouts, Full-Page Background, editor cover wider by spine"
→ **17_DESIGN_TOOL.md** § Design Pages, Backgrounds and Layouts (2026-11)

### "phone editor header height when a page is open"
→ **17_DESIGN_TOOL.md** § Mobile Editor CSS

### "myPixfizz Health tab, store health grades"
→ **70_MYPIXFIZZ_OVERVIEW.md** § Health

### "myPixfizz support ticket form, urgency"
→ **70_MYPIXFIZZ_OVERVIEW.md** § Support

### "custom field type change, custom type code underscores"
→ **51_CUSTOM_FIELDS_REFERENCE.md** § Key Notes

### "connector undo does not remove a created snippet"
→ **75_AI_ASSISTANT_SETUP.md** § 1. Connect Claude to your store (Pixfizz connector)

### "iOS nothing happens after picking many photos"
→ **40_PLAYBOOK_UPDATED.md** § iOS: Nothing Happens After Picking Many Photos

### "page blank only header and footer, escaped script close tag"
→ **40_PLAYBOOK_UPDATED.md** § Page Shows Only Header and Footer: An Inline Script Closed With `<\/script>`

### "link crawl logs itself out, empty filter links after unpublishing"
→ **40_PLAYBOOK_UPDATED.md** § A Link Crawl Logs Itself Out: Skip Logout Links; **40_PLAYBOOK_UPDATED.md** § Links to an Empty Filter After Unpublishing a Product Family

### "unsupported characters fulfillment error, hidden emoji, stacked duplicate images"
→ **40_PLAYBOOK_UPDATED.md** § An Order Fails Production With "Unsupported Characters": Look for Hidden Emoji or Stacked Hairline Images

### "calendar printed page type, check calendar pages without an order"
→ **23_XML_CALENDAR_REFERENCE.md** § 3. Page Attributes Specific to Calendars; **23_XML_CALENDAR_REFERENCE.md** § Two working tips

### "site holiday calendars CSV, dates one day early, website-calendar caption duplicates"
→ **23_XML_CALENDAR_REFERENCE.md** § Calendar Element Tags, Fills and Transformations

### "calendar project saved text is what prints, calendar autofill placeholder frames"
→ **23_XML_CALENDAR_REFERENCE.md** § Per-Page Photo Layouts on Calendar Templates

### "shipping weight element in definition"
→ **19_XML_TEMPLATE_REFERENCE.md** § `<definition>` Attributes

### "commented-out sets ignored"
→ **19_XML_TEMPLATE_REFERENCE.md** § Set Parameters

### "PNG output separate-file layers"
→ **19_XML_TEMPLATE_REFERENCE.md** § PDF Layers in Practice — What Each Setting Does to the Customer and to Production

### "grow set page lists build new books, skipped page names"
→ **19_XML_TEMPLATE_REFERENCE.md** § Sequential Page Types in Grow Sets

### "canvas template outputs PDF"
→ **19_XML_TEMPLATE_REFERENCE.md** § Canvas

### "_additional_files.json nil type error, Shopify line item properties"
→ **19_XML_TEMPLATE_REFERENCE.md** § Sending Original Customer Files to FTP (`_additional_files.json`)

### "500 error on project create, definition page type without design page"
→ **19_XML_TEMPLATE_REFERENCE.md** § Every Definition Page Type Needs a Design Page of the Same Name

### "frame group with photo, page background bgfill"
→ **19_XML_TEMPLATE_REFERENCE.md** § Drawing Order, Groups and Other Elements Seen in Design Exports

### "shrink not shrinking in editor, text fit test"
→ **19_XML_TEMPLATE_REFERENCE.md** § Text Elements: `shrink`, `valign` and Font Size

### "decorate design pages with theme art"
→ **19_XML_TEMPLATE_REFERENCE.md** § Editing Design Pages and Layouts in Place

### "design import font id remap, orphan layout"
→ **19_XML_TEMPLATE_REFERENCE.md** § Design Import (`__print_theme.yml`)

### "design page size vs definition, bleed is the outer band"
→ **19_XML_TEMPLATE_REFERENCE.md** § Output DPI, Bleed and the First `<page>`

### "Live Finish leave face square under radius override"
→ **27_LIVE_FINISH_AND_3D_PREVIEWS.md** § 2.7 Dark child sites

### "picture frame plates rectify, tool-made frame face"
→ **27_LIVE_FINISH_AND_3D_PREVIEWS.md** § 2.10 Photo plates (Live Finish Plates); **27_LIVE_FINISH_AND_3D_PREVIEWS.md** § Findings 2026-11

### "three.js unproject camera matrix"
→ **27_LIVE_FINISH_AND_3D_PREVIEWS.md** § 4. Platform facts both engines rely on

### "three.js transmission white, preserve-3d flattened, gltfpack UVs, Meshopt decoder"
→ **27_LIVE_FINISH_AND_3D_PREVIEWS.md** § Engineering lessons (CSS 3D and three.js)

### "Live Finish ornament face, hidden form hides uploads"
→ **27_LIVE_FINISH_AND_3D_PREVIEWS.md** § Findings 2026-11

### "Live Finish on shared templates, rollback, test without saving"
→ **27_LIVE_FINISH_AND_3D_PREVIEWS.md** § 7. Installing on a site

### "which admin URL do I import custom fields, custom types, a CMS backup or a template on?"
→ **18_ADMIN_NAVIGATION.md** § Admin import screens (confirmed)

### "custom_types/import 404, custom_field_definitions import, cms_snippets backup"
→ **18_ADMIN_NAVIGATION.md** § Admin import screens (confirmed)

### "variant type name on the product page, tool step label from admin, px-title hidden variant"
→ **22_OPTION_VARIANT_RENDERING.md** § 6.3

### "photo lost on size switch, lf_mount design-now URL write, preview mount vs tool mount"
→ **22_OPTION_VARIANT_RENDERING.md** § 6.2

### "AI feature off by default in a parent tool, ai status off:mount off:site, px-ai.js load"
→ **26_CUSTOM_DESIGN_TOOLS.md** § AI image tools in a studio

### "UV print on leatherette or bamboo, colored substrate ink, text on a path edit from cart"
→ **26_CUSTOM_DESIGN_TOOLS.md** § Colored substrates and text on a path

### "prints-autoselect per collection, collection empty in checklist snippet, request.params.collection"
→ **41_IMPLEMENTATION_PATTERNS_UPDATED.md** § Checklist snippets on the photo prints page

### "phone editor cart icon no label, Done button in mobile design tool header"
→ **17_DESIGN_TOOL.md** § Editor Buttons and Per-Site CSS

### "iPhone preparing photos spinner, picker looks frozen, ios-picker-notice"
→ **40_PLAYBOOK_UPDATED.md** § iOS: Nothing Happens After Picking Many Photos

### "move an existing product onto a provider template, print_product_id PUT"
→ **61_PIXFIZZ_API.md** § 13g Create

---

## Routes added 2026-12-11

### "website not defined in price formula, website global removed, price formula parsed once per process, batch loading Liquid"
→ **30_PRICING_ENGINE.md** § What is in scope, and what was removed (Nov 2026 batch-loading series)

### "import is async, import mode, add merge replace, dry run import, ImportExportTask, past exports, drag and drop import, import stuck 15 minutes, export yaml string keys"
→ **18_ADMIN_NAVIGATION.md** § Imports and exports became background tasks (Dec 2026)

### "which orders went to a fulfillment code, fulfillment code history, fulfillment log how far back, raster pdf, flattened pdf fulfillment"
→ **31_FULFILLMENT_ENGINE.md** § Fulfillment Code Resolution and Precedence

### "partner job ticket, offset ink colour, print_process, skip_keys, SKU allow-list in a shared fulfillment template, partner OAuth token url scope"
→ **31_FULFILLMENT_ENGINE.md** § Partner job tickets: four patterns from a wholesale print partner integration

### "order code with a letter on the end, refulfilled order code suffix, duplicate orders in the fulfillment log"
→ **32_ORDER_LIFECYCLE.md** § Order Lifecycle Statuses

### "basic auth throttled, integration stopped working, Make scenario stopped, too many failed logins API, move integration to API key"
→ **61_PIXFIZZ_API.md** § HTTP Basic Auth (server-to-server, recommended)

### "pull integration misses the order number, QR code missing from API generated file, refulfill by API, re-run fulfillment endpoint"
→ **61_PIXFIZZ_API.md** § Production files for a pull integration

### "upload/image rejects my file, cannot upload a pdf to upload/image, upload by url refused, internal address refused"
→ **61_PIXFIZZ_API.md** § 6 (Upload hardening, 10 Dec 2026)

### "tax exempt product, gift certificate tax, voucher taxed twice, untaxed product"
→ **21_SHOPPER_CHECKOUT_POLICY.md** § There are no tax-exempt products

### "checkout works for me but not for customers, province required, state required, first time customer cannot check out"
→ **21_SHOPPER_CHECKOUT_POLICY.md** § Test checkout as a stranger, not as yourself

### "301 from pixfizz subdomain, redirect pixfizz host to custom domain, robots.txt on the pixfizz host, reCAPTCHA key does not cover pixfizz.com"
→ **81_SEO_AND_GEO_REFERENCE.md** § Part (custom domain still serves on `<code>.pixfizz.com`)

### "px_rates minimum charged twice, minimum per copy, floor key, summary_production, 1-up or 2-up"
→ **33_PX_RATES_PRICE_CARDS.md** § 5a `min` is applied per copy, not per line

### "order tag field path, custom.option1, CC folder prefix, colour correction routing, tag logic reversed"
→ **45_ORDERHUB.md** § Order Tags: Field Path, and the Checkbox That Reads Backwards

### "two-sided card prints lines, empty boxes on the back of a card, flat2 paused, letter spacing wider in the studio"
→ **tool-settings/greeting-card-studio.md** § Two-sided cards: the back-photo hand-off

### "hide a book size, take a book size off sale, pbs_products remove id, saved projects in a hidden size"
→ **tool-settings/photo-book-studio.md** § Settings (`pbs_products`)

### "template not in my Templates list, cannot edit an MSP template, shared template read only, MSP cards show as 12 products"
→ **40_PLAYBOOK_UPDATED.md** § A Lab Cannot Edit a Shared Template: It Needs Its Own Copy

### "earliestStart, facefan_upscale_always, pu_color_check, photo-side, handle side, ms_spec, stationery-studio-page, cs_mount"
→ **tool-settings/** the tool's own page: `calendar-studio.md`, `fan-face.md`, `publication-upload.md`, `tumbler-studio.md`, `mug-studio.md`, `stationery-studio.md`, `coaster-studio.md`

### "product nil in html.head, detect a product page in the head, request.path site product"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 27 Findings 2026-12

### "change password form in account, where customers set a new password, password reset only"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 27 Findings 2026-12

### "rename a service or page, header menu snippet navigation/style, menu not in manage navigation"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 27 Findings 2026-12

### "size picker extra UI disappears, spk-group, size picker re-renders, MutationObserver"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 27 Findings 2026-12

### "renamed a design, old product links, theme slug, canonical shows old slug"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 27 Findings 2026-12

### "prints page opens the upload window by itself, stop upload dialog auto-open, triggerUploadDialog"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 27 Findings 2026-12

### "favorites and order bar gone from gallery page, gallery-show-v2 override, gallery-shop include"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 27 Findings 2026-12

### "checkout blocked, three state fields, Canada province required, address form after switching to delivery"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 27 Findings 2026-12

### "upload window skin not applied, px-ud-gallery CSS, specificity"
→ **26_CUSTOM_DESIGN_TOOLS.md** § Findings 2026-12

### "photo upload limit 50 MB, large file refused, raise max upload size"
→ **26_CUSTOM_DESIGN_TOOLS.md** § Findings 2026-12

### "thumbnail 404 right after upload, thumbnails object not string, crop tool unstyled buttons"
→ **26_CUSTOM_DESIGN_TOOLS.md** § Findings 2026-12

### "studio finds no designs in collection, collection missing from theme_categories.json"
→ **26_CUSTOM_DESIGN_TOOLS.md** § Findings 2026-12

### "create static product by API, product category shows category, set variant value default or unpublish by API, child variant trigger"
→ **61_PIXFIZZ_API.md** § 13k

### "description is too long 1024, import 500 asset already exists, import twice -1 codes, publish link wrong design, print_themes range"
→ **18_ADMIN_NAVIGATION.md** § More Admin Screens and Form Routes (2026-12)

### "snippet code printed as text after template copy, custom_script shown raw, import field definitions first"
→ **18_ADMIN_NAVIGATION.md** § More Admin Screens and Form Routes (2026-12)

### "rename a custom field, custom field name read-only"
→ **51_CUSTOM_FIELDS_REFERENCE.md** § Custom Field Definitions Cannot Be Renamed

### "page color for a whole book, recolor all pages, background color option"
→ **22_OPTION_VARIANT_RENDERING.md** § Findings 2026-12

### "design option switches layouts, handle side layouts, layout_id after design copy, element_opacity frame stays hidden"
→ **22_OPTION_VARIANT_RENDERING.md** § Findings 2026-12

### "collection filter shows the same size twice, 20X16 and 20x16"
→ **22_OPTION_VARIANT_RENDERING.md** § Findings 2026-12

### "cart and checkout down after editing an extra fee, 501 application error on cart, rush fee condition"
→ **30_PRICING_ENGINE.md** § Extra Fee formulas that break the cart (2026-12)

### "show percentage off next to discount, promo percent badge, percentage per product multiplier"
→ **30_PRICING_ENGINE.md** § Showing a promo code's percentage in the cart (2026-12)

### "uploaded file URL 403 on pixfizz host, fz signature per host, HTTP destination Authorization header raw JSON, line.sku blank"
→ **31_FULFILLMENT_ENGINE.md** § Findings 2026-12

### "uploader adds to cart without approval, approval_text, prints mode cart quantity, max units 1 wrong price, full parent sheet"
→ **33_PX_RATES_PRICE_CARDS.md** § Findings 2026-12

### "uploaded PDF shows crop marks in bleed, other side in bleed, print-ready PDF not clipped"
→ **17_DESIGN_TOOL.md** § Findings 2026-12

### "DPI cannot be more than 600, shrink drops words with letter spacing, shrink minimum size, preview-01 page"
→ **19_XML_TEMPLATE_REFERENCE.md** § Findings 2026-12

### "holidays not red, calendar without caption field, set-color website calendar, holidays gone after site move"
→ **23_XML_CALENDAR_REFERENCE.md** § Holiday Red Days Without a Caption Field

### "Live Finish slow or crashes with zoom, loose mounting, filter before mask foil edge"
→ **27_LIVE_FINISH_AND_3D_PREVIEWS.md** § Findings 2026-12

### "one print size could not be added to the cart, books.json 500 on one size"
→ **40_PLAYBOOK_UPDATED.md** § One Print Size Says "Could Not Be Added to the Cart"

### "Shopify Horizon cart loses preview, addon lines in Horizon cart, metafield values as collaborator CSRF, one Pixfizz site per Shopify store"
→ **60_SHOPIFY_INTEGRATION.md** § 20 Findings 2026-12

### "block pixfizz.com subdomain in robots.txt, robots.txt per host, request.host"
→ **81_SEO_AND_GEO_REFERENCE.md** Part I: Host-Based robots.txt

### "Photo Book Studio start at N pages, PBS.state"
→ **tool-settings/photo-book-studio.md** § Page script hooks

## Routes added 2026-12-21

### "cart edit opens the options form, Edit should open the design tool, cart_edit_url editor or project-edit, saved projects reopen in the wrong view"
→ **40_PLAYBOOK_UPDATED.md** § Edit in the Cart Opens the Wrong View: Check `cart_edit_url`; field details in **51_CUSTOM_FIELDS_REFERENCE.md** § Design (26 fields)

### "custom field write returns 200 but nothing saved, orderline custom dropped, book custom dropped, public custom field, guest custom field, multitext saved nothing, custom type instance update wrapper"
→ **61_PIXFIZZ_API.md** § Custom fields a shopper can write (public fields only); troubleshooting in **40_PLAYBOOK_UPDATED.md** § A Custom Field Write Answers 200 but Nothing Is Saved

### "template options at project create, text option not applied, perform_element_substitutions, PUT books template options"
→ **61_PIXFIZZ_API.md** § Create a project / § Update a project; rendering side in **22_OPTION_VARIANT_RENDERING.md** § Template Option Substitutions: Target Elements, Types and Limits

### "admin orders.json no paging, orders API timeout on large store, status filter, since until ignored"
→ **61_PIXFIZZ_API.md** § Listing (admin only)

### "orderline status downloaded printed shipped by API, order notes too long 255"
→ **61_PIXFIZZ_API.md** § Updating — admin user; **32_ORDER_LIFECYCLE.md** § Orderlines

### "quantity stuck at 1, cut print max quantity, quantity must be 1, if_in_cart add_to_quantity, cut_print_quantity on create"
→ **40_PLAYBOOK_UPDATED.md** § Quantity Stays at 1 on a Cut Print Product; **20_SHOPPER_CART_RULES.md** § Photo prints

### "customer received identical items, several orderlines same project, edited after ordering, live project, book_id"
→ **40_PLAYBOOK_UPDATED.md** § A Customer Received Identical Items Several Times: Check `book_id` on Each Line; **32_ORDER_LIFECYCLE.md** § Orderlines

### "admin order page shows 0 items, hidden variant shows on order, hide_from_cart on admin order"
→ **40_PLAYBOOK_UPDATED.md** § A Lab Reads a "0" Line on the Admin Order Page as Ordered; **20_SHOPPER_CART_RULES.md** § Hiding options and variants from the cart line

### "extra_charge not charged, oversize surcharge, extra fee loop orderlines, extra_charge cents or currency"
→ **30_PRICING_ENGINE.md** § Canonical use cases; field row in **51_CUSTOM_FIELDS_REFERENCE.md**

### "sample photo printed, placeholder true, cover sample photo, name placeholder does nothing"
→ **40_PLAYBOOK_UPDATED.md** § The Template's Sample Photo Printed; **19_XML_TEMPLATE_REFERENCE.md** § Drawing Order, Groups and Other Elements Seen in Design Exports

### "long name prints on two lines, shrink wraps before shrinking, text fits on screen not in print, kerning pt fontsize mm"
→ **19_XML_TEMPLATE_REFERENCE.md** § Text Elements: `shrink`, `valign` and Font Size; **40_PLAYBOOK_UPDATED.md** § A Long Name Prints on Two Lines but Fits on Screen

### "design import fonts matched by name, font file not used, editor save rewrites fontsize, Resources gallery image link, unlink image"
→ **19_XML_TEMPLATE_REFERENCE.md** § What an import does

### "white border on cut prints, border option does nothing, per-page border, left top crop offset, border template option"
→ **40_PLAYBOOK_UPDATED.md** § The White Border Chosen by the Customer Is Missing From the Production File; **31_FULFILLMENT_ENGINE.md** § Findings 2026-12 (file URLs, HTTP destinations, SKUs)

### "PDF upload uses page 1 only, two-sided PDF, one page PDF upload works"
→ **40_PLAYBOOK_UPDATED.md** § Only the First Page of an Uploaded PDF Was Used; **26_CUSTOM_DESIGN_TOOLS.md** § Open the platform upload dialog standalone

### "upload dialog events payload, changedFile, match upload result, upload concurrency, upload after window closed, supported file types"
→ **26_CUSTOM_DESIGN_TOOLS.md** § Open the platform upload dialog standalone

### "element clone_id, cloned sticker moves with another, spread twins"
→ **17_DESIGN_TOOL.md** § Findings 2026-12 (uploaded PDFs, scripted moves, foil masks); **tool-settings/calendar-studio.md** § Known issues

### "editor-scripts.js on a child, editor header dot cut off, editor css per configuration"
→ **17_DESIGN_TOOL.md** § Where a script can run

### "paid text option Yes to No keeps old text, non-breaking space substitution, empty image option on project-edit"
→ **22_OPTION_VARIANT_RENDERING.md** § Findings 2026-12 (substitutions, layouts, filters)

### "select_quantity off, tool starts at 50, read_only variant breaks add to cart"
→ **22_OPTION_VARIANT_RENDERING.md** § Findings 2026-12 (substitutions, layouts, filters); **tool-settings/sticker-studio.md**

### "move Shopify + Pixfizz site to Shopper, re-parent, api.js 404, missing Pages custom type, missing collection definitions"
→ **13_TEMPLATE_BOUNDARIES.md** § Moving a Shopify + Pixfizz Site onto Shopper 24 in Place; § Custom Types Are Per Site: Export and Import Them

### "export custom types, custom_type_ids, export custom field definitions per type, template export without designs, linked layouts, copy layout, layout tag, snippet save by admin form"
→ **18_ADMIN_NAVIGATION.md** § More Admin Screens and Form Routes (2026-12); § Import and publish routes (admin tab, logged in)

### "Pages instance full bleed, page_hide_navbar string false, page cache after API save, new landing page slug product-landing config"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § Pages instances: frame, booleans and cache (2026-12); § Product landing pages (`product-landing/*` engine)

### "kiosk idle screen while customer works in a framed tool"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § Tools in an iframe reset no idle timer (2026-12-16)

### "fixed modal too tall, cart flyout buttons below fold, dissolve page loader, filter on body"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § A filter on `<body>` makes fixed modals page-tall; the dissolve page loader did this until 2026-12-14

### "pickup contact name reverts to signed-in user, checkout name overwritten"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § Pickup contact name boxes revert to the signed-in user's name (open parent defect, 2026-12-17); **21_SHOPPER_CHECKOUT_POLICY.md** § Pickup contact phone

### "collection description HTML in meta description, show_prices base price, print_ux and pdp_layout together, help_video script, customize-more button sideways scroll, dark header nav hover black"
→ **50_SHOPPER_TEMPLATE_REFERENCE.md** § 26. Collection Pages, Product Pages and the Page Frame (2026-11); § 21.1 `collection_filters` has two syntaxes

### "photo prints NaN quantity, size_selections position, photo prints session kiosk"
→ **41_IMPLEMENTATION_PATTERNS_UPDATED.md** § PhotoPrintsComponent hooks (client-side intercept points in the photo prints flow)

### "orderline.project.theme empty, design id in cart Liquid, orderline custom in Liquid"
→ **50_LIQUID_REFERENCE.md** § Orderline / § Project

### "PayU keys ignored on child store, gateway other"
→ **21_SHOPPER_CHECKOUT_POLICY.md** § Payment Gateway Notes

### "Noritsu file not found, walk-in customer name OrderHub, move lab to HTTP global fulfillment, partner network codes must match"
→ **45_ORDERHUB.md** § Noritsu: job stalls on "file not found"; § Walk-in customer name; § HTTP Artwork Delivery and Partner Labs

### "security questionnaire, dependency patching, API key scope, staff roles, rate limits, connector rate limits, post-quantum"
→ **64_PLATFORM_SECURITY.md**

### "connector did not save product description, snippet write over 64 KB, Claude store key vs organization key, which sites can Claude access"
→ **75_AI_ASSISTANT_SETUP.md** § Common questions; **40_PLAYBOOK_UPDATED.md** § A Product Description Change Through the AI Connector Did Not Save

### "AI image of a lab or darkroom, generated workshop scene"
→ **83_AI_IMAGERY_PRODUCTION.md** § A6. Never pass off a generated room or lab as the client's premises `[RULE]`

### "Calendar Studio wall-12 tent roles, Stationery Studio new design not showing, Photo Book Studio no studio designs after publish, uploader trim box, print_file one_up"
→ **tool-settings/calendar-studio.md**, **tool-settings/stationery-studio.md**, **tool-settings/photo-book-studio.md**, **tool-settings/uploader-2.md**; `print_file` key in **33_PX_RATES_PRICE_CARDS.md** § Findings 2026-12 (uploader cards)

---

## Changelog
- 2026-03-13: Added Shopify Integration section and Shopify scope warning.
- 2026-03-26: Added MyPixfizz section pointing to 70/71/72 files.
- 2026-03-30: Added Pixfizz API section pointing to new 61_PIXFIZZ_API.md. Added custom eCommerce scope warning.
- 2026-04-03: Added 19_XML_TEMPLATE_REFERENCE.md entry for XML template page parameters.
- 2026-04-05: Added 51_CUSTOM_FIELDS_REFERENCE.md — master custom field audit across all v2 object types.
- 2026-04-06: Added 90_FAQ.md — customer-facing Q&A for store owners/operators.
- 2026-04-07: Added 03_VERSION_SCOPE.md — v1/v2 versioning convention and audit status.
- 2026-04-09: Added 62_SHOPIFY_BUY_NOW_PERSONALIZE_LATER.md — full Buy Now, Personalize Later / draft order flow documentation.
- 2026-04-12: Added retrieval entries for §12 (local pickup) and §13 (variable pages / gallery API) in 60_SHOPIFY_INTEGRATION.md.
- 2026-04-18: Added retrieval entry for Design Tool Blend Modes (17_DESIGN_TOOL.md § Blend Modes).
- 2026-04-29: Added retrieval entries for Mapped Preview behavior (17_DESIGN_TOOL.md § Mapped Preview Behavior), Page Masks (17_DESIGN_TOOL.md § Page Masks), Design Option same-code conflict (16_PRODUCT_HIERARCHY.md § Variants vs Options), Caption translation limitations (19_XML_TEMPLATE_REFERENCE.md § Caption Translation Limitations), production file regeneration and font preprocessing (40_PLAYBOOK.md).
- 2026-05-21: Added 45_ORDERHUB.md — comprehensive OrderHub reference (Jobs, Production Board, Processes, Locations, PDF Layout Studio, PrintNode, Film Scans, OHD, EasyPost, POS, category assignment, Email/SMS/RCS notifications). Added retrieval entries for all OrderHub topics. Source: OrderHub help modal articles.
- 2026-05-21: Added routing entries for automatic discounts, static product importer, inventory tracking, login modal, myPixfizz hub, gift vouchers, infrastructure versions, customer training, communication preferences. Source: Q1 2026 webinar KB sync.
- 2026-07-26: Added 83_AI_IMAGERY_PRODUCTION.md — AI marketing imagery and video production with Higgsfield. Added routing entries for AI imagery and the product-representation rule.
- 2026-08-14: Audited the 2026-05-21 routing entries against the files they point at. Two pointed at sections that did not exist: Gift Vouchers (now written into 18_ADMIN_NAVIGATION.md § Marketing) and Customer Training and Support Resources (re-pointed to 90_FAQ.md § Section 1).
- 2026-08-29: Added 16 routing entries for the 2026-08-29 sync — editor gallery folder theming, generated-CSS specificity, acv2 theming, GA4 defects, the trailing-newline flag failure, `default-delivery-option`, Shopify bulk variant metafields, the photo-prints 414, canvas wrap geometry and ipage zoom, the template-import price validation, translations, the currency switcher, single-value variants, per-order charges on variants, the collections export format, and spin GIF optimisation. Every target section was written in the same sync.
- 2026-08-29: Removed a duplicated SEO/GEO block and three leaked kbsync scaffolding lines (RATIONALE / SOURCE / SOURCE TYPE) that had been pasted verbatim into the published file. Replaced the two dangling mobile UX routes with an honest statement of the gap: `82_MOBILE_UX_REFERENCE.md` and `83_MOBILE_UX_AUDIT.md` have never existed in this repo.
- 2026-08-29: `82_MOBILE_UX_REFERENCE.md` now exists, so the mobile routes point at a real file. Added routes for the three-mobile-surfaces distinction, the mobile editor CSS section in 17, and the two mobile-specific checklist keys. Recorded that the audit checklist lives in 82 § 6 rather than in an 83 file.
- 2026-08-29: Audited every filename this map points at against the repo. Corrected `40_PLAYBOOK.md` (3 routes) and `01_CODE_GOVERNANCE.md` (1 route) to their real `_UPDATED` filenames. Added the two files the map had never routed to at all, `41_IMPLEMENTATION_PATTERNS_UPDATED.md` and `52_SNIPPET_INVENTORY.md`. Every route now resolves.
- 2026-09-09: Added 85_GA4_SERVER_SIDE_PURCHASE.md and 40 routing entries for the 2026-09-09 sync — server-side GA4, the GTM-only standard, Google account ownership, the dead Add to Cart / stale page cache / lexicographic sort / formula validator diagnostics, the Extra Fee corrections, unpublished products staying orderable, archive re-import duplication, parent-safe snippet changes and the parent-first snippet rule, collection_filters, root-relative nav hrefs, the reparented modal, kiosk keys, print-on-demand zero-price routing, FTP retention, the _additional_files.json trailing comma, alphabetical export attribute order, the AI preview-scene narrowing, the RLS-in-triggers rule, and the silent-failure index. Every target section was written in the same sync.
- 2026-09-09: Route check run as the mandatory closing step now recorded in 01_CODE_GOVERNANCE_UPDATED.md. Every route resolves. Note for whoever runs the naive one-liner next: it also matches filenames quoted inside this file's own prose and changelog, so `01_CODE_GOVERNANCE.md`, `40_PLAYBOOK.md` and `83_MOBILE_UX_AUDIT.md` are reported as missing. All three are historical references, not live routes: the first two appear only in the 2026-08-29 changelog entries describing corrections already made, and the third only in the note above § 82 recording that it never existed. Excluding the changelog leaves one known false positive.
- 2026-09-16: Added routing for the experimental Admin API, the `/admin` endpoint retirement, site-wide custom field / custom type definition export, and upload dialog login.
- 2026-09-19: Added `26_CUSTOM_DESIGN_TOOLS.md` and 8 routing entries for it. Corrected the "tool does not appear" route, which pointed at a four-step install order that no longer exists.
- 2026-09-24: Added 14 routes for the 2026-09-24 sync, led by the Install-Step Gate and PDF layers. Every target section was written in the same sync.
- 2026-09-24: Route check run as the mandatory closing step. Only the three known historical false positives are reported (01_CODE_GOVERNANCE.md, 40_PLAYBOOK.md, 83_MOBILE_UX_AUDIT.md).
- 2026-09-29: Added 9 routes for the 2026-09-29 sync (Bulk Update Tools, API keys, admin login, notification emails, OrderHub stock, template changes vs existing projects, element rotation, PDP swap and custom_script, myPixfizz connections). Every target section was written in the same sync.
- 2026-10-06: Added 40 routes for the 2026-10-06 sync, led by the new 27_LIVE_FINISH_AND_3D_PREVIEWS.md, the refreshed custom design tool registry, the rebuilt myPixfizz route map, and the Admin Form Writes API section.
- 2026-10-09: Added the route to `orderhub/`, the nightly mirror of the OrderHub help articles (72 at first sync), generated by `scripts/orderhub_kb_sync.py` from the OrderHub kb-export endpoint. Never edit files in `orderhub/` by hand: edit the article in OrderHub.
- 2026-10-09: Added 14 routes for the 2026-10-09 sync (number variant formulas, experimental variant API writes, scripted add to cart, project previews, SiteFlow callbacks, snippet saves and admin sessions, editor crop and toolbar, tools inside the variant selector, photo-prints landing, tool lines on reorder and email, one line to many supplier items, design copy, preview defects and MSP mounts, myPixfizz retention). Every target section was written in the same sync.
- 2026-10-17: Added 84 routes for the 2026-10-17 sync (Shopper frame and header, GA4 bridge live, collection filters and line endings, redirects and query strings, publish routes and the add_themes.json 404, template provider and consumer, 2FA, XML foil and DPI and text attributes, calendar tags and transformations, px_rates and pricing.js, upload dialog and crop tool, fulfillment codes, Live Finish install ids, admin users and calendars API, POD catalog sync). Every target section was written in the same sync.
- 2026-10-22: Added 116 routes for the 2026-10-22 sync (publish wizard positions and Create and Tick, POD publish without variants, template export YAML and import failures, saved vs ordered books, content addressed uploads, preview parameters and layouts, the three ways a product is priced and `px_rates` area mode, editor text and QR controls, calendar layouts and week start, the upload dialog standard for tools, Live Finish plates and room scenes, cart remove confirm, approved-user checkout and multi-store pickup, GA4 browser first, Perfectly Clear upscaling at fulfillment, myPixfizz SSO, webhook auto-deactivation, Shopify order status and duplicate users, OrderHub hot folders on a NAS). Every target section name checked against the file; section names are shortened before an em dash.
- 2026-10-29: Added 48 routes for the 2026-10-29 sync (whole-site login gate, mega menu panels, page cache, POD products in collections, cart line name and extra cart code, pickup and delivery switch, cut print base plus delta, boolean custom fields, studio registry rows, popstate morph and sticky layout, pdf.js, upload size limits and `Filedata`, Live Finish label keys and print borders, Nano Banana fixes, bulk user create, `/upload/file`, cross-site asset library, collection Ace fields, filename tags, Etsy order facts, backups without assets, store health staleness, Versions diff correction, publish positions, snippet override ids, crop value and color controls, file option `db:` values, `pdf_layer`, masks and font size units). Every target file name checked against the repo.
- 2026-11-03: Added 3 routes to the new 28_TOOL_SETTINGS_REFERENCE.md (per-tool mount settings, cut spot names, missing mount settings).
- 2026-11-09: Added 144 routes for the 2026-11-09 sync (tool asset release order, upload dialog behavior and size units, studio standards, Safari canvas limits, round product previews, Photo Book Studio config, account v2 switch, social sharing image, photo prints flow setup, parent CSS scoping, checkout and kiosk fixes, breadcrumbs and redirects, moving a child onto another admin, super user API keys and service users, gallery custom fields, calendar dates, render speed, fulfillment HTTP headers, Shopify collaborator and Personalize window, branded MCP host, Stripe charge references, extra_pages pricing trap, admin import and copy routes, Products inheritance, editor scripting, kerning in points, definition unit default, variant flags in exports). Every target section name checked against the file.
- 2026-11-13: Added 40 routes for the 2026-11-13 sync (admin screens and form routes, photo prints group order correction, collection and product page findings, redirects and silent Liquid failures, uploader price cards, DPI and bleed, editor close button, Live Finish and tool findings, Shopify addon lines, new children).
- 2026-11-19: Email kit route now points to `email-kit/README.md`.
- 2026-11-20: Added 10 routes for the 2026-11-20 sync (Upsell Studio, Pixfizz Kiosk app, light cart pop-up, minimum amount, tax decimals, PayFast, sign in expired, debug checkout, cut print edit).
- 2026-11-21: Added 51 routes for the 2026-11-21 sync (working notes 16 to 20 Nov across 26 files).
- 2026-11-24: Tool settings route now points to the per-tool pages in `tool-settings/`; added the AI switches route.
- 2026-11-25: Added the AI assistant setup route (`75_AI_ASSISTANT_SETUP.md`).
- 2026-11-25: Added the route for AI tools outside the design tool (crop window, photo prints, auto-run) and for the AI image tool endpoint.
- 2026-11-27: Added 119 routes for the 2026-11-27 sync (working notes 21 to 27 Nov, Phase 1 scan, captcha, Kiosk 1.0.7).
- 2026-11-30: Added 10 routes for the 2026-11-30 sync (admin import screens, variant labels, preview mounts, AI switch, substrates, prints autoselect, phone cart button, iOS picker, provider template switch).
- 2026-12-11: Added 17 routes for the 2026-12-11 sync (1 to 11 Dec window): price formula scope, async imports/exports, fulfillment code history and raster PDF, partner job tickets, refulfil order code suffixes, Basic auth throttling, pull-integration limits, upload hardening, tax-exempt products, guest checkout testing, the pixfizz host question, px_rates minimum, OrderHub order tags, two-sided cards, hiding a book size, shared templates, and the new tool settings keys.
- 2026-12-11: Added 31 routes for the second 2026-12-11 commit (findings 21 Nov to 11 Dec). Made the stock route a decision route (Pixfizz-managed vs OrderHub-managed) and pointed the inventory route at 18 § Inventory Management first.
- 2026-12-21: Added 34 routes for the 2026-12-21 sync (findings 11 to 21 Dec): public custom fields, template options at create, admin orders listing, cut print quantity, live project and duplicates, admin order page 0 lines, extra_charge, sample photos, text shrink and kerning, design import fonts, white borders, PDF uploads, upload dialog payload, clone_id, editor scripts, substitutions, re-parenting, admin form routes, Pages instances, kiosk idle, fixed modals, pickup names, collection pages, photo prints positions, Liquid project fields, PayU, OrderHub items, security, connector limits, AI imagery labs, tool settings.
