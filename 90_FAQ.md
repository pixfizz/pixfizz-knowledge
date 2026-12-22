# 90 — Frequently Asked Questions

**Authority Scope:** Customer-facing Q&A grounded in platform truth (files 10–32, 60). Covers Full Pixfizz / Shopper and Shopify + Pixfizz deployments. Not a developer reference — answers are written for store owners and operators.

_Last updated: 2026-12-21_

---

## Scope tags used in this file

- **All** — applies to every Pixfizz deployment
- **Full Pixfizz** — applies to sites using the Pixfizz storefront and checkout
- **Shopper** — applies specifically to Shopper-template sites (subset of Full Pixfizz)
- **Shopify** — applies to Shopify + Pixfizz deployments only
- **Film Labs** — applies to film processing / photo lab businesses specifically

---

## Section 1 — Getting Started & Account Basics

**Q: What is Pixfizz and how does it work?**
_Applies to: All_

Pixfizz is a personalized commerce platform for print and photo product businesses. It handles product personalization (photo books, prints, canvas, calendars, etc.) and the full journey from customization through to production and fulfillment. Depending on your setup, Pixfizz may also run your storefront and checkout, or it may work alongside an existing platform like Shopify.

---

**Q: What's the difference between Full Pixfizz and Shopify + Pixfizz?**
_Applies to: All_

In a **Full Pixfizz** deployment, Pixfizz runs everything — your storefront, checkout, product catalog, payments, and production workflow. In a **Shopify + Pixfizz** deployment, Shopify handles the storefront, catalog, checkout, and payments, while Pixfizz handles product personalization and production. The right setup depends on whether you already have a Shopify store or are starting fresh.

---

**Q: What is a guest user vs a registered user?**
_Applies to: All_

A **registered user** has created an account with login credentials and can access saved projects and order history. A **guest user** completes checkout without registering — they can receive order confirmation emails and their order is tracked, but they cannot log in or access saved projects later. Admins can merge a guest user into a registered account via the admin, which transfers their order history and projects.

---

**Q: Can a customer use the site without being logged in?**
_Applies to: All_

Yes. Pixfizz creates a temporary anonymous identity for every visitor automatically. Customers can browse, personalize products, and add to cart without logging in. If they then register or log in, their cart and any saved projects transfer to their account automatically.

---

**Q: How do I raise a support ticket, and where do I track it?**
_Applies to: All_

Support runs through the **myPixfizz portal** (`my.pixfizz.com`). Raise a ticket there, track its status, and see the full conversation thread in one place. The portal is also where you find training videos, what's new, the roadmap, and your onboarding tasks.

The previous third-party helpdesk is being retired — from **1 September 2026** the myPixfizz portal is the support channel. Tickets raised through the old system before that date are being carried across; if you have an open ticket, it will continue to be worked. Email to the support address still reaches the team either way.

**Update, 9 September 2026 — this completes the change described above.** Inbound support
email now routes **into the myPixfizz support system** rather than into the old helpdesk. The
old helpdesk stays accessible for history and for tickets already open, but **it receives
nothing new**. Emailing the support address and raising a ticket in the portal now arrive in
the same place. Any older instruction that tells you to email the previous helpdesk address
is out of date.

---

**Q: Is there regular training on new platform features?**
_Applies to: All_

Yes. Pixfizz runs a **quarterly review webinar** covering platform updates and new capabilities — the next one is **1 September 2026**. Recordings and walkthrough videos are published in the myPixfizz portal afterwards, so missing the live session is not a problem.

---

## Section 2 — Products, Templates & Collections

**Q: What's the difference between a Product Attribute, a Template, and a Design?**
_Applies to: All_

These three objects work together to define a product:

- A **Template** is the production blueprint — it defines dimensions, DPI, and how artwork is generated for manufacturing.
- A **Design** sits under a Template and is the customer's starting point when they open the editor — a pre-built layout they can personalize.
- A **Product Attribute** is the commercial side — pricing, variants, name, and description — linked to a Template.

Multiple Product Attributes can share the same Template (e.g. metal prints and acrylic prints with identical production specs but different prices).

---

**Q: Some shared templates are labelled "Not For Use". What are they?**
_Applies to: All_

