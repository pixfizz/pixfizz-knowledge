# 32 — Order Lifecycle & Production Pipeline

**Authority Scope:** OrderHub order lifecycle, production pipeline, fulfillment destinations, and OrderHub Desktop.

_Last updated: 2026-12-21_

---

## What is OrderHub?

OrderHub is the Workflow Layer of Pixfizz. It manages everything after a customer places an order — routing orders to production, generating artwork, delivering production assets, and tracking fulfillment.

Handles orders regardless of origin: online storefront, Shopify, kiosk, in-store counter, or external platform via API.

---

## Order Lifecycle Statuses

Every order moves through defined statuses:

1. **Pending** — order received, awaiting confirmation
2. **Draft** — order saved but not yet finalized
3. **Confirmed** — order confirmed, ready for production
4. **Downloaded** — production assets downloaded
5. **Manufactured** — production complete
6. **Shipped** — order dispatched to customer
7. **Fulfilled**: fulfillment complete on the production side. An internal status, not a customer delivery confirmation; the customer's dispatch message is Order Shipped (Corrected 2026-10-06: previously "order delivered and complete"; see Which notification email fires when)

Exception statuses: **Payment Failed**, **Error**, **Canceled**, **Refunded**.

**A refulfilled order picks up a lowercase letter suffix on its code.** Each fulfillment retry of
the same order appears with the order code plus a sequential letter: `EPH5-LVH51X`, then
`EPH5-LVH51Xa`, `EPH5-LVH51Xb`, `EPH5-LVH51Xc` and so on. The order itself is one order; the
suffixed codes are its repeated fulfillment attempts. Two consequences when reading logs or
production folders: a list of fulfillment entries can contain several rows that are all the same
order, and a count of entries is not a count of orders. Strip the trailing letter to group them.
Platform-level (Pixfizz CMS). *Observed in production fulfillment data by the core developer,
10 Dec 2026.*

### Pending orders do not auto-route to production

An order sitting in **Pending** does not flow to production on its own. Nothing downstream fires — no artwork generation, no fulfillment delivery, no OrderHub job — until the order is moved to **Confirmed**.

Where an order lands as Pending (manual payment methods, gateway not configured, payment awaiting capture), someone must **manually confirm it in admin** before production sees it. This is the most common cause of "the order is in Pixfizz but nothing reached the lab".

Check the Pending queue as part of daily order review on any site that accepts manual or offline payment.

### `auto_confirm_orders`: no Pending window, so check it before any test order

When the website setting `auto_confirm_orders` is on, the order history reads "Order auto-confirmed because auto_confirm_orders setting is enabled." at creation, fulfillment is queued at once, and an API (HTTP) fulfillment sends the job to the print partner within seconds. There is no Pending window in which to cancel a test. On one live site, test orders stayed Pending one morning and every order was auto-confirmed from that afternoon; a later test order reached the print partner's live system and had to be cancelled by the partner. Platform-level setting. *Verified by reading an order history, 2026-10-20.*

Rule for every live site: before placing a test order, read the status of the latest orders (or the auto-confirm setting). If orders auto-confirm, do not place it until fulfillment is switched to a test destination or auto-confirm is off for the test window.

### Gateway callback webhooks must be configured on the gateway side

Configuring a payment gateway in Pixfizz admin is only half the setup. Most
gateways will not tell Pixfizz the outcome of a payment unless a callback
webhook is registered in the gateway's own dashboard, pointing back at the
Pixfizz callback endpoint for that site.

Where that webhook is missing, the customer pays successfully and is debited,
but Pixfizz never receives the result. The order stays in **Pending** and never
routes to production. Nothing errors on the storefront, so this presents as a
Pixfizz fault when it is a gateway configuration gap.

**Diagnosing.** Search the server logs for requests to the site's gateway
callback endpoint. No requests at all means the webhook is either not set up,
or set up against the wrong URL. Test payments that debit correctly but leave
the order Pending are the same signal.

**PayU (confirmed).** In the PayU admin under **Developers > Webhooks**, create
two webhooks, one for **Payments > Successful** and one for **Payments >
Failed**. Both point at the same URL:

```
https://<site-domain>/cart/payu_money_callback
```

Treat "is the gateway-side webhook registered" as the first check on any
gateway where payments succeed but orders stay Pending, before looking at
Pixfizz configuration.

### Status codes in Liquid

In Liquid templates, `order.status` returns a **single-letter code**, not the display label. Confirmed codes:
- `P` = Pending
- `F` = Payment Failed

Write conditionals against the letter, e.g. `{% if order.status == 'P' %}`, and fetch the newest pending order with `user.orders | where: 'status', 'P' | sort: 'created_at' | reverse | first`.

**Shopify orders start in `P` and move at once.** A Shopify + Pixfizz order is always created in `P` and is then immediately moved to `C` or `W`, firing `order.status_changed`. A webhook consumer reacting to order state must listen to `order.status_changed`, not `order.created` (`60_SHOPIFY_INTEGRATION.md` § 9). *Confirmed by Pixfizz, 2026-10-21.* The labels for `C` and `W` are not yet confirmed here.

