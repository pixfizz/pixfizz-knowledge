# 80 — Onboarding

**Authority Scope:** Onboarding process, deployment path phase sequences, pre-onboarding preparation, launch readiness, and email notification templates.

_Last updated: 2026-12-19_

---

## How to Use This Guide

This document covers the full onboarding process for getting a Pixfizz site live. It applies to all deployment paths.

- **If you're a new Pixfizz customer:** Start with "Preparing for Onboarding" — it tells you exactly what to gather before work begins.
- **If you're a Pixfizz team member:** Use the phase sequences for your deployment path to track progress and identify blockers.
- **If you're a prospect evaluating Pixfizz:** The deployment path overview and preparation checklist will give you a realistic picture of what's involved.

---

## Deployment Paths

Before anything else, confirm which deployment path applies. This determines which phases are in scope and what the customer owns vs what Pixfizz owns.

| Path | Storefront | Cart & Checkout | Personalization | Production |
|------|-----------|-----------------|-----------------|------------|
| Full Pixfizz (Shopper) | Pixfizz (Shopper template) | Pixfizz | Pixfizz | Pixfizz |
| Full Pixfizz (Custom) | Pixfizz (custom template) | Pixfizz | Pixfizz | Pixfizz |
| Shopify + Pixfizz | Shopify | Shopify | Pixfizz | Pixfizz |
| Custom API Integration | Customer's platform | Customer's platform | Pixfizz | Pixfizz |
| Marketplace (Etsy, etc.) | Marketplace | Marketplace | Pixfizz | Pixfizz |

**Full Pixfizz (Shopper)** is the most common path. The Shopper template provides a fully managed storefront with built-in checkout, cart, and navigation. Most photo labs and print businesses use this path.

**Full Pixfizz (Custom)** is for customers who need a completely bespoke storefront within the Pixfizz CMS — different layout, navigation, or UX than Shopper provides. This path inherits the Pixfizz CMS and eCommerce engine but builds the frontend from scratch. Higher cost, longer timeline.

**Shopify + Pixfizz** is for customers who already have or want a Shopify store. Shopify handles the storefront and checkout; Pixfizz handles personalization and production.

**Custom API Integration** is for customers who have an existing eCommerce platform (not Shopify) and want to add Pixfizz personalization and fulfillment. Requires developer resources on the customer's side.

**Marketplace** is for customers who sell through Etsy or similar marketplaces. Pixfizz handles personalization and production; the marketplace handles the storefront and payment.

---

## How an Onboarding Runs: Launch Core, then Grow

**Applies to every deployment path. Process-level (how Pixfizz runs an onboarding), not a platform rule.**

Most onboardings that stalled in October 2026 stalled because the launch scope kept growing on the Pixfizz side: each new studio or pack was added to every site still waiting to launch. The fix is a fixed minimum, set on day one.

- **Launch Core** is a short, written scope per deployment path. It is agreed on the kickoff call, together with the launch date. It changes only with a logged reason and a moved date.
- **The Grow list** holds everything else (design studios, packs, Live Finish previews, extra suppliers and integrations). It is delivered in the first 30 days after launch, one item at a time, starting with what will sell most.
- **Missing client inputs are not blockers.** Where a price or a policy is missing, Pixfizz proposes one and the client confirms or changes it. The launch date does not wait for them.

### Launch Core, Full Pixfizz (Shopper)

- Brand: logo, colors, fonts, header, footer and homepage.
- Navigation: every menu item lands on something orderable or a real information page. No dead ends, no empty collections.
- The client's top product lines from kickoff (usually prints, wall art and one gift range), priced or clearly flagged for the client to confirm.
- Checkout: payment gateway connected by the client, shipping, tax, pickup and order emails.
- Fulfillment routing for every published product, with one test order per route through to OrderHub or the supplier.
- Domain and SSL, Google access, and the client's own admin login done on a call.

For a lab moving from another platform, add: redirects from the old site's page addresses (§ SEO Migration), and the customer list imported (names and emails). Passwords and saved projects are not migrated; order history only rarely, by exception. *Alex, 2026-12-20.* For Shopify + Pixfizz, replace the brand, navigation and checkout items with: the Personalize button live on the launch products, and orders flowing from Shopify checkout to production (§ Shopify + Pixfizz, Phases 4 to 6).

### The six steps the client sees

| Step | When | Pixfizz | Client |
|------|------|---------|--------|
| 1. Kickoff call | Day 1 | Account and starting store prepared before the call; brings a proposed Launch Core | Top products and who prints them; logo, colors, fonts. Agrees Launch Core and the launch date |
| 2. Build | After kickoff | Pages, products, fulfillment routing, checkout setup (Phases 1 to 4 of the path) | Answers questions as they come |
| 3. Client inputs | During the build | Proposes prices and drafts content for the client to confirm | Confirms prices, connects the payment account, names the domain contact, approves policies |
| 4. Launch test | Before launch | An independent check (not by whoever built it): every menu link and product on phone and desktop to the cart, then one test order per fulfillment route | Reviews the store |
| 5. Launch day | The date set on day 1 | Domain switch, noindex off, redirects, order handling training | Logs in to admin on the call |
| 6. First 30 days | After launch | Grow list items, first orders reviewed | Chooses what comes next |

Client inputs are chased on day 0, 2, 5 and 8 after they are asked for; after that Alex calls the client. Invoices are not part of these reminders. *Decided by Alex, 2026-11-02.*

Durations between steps are not standardized yet. Do not quote a launch time to a prospect from this guide.

The customer-facing version of these six steps is the onboarding walkthrough prototype in `pixfizz-design-tools` (`sales/onboarding-walkthrough/`).

*Source: onboarding review of 2026-11-02 (Launch Core freeze approved by Alex for four sites that day), confirmed as the standard model on merge of this section.*

---

## Preparing for Onboarding — What You Can Do Before We Start

This section is for customers who have committed to Pixfizz and want to get a head start. Gathering these items before the kickoff call significantly reduces onboarding time.

### Required for all deployment paths

**Brand assets:**
- Logo in SVG or high-resolution PNG (minimum 1000px wide)
- Brand colours as hex codes (primary, secondary, accent)
- Brand fonts — if you use custom fonts, provide the font files (OTF or TTF) or the Google Fonts name
- Brand guidelines document if you have one (not required, but helpful)

**Product information:**
- Complete product list — every product you want to sell, with names, descriptions, and categories
- Pricing for each product, including any variant-based pricing (e.g. different sizes at different prices)
- Variant structure for each product: sizes, finishes, paper types, quantity tiers — whatever options customers choose from
- Product images — at least one hero image per product. Lifestyle or in-context photography is ideal but not required at launch

**Production specifications:**
- File format requirements from your lab or print supplier (PDF, JPEG, TIFF, colour profile)
- Bleed and trim specifications per product (your print supplier will know these)
- Any special production requirements (e.g. spine width calculations for books, packaging inserts)

### Required for Full Pixfizz (Shopper or Custom)

Everything above, plus:
- **Domain name** — the domain your store will live on (e.g. shop.yourbusiness.com). You'll need DNS access to point it to Pixfizz.
- **Payment gateway account** — Stripe is the most common. Have your Stripe account created and verified before kickoff. Pixfizz will connect it during onboarding.
- **Shipping rate structure** — flat rate, weight-based, zone-based, or free shipping. Include any free shipping thresholds. If you offer in-store collection, note the pickup location(s).
- **Tax registration** — VAT/sales tax registration details if applicable.
- **Navigation structure** — a rough outline of how you want your site organized. Categories, subcategories, service pages. A simple list or sketch is fine.
- **Content** — About Us text, contact information, FAQs, terms and conditions, privacy policy. These can be drafted during onboarding but having them ready saves time.