That is Pixfizz's own label for older templates in the shared catalog. You can delete them from your store. If you need the same product, copy the description and price from one of your own products. *Confirmed by Pixfizz, 2026-12-21.*

---

**Q: What's the difference between a design product and a static product?**
_Applies to: All_

A **design product** is a Product Attribute linked to a Template. It requires personalization — customers go through the editor before adding to cart. A **static product** has no Template link — it's a standard item like a frame, gift voucher, or accessory that goes straight to the cart without any customization step.

---

**Q: What is a Collection and how does it relate to products?**
_Applies to: Full Pixfizz_

A Collection is how products are published to your storefront. A product does not appear in your store until it's added to at least one Collection. Collections also determine the URL structure — customers browse by collection path (e.g. `/shop/photo-books`). A product can appear in more than one Collection.

---

**Q: Why can't my customers see a product I've just set up?**
_Applies to: Full Pixfizz_

The most common reason is that the product hasn't been added to a Collection yet. Check that it's published to at least one active Collection. If it is, also check that the Collection itself is active and accessible from your storefront navigation. For Shopify deployments, check that the product metafields are correctly configured — see the Shopify section below.

---

**Q: What are Variants and Options, and what's the difference?**
_Applies to: All_

**Variants** live on Product Attributes. They're the commercial choices customers make (size, finish, material) and affect pricing. **Options** live on Templates or Designs. They're production-level choices. This split means multiple products sharing the same Template don't have to duplicate their production options.

---

**Q: Can I track inventory on my products?**
_Applies to: All_

Yes. Inventory tracking can be enabled per product at the product attribute level. Once enabled, set the current stock count in admin. Pixfizz automatically reduces stock the first time an order reaches Confirmed or Draft status. Stock is only deducted once per order. Note that out-of-stock does not automatically block purchases — the count can go negative. You can add storefront logic to show "Out of stock" messaging or hide the Add to Cart button using the `product.tracks_inventory` and `product.current_inventory` Liquid properties. See `18_ADMIN_NAVIGATION.md` for the full setup guide.

---

## Section 3 — The Design Tool & Personalisation

**Q: How do customers start personalizing a product?**
_Applies to: All_

From the storefront, customers browse to a product, select a Design (their starting point), and enter the design editor. Inside the editor they can upload images, add text, apply layouts, and preview their product. When satisfied, they add it to cart and proceed to checkout. On Shopify, this flow is triggered by a Customize or Personalize button on the product page.

---

**Q: Can I control which features appear in the editor?**
_Applies to: All_

Yes. Design Tool Configurations (found in admin under Settings > Design Tool) let you toggle 30+ individual features on or off — image rotation, crop, filters, autofill, text tools, shape buttons, and more. Different product types can use different configurations. Some configuration settings are managed by Pixfizz staff at the platform level.

---

**Q: I only want image upload available on some templates, not all of them — how do I do that?**
_Applies to: All_

A single global `editor.css` rule (or Custom CSS field) that hides image upload applies to every template using that configuration, so it can't give you per-template control on its own. Because a Design Tool Configuration is assigned per Template or per Design (not per product or category), the way to get per-template control is to create a separate configuration for the templates that should hide image upload, with its own CSS, and assign only those templates to it — leaving the rest on a configuration where upload stays visible. See "Can I control which features appear in the editor?" above and 17_DESIGN_TOOL.md § Design Tool Configurations / Editor CSS Customization.

---

**Q: Can customers save their designs and come back to them later?**
_Applies to: All_

Yes. Personalization projects are saved to the customer's account (or to their browser session if not logged in). Registered users can access saved projects by logging in. Admins can view and manage all projects in the admin under Orders > Projects.

---

**Q: What happens if a customer uploads a low-resolution image?**
_Applies to: All_

The design tool can display a resolution warning when an uploaded image is below the minimum DPI required for quality output. Whether this warning appears depends on your Design Tool Configuration. Customers can still proceed with a low-resolution image, so it's worth communicating minimum image requirements in your product descriptions or FAQs.

Relatedly, uploading **CMYK JPEGs** (for example to business-card products) can cause print-quality problems, because the design tool and previews are built around RGB/sRGB. Advise customers to upload **sRGB** images and reserve any CMYK conversion for the fulfillment transformation step.

---