**Pay Now / payment retry.** Orders in Pending (`P`) or Payment Failed (`F`) can be re-paid using the `order_payment` form: `{% form 'order_payment', order: order %}`. This is used to surface a "Pay Now" action on the account orders page and on the empty-cart page for back-from-gateway recovery. (Form tag confirmed in use on a live site; verify the tag name against the current template before reusing.)

Each status transition can trigger an email notification (configured in admin: Settings > Email Notifications).

### Which notification email fires when

- **Order Pending** fires when the order is created in Pending, before payment is captured. It is an order-received or awaiting-payment message, never a confirmation (see the FAQ entry on confirmation emails for Pending orders in `90_FAQ.md`).
- **Order Confirmed** fires when the order reaches Confirmed. It is the customer's real confirmation, and it can carry a **BCC** address so the lab receives an internal copy.
- **A status change made by hand or by API only sends its email when asked.** The admin order status form has a send-email checkbox per status; Downloaded, Manufactured and Shipped are ticked by default, **Confirmed is not**. A lab that confirms orders by hand must tick the Confirmed email on each confirm, or the customer gets no Order Confirmed email. A status change through the API (connector `order_update`, Pending to Confirmed) and an admin Refulfill sent no Order Confirmed email either. Shipped set in admin with its box ticked sent Order Shipped within seconds, in the site's default language. *Verified live on a customer site, 2026-11-24.*
- **Order Downloaded** and **Order Manufactured** follow production-tracking statuses.
- **Order Fulfilled** and **Orderline Fulfilled** mean the production files are done, not that the order has shipped. They are for internal fulfillment use only, never customer emails (confirmed by Pixfizz, 2026-10-03); the customer's dispatch message is **Order Shipped**. **Exception: gift vouchers are issued by the Orderline Fulfilled email.** On a working gift voucher site the Super Admin orderline script is empty, and the Orderline Fulfilled template creates the code: the Body is gated on `orderline.product.category == 'Gift Vouchers'` and runs `{% promocode amount: orderline.unit_price, name: <name>, reuse_credit: true, applies_to_shipping: true, expires_in: '3 year' %}`, which creates the promo code and prints it (codes appear under Promocodes named "Gift voucher<order code>-..."). The To field is `{% if orderline.product.category == 'Gift Vouchers' %}{{ orderline.chosen_variants['recipient'].value | default: order.email }}{% endif %}`, so the email goes to the recipient when the buyer gave one; the Subject is gated the same way. The product is a static product, category exactly "Gift Vouchers", price 0, a multiple choice variant `value` priced per value and a text variant `recipient` (optional `note`). shopper24 has `email-shopper/templates/gift-voucher` with the same pattern (1 year expiry). Do not translate the product category when Liquid gates on it. So check for gift vouchers before switching Orderline Fulfilled off on a site. Platform-level (promocode tag, email template). *Verified by reading the website form and by query (promo codes list), 2026-11-19; no site found using the promocode tag in an orderline script.* (Corrected 2026-11-21: was "Gift cards are now issued through the superadmin orderline custom scripts, not through the Orderline Fulfilled email, so the legacy gift card content snippet is no reason to keep that email on".)
- **Gift voucher product display (template-level, Shopper 24).** On a static product priced only by variants the Add to Cart button shows no price ("Add to cart · " with nothing after it); the cart shows the right price. Text variants (`recipient`, `note`) are not shown in the cart summary (`20_SHOPPER_CART_RULES.md`). *Observed on two client sites, 2026-11-19.*
- **Sign-in Token Renewed** fires when a customer clicks an expired sign-in link and asks for a new one. *Confirmed by Pixfizz, 2026-10-03.*
- **Order Error** goes to the team, not the customer. An error is something the lab has to act on.
- **Checking what was sent:** the order's history in admin shows which notification emails fired for that order.
- **Recovering a template:** a notification template can be restored from its saved versions after a bad edit.
- **Photo print counts:** in the Order Confirmed email, show `orderline.cut_print_quantity` for a photo print line to give the true number of prints. `orderline.quantity` is the line quantity (`50_LIQUID_REFERENCE.md`; `31_FULFILLMENT_ENGINE.md` § jobs[]).

*Confirmed by Pixfizz on a client call, 2026-09-29. `orderline.cut_print_quantity` is verified in `50_LIQUID_REFERENCE.md`; its use in the email template is not verified. The Fulfilled meaning is reconciled with the status list above as of 2026-10-06 (confirmed by Pixfizz, 2026-10-03).*

### How notification email templates behave

Platform-level unless marked. *Verified by query on admin and in Preview on baseline, 2026-10-03, unless marked.*