### Required for Shopify + Pixfizz

Everything in the "all deployment paths" section, plus:
- **Shopify store** — your Shopify store must be on at least the Basic Shopify plan
- **Admin access** — Pixfizz needs collaborator access to your Shopify admin
- **Existing products** — if you already have products in Shopify, provide a mapping of which ones should have personalization enabled

### Required for Custom API Integration

Everything in the "all deployment paths" section, plus:
- **Developer availability** — this path requires a developer on your side who can integrate with the Pixfizz API. They should be available for the full onboarding period.
- **Platform details** — what eCommerce platform you're running, what language/framework, and how orders currently flow
- **User identity approach** — how your users log in and how you'll pass their identity to Pixfizz (see `61_PIXFIZZ_API.md` § 7 for the user handoff mechanism)
- **Domain setup** — Pixfizz needs a subdomain on your domain (e.g. `design.yoursite.com`) pointing to Pixfizz hosting. This is required for the design tool to work within your site's domain.

### Required for Marketplace (Etsy, etc.)

Everything in the "all deployment paths" section, plus:
- **Active marketplace store** — your Etsy (or other marketplace) store must be set up and active
- **Listing structure** — how your personalized products are listed on the marketplace
- **Order notification setup** — how you'll receive orders from the marketplace (email, API, CSV export)

### Things you do NOT need to have ready

- You don't need final product photography — we can use placeholder images during setup and replace them before launch
- You don't need every product priced to the penny — pricing can be refined during Phase 2, but the structure (flat, tiered, volume-based) should be decided
- You don't need your domain pointed to Pixfizz yet — that happens near the end of onboarding
- You don't need to know how Pixfizz works — that's what onboarding is for

---

## Pre-Onboarding (Pixfizz Internal — Before Kickoff Call)

Before the customer kickoff call, Pixfizz handles these internally:
- Organisation created in myPixfizz (contacts, billing, subscription)
- Pixfizz environment provisioned
- Asset storage and SFTP access configured (if needed)
- Base product templates prepared based on customer's product list
- Production pipeline validated end-to-end

Do not schedule the kickoff call until these are confirmed complete.

---

## Full Pixfizz (Shopper) — Onboarding Phases

A typical Shopper onboarding runs 25–40 tasks across 5 phases, managed in myPixfizz.

### Phase 1: Store Foundations

_Pixfizz completes internally; customer provides brand assets._

- Select and configure Shopper theme
- Upload logo and configure brand colours in style snippets
- Set up custom domain and SSL
- Build primary navigation structure
- Configure homepage (sections, hero, featured products)
- Set announcement bar, footer content, contact information

**Blockers:** Logo, colours, domain/DNS access, and a rough navigation structure from customer.

#### Custom domain and SSL sequence

Domain setup is a sequence with waiting built into it, not a single step to be
left until launch week. Start it early in Phase 1.

1. Customer creates a CNAME for the storefront domain or subdomain pointing at
   `hosting.pixfizz.com`.
2. Register the domain in Pixfizz admin under **Settings → General → Domain
   Hosting**.
3. Wait for DNS propagation. Allow up to **48 hours**. Tell the customer not to
   change DNS records again while propagation is in flight, since further edits
   restart the wait and make the problem much harder to diagnose.
4. Once the domain resolves to Pixfizz, **request the SSL certificate**. SSL is
   not provisioned automatically when DNS changes, it is requested after DNS is
   confirmed correct.
5. Certificate issuance takes roughly **40 minutes** from the request.

If propagation is still failing well past 48 hours, the problem is normally at
the registrar or the previous host rather than at Pixfizz. Have the customer
raise it with whoever manages the domain.

The same sequence applies to every additional domain on a site, including kiosk
domains and the personalization subdomain on a Shopify plus Pixfizz build.

### Phase 2: Product Setup

_Longest phase. Can run in parallel with Phase 1 if assets are ready._

- Define product categories and collection structure
- Create product templates (XML) for each product type
- Create design templates and configure personalization options
- Set up product variants (size, finish, quantity tiers, etc.)
- Configure pricing rules per product (Ruby pricing formulas)
- Upload product imagery and preview designs
- For stores with large static product catalogs (standard print sizes, fixed products without personalization), use the bulk static product CSV importer at **Custom Admin → manage/tools/product-importer**. Download the CSV template directly from that page.

**Migrating a catalog from another platform.** Where the old store publishes a full price list page, start there: it is usually the fastest complete source of sizes and prices. Then cross-check it against what the old store actually lets a customer order, because lines that appear only on a price list, or are marked as supplier-unavailable, may not be orderable; confirm them with the lab before building them. Never carry an unexplained price line (for example a negative "no upgrade" upcharge) into Pixfizz pricing without asking the lab. Shipping, tax, member pricing and coupon rules are not visible on the old storefront without a checkout; ask the lab for them. *Learned on a client migration, 2026-10-03.*

**Blockers:** Complete product catalog, pricing structure, and product images from customer. Pricing must be fully confirmed before launch — changes after go-live cause friction.

### Phase 3: Checkout Configuration

- Connect payment gateway (Stripe typical)
- Configure shipping rules and rates
- Set up tax handling (VAT, sales tax). Tax applies store-wide by location (`21_SHOPPER_CHECKOUT_POLICY.md` § Tax model); Pixfizz cannot set a different rate per product or exempt individual products. Ask the customer for the store's rate, never which products are taxable. *Confirmed by Pixfizz, 2026-10-04.*
- Configure order confirmation and notification emails (14 templates available — see Email Notifications section below)
- Set minimum order amounts if required

**Email delivery:** Shopper email notifications are sent via SendGrid. Deliverability problems are almost always caused by missing or misconfigured SPF/DKIM DNS records on the customer's sending domain. Verify email authentication DNS records during this phase and send test notifications before launch.

Each lab domain is authenticated in the Pixfizz SendGrid account as `pxemail.<lab domain>` (Domain Authentication status Verified, Pending or Failed). The site's Default Email (From) must be on a domain with a Verified entry, or mail shows as unverified and risks spam. Free mailboxes (Gmail and the like) cannot be authenticated, so a lab sending from one needs its own domain first. *From a SendGrid account screenshot, 2026-10-03.*

The admin shows a warning badge on a site whose sending email domain is not verified (the `pxemail.<lab domain>` DNS records missing or failing). The status is refreshed periodically, so the badge clears on its own a while after the DNS records are added. Treat the badge as a launch blocker for email. The CNAME records the sending domain needs are listed in the admin at `/site/<site>/admin/site/email_advanced` (host, data and a Valid column): read them there, then check those hosts in DNS. *Confirmed by Pixfizz, 2026-11-24.*

**Blockers:** Payment gateway credentials, shipping rate structure, tax registration info.

### Phase 4: Production Setup

- Verify artwork generation for each product template
- Test production file output and confirm format matches lab/production requirements
- Confirm OrderHub job creation per product type
- Validate production file downloads
- Configure fulfillment template (job ticket) if sending to external lab

**Blockers:** Production specs from the lab or print supplier. Must know file format, colour profile, bleed/trim requirements per product before this phase can complete.

### Phase 5: Launch Readiness

- Place internal test orders across all product types, at least one per fulfillment route
- Run the launch test against Launch Core (§ How an Onboarding Runs). Whoever built the site does not grade it, and a check that only confirms pages return HTTP 200 is not a launch test
- Validate full order lifecycle end-to-end (order → payment → production → fulfillment)
- Confirm payment capture and production routing
- Verify all email notifications fire correctly
- Content completeness check — all products and pages have descriptions (see Content Completeness section below)
- Launch check for empty collections and unpriced products (see Launch Check: Empty Collections and Unpriced Products below)
- SEO setup — redirects configured if migrating from an existing site (see SEO Migration section below)
- Soft launch (restricted access or internal only)
- Fix any issues found in soft launch
- Full launch