**Q: Can customers upload a PDF instead of a photo?**
_Applies to: Full Pixfizz_

Yes, for a one-page PDF: it becomes an image at 300 dpi that can be cropped and goes into the project and the production file. A PDF with more than one page uses page 1 only, with no warning, so a two-sided item needs one PDF per side. *Verified by query, 2026-12-17.*

---

**Q: Customers uploading photos from an iPhone think the site has frozen. Why?**
_Applies to: All_

Uploading photos from an iPhone or iPad shows no progress indicator, so on a large upload a customer can think the site has crashed and leave. There is no workaround at the operating system level (core developer, October 2026). A warning shown before an iPhone or iPad upload was on staging in October 2026; until it is live, set expectations on upload-heavy pages. Reported on several client calls, 2026-10-05 to 2026-10-08.

---

## Section 4 — Pricing & Options

**Q: How is product pricing set up?**
_Applies to: Full Pixfizz_

Pricing is set on Product Attributes using Ruby formula expressions. Formulas can be simple fixed prices, linear (per item), tiered (volume price breaks), or page-based for multi-page products like photo books. You can also use Price Variables — named numeric values defined once in admin and referenced across multiple formulas — to make bulk pricing updates easier.

---

**Q: What are Price Variables?**
_Applies to: Full Pixfizz_

Price Variables are named numeric values you define once in admin and reference by name in pricing formulas. For example, you could define a variable called `base_rate` and use it across multiple product formulas. When you need to change the rate, you update it in one place and all products using that variable reflect the change automatically.

---

**Q: My pricing isn't displaying correctly — what should I check?**
_Applies to: Full Pixfizz_

Start with the pricing formula on the Product Attribute. Check that it uses the correct variable for the product type — `cut_print_quantity` is only valid for photo prints; all other products should use `units` or `quantity`. Check that any Price Variables referenced actually exist in admin with the right values. If tiered pricing is set up, make sure all quantity ranges are correctly defined and cover the full expected range.

---

**Q: Can I edit product prices without opening each product individually?**
_Applies to: Full Pixfizz_

Yes. Prices are editable inline directly from the product attributes list page. Click on any price field to switch to edit mode, type the new price or formula, and press Enter for simple prices or click OK for multi-line formulas. Press Esc to cancel without saving.

---

**Q: My catalogue and category pages show $0 for a product, but the product page shows the right price.**
_Applies to: Full Pixfizz_

That happens whenever a product's price lives **entirely on its variants**. Listing and
category pages have no variant selection to price against, so they render zero.

The fix is the **product-level starting-price field**, which gives the listing something to
display. Note which field to use: `From pricing`, `To pricing` and `Starting at` are **number**
fields and will render `$0` in exactly this situation. **`Custom pricing` is the only product
custom field that accepts free text for a price label** — so it is the one to use for "from
$25" or "priced per size". It is display only and does not interfere with the pricing formula.

Seen independently at two stores. Known cosmetic issue: the `Custom pricing` label renders at
a smaller font than the sibling price label. Cause not yet confirmed.

---

**Q: A customer has asked why ordering one more unit costs them less than the order below it.**
_Applies to: Full Pixfizz_

Because a **whole-order stepped tier ladder is not monotonic**, and that is inherent to the
model rather than a fault. When crossing a tier boundary re-prices **every** unit at the lower
rate, the total can fall as the order grows — 24 units at the higher rate can cost more than
25 units at the lower one.

**State it, do not fix it.** It is what a published stepped price table specifies, and most
print businesses accept it. The alternative is marginal tiering, where only the units above
each break get the lower rate. That is a different commercial model and a different formula,
so it is a decision for the business, not a correction to make quietly.

---

## Section 5 — Cart & Checkout (Full Pixfizz / Shopper)

**Q: Can customers edit their personalized product from the cart?**
_Applies to: Full Pixfizz / Shopper_

Yes, depending on your site's cart settings. If the cart edit setting is enabled, customers can re-enter the editor directly from the cart. If not, they would need to return to the product and start a new project. Photo print quantities are not editable in the cart — they are managed inside the Photo Prints UI.

---

**Q: Why is a delivery option missing at checkout?**
_Applies to: Full Pixfizz / Shopper_