- **Templates are per site and are not inherited from the Shopper parent.** A child site starts with **14 empty templates**. A parent snippet change reaches a site's emails only through snippets the template body calls at send time.
- **Enabled means the Body is not empty.** On Settings > Email Notifications the Enabled tick reflects a non-empty Body; there is no separate switch. A template whose Body is empty never sends (confirmed by Pixfizz).
- **Orderline Fulfilled is missing from the list page** but has an edit page at `/admin/site/email/email_template/orderline-fulfilled`.
- **Preview and Versions.** Each template has Preview (`.../email_template/<slug>/preview`, takes a test order code and can send a test email) and Versions. Preview runs `{% promocode %}` and creates a real code. In Preview `website.signin_tokens[token].signin_url` is blank; the token URL format is `https://<host>/v1/session?stok=<token>`.
- **The Subject field runs Liquid**, including `{% snippet %}` calls. Liquid rules for email bodies (variables per email, snippet scope, `currency` not `money`, absolute asset URLs) are in `50_LIQUID_REFERENCE.md` (Notes on Contexts, KNOWN CMS LIQUID QUIRKS).
- **Cart Abandoned sends nothing until its Schedule has at least one row** (admin help text; a test site had none). The admin form accepts several `settings_schedule[]` values in one save.
- **Writing a template by script.** The edit page `/site/<site>/admin/site/email/email_template/<slug>` is a normal Rails form: a same-origin POST from the admin tab with `authenticity_token`, `email_template[subject]`, `[to]`, `[bcc]` and `[body]` saves it, plus `_method=patch` when the template already exists (a never-saved template has no `_method` field). The Body is not in the textarea of the fetched HTML: it is embedded as `const content = "..."` for the Ace editor, so read it from there for a backup. The Cart Abandoned schedule is on the same form, `settings_schedule[]` once per row, in hours from 1 to 168. *Verified by read-back on a client site, 2026-10-24.*
- **Etsy-enabled sites:** the Cart Abandoned email was seen going out once at cart creation with an empty Schedule (`80_ONBOARDING.md` § Marketplace).
- **HTML only.** With HTML Format on, emails are sent as HTML with no plain-text alternative part (confirmed by Pixfizz).
- **Inline SVG does not render in Gmail or Outlook.** The `icons/*.svg` snippets are no use in emails; use PNG. Template-level, verified by reading source.
- **Sending domain.** CMS email goes out through SendGrid. Each lab domain is authenticated in the Pixfizz SendGrid account as `pxemail.<lab domain>` (Domain Authentication: Verified, Pending or Failed). A site's Default Email (From) must be on a domain with a Verified entry, or mail shows as unverified and risks spam. Free mailboxes (Gmail and the like) cannot be authenticated. *From a SendGrid screenshot supplied by Pixfizz, 2026-10-03.*
- **Order emails are sent From the Orders Email address.** Settings > Email Notifications has two addresses: Default Email ("Used for signup emails, password reset emails, etc.") and Orders Email ("Used for pending order email, order confirmation emails, etc."). The Order Pending preview showed From = Orders Email and changed as soon as Orders Email changed. To change the sender a customer sees on order emails, change Orders Email, not only Default Email. Neither setting sends a staff copy: use the template's BCC for that. *Verified in the admin preview, 2026-11-23.*
- **With auto confirm off, every manual order stays Pending and Order Pending is the only email at order time.** A condition on its body that limits it to bank transfer leaves cash-on-delivery or pay-in-store customers with no email at all. Send Order Pending for every order and branch inside the template on the payment method (for example `order.custom.pay_in_store`). This is about the email sent at order time; § Pending Order Email below is about later reminders for unpaid manual orders. *Verified by preview on a customer site, 2026-11-23.*

### The Shopper email kit (template-level)