**Do not skip internal test orders.** Issues found here are far cheaper than issues found by live customers.

---

## Full Pixfizz (Custom) — Onboarding Phases

Custom template builds follow the same phase structure as Shopper but with additional time and scope in Phase 1.

### Phase 1: Store Design & Build

_Significantly longer than Shopper Phase 1. Requires design approval cycles._

- Design review and approval (wireframes, mockups, or reference sites)
- Custom template development (layouts, snippets, CSS, navigation)
- Homepage and key page builds
- Responsive testing across devices
- Custom admin configuration (if applicable)

**Blockers:** Design approval from customer. This phase cannot proceed without signed-off designs. Budget 2–4 weeks for design iteration on top of the build time.

### Phases 2–5

Same as Shopper (Product Setup, Checkout Configuration, Production Setup, Launch Readiness).

---

## Shopify + Pixfizz — Onboarding Phases

### Phase 1: Shopify Store Access

- Customer grants Pixfizz collaborator admin access
- Confirm Shopify plan and theme compatibility
- Review existing product catalog structure
- Identify which products will have personalization

### Phase 2: Pixfizz Integration Setup

- Install Pixfizz Shopify integration code (snippets, scripts, metafields)
- Generate API credentials and connect systems
- Configure webhooks for order sync
- Set up the Pixfizz subdomain on the customer's domain

### Phase 3: Product Synchronization

- Map Shopify products to Pixfizz templates via product metafields
- Configure personalization options per product
- Map variants between Shopify and Pixfizz
- Validate pricing alignment between platforms
- Test the "Personalize" button and design tool launch flow

### Phase 4: Order Flow Validation

- Validate cart integration and personalization data transfer
- Verify orders flow correctly from Shopify to Pixfizz on payment
- Confirm order line item data is complete for production routing
- Test the full checkout flow end-to-end

### Phase 5: Production Verification

- Place test orders through Shopify
- Confirm artwork generation and OrderHub job creation
- Validate production routing and file output for each product type

### Phase 6: Launch

- Validate full personalization and checkout UX on the live theme
- Confirm production output quality
- Enable products for public purchase

---

## Custom API Integration — Onboarding Phases

This path requires developer resources on the customer's side. Pixfizz provides the API, documentation, and support; the customer's developer builds the integration.

### Phase 1: Environment Setup

- Pixfizz environment provisioned
- Customer's subdomain configured (e.g. `design.customersite.com` → `hosting.pixfizz.com`)
- External host authorized for CORS in Pixfizz admin
- API credentials generated and shared securely
- Customer's developer reviews `61_PIXFIZZ_API.md`

### Phase 2: User Handoff Integration

- Implement the user handoff endpoint (POST `/v1/users/_uid/...`) — see `61_PIXFIZZ_API.md` § 7
- Generate the security hash server-side (never expose the shared secret to the browser)
- Call user handoff on every page load where the user is logged in, and before any Pixfizz API interaction
- Test: verify Pixfizz user is created and logged in when handoff is called

**Important:** Users created via the `_uid` handoff endpoint are classified as **external users** — they log in via the customer's platform, not directly into Pixfizz. Do not use the `_uid` endpoint to create users who need direct Pixfizz login access (e.g. admin users or OrderHub operators). Those users must be created via the standard `/v1/users` endpoint.

**Blocker:** This must work before any other integration step. If user handoff fails, nothing else will work.

### Phase 3: Product & Template Setup

- Create product templates (XML) and design templates in Pixfizz
- Configure personalization options and pricing
- Map customer's product IDs to Pixfizz product/template codes
- Test project creation via the API (POST `/v1/books.json`)

### Phase 4: Design Tool Integration

- Implement the design tool launch flow: create project → redirect to editor → handle cart callback
- Configure the `cart_target` URL to receive the completed project ID
- Test the full flow: launch editor → personalize → add to cart on customer's platform
- Test re-editing: reopen a saved project in the editor

### Phase 5: Order & Fulfillment Integration

- Implement order creation via the API (POST `/v1/admin/orders/_external/...`) or
  configure webhook-based order sync
- Test: place an order on the customer's platform → verify it appears in Pixfizz → verify artwork generation → verify production file output
- Configure fulfillment template if needed

### Phase 6: Launch

- End-to-end test of the full flow: browse → personalize → cart → checkout → order → production
- Validate production output quality
- Go live

**Note:** Custom API integrations typically take longer than Shopper or Shopify paths because of the development work on the customer's side. Budget 4–8 weeks depending on the customer's developer availability and platform complexity.

---

## Marketplace (Etsy, etc.) — Onboarding Phases

Marketplace integrations are the simplest from a storefront perspective — the marketplace handles the customer-facing side. Pixfizz handles personalization and production.

### Phase 1: Workflow Design

- Define how customers will submit personalization requests (e.g. upload photos via Etsy message, use a linked Pixfizz design tool page, provide details in order notes)
- Decide whether the design tool will be linked from marketplace listings or managed via a separate Pixfizz page
- Set up the Pixfizz environment and product templates
- **Etsy integration is enabled per site by the Pixfizz core developer.** No site-owner setting for it has been seen: ask Pixfizz to enable it for the site before planning the order workflow. *Observed in a release commit (a site added to the list of Etsy-enabled websites), 2026-10-17, and stated by support, 2026-10-20; not stated as a rule by the developer.*

### Phase 2: Product & Template Setup

- Create product templates matching the marketplace listings
- Configure personalization options
- Set up pricing (the marketplace handles payment; Pixfizz pricing is for internal cost tracking and production routing)

### Phase 3: Order Workflow Setup

- Define how marketplace orders enter Pixfizz:
  - **Manual entry:** operator creates orders in Pixfizz admin from marketplace notifications
  - **CSV import:** batch import orders from marketplace export files
  - **API automation:** use the external order API to push marketplace orders into Pixfizz programmatically (requires development)
- Configure production routing and fulfillment