If a product in the cart has shipping or pickup marked as unavailable via its custom fields (`shipping_unavailable` or `pickup_unavailable`), those delivery methods are hidden at checkout for that cart. Check the product's custom fields in admin. Film processing products also affect checkout delivery options if the film processing flag is set.

---

**Q: Can I set a different tax rate for some products, or make some products tax-exempt?**
_Applies to: Full Pixfizz_

No. Tax applies to the whole store and is set by location, not by product. Pixfizz cannot charge a different rate on individual products or exempt them. During setup we only need your store's tax rate (or your location rules).

---

**Q: How does digital-only delivery work?**
_Applies to: Full Pixfizz / Shopper_

For digital products — those with the variant version set to `digital-only` — Pixfizz bypasses shipping entirely at checkout. A system address is applied in the background and the customer sees a digital delivery state rather than shipping options. The `digital-only-delivery` admin checklist toggle must be enabled for this to activate.

---

## Section 6 — Shopify + Pixfizz

**Q: How does the Pixfizz integration work on my Shopify store?**
_Applies to: Shopify_

Pixfizz runs on a custom subdomain of your store (e.g. `create.yourstore.com`). A Pixfizz JavaScript API loads into your Shopify theme. When a customer clicks Personalize on a product page, they're taken into the Pixfizz editor. On completion, their project is linked to a Shopify cart item. When the order is paid, Shopify sends a webhook to Pixfizz, which confirms the order and triggers the production pipeline.

---

**Q: My Shopify product isn't launching the Pixfizz editor — what should I check?**
_Applies to: Shopify_

The most common causes are:
1. The `pixfizz.product_sku` metafield isn't set on the product (or on the variant if the product has Shopify variants — the variant-level SKU takes precedence).
2. The `pixfizz.integration_type` metafield is missing or set to an unrecognised value.
3. The Pixfizz JS snippet isn't included in the Shopify theme on that product page.

Check all three before raising a support ticket.

---

**Q: What integration types are available for Shopify products?**
_Applies to: Shopify_

There are four, set via the `pixfizz.integration_type` metafield:

- `editor` — launches the full Pixfizz editor. Default. Used for photo books and products requiring full customization.
- `options-to-editor` — customer selects options first (e.g. calendar start month), then enters the editor.
- `options-to-cart` — shows a live preview modal. Customer selects options and previews before adding to cart, with no full editor. Used for simpler products like notebooks.
- `photo-prints` — launches the photo prints flow. Quantity is managed inside Pixfizz, not in the Shopify cart.

---

**Q: Why isn't my Shopify order being confirmed in Pixfizz?**
_Applies to: Shopify_

This is almost always a webhook configuration issue. Shopify must be set up to send order payment webhooks to Pixfizz. Check that the webhook is active in Shopify (Settings > Notifications > Webhooks) and that the endpoint URL is pointing to your Pixfizz instance. Also verify that the shared secret configured in both systems matches.

---

**Q: Why are extra pages showing as a separate line item in my Shopify cart?**
_Applies to: Shopify_

This is expected for photo book products. Pixfizz adds extra page charges as a linked addon line item, using the product variant configured in the `pixfizz.page_addon_product` metafield. These addons are automatically linked to the parent item and scale with quantity changes. They should not display independently to the customer if the cart template is correctly filtering private line item properties (those prefixed with an underscore).

---

**Q: Can Pixfizz send fulfillment updates back to Shopify?**
_Applies to: Shopify_

Yes. When an order is fulfilled in Shopify, a second webhook can be configured to fire and mark the corresponding Pixfizz order as Shipped. This keeps order status in sync between both platforms.

---

## Section 7 — Orders & Production

**Q: What do the different order statuses mean?**
_Applies to: All_

| Status | Meaning |
|---|---|
| Pending | Order received, awaiting confirmation |
| Confirmed | Order confirmed, ready for production |
| Downloaded | Production assets downloaded by production team |
| Manufactured | Production complete |
| Shipped | Order dispatched to customer |
| Fulfilled | Fulfillment complete on the production side (production files done). An internal status, not a delivery confirmation; Order Fulfilled and Orderline Fulfilled emails are internal only, and the customer's dispatch email is Order Shipped. (Corrected 2026-10-06.) See `32_ORDER_LIFECYCLE.md` § Which notification email fires when |
| Payment Failed | Payment was not successfully captured |
| Error | An error occurred — check the order history log |
| Canceled | Order canceled |
| Refunded | Order refunded |