From 2026-10-03 the supported way to set up CMS notification emails on a Shopper site is the **email kit**: `email-kit/*` snippets on the shopper24 parent, with each site's 14 templates reduced to one-line Subjects and Bodies that call the kit's snippets. Kit 1.0.0 was installed on shopper24 on 2026-10-03 (76 snippets, verified by hash) and all 14 templates rendered from the real snippets in Preview on baseline. The full kit (every snippet's Liquid, the per-site Subject and Body lines, settings and how to customize) is in the `email-kit/` folder of this repository, starting at `email-kit/README.md`. The older `email-shopper/*` and `email-notifications/*` snippets are listed in `52_SNIPPET_INVENTORY.md`.

**Cart reminders, kit 1.1.0** (on shopper24 2026-10-05, verified by query):

- Sends 1 to 3 are handled; kit 1.0.0 handled sends 1 and 2 only, and a third Schedule row resent send 1.
- Copy per send lives in plain-text snippets `email-kit/cart/subject-N`, `heading-N`, `preheader-N` and `email-kit/messages/cart-abandoned`, `-2`, `-3`. The token `{discount}` fills only on the send that carries the code.
- `email-kit/settings/cart-discount-reminder` picks the send that carries the code: `2` (default) or `3`. `email-kit/settings/cart-discount` sets the discount offered: `5`, `10`, `15` or `20`.
- `email-kit/settings/cart-help` = `TRUE` shows `email-kit/parts/help` on send 2: Call (store phone), Email us (store email), and one site link from `email-kit/cart/help-link-label` plus `email-kit/cart/help-link-url` (a path or a full URL). `FALSE` by default.
- `email-kit/parts/message` writes "Hi there" when the customer has no first name, instead of "Hi {first_name}".
- With defaults, a two-send site gets the same output as 1.0.0 (checked in Preview on baseline).
- On the parent's own stock templates (before the kit), the Cart Abandoned Subject held `assign` code and rendered blank.

**Kit setup notes** (platform-level, verified by query): when a child override of a parent snippet is created through the CMS snippets API, its Description is blank unless sent, so always send the parent's Description; the admin snippet create form accepts the content in the same request; content saved through the admin comes back with CRLF line endings, so compare content after normalizing line endings. API detail is in `61_PIXFIZZ_API.md`.

---

## Order Origination

Orders can enter Pixfizz through multiple paths:
- **Pixfizz storefront** — orders placed on a Full Pixfizz site
- **Shopify** — ingested via webhooks
- **External platforms** — submitted via Pixfizz API
- **Marketplaces** — from connected marketplaces (e.g. Etsy)
- **Kiosk / In-store** — orders at physical retail locations

### Kiosk Terminal Tracking

`custom.kiosk_id` is a **whitelisted custom order property** — it is preserved through checkout
and accessible on the order record in admin.

Kiosk sites can tag orders by terminal by appending `?terminal=N` to any page URL:

https://yoursite.pixfizz.com/shop?terminal=1 https://yoursite.pixfizz.com/shop?terminal=2


The terminal value is captured in the order source (`order_source` = `kiosk-N`), enabling per-terminal order routing and
reporting in OrderHub. In use on production kiosk sites (confirmed Aug 2026).

**(Corrected 2026-10-17: before 2026-10-12 nothing on the parent wrote `cart.custom.kiosk_id`.)** The terminal reached the order only as `order_source`. Since 2026-10-12 `checkout/order-source-code` also writes `kiosk_id` as the bare terminal id. The site needs an Order custom field definition `kiosk_id` (text, Public) before the value is stored. Pickup location is `cart[location_id]` (the address id), saved by the autosubmit radios in `checkout/public-list-addresses`. Template-level (Shopper 24). *Verified by reading source, 2026-10-12.*


All orders follow the same lifecycle and production pipeline regardless of origin.

---

## Production Pipeline

Once an order is confirmed, it enters the production pipeline:

1. **Order confirmation** — order finalized, payment captured
2. **Artwork generation** — Pixfizz renders personalized design into production-ready artwork (based on Template specs: DPI, dimensions, format)
3. **Fulfillment transformation** — transformations defined on Template or Design are applied (color profile conversion, bleed adjustments, etc.)
4. **Asset delivery** — production files delivered to configured fulfillment destination via FTP or HTTP
5. **Job creation** — OrderHub job created with all production details
6. **Production download** — production team downloads via OrderHub Desktop
7. **Status updates** — order progresses: Downloaded → Manufactured → Shipped → Fulfilled

---

## Custom Order & Orderline Fields via Liquid Scripts

Pixfizz supports configurable Liquid scripts (set in the Super Admin) that automatically populate custom fields on orders and orderlines at the moment an order is created from a cart. This removes the need for manual data entry on orders.

### What scripts can do

- Set **custom fields on the order** (order-level script)
- Set **custom fields on individual orderlines** (orderline-level script)

**Reading the customer inside these scripts:** use the `user` global (`user.custom.<field>`), never `order.user`, which does not exist (`50_LIQUID_REFERENCE.md`). `orderline.product.category` renders the plain category name, so `contains 'Film Processing'` is a valid film-only gate, and a snippet-type orderline custom field stores the script's output as written. *Verified by query, 2026-09-22.*

**Named orderline fields and where they surface.** The orderline script can write any named custom field defined on the Orderline object, for example `film_instructions`. The values show in the orderline's Custom Fields in admin and in the fulfillment JSON. (Corrected 2026-11-21: was "and the same mechanism is used for gift vouchers"; gift vouchers are issued by the Orderline Fulfilled email, see § Which notification email fires when.) The field definition must exist on the site first, or the value is dropped (`80_ONBOARDING.md` § Configuration Order on a New Site). *Stated on a client call, 2026-09-22. Partially verified: a test order the same day showed the fields empty, so confirm the values on a real order, in admin and in the job ticket, before relying on them in production.*

**Stamping an uploaded file's URL onto the orderline.** Inside the Orderline Custom Fields Script, loop `orderline.chosen_template_options`: `o.template_option.type == 'file_upload'` matches and `o.uploaded_file.url` resolves, so the script can write the file URL into an orderline text custom field at order creation. The keyed lookup `orderline.chosen_template_options['<option code>'].uploaded_file.url` also works; a code the template does not have returns blank without error and the order is created normally. The stamped URL is a `/fz/` URL signed for the storefront host and downloads with no session. This is the only server-readable route to an uploaded file: the API and the order webhook give file options as `db:<id>` only. The scripts are textareas on the Super Admin website form (`/site/-/superadmin/websites/website_form/<website id>`, for example `website_settings[set_orderline_custom_fields_custom_script]`). *Verified by query, 2026-10-11.*

### Script execution order

When an order is created, scripts run in this fixed sequence:

1. Auto-confirm script
2. Priority script
3. **Order-level custom field script**
4. **Orderline-level custom field script**

Custom field scripts run **after core processing**, so all standard order data (pricing, user, address, etc.) is available to the script at execution time.

### Script return format

Each script must return a **JSON dictionary**:

```json
{
  "field_name": "value",
  "another_field": "value"
}
```

Each key is a custom field name. Each value is what gets saved.

### Merge behavior

- The values generated by the script are **merged** with any existing custom fields on the order or orderline.
- Existing fields are preserved unless the script explicitly overwrites them with a new value for the same key.

### Use cases

- Automatically tagging orders with metadata (e.g. source channel, campaign)
- Storing calculated values at order time (e.g. margin, weight estimate)
- Passing data to external systems or fulfillment workflows
- Adding per-item attributes to orderlines (e.g. processing instructions, routing codes)

### Who configures this

This is an **advanced / developer feature**. Scripts are configured in the **Super Admin** — not in the per-site admin. It requires familiarity with Liquid and JSON structure. Contact Pixfizz support if unsure.

---

## Order Cancellation and Transaction Fees

When cancelling orders, marking an order as "Canceled" in the admin may not automatically prevent Pixfizz transaction fees from being applied.

### Cancellation process

1. **Collect order codes** — gather the order codes for all orders that need to be cancelled.
2. **Email finance@pixfizz.com** — send the list of order codes to the Pixfizz finance team. This ensures the cancellations are processed correctly and fees are waived.
3. **Mark as canceled in admin** — update the order status in your admin. This is for your own record-keeping, but alone it does not guarantee fee removal.
4. **Follow up** — confirm with Pixfizz that the cancellations have been processed and no charges will apply.
5. **Check for duplicates** — verify that cancelled orders are not also duplicated (e.g. from a customer re-ordering after a failed attempt). Duplicate charges can occur if both the original and replacement order remain active.

> Simply marking an order as cancelled in admin is **not sufficient** to prevent transaction fees. You must also notify finance@pixfizz.com.

---

## Fulfillment Destinations

Define where production assets are delivered. Configured in Super Admin.

### FTP Delivery
- FTP Host, User, Password
- FTP Directory
- Filename Template (using Liquid variables from order/orderline context)
- Directory Template (folder structure on FTP server)

### HTTP Delivery
- WebService URL
- Content Type (e.g. application/json)
- Parameter Name and Fixed Parameters

### Common Output Settings (both delivery types)
- Format (PDF, JPEG, etc.)
- Color Profile (sRGB, CMYK, etc.)
- Single Page Output — each page as separate file
- Multiple Cut Print Copies — generate copies for cut-print workflows

### Fulfillment Hold (Super Admin)
- Delays fulfillment after an order is confirmed. The value is in **minutes**: 5000 holds orders for 5,000 minutes, about 3.5 days. Use it when orders should not go to production straight after confirmation.
- Platform-level. *Confirmed by Pixfizz, 2026-10-06.* Not verified: whether the field is per website or per fulfillment destination.

### Filename Template
Uses Liquid-style variables to dynamically name production files. Example:
`{{ orderline.product.code }}.{{ order.code }}.{{ orderline.barcode }}_{{ page_output_name }}.{{ format }}`

---

## Order Management in Admin

### Orders List
- Order Code (PREFIX-ALPHANUMERIC pattern)
- Customer email, date, total, orderline count, status
- Filter by status, search by code/barcode, CSV export

### Order Detail
- Order ID, Code, Status, Date, Total, Paid status
- Shipping Service
- User Notes and internal Notes
- Priority flag
- Customer info (email, name, telephone, address)
- Job Ticket link
- Order History (status change log)
- Force-Refulfill option

### Orderlines
Each order has one or more orderlines (individual products). Each shows:
- Generated Files (downloadable production assets)
- Product options selected by customer
- Custom Fields
- Fulfillment Code (determines which destination receives assets)
- Status (values seen: `pdf`, `downloaded`, `printed`, `shipped`; an admin can set it by API, `61_PIXFIZZ_API.md` § 8a)

Internal order notes are capped at 255 characters (a longer API write answers 422).

**An orderline points at the live project, not a frozen copy.** Platform-level. *Verified by reading project history and by query, 2026-12-18.*
- The customer can keep editing a project after ordering, and the production files are generated from the project as it is now. A refulfill after such an edit prints the edited version. A hand fix by the lab on the project overwrites the evidence of what was ordered, so save a copy of the production file before changing anything.
- **Several orderlines can point at the same project** (the same `book_id`). An outside cart that adds the same project more than once does not fork a copy, so editing after add to cart changes every line. When a customer reports identical items on one order, check `book_id` on each orderline first (admin order read, `61_PIXFIZZ_API.md` § 8a).

### Other Admin Order Sections
- **Abandoned Carts**: carts that never became an order. A cart is flagged abandoned about an hour after it was left. Only **Confirm Order** at checkout creates an order, so a customer who stops before it appears here and not in Orders; this is a repeated pattern on kiosks (`21_SHOPPER_CHECKOUT_POLICY.md` § Kiosk Sessions). *Stated on a client call, 2026-09-24.*
- **Production Files**: production book files with project, page count, status. A project's **Generate new file** refuses while a production file exists ("A new file cannot be generated until the existing one is deleted"); for a test re-render, create a new project rather than deleting files. *Verified by query, 2026-10-19.*
  - A Pending order has no production file yet. To read one before confirming: Admin > Projects > the project (`/admin/print_books/<book id>`) > Production Files > **Generate new file** builds it in about 20 seconds, and the file link appears there. *Verified by query, 2026-11-25.*
  - **A kiosk pay-in-store order stays in status P with no production files** until it is confirmed. Setting status C (admin or the connector's order update) generated the files within a minute. When a test order from the kiosk shows no files, confirm it first. Platform-level. *Verified by test order, 2026-11-24.*
- **Projects**: saved personalization projects. Every cart item becomes a project the moment it is added, for guests as well as registered customers, so a customer's files can be recovered here even when no order exists. *Stated on a client call, 2026-09-24.*
- **Cross-Website Order Management** — Super Admin aggregates orders from all websites

---

## OrderHub Desktop (OHD)

Desktop application for photo lab operators. Runs locally, polls OrderHub for new jobs, downloads print files, and feeds them to local print controllers.

### Key Capabilities
- Continuous polling for new jobs flagged for local production
- Downloads job details and print files from OrderHub via API
- Organises files into structured folders with human-readable naming
- Generates **DPOF files** for compatible print controllers (Epson, Noritsu, etc.)
- **AI-powered upscaling** for low-resolution images
- Channel and product routing to match jobs to the correct print workflow
- Job review tools: colour correction, quantity management
- Updates job status back in OrderHub once processed

### OHD Workflow
1. OrderHub creates a production job (on order confirmation + artwork generation)
2. Assets delivered to fulfillment destination (FTP/HTTP)
3. Job appears in OHD queue
4. OHD polls, downloads job and production assets to local machine
5. Team processes job; OHD updates status (Downloaded → Manufactured)
6. Status change flows back to OrderHub, triggers next lifecycle step

### Multi-instance Behaviour
If multiple OHD instances run across workstations, job delivery is **first-come-first-served** — a job goes to only one instance. Instances can be filtered by location.

### FTP Folder Fulfillment Mode

OHD can connect directly to a local FTP folder and move fulfillment files to local lab
infrastructure — useful for labs that do not have Syncovery installed.

**Configuration:** OHD Settings → connect to FTP folder → set the folder name to the lab's
hotfolder name (e.g. "Labworks"). Do **not** name the folder "OrderHub".

**Use case:** Labworks hotfolder integration for labs without Syncovery (e.g. Diversified Prints
setup). Files are moved to the local hotfolder directly from OHD rather than being pulled via Syncovery.


### API Status Update Endpoint
```
POST /functions/v1/update-job-status
Headers: X-API-Key: <api_key>
```

> OHD is a companion tool to OrderHub — not standalone. Requires active OrderHub connection. For full operational detail see `45_ORDERHUB.md`.

---
## Rush / Urgent Order Options

The platform supports a rush/urgent order flag compatible with OrderHub file-naming conventions.
Tested and confirmed on production sites (Aug 2026) — ready for broad rollout.

- Configure via order settings in admin
- Rush orders are correctly identified by OrderHub for priority processing
- The `cart.rush_production` custom field (boolean) is set at checkout when the shopper selects rush

---
## Automatic Discounts

Pixfizz supports **automatic discounts** applied as negative line values on orders. Key behavior:

- Discounts appear as **negative values on order lines** (not as a separate discount field)
- Automatic discounts **stack with promo codes** — both can be applied to the same order
- Applied at the checkout page
- Configured in admin — no customer action required to apply them

This differs from promocode-based discounts, which require the customer to enter a code. Automatic discounts trigger without any input.

---

## Pending Order Email — Scope to Manual Payment Orders

When sending reminder emails for orders stuck in `pending` status, the trigger must be scoped to orders where the `manual_payment` custom field equals `true`.

Reason: without this condition, the email would also fire for failed credit card attempts — where the customer has likely already given up or re-ordered. A "please pay" email arriving a week after a failed card attempt creates a confusing experience.

Before sending:
1. Check `order_custom_manual_payment == true`
2. Check the customer has not placed a newer confirmed order — if they have, skip the reminder

The `manual_payment` field is a custom field set at order creation. It returns `true` for orders placed using manual payment methods (e.g. bank transfer, pay-in-store). Confirmed in a production implementation (April 2026).

---

## Print-on-Demand Parent/Child Routing

Where a child site outsources an orderline to a parent lab's OrderHub, the line is priced by
the **parent**, not by the child.

**How the price is resolved.** The parent looks the line up by **product code and variant
code against the parent lab's own site**, and takes the parent's wholesale value for it. The
price is not passed through from the child's order.

**The failure mode is silent and it is expensive.** A code that does not match anything on
the parent's site **does not reject the order — it inserts a zero price**, and that zero
flows straight into the parent's automatic wholesale invoicing. Nothing errors, the job
prints, and the parent lab bills nothing for it.

Two more properties of the routing:

- **Only the outsourced items reach the parent lab.** The whole order still goes to the
  child's own fulfilment; the parent sees just the lines routed to it.
- **The product feed carries nothing from the template**, so template-level variants cannot
  be resolved this way at all.

**A POD-specific SKU property populated from the template code was discussed and is NOT
built. Do not document it as existing.**

**Why the codes drift.** Cross-reference the semi-inheritance rule in
`16_PRODUCT_HIERARCHY.md`: once a parent lab grants a template to a child site, selecting
that template on Publish Products auto-populates the product code from the template code —
and **the auto-populated code is editable by the child admin**. Any edit there breaks the
lookup above. When a parent lab reports zero-priced wholesale lines, compare the child's
product and variant codes against the parent's before looking anywhere else.

_Stated on a client call and consistent with the semi-inheritance behaviour recorded in
16_PRODUCT_HIERARCHY.md; not independently verified by test, 2026-09-09._

---

## Stock Decrement Timing

Where a product tracks inventory, stock is decremented **the first time an order enters
Confirmed or Draft, once only**. It is not decremented again on later status transitions, and
not at cart or checkout time.

Cross-reference `16_PRODUCT_HIERARCHY.md` (inventory is tracked per product, not per variant)
and `18_ADMIN_NAVIGATION.md` § Inventory Management.

_Verified by reading source (platform documentation), 2026-09-09._

---

## Server-Side GA4 `purchase` Depends on `confirmed_at`

The server-side GA4 `purchase` event is sent **only when `confirmed_at` is present** on the
order. In practice that means it fires:

- on `order_status_changed` / `order_updated`, once the order reaches confirmed; and
- on `order_created`, only where the order arrives **already** confirmed — the pay-in-store
  and auto-confirm cases.

**A brand whose orders never reach confirmed sends nothing at all.** Counter and pickup
workflows are the classic cause: the order is taken, fulfilled and collected without anyone
moving it to Confirmed, so revenue never appears in GA4 while the storefront looks healthy.
This is the same underlying behaviour as "Pending orders do not auto-route to production"
above — the confirm step gates both.

Full detail in `85_GA4_SERVER_SIDE_PURCHASE.md`.

_Verified by reading source, 2026-09-09._

### The order webhook payload does not carry `orderlines[].product_code`

The webhook payload exposes only the numeric `product_id` on each orderline. There is no
product code.

Consequence: item-level GA4 funnels do not join — the analytics side has product codes from
the storefront and numeric ids from the webhook, with nothing to join on — and this blocks
the item-level fix rather than merely complicating it.

_Verified by query, 2026-09-09._

---

## Cart Custom Fields Promote to Order Custom Fields at Checkout

A custom field written on the cart is carried onto the order at checkout:

```
cart[custom][x]   ->   order.custom.x
```

The promoted value is then available in order management, in exports, and in email
templates — so anything a storefront or a custom tool needs to survive checkout should be
written as a cart custom field rather than held in page state or a hidden form field outside
the cart.

_Verified by reading source, 2026-09-09._

**Each field needs an Order custom field definition on the site** (Public where the storefront
writes it), created before go-live and tested with a placed order. A checkout re-render proves
nothing, because the cart stores the value freeform either way. Detail and the open question in
`20_SHOPPER_CART_RULES.md`. *Verified by reading admin on a client site, 2026-10-02.*

---

## Changelog
- 2026-03-30: Created from master platform documentation export.
- 2026-04-23: Added pending order email scoping rule for manual_payment field.
- 2026-05-19: Added Custom Order & Orderline Fields via Liquid Scripts section (from the Pixfizz documentation). Added Order Cancellation and Transaction Fees process (from the Pixfizz documentation).
- 2026-05-21: Added Automatic Discounts (negative order line values, stack with promo codes, applied at checkout).
- 2026-05-21: Expanded OrderHub Desktop (OHD) section with DPOF generation, AI upscaling, multi-instance behaviour, and API endpoint. Added cross-reference to 45_ORDERHUB.md. Source: OrderHub help modal.
- 2026-06-26: Documented order.status single-letter Liquid codes (P=Pending, F=Payment Failed) and the order_payment form for Pay Now / payment retry.
- 2026-07-25: Clarified that Pending orders do not automatically route to production and must be manually confirmed in admin before artwork generation, fulfillment delivery, or OrderHub job creation occurs.
- 2026-08-05: Documented gateway callback webhooks as a required gateway-side configuration step, covering the failure mode where payment succeeds but the order stays Pending. Added the confirmed PayU setup (two webhooks, Successful and Failed, both to `/cart/payu_money_callback`) and the log-based diagnosis.
- 2026-08-21: Added OHD FTP folder fulfillment mode.
- 2026-08-21: Added kiosk terminal tracking (custom.kiosk_id + ?terminal=N URL param).
- 2026-08-21: Added rush/urgent order options section.
- 2026-09-09: Added print-on-demand parent/child routing — the parent lab prices the outsourced line by product code and variant code against its own site, a mismatch inserts a zero price into automatic wholesale invoicing rather than rejecting the order, only outsourced items reach the parent, template-level variants cannot be resolved because the feed carries nothing from the template, and the discussed POD SKU property is not built; cross-referenced to semi-inheritance and the editable auto-populated product code in 16_PRODUCT_HIERARCHY.md. Added stock decrement timing (first entry to Confirmed or Draft, once only). Added that the server-side GA4 purchase event is sent only when `confirmed_at` is present, so brands whose orders never reach confirmed send nothing, cross-referenced to 85_GA4_SERVER_SIDE_PURCHASE.md, and that the order webhook payload carries only the numeric `product_id` and no `orderlines[].product_code`, which is what blocks item-level funnels. Added cart custom fields promoting to order custom fields at checkout (`cart[custom][x]` to `order.custom.x`).
- 2026-09-24: Scripts read the customer from the `user` global, not `order.user`; `orderline.product.category` is a usable gate.
- 2026-09-29: Which notification email fires when: Pending before payment, Confirmed with BCC, Fulfilled/Orderline Fulfilled internal only, errors to the team, order history, template versions, cut_print_quantity in the confirmation. Abandoned Carts (flagged after about an hour, only Confirm Order creates an order) and Projects (every cart item, guest included, is a recoverable project). Orderline script writes named fields that surface in admin and fulfillment JSON (partially verified).
- 2026-10-06: CORRECTED the Fulfilled status meaning (internal production status, not delivered) and reconciled it with Which notification email fires when; Order Fulfilled and Orderline Fulfilled internal only; CORRECTED the gift card note (gift cards now issue through superadmin orderline scripts). Added Sign-in Token Renewed trigger. Added How notification email templates behave (per site, not inherited, 14 empty on a child, Enabled = non-empty Body, Orderline Fulfilled edit URL, Preview and Versions, Subject runs Liquid, Cart Abandoned needs a Schedule row, HTML only, no inline SVG, SendGrid sending-domain authentication). Added The Shopper email kit, including kit 1.1.0 cart reminders. Cart custom fields promotion: each field needs an Order definition, tested with a placed order.
- 2026-10-06 (later): Added Fulfillment Hold (Super Admin), in minutes.
- 2026-10-17: Kiosk Terminal Tracking: corrected, `kiosk_id` was not written on the parent before 2026-10-12 (terminal reached the order only as `order_source` `kiosk-N`); now written by `checkout/order-source-code`, needs an Order `kiosk_id` definition; pickup location is `cart[location_id]`. Scripts: the orderline script can stamp an uploaded file's signed URL onto the orderline (the only server-readable route to the file).
- 2026-10-22: Order Lifecycle Statuses: new `auto_confirm_orders` subsection (no Pending window; check before any test order on a live site). Other Admin Order Sections: Generate new file refuses while a production file exists. Status codes in Liquid: Shopify orders start in `P` and move to `C` or `W` at once (pointer to 60 § 9).
- 2026-10-29: § How notification email templates behave: writing a template through the admin form (fields, `_method`, Body in `const content`, schedule hours 1 to 168); Etsy-site Cart Abandoned observation.
- 2026-11-19: The Shopper email kit: the full kit (92 snippets copied from the Shopper parent, setup and customizing guide) now lives in `email-kit/` in this repository.
- 2026-11-21: CORRECTED Which notification email fires when: gift vouchers are issued by the Orderline Fulfilled email (promocode tag gated on the Gift Vouchers category, To field from the recipient variant, product shape), not by Super Admin orderline scripts; gift voucher product display (no price on the button, text variants not in the cart). CORRECTED Custom Order & Orderline Fields: orderline scripts are not the gift voucher mechanism.
- 2026-11-27: Which notification email fires when: a hand or API status change sends its email only when its box is ticked (Confirmed is unticked by default). Email templates: order emails are sent From the Orders Email; with auto confirm off, send Order Pending for every order and branch on payment method. Production Files: generate a production PDF before confirming; a kiosk pay-in-store order makes no files until confirmed.
- 2026-12-11: Order Lifecycle Statuses: a refulfilled order picks up a sequential lowercase letter suffix on its code (`...Xa`, `...Xb`), so fulfillment entries are not a count of orders.
- 2026-12-21: Orderlines: status values and admin API pointer; internal notes capped at 255 characters; an orderline points at the live project (editing after ordering changes production files; several lines can share one `book_id`, check it when a customer reports identical duplicates).