**How the built-in Etsy integration presents orders** (platform-level; *read on an Etsy-enabled client site's admin and storefront, 2026-10-28*, unless marked):
- An Etsy order arrives as a cart. Its orderlines carry SKU `<Etsy listing id>:<product code>` and the options `Personalization` and `etsy_transaction_id`; the cart carries `cart.custom.etsy_receipt_id`. The admin abandoned-cart page shows "Etsy Receipt ID" and "Etsy Cart Link".
- The cart link is `https://<host>/custom/etsy/order/<cart id>`. It signs the browser in as the cart's user and lands on `/site/cart`; an admin session in that browser is replaced (*stated on a client call, 2026-10-07, consistent with tests*). Open it in a private window when testing.
- Abandoned cart statuses in admin: Active, Recovered (the customer approved and the order is confirmed), Abandoned (left unfinished).
- On the Etsy-enabled site the Cart Abandoned email went out once, at cart creation ("email #1 sent at" equal to the cart's Created At), with an empty Schedule list. Whether Schedule rows add reminders for Etsy carts is not verified.
- The webhook sets an option by code: a design option with that code wins, otherwise the template option with that name (*confirmed by Pixfizz, 2026-10-09*). **Pending confirmation:** Etsy variations mapped to template options still failed in a test on 2026-10-14.
- **The order stores the Etsy variation value as its name, not a value code.** `create_order` writes the formatted value into the template option as given (for example "Cream"), while the edit page radios use value codes ("With Cream Tassel"), so no radio is checked and the option looks empty in the DOM. Fields not submitted keep their stored value on project update (the option kept "Cream" after Save). A personalize page or tool must therefore match the Etsy value to a radio by code **or** label, and a second visible option that drives the preview can contradict it (a buyer saw the default color instead of the one bought). Platform endpoint, seen on an Etsy-enabled client site. *Verified live, 2026-10-29.*
- **A later test passed (2026-10-29):** each variation whose `formatted_name` matched a template option name on the design was set on that template option (for example a style and a material choice), and the others were stored as orderline options (for example `Personalization`, a hanger choice, an agreement checkbox), next to `etsy_transaction_id`. *Verified by query on two test carts, 2026-10-29.* Not verified: that the mapped value drives the preview and the print file; check the project.
- **The order endpoint** (*verified by query, 2026-10-29*): `POST https://<site host>/custom/etsy/create_order`, HTTP Basic auth, JSON body. It answers 201 with the cart JSON (`id`, `custom.etsy_receipt_id`, orderlines with `options` and `template_options`). Body fields: `name`, `first_line`, `second_line`, `city`, `state`, `zip`, `country_iso`, `receipt_id`, `buyer_email`, `buyer_user_id`, `message_from_buyer`, and `transactions[]` with `transaction_id`, `quantity`, `listing_id`, `sku`, `price {amount, divisor, currency_code}` and `variations[] {formatted_name, formatted_value}`. `listing_id` is the design code (the Etsy listing id) and `sku` the product code; each transaction becomes one project in the one cart.
  - **Numbers must be JSON numbers:** `quantity`, `transaction_id`, `receipt_id`, `buyer_user_id`, `amount` and `divisor`. A string `quantity` answers 500 (`undefined method 'times' for "1":String`). Look up any 500 reference under Admin → Advanced → Error Query.

### Phase 4: Production Verification

- Place test orders through the marketplace workflow
- Verify artwork generation and production file output
- Test the fulfillment and shipping notification flow

### Phase 5: Launch

- Validate the full workflow end-to-end
- Update marketplace listings with personalization instructions or design tool links
- Go live

**Note:** Marketplace integrations vary significantly depending on the marketplace's API capabilities. Etsy's API supports order retrieval but not real-time webhooks for all events, so some manual steps may be required.

---

## Common Blockers by Phase

These are the most common reasons a phase stalls. Flagging them early saves weeks.

| Phase | Typical blocker |
|-------|-----------------|
| Phase 1 | Customer slow to provide logo / brand assets |
| Phase 1 | Domain/DNS access not available (IT department delays) |
| Phase 2 | Product catalog incomplete or pricing not finalized |
| Phase 2 | Customer hasn't decided on variant structure |
| Phase 3 | Payment gateway credentials missing or gateway not yet set up |
| Phase 3 | Shipping rate structure not defined |
| Phase 4 | Production specs not confirmed with lab/supplier |
| Phase 4 | Lab requires a specific file format Pixfizz doesn't output by default (confirm early) |
| Phase 5 | Customer unavailable to approve test orders |
| Phase 5 | Missing content — product descriptions, about page, terms and conditions |

### Questions to put to the customer

Every question in a customer email costs a round trip. Before including one, check that it is
a question only the customer can answer **and** that the platform can act on the answer. If
Pixfizz cannot do it, or the answer is obvious from the business, leave it out.

- **Tax:** ask for the store's rate only. Never ask which products are taxable or which rate
  applies to which product; Pixfizz cannot set tax per product.
- **Pickup:** a photo lab offers in-store pickup at its own address. Do not ask about curbside
  pickup, drive-through or similar retail-chain options. A "curbside pick-up" page on the old
  store is a legacy page to redirect, not a question for the customer.

*Confirmed by Pixfizz, 2026-10-04.*

---

## Vertical-Specific Notes

### Photo Labs

- **Kiosk mode:** If the lab needs an in-store kiosk experience, plan for this in Phase 1 — it affects storefront structure. Basic kiosk mode uses a dedicated alternate domain (separate CNAME pointing to `hosting.pixfizz.com` with SSL). The kiosk domain is registered under **Settings → General → Domain Hosting** in admin. Checklist keys to set: `kiosk-mode-enabled: TRUE`, `kiosk-mode-domain: <kiosk-domain>`, `kiosk-pay-in-store-only: TRUE` (restricts pay-in-store to kiosk sessions only). Pay-in-store auto-confirmation is configured separately in admin. If the kiosk offers products at different pricing than the web store, unpublish those collections from the public storefront or access-gate them. **See Kiosk Storefront Prerequisites below for the minimum checklist keys, the subdomain trap on captcha, and multi-terminal identification.**
- Establish whether the lab offers in-store collection (affects checkout/shipping config)
- **Film processing:** If offered, needs separate product template setup. 120 and 220 film formats have different frame counts and scan rates — set them up as separate products, not as variants of the same product.
- **Same-day collection:** Same-day or next-day collection messaging is a strong commercial differentiator — plan for it in Phase 1. A JavaScript-based time cutoff (typically after 1pm Mon–Fri) can be configured in Shopper to switch checkout messaging once the same-day window has passed. This is implemented at the snippet level.
- **OrderHub Desktop (OHD):** OHD is a single-location install only. Installing it at multiple workstations in the same location without proper single-instance setup causes order conflicts. Verify Mac compatibility against the current OHD release before recommending it.
- Photo labs often have existing customers who expect a specific workflow — discuss migration messaging

### School / Sports Photography

- Access code or class lookup flow must be planned before navigation is built (Phase 1)
- Package tiers (print bundles vs single prints) must be fully defined before Phase 2
- Seasonal campaigns mean launch timing is critical — delay past peak season has real revenue impact
- High-volume gallery management is a core requirement — plan gallery structure early

### Photo Gifting Brands

- Occasion-based navigation structure should be confirmed in Phase 1 before building nav
- Gift wrapping and delivery date options add complexity to Phase 3 — flag early
- Shopify + Pixfizz is the most common path for gifting brands

### Print-on-Demand / Trade

- Fulfillment routing is the core complexity — multiple production partners, each with different file format and delivery requirements
- Pricing formulas often need wholesale/retail logic — confirm pricing model in Phase 2
- Template auto-import may be relevant if the catalog is large

---

## Content Completeness Before Launch

Before going live, verify that all products and pages have descriptions populated. Missing descriptions are a common missed step during setup.

Missing descriptions cause:
- **Sitemap quality degradation** — blank description entries reduce the usefulness of the XML sitemap submitted to search engines
- **Product feed issues** — Google Shopping and Meta catalogue feeds require descriptions; missing ones cause feed errors or rejected products
- **Google Search Console warnings** — structured data validation flags missing or empty description fields
- **Crawler / feed generation errors** - when the built-in crawler runs (Admin > Website Crawls), products or pages with missing descriptions can throw JSON or crawl errors that interrupt `sitemap.xml` / `product-feed.json` generation. The fix is to populate the missing descriptions in admin. Seen across multiple client sites.

Add a description check to the final pre-launch validation step for all deployment paths. Setting the crawler to run automatically on a daily schedule catches newly added products with blank descriptions before they cause feed errors.

**Parent placeholder text on every child (until the parent is fixed).** Two shopper24 pages ship placeholder content to every child that does not override them:
- `/site/terms-conditions-privacy` holds six lorem-ipsum FAQ items ("Saw wherein fruitful good days...") and a "Payment:" heading, all `d-none`. Invisible, but in the HTML, so crawlers and text scans see it. Replace the whole page with `admin/checklist/custom-terms-page` set to `TRUE` and an override of `website/terms_page`.
- `/site/shipping-and-returns` renders the parent `website/shipping-returns-policy`, whose rush FAQ shows a placeholder phone number ("(605)555-5555"), visible. Override the snippet; the site phone is `{% snippet 'website/contact/support-telephone' %}`.

Launch check: scan both pages for "555-5555" and "Saw wherein". Template-level (Shopper 24). *Verified by reading source and live DOM on two child sites, 2026-10-10.*

---

## Launch Check: Empty Collections and Unpriced Products

Platform-level (Pixfizz CMS). Both checks run from the public API with no admin login.

- **A product priced at 0.00 that sits in a collection is live and free to buy.** Price it or
  take it out of the collection before launch. *Observed on a client launch, 2026-10-02.*
- **A product never added to any collection has no storefront URL**, so unpriced products that
  were never published need no action. Do not add them to a collection until they are priced
  (`16_PRODUCT_HIERARCHY.md` § Unpublishing Does Not Make a Product Unreachable).
- **Empty collections cannot be unpublished away.** A top-level collection has no verified
  unpublish flag, and an empty one renders a blank shop page with status 200
  (`16_PRODUCT_HIERARCHY.md` § Collections). The check instead:
  1. Crawl the homepage and key pages logged out and collect every `/site/shop/<path>` link.
  2. Compare them against `/v1/theme_categories.json`. Each entry carries `themes` and
     `static_products` arrays; both empty means an empty collection.
  3. Remove or repoint those links in the navigation, footer, homepage and page content.
- **Reading the whole catalog:** `/v1/products.json?per_page=500` returned every product of a
  238-product site in one call (without `per_page` it pages at 20). Each product carries
  `category`, `price` and `print_product_id` (null means a static product).
  `/v1/products/<id>/variants.json` and `/v1/products/<id>/price_forecast.json` are public too;
  a static product with a base price of 0 forecasts 0 until variants are applied, which is
  normal for roll builder products.

*Verified by query on a client site, 2026-10-02 and 2026-10-04.*

- **Every static product needs an image.** A static product line has no project, so the cart
  fly-out, order details and emails draw the product image, and a static product with an empty
  image field shows no thumbnail. Filter an "image is null" check to products with
  `print_product_id` null, or design products flood it (`20_SHOPPER_CART_RULES.md`).
  Template-level. *Verified by reading source and by query, 2026-10-10.*
- **A 200 from `<subdomain>.pixfizz.com` does not mean a store is live.** A Pixfizz subdomain
  with no live storefront answers HTTP 200 with a blank page of about 370 to 380 bytes, with no
  text and no links. An uptime check or crawler that reads only the status code reports it as
  healthy. Check for page content, and never derive a brand's store address from its subdomain
  alone: brands that sell from their own domain or from Shopify need their storefront URL
  recorded explicitly. *Observed across 146 subdomains, 2026-10-13.*

---

## SEO Migration: Sitemap and 301 Redirects

When migrating a customer from an existing website to Pixfizz, SEO continuity requires three things:

1. **URL mapping** — the customer provides a spreadsheet of their current live URLs, categorized by content type (products, pages, blog posts). Map each to the corresponding new Pixfizz URL structure.
2. **301 redirects** — configure redirects in Pixfizz using the JSON config format. The config is an **array of pairs** (array of arrays), even for a single redirect: `[["^/old-path/?$", "/new-path"]]`. Each inner pair is `[regex_pattern, destination]`. A bare single pair (`["^/old-path/?$", "/new-path"]`) **silently fails** with no error and no redirect, so always wrap pairs in the outer array. On sites that use the `/site/` prefix it is included in the pattern. This preserves Google rankings and prevents 404s for bookmarked or indexed URLs. **The regex is matched against the path including the query string**, so a rule ending in `/?$` misses `/old-path/?fbclid=...` and sends the visitor to `/site/404`. End rules in `/?(\?.*)?$` (in the JSON: `/?(\\?.*)?$`); see `50_LIQUID_REFERENCE.md` § Website Redirects. *Verified live, 2026-10-10 and 2026-10-11.*
3. **Sitemap submission** — once the new site is live, submit the new sitemap to Google Search Console. Monitor indexing for the first 2–4 weeks to catch any missed redirects.

System paths (cart, checkout, account, order-confirmation) do not need redirects — they are handled by the platform.

Redirects are entered in admin under **Advanced → Redirects**; the JSON shape is also recorded in `18_ADMIN_NAVIGATION.md` § Website Settings Worth Knowing.

Start the URL mapping exercise early in the onboarding process. It is the customer's responsibility to provide the existing URL list, but Pixfizz should prompt for it and explain why it matters.

---

## Pre-Launch Handoff Checklist

Use this checklist before declaring a site ready for launch.

- [ ] All product types have been test-ordered internally
- [ ] Every Launch Core item passed an independent launch test (not graded by the builder); anything outside Launch Core is on the Grow list, not blocking launch
- [ ] Payment capture confirmed (real test transaction, not test mode only)
- [ ] Production files generated and approved for each product type
- [ ] All email notification templates reviewed — active ones customized for customer brand
- [ ] Email delivery verified — SPF/DKIM DNS records confirmed for SendGrid deliverability, and the Default Email (From) domain shows Verified as `pxemail.<lab domain>` in SendGrid
- [ ] Captcha works on the live domain: if the site uses reCAPTCHA, every live domain (custom domain, any country domains, and the pixfizz.com subdomain if still reachable) is listed on the lab's reCAPTCHA key in Google. Register a test account and start a guest checkout on the live domain after the DNS switch. A missing domain blocks every registration and guest checkout (`21_SHOPPER_CHECKOUT_POLICY.md` § Captcha on registration and guest checkout).
- [ ] Custom domain live with SSL confirmed
- [ ] Navigation and homepage signed off by customer
- [ ] Pricing confirmed and validated against customer's agreed rate card
- [ ] Shipping rules tested with real address(es)
- [ ] All products and pages have descriptions populated
- [ ] No product priced 0.00 in any collection, and no link to an empty collection (§ Launch Check: Empty Collections and Unpriced Products)
- [ ] 301 redirects configured and tested (if migrating from existing site)
- [ ] Sitemap submitted to Google Search Console (if applicable)
- [ ] Kiosk mode tested on intended hardware (if applicable)
- [ ] Mobile experience reviewed on actual devices
- [ ] Legal pages present (terms, privacy policy, returns policy), and `/site/shipping-and-returns` carries the lab's real phone number, not the parent placeholder
- [ ] Every header, megamenu and footer link loads logged out (no 404 to a page that was never built)
- [ ] Analytics and Tag Manager IDs are the client's own: a site copied from another site keeps that site's tag until it is replaced
- [ ] `no-index` off and `/sitemap.xml` generated at go-live (every page of six audited sites still carried noindex, and most had no sitemap)
- [ ] Favicon uploaded as a site asset named exactly `favicon.png` (512x512, transparent) and the live head icon link points at it; see `50_SHOPPER_TEMPLATE_REFERENCE.md` § 9
- [ ] `footer/logo` overridden on the site; the parent's points at an asset most child sites do not hold, so an un-overridden footer shows a broken image
- [ ] Social sharing image uploaded as a site asset named exactly `og-preview-image.jpg` (1200 x 630 JPG, logo on the brand background at least, evergreen); without it every shared link shows the parent's stock camera photo. See `50_SHOPPER_TEMPLATE_REFERENCE.md` § 9. *Verified by reading source, 2026-11-06.*
- [ ] Photo prints: every prints link is `/site/prints?collection=<path>` (without `collection` the page lists nothing); the prints collection holds cut print templates only; `print_ux` = `TRUE` plus the two redirects, and no storefront `href` to `/site/product/c/<prints collection>`; the `/site/photo-prints` landing has its description, `starting_at`, `pricing`, `features` and `photo-prints*.webp` assets filled. See `50_SHOPPER_TEMPLATE_REFERENCE.md` § 25 and § 14. *Verified live and by query, 2026-11-02 and 2026-11-06.*
- [ ] Moving a finished child onto another admin: custom types, instances, redirects and holiday calendars copied (the CMS tar carries only snippets and assets), the admin's `default_fulfillment` checked and shipping services present on the products parent. See `13_TEMPLATE_BOUNDARIES.md` § Moving a Shopper Child Onto Another Admin. *Verified by query, 2026-11-06.*

---

## Email Notification Templates

Pixfizz includes 14 email templates mapped to the order lifecycle. Configured in Admin → Settings → Email Notifications. The templates are **per site and not inherited** from the Shopper parent: a new child site starts with 14 **empty** templates. "Enabled" means the Body is not empty; there is no separate switch, and a template with an empty Body never sends (confirmed by Pixfizz). From 2026-10-03 the supported set-up on a Shopper site is the **email kit** (`email-kit/*` on shopper24), which reduces each template to a one-line Subject and Body. Cart Abandoned sends nothing until its Schedule has at least one row. *Verified by query (admin and Preview on baseline), 2026-10-03.* See `32_ORDER_LIFECYCLE.md` (How notification email templates behave; The Shopper email kit). (Corrected 2026-10-06: previously said each template can be enabled or disabled individually.)

**Order lifecycle emails:**
- Order Pending
- Order Draft
- Order Confirmed
- Order Downloaded
- Order Manufactured
- Order Shipped
- Order Fulfilled
- Order Error
- Order Canceled
- Orderline Fulfilled

**Other emails:**
- Cart Abandoned
- User Signup
- Password Reset
- Sign-in Token Renewed

Review and customize all active templates before launch — default content references generic Pixfizz copy that should be replaced with the customer's brand voice.

**Check the sender domain before using a client address as From.** Pixfizz sends through SendGrid with the site's Default/Orders Email as From. If the client domain publishes DMARC `p=reject` or `quarantine` and has no SendGrid domain authentication (`s1._domainkey.<domain>` CNAME), every email is rejected or junked while the order log still says it was sent. Query `_dmarc.<domain>` TXT and `s1._domainkey.<domain>` CNAME first; if they fail, set up SendGrid domain authentication and have the client publish the CNAMEs before go-live. Platform-level. *Verified by DNS query and the order log on a client site, 2026-11-17.* Detail: `62_SHOPIFY_BUY_NOW_PERSONALIZE_LATER.md` § 13.

---

## Site Backups: Ask for the One Without Assets

For template, snippet, CSS or homepage work, request the CMS backup **without assets** (on a large site this is a few hundred KB and downloads at once). Ask for the full backup with assets only when the task needs the asset files themselves. On one client site the "with assets" download cancelled itself repeatedly once it passed about 1 GB (*seen 2026-10-26*; not verified whether the cut-off is the browser, a proxy or the platform). Asset names can be checked in admin at `/site/<site>/admin/assets?search=<name>` instead.

---

## Post-Import Checks a Tar Cannot Cover

A CMS tar imports snippets. It cannot set anything that lives outside the snippet
tree, and the failures are silent — the site looks imported and behaves like the
seed. Check these by hand after every import, on the live site:

1. **`admin/checklist/no-index` ships `TRUE` on the parent.** Any live storefront
   needs it set to `FALSE`. Nothing on the page shows it. This also applies when an
   existing custom CMS site is re-pointed to Shopper 24 as its design parent: it
   inherits `no-index` TRUE at once. Create the child override with `FALSE` straight
   after the switch (Snippets > Add Snippet, parent `admin/checklist/no-index`).
   *Verified on a customer site, 2026-11-24.*
   After the same switch, the Pixfizz connector can still refuse snippet tools ("This
   store doesn't use Shopper snippets") because it keeps the store type it saw when the
   site was verified. Ask Pixfizz support to re-verify the site in the connector.
   *Observed 2026-11-24.*
2. **The custom home page.** Load the site root and confirm the custom homepage
   renders rather than the seed one, by asserting the wrapper class the homepage
   emits is in the DOM. See 50_SHOPPER_TEMPLATE_REFERENCE.md § 14 and § 17.
3. **The navigation style.** Which `navigation/style*` renders is an admin setting
   a tar cannot read or set. Override every style the parent ships, then view-source
   the live header to confirm which one is actually rendering.
4. **`default-delivery-option`** and the other checkout preselects, if the site
   overrides them — the importer is wipe-and-replace, so a later bundle that does not
   carry the override silently reverts it to the parent value.
5. **Every value snippet's trailing whitespace**, if the bundle was generated rather
   than exported. See 01_CODE_GOVERNANCE_UPDATED.md.
6. **The Website title (Settings → General, `website[title]`).** The parent-rendered
   Terms and Shipping pages and the services heading print the company name from this
   platform setting, not from the `website/brand` snippet, so a blank or stale title
   shows there even when the brand snippet is right. *Verified by reading the Shopper 24
   parent backup and by use on client sites, 2026-11-02 and 2026-11-03.* Route:
   61_PIXFIZZ_API.md § 13h *Site settings*.
7. **Shipping service formulas.** A service whose formula is `0` is free at checkout.
   Open each service under Shipping and confirm the formula is intended. *Verified by
   query, 2026-11-03.*

**A local render verifies the file, not the site.** Rendering a snippet through a
Liquid engine and screenshotting it says nothing about a live storefront. Load the
live URL and assert the expected DOM before reporting an import as done.

## Google Account Ownership and Analytics Setup

### The ownership standard

**The customer owns every Google account. Pixfizz takes delegated administrator access. No
credentials are shared, held, or created on the customer's behalf.**

| Account | Owner | Pixfizz role |
|---|---|---|
| Tag Manager container | Customer | Administrator |
| GA4 property | Customer | Administrator |
| Search Console property | Customer | Full user |

This is not a formality. A property held under a Pixfizz login is a hostage on the way out
and a liability on the way in; a delegated admin seat is removed with one click by either
side. It is also the shape the customer-facing setup flow assumes, so anything configured by
hand today has to match it or it cannot be adopted later.

**Two working rules follow, and both are onboarding rules rather than technical ones:**

1. **Use a shared business Google account, never a staff member's personal login.** A
   personal login walks out with the person.
2. **Add the Pixfizz contact as administrator at creation time, not after.** Access latency
   is the main cause of stalled analytics onboarding — the accounts exist, nobody can get
   into them, and the phase sits open for weeks.

### The technical standard

**Set the Tag Manager container id. Leave the GA4 tag id field blank.** Both are on the Shopper custom admin page `manage/integrations` (verified by reading source, 2026-09-28). The admin menu path "Setup and Manage → Integrations" given in earlier notes is **not verified**; confirm the real click path before putting it in customer instructions. See `50_SHOPPER_TEMPLATE_REFERENCE.md` § 20.

- The direct GA4 tag path cannot carry the funnel — it delivers page views and product views
  and nothing past them.
- The dataLayer path through the container carries the full ecommerce set.
- **Both fields set is roughly 2x double counting** on product views and view-to-cart rate.
- **Google Ads conversion tracking has no Shopper preset and must go through the container
  anyway**, so a site that will ever run paid media needs the container regardless.

Verified live on a customer storefront, 2026-09-02. See `50_SHOPPER_TEMPLATE_REFERENCE.md`
for the storefront tagging implementation and `85_GA4_SERVER_SIDE_PURCHASE.md` for the
server-side purchase path.

**The trap to state on every handover:** a container on the site is only half the chain. If
the container carries no GA4 event tags for the ecommerce events, GA4 shows traffic and no
revenue. That is the first thing to check on any "analytics is connected but I see nothing"
report — see `40_PLAYBOOK_UPDATED.md`.

### What a GA4 API secret is, in customer terms

Where server-side purchase reporting is being set up, the customer is asked for a **GA4 API
secret**. Worth saying plainly, because "we need a key from your Analytics" sounds like more
than it is:

**An API secret is not a login.** It is a **write-only ingestion key scoped to one GA4 data
stream**. The customer creates it, the customer can revoke it, it cannot read their data, and
it gives access to nothing else in their Google account. It does not contradict the ownership
standard above. Verified by reading source (Measurement Protocol documentation and the
implementation), 2026-09-02.

### Writing setup steps a customer can follow

From a review of the myPixfizz GA4 setup steps (2026-09-28). They failed because they said "the URL above" and "the same secret as below", did not say which system each step happened in, and gave no clicks for the Tag Manager change.

- **Group the steps by the system they happen in**, named as a place: In Google Analytics / In your Pixfizz admin / In Google Tag Manager / Here in myPixfizz.
- **Every step gives the click path** and puts the value to paste **inside the step**, with a copy button where the medium allows.
- **Never refer to "above" or "below".** A reader who lands on one step must be able to complete it.
- Mark optional steps as optional and give a fallback ("Ask Pixfizz to do this").
- Where the system can show whether a step is done (last webhook received, a value present on the last order), show that status next to the step.

*Confirmed by Pixfizz, 2026-09-28.*

---

## Configuration Order on a New Site

Two ordering rules that produce no error at all when they are broken. Both cost a debugging
session every time they are missed, because the first test looks like a code fault when it is
a configuration fault.

### Create custom field definitions before adding any records

**This is the single most repeated failure mode in the field.**

A value written against a custom field definition that **does not exist** is **silently
dropped on save**. There is no error in admin, no error in the log, and nothing on the
storefront to say a value was discarded. The field simply reads empty next time, and the
build that consumes it behaves as though the customer never filled it in.

So on any new site, in this order:

1. Import or create the **custom field definitions**, on each object that needs them.
   Site-wide import: `https://admin.pixfizz.com/site/<site>/admin/custom_field_schemas`.
2. **Only then** create or edit the records that carry values in those fields.

Two things that make this worse than it sounds:

- **Definitions do not inherit.** A child site needs its own definitions even where the
  parent has them.
- **The definition archive carries no object type**, so the object the fields land on is
  decided by where in admin the import is run — see `18_ADMIN_NAVIGATION.md`. Importing at
  the wrong screen produces definitions that exist and are still not the ones the code reads.

Verified by reading source (archive contents and a field-by-field audit against the parent
template, 2026-09-09). Field inventories per object are in `51_CUSTOM_FIELDS_REFERENCE.md`.

### Create Order custom field definitions for every cart field

Any feature that writes `cart[custom][x]` and expects it on the order (kiosk associate tip, terminal capture `order_source`, `kiosk_mode`, GA4 `ga_client_id` / `ga_session_id`) needs an **Order** custom field definition (text, Public) on the site, created before go-live. Admin has no Cart object type, so a checkout re-render proves nothing: test with a placed order. See `20_SHOPPER_CART_RULES.md`. *Verified by reading admin on a client site, 2026-10-02.*

### Custom design tool install order

Installing a custom design tool on a new site is **two steps**, and **getting the order
wrong produces no error** — the tool simply never appears, which sends people to the tool's
own code rather than to the site's configuration.

1. Import the **template-option custom field schema**
   (`https://admin.pixfizz.com/site/<site>/admin/custom_field_schemas`), which creates `custom_script` on the
   child site. Definitions do not inherit from the parent, so this is the step most often
   missed and the most likely cause of a tool that never renders.
2. Import the **template export** (Import Template on
   `https://admin.pixfizz.com/site/<site>/admin/print_theme/index`), which carries the tool's options, its variants and the
   mount block.

Then set prices and verify on the live URL. There is no third step: since 11 September 2026 a
tool reads its configuration from its mount argument list, not from product custom fields or
checklist keys. Full order, per-tool detail and the estate itself are in
`26_CUSTOM_DESIGN_TOOLS.md`.

---

## Kiosk Storefront Prerequisites

For a kiosk storefront, the storefront side must be configured before any in-store hardware
is worth setting up. Minimum checklist keys:

| Checklist key | Value |
|---|---|
| `kiosk-mode-enabled` | `TRUE` |
| `kiosk-mode-domain` | the **exact host** the kiosk points at |
| `kiosk-remove-captcha` | `TRUE` |
| `kiosk-pay-in-store-only` | `TRUE` where pay-in-store should be kiosk-only |

**`kiosk-remove-captcha` must be set on the kiosk subdomain specifically. It does not carry
over** from the main site — this is the one that gets missed, and the symptom is customers
being handed repeated captcha challenges at a terminal with no keyboard. On one client kiosk the key hid the checkout robot check (reCAPTCHA there) but the server still validated it and the guest form returned "Captcha invalid" (not verified why, 2026-11-18): place one real walk-in order on the kiosk host before launch. See `21_SHOPPER_CHECKOUT_POLICY.md` § Walk-in kiosk checkout.

**Terminals are distinguished by `?terminal=N` on a single kiosk domain**, not by a domain per
terminal. Kiosk mode compares the request host against the single value in `kiosk-mode-domain`,
so one host serves every terminal.

**Per-order terminal attribution is additional.** It needs the terminal checklist keys and the
terminal-capture snippet on top of the above; without them the orders arrive with no terminal
recorded. Verified by reading source (kiosk-mode helper and the checklist keys, 2026-09-08).

**The Pixfizz Kiosk desktop app is optional and comes after the storefront setup.** The Windows
app is downloaded from myPixfizz (Tools → Pixfizz Kiosk) and only works on a site with kiosk mode
enabled. It locks the terminal to the kiosk domain, allows USB image import, and adds an idle reset
(default 4 minutes, 0 turns it off), which is the only logout that does not depend on the customer
reaching the thank-you page (`18_ADMIN_NAVIGATION.md` § Pixfizz Kiosk App,
`21_SHOPPER_CHECKOUT_POLICY.md` § Kiosk Sessions). The storefront configuration above is
independent of it and must be done first. *Stated on client calls, 2026-09-22 and 2026-09-24.*

---

## Support Intake — Changed 9 September 2026

**Inbound support email now routes into the myPixfizz support system.** The previous helpdesk
stays accessible for history and for tickets already open, but **receives nothing new**.

- Raising a ticket in the myPixfizz portal and emailing the support address now arrive in the
  same place.
- **Any onboarding material, welcome email, handover pack or help page that tells a customer
  to email the old helpdesk address is now wrong.** Check the customer-facing documents used
  in Phase 5 and the pre-launch handoff before the next handover, not after a customer sends
  mail into a system nobody is reading.

Verified by reading source (the ingestion endpoint and its go-live tests, 2026-09-09). See
`90_FAQ.md` for the customer-facing wording.

---

## Custom Domain Setup

1. The client points the domain at Pixfizz hosting (a CNAME, plus the `www` or apex record as advised).
2. Check propagation with a public DNS checker.
3. Tell Pixfizz, who then request the SSL certificate.
4. Only after the certificate is issued, set the domain as primary and force SSL.

After any domain change, repoint payment-provider webhooks that carry the old domain (`21_SHOPPER_CHECKOUT_POLICY.md` § Payment Gateway Notes). *Stated on client calls, 2026-09-22 and 2026-09-24.*

## New Shopper Children: Check Before Writing (2026-11)

- **A new child can share catalog data with the old site.** A child started from an existing site showed the same product and collection ids, the same custom field definitions and shipping services "inherited from" the old domain. Editing a product there edits the live one. Before importing a custom field kit or editing products, compare definitions and product ids with the old site; if they match, treat every write as live and do not import a field kit on top. Calendars, currency format and snippets are per site. *Verified 2026-11-10.*
- **A child with no `custom_script` field definition prints tool mounts as text** and ignores hidden and hide_from_cart. Import the shopper24 site kit custom fields, then open each mount option and save it once. The product page can serve the old render for a few minutes; add a throwaway query string to check. *Verified by query, 2026-11-12.* (`51_CUSTOM_FIELDS_REFERENCE.md` § Key Notes, `custom_script`.)
- **The admin slug can differ from the name the customer uses.** The wrong slug answers 404 everywhere; confirm the slug in admin before using it.
- **Clear the To field on customer emails** when moving a site to new email templates (`18_ADMIN_NAVIGATION.md` § More Admin Screens).
- **Test the FTP login** for every fulfillment destination (`31_FULFILLMENT_ENGINE.md`).
- **Languages and currencies.** The Settings language list has no Serbian, Croatian or Bosnian, and the currency list has no Serbian dinar. Currency format settings (unit, format, precision, separators) can change how prices display, but the base currency code stays wrong for payments: confirm with Pixfizz before a go-live in a missing currency. *Verified in admin, 2026-11-11.*

## Changelog
- 2026-03-30: Created from master platform documentation export.
- 2026-04-23: Added content completeness (descriptions) pre-launch checklist item.
- 2026-04-27: Added SEO migration workflow (sitemap + 301 redirects for domain moves).
- 2026-06-26: Corrected 301 redirect config to outer-array format (bare single pair fails silently). Added crawler/feed JSON-error failure mode for missing product descriptions and daily auto-crawl note.
- 2026-05-21: Major rewrite. Added all deployment paths (Custom API, Marketplace/Etsy). Added "Preparing for Onboarding" customer preparation section. Added Full Pixfizz Custom path. Expanded phase sequences with blockers. Merged content from onboarding skill. Added pre-launch handoff checklist. Added vertical-specific notes.
- 2026-05-27: Photo Labs vertical notes: added kiosk mode setup procedure (CNAME, checklist keys, pay-in-store config), OHD single-location install rule, film 120/220 as separate products, same-day JS cutoff pattern. Phase 2: added static product CSV importer note (manage/tools/product-importer). Phase 3: added SendGrid deliverability and DNS authentication note. Pre-launch checklist: added email delivery DNS check. Custom API Phase 2: added external user warning (_uid creates non-login users; OrderHub operators must use /v1/users).
- 2026-08-05: Added the custom domain and SSL sequence to Phase 1 (CNAME to hosting.pixfizz.com, register under Settings > General > Domain Hosting, up to 48 hours propagation, SSL requested manually after DNS confirms, roughly 40 minutes to issue). Confirms SSL is not auto-provisioned.
- 2026-09-09: Added Google Account Ownership and Analytics Setup — the customer owns every Google account with Pixfizz taking delegated administrator access, use a shared business account and add the Pixfizz contact at creation time, set the container id and leave the GA4 tag id blank (both set is roughly 2x double counting), Google Ads conversion tracking has no Shopper preset, and what a GA4 API secret is in customer terms. Added Configuration Order on a New Site — create custom field definitions before adding any records, because values written against a definition that does not exist are silently dropped on save, plus a cross-reference to the four-step custom design tool install order. Added Kiosk Storefront Prerequisites — the minimum checklist keys, `kiosk-remove-captcha` needing to be set on the kiosk subdomain specifically, terminals distinguished by `?terminal=N` on one domain, and per-order terminal attribution needing the terminal keys and capture snippet. Added Support Intake — Changed 9 September 2026, flagging that any material pointing customers at the old helpdesk address is now wrong.
- 2026-08-29: Added Post-Import Checks a Tar Cannot Cover — `no-index` ships `TRUE` on the parent and must be set to `FALSE` on a live store; assert the custom homepage wrapper class on the live root; confirm which navigation style actually renders because a tar cannot read or set that admin value; re-check checkout preselects after any wipe-and-replace import; and verify value-snippet trailing whitespace on generated bundles. Restated that a local render verifies the file and not the site.
- 2026-09-19: Custom design tool install order rewritten as two steps, with the third and fourth (product custom fields, checklist values) retired. Cross-referenced `26_CUSTOM_DESIGN_TOOLS.md`.
- 2026-09-24: Added "Custom Domain Setup".
- 2026-10-06: Phase 2: migrating a catalog from another platform. Phase 3: tax is store-wide, never per product. Common Blockers: Questions to put to the customer (tax, pickup). New Launch Check: Empty Collections and Unpriced Products, linked from Phase 5 and the pre-launch checklist. SEO Migration: Advanced → Redirects pointer to 18. Email Notification Templates: CORRECTED, templates are per site, not inherited, enabled means a non-empty Body, email kit, Cart Abandoned Schedule. Phase 3 and pre-launch checklist: SendGrid `pxemail.<lab domain>` authentication. Configuration Order: Order custom field definitions for every cart field.
- 2026-09-29: CORRECTED where the GTM and GA4 fields live; Setup and Manage path unverified. Added the rule for customer setup steps (system named, click path, value inside the step, never above/below). Pre-launch checklist gains favicon.png and footer/logo override. Corrected the kiosk desktop app note: now distributed from myPixfizz Tools, optional, with domain lock, USB import and idle reset.
- 2026-10-17: Content Completeness: shopper24 terms and shipping-and-returns pages ship placeholder text to children (lorem ipsum, placeholder phone) with the scan check. Launch Check: every static product needs an image; a blank 200 from a pixfizz.com subdomain is not a live store. SEO Migration: redirect regexes match the query string, end rules in `/?(\?.*)?$`. Handoff checklist: real phone on shipping-and-returns, nav and footer links load logged out, client-owned analytics IDs, noindex off and sitemap generated.
- 2026-10-22: Marketplace Phase 1: Etsy integration is enabled per site by the Pixfizz core developer (observed in a release commit and stated by support, not stated as a rule by the developer); no site-owner setting seen.
- 2026-10-29: Marketplace Phase 3: how the Etsy integration presents orders (SKU format, options, receipt id, cart link signs in as the cart user, abandoned cart statuses, one Cart Abandoned email at creation, option mapping by code; template-option variations pending). New § Site Backups: ask for the one without assets.
- 2026-11-09: Marketplace Phase 3: Etsy variations mapped to template options passed a later test (mapping by name, the rest as orderline options); new `create_order` endpoint payload and numeric-type rule. Post-Import Checks: Website title feeds the legal pages' company name; shipping formula 0 is free. Round 2: Pre-Launch Handoff Checklist: social sharing image, photo prints setup, child moved onto another admin. Marketplace: Etsy orders store the variation value name, not the code.
- 2026-11-13: New section New Shopper Children: shared catalog data with the old site, custom_script definition missing prints mounts as text, admin slug can differ, clear To on customer emails, test the FTP login, missing languages and currencies.
- 2026-11-21: Email Notification Templates: check DMARC and SendGrid DKIM before using a client domain as From. Kiosk Storefront Prerequisites: `kiosk-remove-captcha` can hide the robot check while the server still validates it, test one real walk-in order.
- 2026-11-27: Post-Import Checks: a custom CMS site re-pointed to Shopper 24 inherits `no-index` TRUE at once; the Pixfizz connector needs the site re-verified after the switch. Phase 3: unverified email domain warning badge and where the sending domain's CNAME records are listed. Pre-launch checklist: every live domain on the reCAPTCHA key.
- 2026-11-30: Definitions before values and Custom design tool install order: confirmed import screen URLs.
- 2026-12-19: New § How an Onboarding Runs: Launch Core, then Grow (fixed minimum scope and launch date set at kickoff, Grow list for the first 30 days, missing client inputs proposed not blocking, Launch Core for Shopper with migrating and Shopify variations, the six client-facing steps, client-input reminder cadence, customer list only migration for a lab moving platforms). Phase 5 and the handoff checklist: one test order per fulfillment route and an independent launch test.