---

**Q: Why hasn't my order moved to Confirmed?**
_Applies to: All_

For Full Pixfizz orders, confirmation happens after payment is successfully captured. For Shopify orders, confirmation is triggered by the Shopify order paid webhook — if it isn't firing or is misconfigured, the order stays in Pending indefinitely. Check your webhook configuration and review the order's history log in admin for any error messages.

---

**Q: Where do I find production files for an order?**
_Applies to: All_

Open the order in admin and look at the individual orderlines. Each orderline has a Generated Files section with downloadable production assets. You can also use the OrderHub Desktop (OHD) application to manage and download production jobs from your queue.

---

**Q: How do I update an order's status to Shipped?**
_Applies to: Full Pixfizz_

In the order detail view in admin, you can manually update the order status. Moving it to Shipped will trigger the shipping notification email to the customer if email notifications are configured for that status transition (Settings > Email Notifications).

---

**Q: A customer says they didn't receive a confirmation email — what should I check?**
_Applies to: All_

Check that email notifications are configured and active for the relevant status (Settings > Email Notifications). Verify the customer's email address is correctly recorded on the order. Also check that your email sending domain is correctly configured and not being flagged as spam — your Pixfizz account needs a verified sender domain for reliable delivery.

---

**Q: How do I cancel an order and avoid being charged transaction fees?**
_Applies to: All_

Marking an order as "Canceled" in the admin is **not sufficient** on its own to prevent Pixfizz transaction fees. You must also email the order codes to **finance@pixfizz.com** so the finance team can process the cancellation correctly. After sending, follow up to confirm the cancellations have been processed and no charges will apply. Also check that cancelled orders are not duplicated (e.g. from a customer re-ordering after a failed attempt) — duplicate charges can occur if both remain active.

---

**Q: Why does the admin order page show options with a 0, or options the customer never chose?**
_Applies to: Full Pixfizz_

The admin order page lists every variant of the product, including number options left at 0 and options hidden from the cart. They are not ordered items. Order emails built on the email kit leave them out. See `22_OPTION_VARIANT_RENDERING.md`. *Verified by query, 2026-12-17.*

---

## Section 8 — Storefront & Site Management (Full Pixfizz / Shopper)

**Q: Where do I make changes to my homepage?**
_Applies to: Shopper_

Custom homepage content lives in the `website/homepage` snippet in the CMS. This snippet only renders when the "Custom snippet (website/homepage) for home page" checkbox is enabled in Admin > Storefront Settings. Both the snippet content and the checkbox must be active at the same time for your changes to appear.

---

**Q: How do I add a new page to my site?**
_Applies to: Shopper_

On Shopper-based sites, new pages are created by adding instances of the `pages` Custom Type in your CMS admin — not by creating standard CMS pages. Each instance needs a page path, title, and content snippet. The page path must be a URL segment that doesn't conflict with any existing CMS page.

---

**Q: How do I change the logo or site fonts?**
_Applies to: Shopper_

Logo, fonts, and most branding settings are controlled through the admin checklist system in Storefront Settings. The relevant checklist keys are `update-website-logo` for the logo and `font-body` for the body font. Set the value in the checklist and save.

---

**Q: How do I add a promotion bar to the top of my site?**
_Applies to: Shopper_

Enable the `top-promotion-bar` checklist key in Storefront Settings. Once enabled, you can configure the bar content in the associated snippet or setting.

---

**Q: Can I run my store in multiple languages?**
_Applies to: All_

Yes. Pixfizz has built-in translation support for core objects including products, designs, collections, templates, variant types/values, and template option types/values. Enable multi-language support in the Super Admin, select your languages, and then use the "Translate" link that appears on supported objects in admin. Translations are applied automatically across the storefront and design tool — Liquid properties like `{{ design.name }}` resolve to the correct language automatically. Bulk translation management is also available via export/import. See `18_ADMIN_NAVIGATION.md` for the full setup guide.

**Q: A customer wants their Life Event List (saved reminders) on a different account. How?**
_Applies to: Shopper_

Change the email address on the account that holds the list; the list stays with the account. Sharing a project with the other account does not move the list. Yearly events carry over automatically each year; one-off events do not repeat. *Confirmed by Pixfizz, 2026-11-24.*

---

## Section 9 — Common Troubleshooting

**Q: A customer says their project has disappeared — what happened?**
_Applies to: All_

Projects are stored against user accounts. If the customer was browsing anonymously and didn't log in, their project is tied to their browser session — it will be lost if they clear cookies, switch browsers, or use a different device. If they were logged in, the project should still be accessible under their account. Admins can search for projects in admin under Orders > Projects.

---

**Q: Customers are getting a confirmation email but the order still shows as Pending — is that normal?**
_Applies to: All_

It's possible — email notifications can be configured to fire at the Pending stage, so a confirmation-style email can go out before the order is fully confirmed. Check Settings > Email Notifications to see which status triggers which email. If an order stays in Pending for an extended period, investigate the payment or webhook flow.

---

**Q: A kiosk customer says they ordered, but there is no order in admin.**
_Applies to: Shopper (kiosk mode)_

Only **Confirm Order** at checkout creates an order. A customer who fills in their details and walks away has placed nothing. Their photos and design are still saved: look under **Orders → Projects** (guest carts included) and in **Abandoned Carts**, where the cart appears about an hour later. See `21_SHOPPER_CHECKOUT_POLICY.md` § Kiosk Sessions.

---

**Q: On our kiosk, the next customer sees the previous customer's cart.**
_Applies to: Shopper (kiosk mode)_

Kiosk auto-logout runs only from the thank-you page, about 10 seconds after a completed order. If anyone navigates away before that, the session and its cart carry over. The Pixfizz Kiosk app's idle reset (default 4 minutes) is the other logout; a site that sets it to 0 has none. See `21_SHOPPER_CHECKOUT_POLICY.md` § Kiosk Sessions and `18_ADMIN_NAVIGATION.md` § Pixfizz Kiosk App.

---

**Q: Sorting on my site looks wrong — items aren't appearing in the order I set.**
_Applies to: Shopper_

Sort order only works correctly when every item in a set has a value in the sort field. If some items are missing a position or order value, the result is unpredictable — those items appear in a random order. Go into admin and make sure every record in that Custom Type has a position value assigned, using a simple sequential numbering like 1, 2, 3. This is a common issue with services, FAQ items, and other Custom Type records.

---

**Q: A customer is getting an error when trying to add a product to cart — what could cause it?**
_Applies to: All_

Common causes include: the product isn't correctly published to a Collection (Full Pixfizz), the product's pricing formula has an error and can't return a valid price, required metafields are missing or incorrectly configured (Shopify), or the customer's session has a conflict with an existing project. Check the admin order logs and, if the issue persists, contact Pixfizz support with the order or error details.

---

## Section 10 — Film Lab Workflows

**Q: How does the Batch Film Uploader work?**
_Applies to: Film Labs_

The Batch Film Uploader automates the process of uploading scanned film to customer galleries via FTP. The full workflow is:

1. **Upload scans to FTP** — copy your daily scanned film folders to the designated Pixfizz FTP folder (typically `Pixfizz/Film Scans`). Pixfizz sets this up for you.
2. **Automatic sync** — Syncovery automatically moves the scanned folders every 5 minutes. When the source folder is empty, your scans have uploaded successfully.
3. **Link folders to orders** — open the order in admin (scan the QR code from the 6x4 label or the barcode on the order sheet). Find the `film_scans` custom field at the bottom of the order page. Enter the film scan folder IDs (must match FTP folder names exactly) and click Add, then Save.
4. **Mark order as Shipped** — after uploading all folders to FTP and linking them, mark the order as Shipped (or Ready for Collection). You can complete this step and step 3 at the same time.
5. **Automatic gallery creation** — after step 4, the system matches the film scan folder IDs with the FTP folders and creates Image Galleries in the customer's account. Each roll of film creates a separate gallery, named "Order code - Folder ID". There is a default 1-hour processing delay to ensure all scans finish uploading before matching begins.
6. **Customer notification** — the customer receives an email notification when their scans are available in their gallery.

Configurable options include:
- Custom notification email content (can include product recommendations)
- BCC email address for record-keeping
- Folder numbering prefix accommodation (e.g. auto-adding "0000" prefix)
- Reply-to address separate from the sending address
- Processing delay adjustment (default 1 hour)

---

## Section 11 — Silent Failures (symptom first)

Every entry in this section shares one property: **there is no error message anywhere**, on
either side. Something looks saved, or looks configured, and does nothing. They are listed
symptom first, because in every one of these the symptom points somewhere other than the
cause. One line of cause, then where the detail lives.

| Symptom | Cause | Detail in |
|---|---|---|
| A custom field value vanishes on save. It looks accepted, and the field is empty next time you open it | **No definition exists for that field.** A value written against a definition that does not exist is discarded on save | `51_CUSTOM_FIELDS_REFERENCE.md`, `80_ONBOARDING.md` |
| A custom design tool never appears on the product page | The `custom_script` **definition does not exist on the child site** (definitions do not inherit), or the install steps were done in the wrong order | `51_CUSTOM_FIELDS_REFERENCE.md` |
| Add to Cart does nothing, no error, no network request | A **required upload option behind a trigger** on a branch the shopper did not select. It stays permanently invalid and the browser refuses to submit | `40_PLAYBOOK_UPDATED.md`, `22_OPTION_VARIANT_RENDERING.md` |
| A checklist flag never fires, though the value reads correctly in admin | A **trailing newline in the snippet body** (`capture` does not trim, so the comparison never matches), or the snippet was **created on the child instead of the parent with Allow Override** | `01_CODE_GOVERNANCE_UPDATED.md` |
| A net-new snippet pasted into a child site appears to save, then resolves blank forever | A child can only **override** a snippet that already exists on the parent. It cannot create one | `01_CODE_GOVERNANCE_UPDATED.md` |
| A design tool writes a value and the write no-ops | **`read_only` is set on the option** the tool writes to | `51_CUSTOM_FIELDS_REFERENCE.md` |
| A per-product setting is ignored and every product behaves the same | The tool has **no `product` in Liquid scope** at that point and has fallen back to the site-level checklist value | `51_CUSTOM_FIELDS_REFERENCE.md`, `50_SHOPPER_TEMPLATE_REFERENCE.md` |
| Navigation links work from the homepage and 404 between sibling pages | A **relative `href`**. It resolves against whatever path the visitor is currently on | `50_SHOPPER_TEMPLATE_REFERENCE.md` |
| `+$0.00` renders against option values that are supposed to be free | **`value.price` exports blank, not zero**, so the template prints a zero adjustment | `22_OPTION_VARIANT_RENDERING.md` |
| A nav or filter change opens the wrong instance of a tool or modal | A **modal reparented to `<body>`** survives the AJAX re-render, so the old instance is still in the DOM and still bound | `40_PLAYBOOK_UPDATED.md`, `01_CODE_GOVERNANCE_UPDATED.md` |
| A corrected archive is re-imported and the site now has two of everything | **Re-import creates a suffixed duplicate, it does not update.** The suffix lands on the code as well as the name | `01_CODE_GOVERNANCE_UPDATED.md`, `51_CUSTOM_FIELDS_REFERENCE.md` |
| A regex written against a template export matches nothing at all | **Export attribute order is alphabetical**, not the order the attributes were authored in | `19_XML_TEMPLATE_REFERENCE.md` |
| An outsourced print-on-demand line invoices at zero | **Product or variant code mismatch** against the parent lab's site. A mismatch inserts a zero price rather than rejecting the order | `45_ORDERHUB.md` |
| The editor opens in the wrong language, though the language is enabled | **Editor-namespace translations are absent on the site.** Enabling a language does not create them | `18_ADMIN_NAVIGATION.md` |
| An option brought in with a template export never appears on the website (a custom tool never mounts), but shows in kiosk mode | The source site's option custom keys have **no definition on this site**, so they were stored as the string `"false"` and `kiosk_mode_only` reads as true | `22_OPTION_VARIANT_RENDERING.md` |
| A template import fails, and the retry gives every code a `-1` suffix | **A template import is not atomic.** The failed attempt left a partial template behind; delete it before importing again | `16_PRODUCT_HIERARCHY.md` |
| A generated product archive import returns to the same page and creates nothing | A **long scalar folded across lines** in the YAML | `01_CODE_GOVERNANCE_UPDATED.md` |
| A collection link opens a blank shop page with no error | The **top-level collection is empty**, and a top-level collection cannot be unpublished | `80_ONBOARDING.md`, `16_PRODUCT_HIERARCHY.md` |
| Shopify My Projects: clicking a saved project does nothing | The **Shopify page with handle `pixfizz-product-api` is missing**, so the product loader never resolves | `60_SHOPIFY_INTEGRATION.md` |

If a report matches one of these, check the cause before anything else. Every one of them has
cost at least one debugging session that started somewhere else.

---

## Section 12 — Design Templates

**Why did part of my design not print?**
A placeholder the customer never edits is left out of production on purpose: the platform treats it as something that was meant to be replaced. This only applies to an image frame marked `placeholder="true"`; a sample photo in a frame without it is real content and prints (`19_XML_TEMPLATE_REFERENCE.md`). If something must always print, it must not be a placeholder. The same rule is used deliberately to show a guide in the editor that never prints (`17_DESIGN_TOOL.md` § Show in the Editor, Never Print).

**How do I make something print that the customer never sees, like cut marks?**
Put it on a PDF layer with `visibility="fulfillment"` in the template's XML definition (`19_XML_TEMPLATE_REFERENCE.md` § PDF Layers in Practice).

**I cannot click an element because another one is on top of it.**
Assign elements to layers and switch the layer on top off under View Settings in the design tool. This only affects your editing view.

**Can the production file be mirrored for printing on the back of acrylic?**
Not by a setting. It may be possible with inline pages but there is no confirmed recipe yet; contact Pixfizz support with an example of the production file you need.

## Changelog
- 2026-09-09: Added Section 11 — Silent Failures, a symptom-first consolidation of the failure modes that produce no error on either side, each with a one-line cause and a pointer to the file carrying the detail. Added Section 4 entries for catalogue and category pages showing $0 on variant-driven pricing (with `Custom pricing` as the only product custom field accepting a free-text price label) and for a whole-order stepped tier ladder not being monotonic. Added an update to the Section 1 support entry: from 2026-09-09 inbound support email routes into the myPixfizz support system and the old helpdesk receives nothing new.
- 2026-08-14: Added Section 1 entries for the support channel (myPixfizz portal; third-party helpdesk retired 1 September 2026) and the quarterly review webinar.
- 2026-04-06: Initial version. 35 Q&As covering Getting Started, Products, Design Tool, Pricing, Cart/Checkout, Shopify, Orders, Storefront, and Troubleshooting.
- 2026-05-19: Added inventory tracking Q&A (Section 2), inline price editing Q&A (Section 4), order cancellation and transaction fees Q&A (Section 7), multi-language support Q&A (Section 8), and Batch Film Uploader workflow (new Section 10 — Film Lab Workflows).
- 2026-07-04: Added CMYK-JPEG upload caution to the image-upload Q&A (Section 3) — upload sRGB; reserve CMYK for fulfillment transformation.
- 2026-07-31: Added per-template image upload visibility Q&A (Section 3) — use a separate Design Tool Configuration per template rather than a single global editor.css rule.
- 2026-09-24: Added Section 12 Design Templates: unedited placeholders do not print, production-only layers, hiding layers while editing, mirrored output.
- 2026-09-29: Two kiosk FAQs: no order because Confirm Order was never pressed; next customer inherits the session.
- 2026-10-06: Section 5: tax cannot be set per product. Section 11: five silent failures (imported option hidden by string "false", non-atomic template import, folded scalar in a generated archive, blank empty top-level collection page, Shopify My Projects loader hang). Section 7: CORRECTED the Fulfilled status meaning (internal production status, not delivered).
- 2026-10-09: Section 3: iPhone and iPad uploads show no progress indicator.
- 2026-11-27: Section 8: moving a Life Event List to another account (change the account email; sharing a project does not move it).
- 2026-12-21: Section 2: "Not For Use" shared templates. Section 3: one-page PDF uploads work, multi-page uses page 1. Section 7: 0 and hidden options on the admin order page. Section 12: unedited placeholders are left out only when the frame is marked `placeholder="true"`.
