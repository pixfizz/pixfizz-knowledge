# 50 — Pixfizz Liquid Reference

**Authority Scope:** Pixfizz Liquid objects, filters, and tags.
**Source:** Compiled from https://pixfizz.notion.site/Liquid-Documentation
**Last compiled:** 2026-04-10
_Last updated: 2026-12-21_

---

# FORMS

---

## address_create

Creates a new address for the current user.

### Default behaviour

With no options, a successful submission does two things:
1. Saves the new address to the user's saved addresses.
2. Sets the new address as the selected address on the current cart.

```liquid
{% form 'address_create' %}
  <!-- address fields -->
  <button type="submit">Save address</button>
{% endform %}
```

### Options (added 2026-08-21)

| Option | Default | Effect when set to `false` |
|---|---|---|
| `assign_to_user` | `true` | The address is **not** saved to the user's saved addresses. Applied to the current cart only. Use for a one-off delivery address the shopper should not keep. |
| `assign_to_cart` | `true` | The address is **not** set as the selected address on the current cart. Saved to the address book only. Use when collecting addresses for later, not for the order in progress. |

**Only one of the two may be `false`.** The platform does not accept
`assign_to_user: false` together with `assign_to_cart: false`: an address that is attached to
neither the cart nor the address book has nowhere to go. Set one or the other, never both.

### Examples

Save to address book, do not apply to current cart:
```liquid
{% form 'address_create', assign_to_cart: false %}
  <!-- fields -->
{% endform %}
```

Apply to cart only, do not save to address book (one-off address):
```liquid
{% form 'address_create', assign_to_user: false %}
  <!-- fields -->
{% endform %}
```

> **Correction, 2026-09-19.** An earlier version of this section said the two options are
> independent and that setting both to `false` creates an orphaned address. That is wrong.
> Only one of `assign_to_user` and `assign_to_cart` can be `false`.

Signature:

```
address_create(*assign_to_user:, *assign_to_cart:)
```

*Announced 2026-08-21.* Help article: https://help.pixfizz.com/ecommerce/pixfizz-ecommerce/pixfizz-cms/liquid/forms/address_create-form-options

## Overview

Pixfizz extends [stock Liquid](https://shopify.github.io/liquid/) with Pixfizz-specific objects, filters, and tags.
Liquid is supported in: CMS pages/layouts/snippets, email templates, SMS templates, and fulfillment templates.
Most objects, filters, and tags behave the same in all rendering contexts unless otherwise specified.

---

## String Quoting Rules

Pixfizz Liquid strings are delimited by single quotes (`'...'`). There is **no escape character** for single quotes inside Liquid strings. Backslash escaping (e.g. `\'`) is not supported and will cause a Liquid syntax error.

**Consequences:**
- **Apostrophes and contractions** (`we'll`, `don't`, `it's`) cannot appear inside single-quoted Liquid strings.
- If a string contains an apostrophe, rephrase to avoid it (e.g. `we will` instead of `we'll`).
- This applies to all Liquid contexts: `{{ '...' | t: ns: '...' }}`, `{% assign x = '...' %}`, `{% capture %}` string arguments, etc.
- **CMS import silently rejects** any snippet file containing this error — the file will not appear in the CMS after import, with no error message during the import process.
- **A name or phrase that needs an apostrophe can use the typographic apostrophe (`’`, U+2019)** instead of the straight one: `{% assign card = 'Season’s Greetings' %}` sits safely inside a single-quoted string, because only the straight `'` closes it. Check the file is saved as UTF-8. Platform-level. *Not verified by a test render (2026-10-19).*

**Example — WRONG:**
```liquid
{{ 'Answer a few questions and we\'ll recommend something.' | t: ns: 'homepage' }}
```

**Example — CORRECT:**
```liquid
{{ 'Answer a few questions and we will recommend something.' | t: ns: 'homepage' }}
```

**A literal `{` directly before a tag opens an output tag.** In `"rooms":{{%- assign ... %}`, the `{{` is tokenized as the start of an output tag. Put a space after a literal `{` before any `{%` tag (common when Liquid fills a JSON block). Platform-level. *Verified live (build failure), 2026-10-14.*

---

# OBJECTS

---

## Address

Represents a user registration address, an order delivery address, or a store public location.

**Filtering:** `id`, `custom.<field-name>`
**Sorting:** `id`, `custom.<field-name>`

| Property | Description |
|---|---|
| `address.id` | Unique ID |
| `address.title` | Title |
| `address.email` | Email |
| `address.first_name` | First name |
| `address.last_name` | Last name |
| `address.company` | Company |
| `address.street` | Street |
| `address.street2` | Street line 2 |
| `address.city` | City |
| `address.region` | Region |
| `address.postcode` | Postcode |
| `address.telephone` | Telephone |
| `address.country` | Associated `Country` object |
| `address.is_public` | `true` if public/system address |
| `address.custom` | `CustomFields` object |

---

## Asset

Represents a website static asset (image or file uploaded to the CMS).

**Filtering:** `name`
**Sorting:** `name`

| Property | Description |
|---|---|
| `asset.name` | Asset name |
| `asset.url` | Asset URL path |
| `asset.description` | Asset description |

**Usage:** Access via `website.assets['filename.png']` or directly on objects that return an Asset (e.g. `product.image`, `collection.image`).
**Rendering:** Use the `asset_url` filter to generate a sized/formatted URL.

---

## Cart

Represents the current user's cart. Available globally as `cart` in the CMS.

**Filtering:** `id`, `custom.<field-name>`
**Sorting:** `created_at`, `custom.<field-name>`

| Property | Description |
|---|---|
| `cart.id` | Unique ID |
| `cart.promocode_code` | Text code of applied promocode, if any |
| `cart.total` | Total (orderlines + tax + shipping - discounts). Use `currency` filter. |
| `cart.orderlines_total` | Orderlines subtotal. Use `currency` filter. |
| `cart.orderlines_discount` | Amount discounted from orderlines. Use `currency` filter. |
| `cart.shipping_discount` | Amount discounted from shipping. Use `currency` filter. |
| `cart.discount` | Total discount (always = `orderlines_discount` + `shipping_discount`). Use `currency` filter. |
| `cart.shipping` | Shipping cost. Use `currency` filter. |
| `cart.extra_fees` | Array of active `ExtraFee` objects |
| `cart.tax` | Total tax amount. Use `currency` filter. |
| `cart.user_notes` | Customer notes (empty string if none) |
| `cart.telephone` | Buyer telephone |
| `cart.created_at` | Cart creation datetime. Use `date` filter. |
| `cart.updated_at` | Last updated datetime. Use `date` filter. |
| `cart.orderlines` | Paginated collection of `Orderline` objects (excludes child orderlines, default page size 50) |
| `cart.all_orderlines` | Paginated collection of all `Orderline` objects including children (default page size 50) |
| `cart.address` | Associated `Address` object, if any |
| `cart.shipping_option` | Associated `ShippingOption` object, if any |
| `cart.available_shipping_options` | List of all available `ShippingOption` objects |
| `cart.custom` | `CustomFields` object |

---

## ChosenOption

Represents a chosen value of a variant or template option on a specific `Orderline`.

| Property | Description |
|---|---|
| `chosen_option.key` | Key (typically the option type's code) |
| `chosen_option.value` | Value stored (option value code, or user-entered text for text options) |
| `chosen_option.variant` | `OptionType` object if this is a product variant, else `nil` |
| `chosen_option.variant_value` | `OptionValue` object if multiple choice variant, else `nil` |
| `chosen_option.template_option` | `OptionType` object if this is a template option, else `nil` |
| `chosen_option.template_option_value` | `OptionValue` object if multiple choice template option, else `nil` |
| `chosen_option.option_type` | Alias: `variant` or `template_option` depending on context |
| `chosen_option.option_value` | Alias: `variant_value` or `template_option_value` depending on context |
| `chosen_option.uploaded_image` | `Image` object if `image_upload` type, else `nil` |
| `chosen_option.uploaded_file` | `UploadedFile` object if `file_upload` type, else `nil` |

**Reading a `file_upload` option's asset.** Use `chosen_option.uploaded_file.url`
and `chosen_option.uploaded_file.filename`. The obvious alternatives do not work:
`chosen_option.value` returns the raw internal reference (`db:NNN`),
`chosen_option.asset.url` and `chosen_option.thumbnail_url` are not defined on a
chosen option, and the `preview_url` filter applies to projects, not uploads.
This matters most when rendering a cart thumbnail for a file attached by a
custom design tool.

---

## ChosenOptions

Proxy that allows access to `ChosenOption` objects on an `Orderline`. Returned by `orderline.chosen_variants` and `orderline.chosen_template_options`.

```liquid
{{ orderline.chosen_variants['foil-color'].variant_value.name }}

{% for option in orderline.chosen_template_options %}
	{{ option.template_option.name }}: {{ option.value }}
{% endfor %}
```

**Shopify IDs live in `chosen_variants`.** `shopify_product_id`, `shopify_variant_id`,
and `shopify_line_id` are accessed via `orderline.chosen_variants['<key>'].value`,
not `chosen_template_options`. See `31_FULFILLMENT_ENGINE.md` for the worked example.

| Property | Description |
|---|---|
| `chosen_options.size` | Number of chosen options |

---

## Collection

Represents a collection of design/product combinations as defined in "Manage Products → Collections". Auto-defined as `collection` on CMS URLs of form `/site/<pagename>/c/<collection-path>`.

**Filtering:** `id`, `path`, `custom.<field-name>`
**Sorting:** `path`, `custom.<field-name>`

| Property | Description |
|---|---|
| `collection.id` | Unique ID |
| `collection.path` | Collection path |
| `collection.name` | Display name |
| `collection.description` | Description |
| `collection.image` | `Asset` image |
| `collection.preview_images` | Paginated collection of `Asset` objects |
| `collection.collections` | Paginated collection of direct sub-`Collection` objects |
| `collection.design_products` | Paginated collection of published `DesignProduct` objects |
| `collection.static_products` | Paginated collection of published static `Product` objects |
| `collection.custom` | `CustomFields` object |

---

## Country

Represents a country. Exposed as `website.countries`.

**Filtering:** `id`, `code`, `code3`, `name`
**Sorting:** `code`, `code3`, `name`

| Property | Description |
|---|---|
| `country.id` | Unique ID |
| `country.name` | Country name |
| `country.code` | 2-char ISO code |
| `country.code3` | 3-char ISO code |
| `country.numeric_code` | Numeric ISO code |

---

## CustomFields

Proxy for accessing custom fields on various objects. Accessed via `.custom` on most objects.

- Custom field of type `snippet` → returns rendered snippet
- Custom field of type `asset` → returns `Asset` object
- All other types → returns string value (or `nil`)
- Custom field of type `multitext` → a list: loop it with `for`, do not `split` it. *Verified by query, 2026-12-18.* (Writing one: `61_PIXFIZZ_API.md`.)

```liquid
{{ collection.custom['product-types'] }}
{% if user.custom.is_vip == 'true' %}VIP{% endif %}
<img src="{{ page.custom.banner_image | asset_url }}" />
```

---

## CustomTypeInstance

Represents an instance of an admin-defined custom type.

**Filtering:** `id`, `custom.<field-name>`
**Sorting:** `id`, `custom.<field-name>`

| Property | Description |
|---|---|
| `custom_type_instance.id` | Unique ID |
| `custom_type_instance.custom` | `CustomFields` object |

---

## CustomTypes

Proxy object for accessing custom type instances via `website.custom_types`.

```liquid
{% for post in website.custom_types['blog_posts'] %}
	{{ post.custom.title }}
{% endfor %}
```

Returns a paginated collection of `CustomTypeInstance` objects, or `nil` if the type doesn't exist.

---

## Design

Represents a design. Auto-defined as `design` when URL query string contains `?theme=<design_id>`.

**Filtering:** `id`, `code`, `name`, `custom.<field-name>`, `template.<field-name>`
**Sorting:** `id`, `custom.<field-name>`

| Property | Description |
|---|---|
| `design.id` | Unique ID |
| `design.code` | Code |
| `design.name` | Name |
| `design.description` | Description |
| `design.image` | `Asset` image |
| `design.preview_images` | Paginated collection of `Asset` preview images |
| `design.template` | Associated `Template` object |
| `design.template_options` | Paginated collection of published top-level `OptionType` objects |
| `design.all_template_options` | Paginated collection of all `OptionType` objects (all levels, including unpublished) |
| `design.preview_page_names` | Array of page names marked as previews, in sort order |
| `design.custom` | `CustomFields` object |

---

## DesignProduct

Represents a Design + Product combination (what "Manage Products → Products" shows in admin). Note: equivalent to "Manage Products → Products" in the admin.

**Filtering:** `id`, `sku`, `design.<field-name>`, `product.<field-name>`
**Sorting:** `order`

| Property | Description |
|---|---|
| `design_product.id` | Unique ID |
| `design_product.sku` | Unique combination of design + product codes separated by `:` |
| `design_product.design` | Associated `Design` object |
| `design_product.product` | Associated `Product` object |

---

## ExtraFee

Represents an extra fee charged on an order or associated with a cart.

| Property | Description |
|---|---|
| `extra_fee.name` | Fee name |
| `extra_fee.code` | Fee code |
| `extra_fee.is_taxable` | `true` if taxable |
| `extra_fee.amount` | Fee amount. Use `currency` filter. |

---

## ExternalFile

> **DEPRECATED.** External files are deprecated. Use file_upload variant/template option instead.

| Property | Description |
|---|---|
| `external_file.url` | Download URL |
| `external_file.page_count` | Page count as provided by user (`nil` if not provided) |
| `external_file.description` | Description (`nil` if not provided) |

---

## Form

Available as `form` inside a `{% form %}` block.

| Property | Description |
|---|---|
| `form.errors` | `FormErrors` object from previous submission (`nil` if no prior submission) |
| `form.values` | `FormValues` object from previous submission (`nil` if no prior submission) |
| `form.captcha` | Renders default captcha (currently hCaptcha) |
| `form.hcaptcha` | Renders hCaptcha widget |
| `form.recaptcha` | Renders reCaptcha widget (requires superadmin setup; the key must list every live domain, or registration and guest checkout fail on the missing domain; with the keys cleared the site falls back to hCaptcha; see `21_SHOPPER_CHECKOUT_POLICY.md` § Captcha on registration and guest checkout) |

---

## FormValues

Accessible as `form.values` inside a form block. Proxy that lets you access submitted field values by parameter name.

```liquid
{% form 'address_create' %}
  <input name="address[street]" value="{{ form.values.street | escape }}" />
{% endform %}
```

---

## Gallery

Represents an image gallery.

**Filtering:** `id`, `code`, `custom.<field-name>`
**Sorting:** `id`, `created_at`, `custom.<field-name>`

| Property | Description |
|---|---|
| `gallery.id` | Unique ID |
| `gallery.name` | Name |
| `gallery.code` | Code |
| `gallery.created_at` | Creation datetime. Use `date` filter. |
| `gallery.images` | Paginated collection of `Image` objects |
| `gallery.custom` | `CustomFields` object |

---

## GeneratedFile

Represents a file generated during fulfillment. **Only available in fulfillment templates.**

| Property | Description |
|---|---|
| `generated_file.format` | `pdf` or `jpeg` |
| `generated_file.type` | `cover` or `pageN` (N = 1-based incrementing counter) |
| `generated_file.url` | Download URL |
| `generated_file.dirname` | Directory the file was fulfilled into (typically the order code) |
| `generated_file.filename` | Name of the generated file |
| `generated_file.quantity` | Always `1` except cut prints as JPGs/single-page PDFs, where it equals the user's chosen quantity |
| `generated_file.original_filename` | Original uploaded filename (cut print JPGs only) |
| `generated_file.autorotated` | `true` if image was auto-rotated to fit (cut print JPGs only) |

---

## Group

Represents a user group.

**Filtering:** `id`, `code`
**Sorting:** `id`, `created_at`, `updated_at`

| Property | Description |
|---|---|
| `group.id` | Unique ID |
| `group.name` | Name |
| `group.code` | Code |
| `group.category` | Category |
| `group.created_at` | Creation datetime. Use `date` filter. |
| `group.updated_at` | Last updated datetime. Use `date` filter. |
| `group.projects` | Paginated collection of shared `Project` objects |

---

## Image

Represents an image uploaded to Pixfizz (user-uploaded, gallery image, etc.).

**Filtering:** `id`
**Sorting:** `created_at`

| Property | Description |
|---|---|
| `image.id` | Unique ID |
| `image.filename` | Original uploaded filename |
| `image.width` | Width in pixels |
| `image.height` | Height in pixels |
| `image.url` | Full-size image URL |
| `image.created_at` | Creation datetime. Use `date` filter. |

> Use the `thumbnail_url` filter to get sized thumbnail URLs.

---

## Order

Represents a completed order. Auto-defined as `order` in email/SMS and fulfillment templates. Accessible via `user.orders` in the CMS.

**Filtering:** `id`, `code`, `status`
**Sorting:** `created_at`

**Status codes:**
- `P` = Pending, `W` = Draft, `C` = Confirmed, `F` = Payment Failed
- `D` = Downloaded, `M` = Manufactured, `S` = Shipped
- `X` = Cancelled, `E` = Error, `R` = Refunded

| Property | Description |
|---|---|
| `order.id` | Unique ID |
| `order.code` | Order code |
| `order.status` | One-letter status code |
| `order.promocode_code` | Associated promo code, if any |
| `order.total` | Order total. Use `currency` filter. |
| `order.orderlines_total` | Orderlines subtotal. Use `currency` filter. |
| `order.orderlines_discount` | Orderlines discount. Use `currency` filter. |
| `order.shipping_discount` | Shipping discount. Use `currency` filter. |
| `order.discount` | Total discount (= orderlines_discount + shipping_discount). Use `currency` filter. |
| `order.shipping` | Shipping cost. Use `currency` filter. |
| `order.extra_fees` | Array of `ExtraFee` objects |
| `order.tax` | Total tax. Use `currency` filter. |
| `order.email` | Buyer email |
| `order.telephone` | Buyer telephone |
| `order.first_name` | Buyer first name |
| `order.last_name` | Buyer last name |
| `order.payment_gateway` | Payment gateway name (`nil` if unpaid/manual) |
| `order.payment_reference` | Payment reference from gateway |
| `order.is_paid` | `true` if paid |
| `order.is_priority` | `true` if priority flag is set |
| `order.external_source` | External source name (`shopify`, `etsy`, etc.) if applicable |
| `order.external_reference` | External order reference if applicable |
| `order.created_at` | Cart session creation datetime. Use `date` filter. |
| `order.updated_at` | Last updated datetime. Use `date` filter. |
| `order.confirmed_at` | Confirmation datetime. Use `date` filter. |
| `order.manufactured_at` | Manufactured datetime. Use `date` filter. |
| `order.shipped_at` | Shipped datetime. Use `date` filter. |
| `order.shipping_method` | Shipping method name |
| `order.user_notes` | Customer notes (empty string if none) |
| `order.user` | **Does not exist.** `order.user.id` and `order.user.custom.*` render empty even when the order has a user. Inside an Order or Orderline custom fields script the order's user is the **`user` global** (`user.id`, `user.custom.<field>`). Elsewhere, buyer identity is `order.email`, `order.first_name`, `order.last_name`, `order.telephone`. *Verified by query, 2026-09-22.* |
| `order.notes` | Admin notes (internal — do not display to customers) |
| `order.address` | `Address` object |
| `order.orderlines` | Paginated collection of `Orderline` objects (excludes children, default page size 50) |
| `order.all_orderlines` | Paginated collection of all `Orderline` objects including children (default page size 50) |
| `order.custom` | `CustomFields` object |
| `order.fulfillment_code` | Fulfillment code for the order |

---

## Orderline

Represents an orderline in a cart or order. Atomic commerce unit in Pixfizz.

**Filtering:** `id`, `is_draft`

| Property | Description |
|---|---|
| `orderline.id` | Unique ID |
| `orderline.quantity` | Quantity |
| `orderline.units` | Sum of quantities of all orderlines for the same product |
| `orderline.page_count` | Page count |
| `orderline.is_draft` | `true` if draft status. The same flag is `draft` (boolean) in the API orderline, and the admin shows "(Draft)" next to the line, which is easy to miss (`61_PIXFIZZ_API.md` § Draft orderlines). *Confirmed by Pixfizz, 2026-10-22.* |
| `orderline.is_cut_print` | `true` if cut print product |
| `orderline.cut_print_quantity` | Quantity of cut prints (for non-cut-print projects, equals page count — not `0`) |
| `orderline.unit_price` | Unit price. Use `currency` filter. |
| `orderline.price` | Orderline total price. Use `currency` filter. |
| `orderline.barcode` | Barcode (only available after fulfillment) |
| `orderline.product` | Associated `Product` object |
| `orderline.design` | Associated `Design` object, if any |
| `orderline.project` | Associated user `Project`, if any |
| `orderline.chosen_variants` | `ChosenOptions` object for product variants |
| `orderline.chosen_template_options` | `ChosenOptions` object for template options |
| `orderline.fulfillment_code` | Fulfillment setting code that would be used now |
| `orderline.external_files` | List of `ExternalFile` objects (deprecated) |
| `orderline.generated_files` | List of `GeneratedFile` objects (fulfillment templates only) |
| `orderline.children` | Paginated collection of child `Orderline` objects |
| `orderline.custom` | `CustomFields` object. A key a shopper's storefront write sets (for example a cart grouping key from a custom tool) is kept only when it is declared as a **public** Order Line custom field; then `orderline.custom.<key>` renders in a `cart.orderlines` loop. *Verified on a live cart, 2026-12-17.* Public rule: `61_PIXFIZZ_API.md`. |

> `orderline.preview_url` is deprecated — use the `preview_url` filter instead.

---

## OptionType

Represents a product variant type or template option type.

**Filtering:** `id`, `code`, `name`, `type`, `custom.<field-name>`
**Sorting:** `id`, `custom.<field-name>`

**Types:** `multiple_choice`, `text`, `number`, `color`, `image_upload`, `file_upload`

| Property | Description |
|---|---|
| `option_type.id` | Unique ID |
| `option_type.type` | Type string (see types above) |
| `option_type.name` | Name |
| `option_type.code` | Code |
| `option_type.description` | Description |
| `option_type.image` | `Asset` image, if any |
| `option_type.is_required` | `true` if required |
| `option_type.is_published` | `true` if published |
| `option_type.default_value` | Default value (number/color/font types only; `nil` otherwise) |
| `option_type.placeholder` | Placeholder text (text/number types; `nil` otherwise) |
| `option_type.min_length` | Min length (text only; `nil` otherwise) |
| `option_type.max_length` | Max length (text only; `nil` otherwise) |
| `option_type.pattern` | Pattern setting (text only; `nil` otherwise) |
| `option.min` | Min value (number only; `nil` otherwise) |
| `option.max` | Max value (number only; `nil` otherwise) |
| `option.step` | Step (number only; `nil` otherwise) |
| `option_type.accept` | Accept setting (file_upload only; `nil` otherwise) |
| `option_type.crop_aspect_ratio` | Crop aspect ratio (image_upload only; `nil` otherwise) |
| `option_type.color_palette` | Associated `ColorPalette`, if any (color type only) |
| `option_type.font_palette` | Associated `FontPalette`, if any (font type only) |
| `option_type.target_element_names` | Target element names as array (text/image_upload only; `nil` otherwise) |
| `option_type.has_pricing` | `true` if this option influences price |
| `option_type.has_element_substitutions` | `true` if this option or any children trigger element substitutions |
| `option_type.trigger_value` | `OptionValue` that triggers this child option (`nil` if not a child) |
| `option_type.children` | Paginated collection of published child `OptionType` objects |
| `option_type.values` | List of published `OptionValue` objects (multiple_choice only; `nil` otherwise) |
| `option_type.all_values` | List of all (including unpublished) `OptionValue` objects (multiple_choice only) |
| `option_type.custom` | `CustomFields` object |

**One type covers two different things.** Liquid defines a single `OptionType` for both a
**product variant type** and a **template option type**. Nothing on the object distinguishes
them, so the two cannot be told apart from the template tree — you have to know which
collection you walked in from (`product.variants` versus `design.template_options`).
*Verified by reading source (this reference's own object model), 2026-09-09.*

---

## OptionValue

Represents an available value for a multiple choice variant or template option.

| Property | Description |
|---|---|
| `option_value.id` | Unique ID |
| `option_value.name` | Name |
| `option_value.code` | Code |
| `option_value.description` | Description |
| `option_value.is_default` | `true` if this is the default value |
| `option_value.is_published` | `true` if published |
| `option_value.price` | Price. Use `currency` filter. |
| `option_value.image` | `Asset` image, if any |
| `option_value.custom` | `CustomFields` object |

---

## Paginate

Represents a paginated collection. Returned by most collection properties (e.g. `user.orders`, `cart.orderlines`). Default page size is usually 20 (cart.orderlines defaults to 50).

Items on the current page can be iterated with `{% for %}`.

| Property | Description |
|---|---|
| `paginate.current_page` | Current page number (defaults to `1`) |
| `paginate.current_offset` | Offset of first item on current page |
| `paginate.total_items` | Total items in entire collection (same as `paginate.size`) |
| `paginate.total_pages` | Total available pages |
| `paginate.page_size` | Items per page |
| `paginate.first` | First item on current page |
| `paginate.last` | Last item on current page |
| `paginate.size` | Total items in collection |

**Compatible filters:** `first`, `last`, `size`, `map`, `sort`, `where`, `page`, `page_size`, `reverse`

```liquid
{% for order in user.orders %}
  {{ order.code }}
{% endfor %}

{% assign lines = cart.orderlines | page_size: 1000 %}
{% for line in lines %}
  {{ line.product.name }}
{% endfor %}
```

**Every `website.*` list is a Paginate: an exhaustive loop must set `page_size`.** `website.all_collections`, `website.collections`, `website.design_products`, `website.static_products`, `website.galleries`, `website.public_addresses` and `website.calendars` all return a Paginate with the default page size of 20 (`website.countries` is the exception, 300). A bare `{% for x in website.all_collections %}` renders page 1 only, the first 20 items alphabetically by path, with no error. Set the page size at assignment:

```liquid
{% assign all_collections = website.all_collections | page_size: 1000 %}
{% for collection in all_collections %}
  ...
{% endfor %}
```

**Symptom:** an admin dropdown, sitemap, nav builder or export that shows a plausible but alphabetically truncated list (one showed 20 of 79 collections and stopped in the letter "t"). **Diagnostic:** render `{{ all_collections.size }}` next to the control; `.size` on a Paginate is the total across all pages, so the mismatch shows at once. Platform-level. *Verified live on shopper24, 2026-09-18.*

---

## Product

Represents a product (equivalent to "Manage Products → Product Attributes" in admin). Auto-defined as `product` when URL contains `?product=<product_id>`.

**Filtering:** `id`, `code`, `name`, `category`, `custom.<field-name>`, `template.<field-name>`
**Sorting:** `id`, `custom.<field-name>`

| Property | Description |
|---|---|
| `product.id` | Unique ID |
| `product.code` | Product code |
| `product.name` | Name |
| `product.description` | Description |
| `product.category` | Category |
| `product.price` | Calculated price. Use `currency` filter. |
| `product.is_static` | `true` if static product |
| `product.is_deleted` | `true` if deleted from admin |
| `product.min_quantity` | Minimum quantity |
| `product.max_quantity` | Maximum quantity |
| `product.quantity_intervals` | Array of available quantity values, or `nil` |
| `product.tracks_inventory` | `true` if inventory tracking is enabled |
| `product.current_inventory` | Current inventory count |
| `product.image` | `Asset` image |
| `product.preview_images` | Paginated collection of `Asset` preview images |
| `product.template` | Associated `Template` object (`nil` for static products) |
| `product.variants` | Paginated collection of published top-level `OptionType` objects |
| `product.all_variants` | Paginated collection of all `OptionType` objects (all levels, including unpublished) |
| `product.custom` | `CustomFields` object |

---

## Project

Represents a user-created project (book, print set, etc.).

**Filtering:** `id`, `is_saved`, `is_ordered`, `share_code`
**Sorting:** `created_at`, `updated_at`

| Property | Description |
|---|---|
| `project.id` | Unique ID |
| `project.name` | Project name |
| `project.created_at` | Creation datetime. Use `date` filter. |
| `project.updated_at` | Last updated datetime. Use `date` filter. |
| `project.share_code` | Share code |
| `project.page_count` | Page count (excludes `count="false"` pages) |
| `project.uncounted_page_count` | Count of `count="false"` pages |
| `project.double_page_count` | Count of double (`position="left-right"`) pages |
| `project.uncounted_double_page_count` | Count of pages that are both double and uncounted |
| `project.cut_print_quantity` | Total cut prints in project (equals page count for non-cut-print projects) |
| `project.is_cut_print` | `true` if cut print project |
| `project.is_saved` | `true` if explicitly saved by user |
| `project.is_ordered` | `true` if this is a copy added to cart (does not guarantee actual order placed) |
| `project.weight` | Project weight (requires template setup; `0` if not configured) |
| `project.price` | Project price. Use `currency` filter. |
| `project.preview_page_numbers` | Array of 1-based page numbers marked with `preview="true"` |
| `project.editor_page_numbers` | Array of 1-based page numbers not marked `editor="false"` |
| `project.fulfillment_page_numbers` | Array of 1-based page numbers not marked `fulfillment="false"` |
| `project.product` | Associated `Product` object |
| `project.design` | Associated `Design` object. In the cart, `orderline.project.theme` renders empty: use `orderline.project.design.id` for the design id. *Verified by query, 2026-12-14.* |
| `project.chosen_variants` | `ChosenOptions` for product variants |
| `project.chosen_template_options` | `ChosenOptions` for template options |
| `project.images` | Array of `Image` objects for each editable image used |
| `project.custom` | `CustomFields` object |

**Preview in email (requires share code):**
```liquid
https://{{ website.hostname }}{{ orderline.project | preview_url: height: 300, share: orderline.project.share_code }}
```

---

## Request

Contains information about the current HTTP request. Available globally as `request` in the CMS only (not in email/SMS/fulfillment).

| Property | Description |
|---|---|
| `request.url` | Current URL |
| `request.base_url` | Scheme + host (with optional port) |
| `request.scheme` | `http` or `https` |
| `request.host` | Host of the request |
| `request.port` | Port |
| `request.path` | Path |
| `request.fullpath` | Path + query string |
| `request.query_string` | Query string |
| `request.params` | Proxy for query parameters. Access with `request.params.book_id` or `request.params['param-name']` |
| `request.locale` | Two-letter code of active language |

**`request.params` works in snippets and in page Liquid, and the page is not cached across query strings.** `request.params.<name>` read a URL query parameter inside a snippet rendered on the cart page and on a product page (through `product/custom-scripts`): `request.params.us_test == '1'` was true with `?us_test=1` and false without it, and both pages served the parameter-dependent output on the first request. It is also readable in a page's own Liquid. Platform-level. *Verified by test on a client site, 2026-11-17 and 2026-11-18.*

**`slice` works on arrays, not only strings.** `request.path | split: '/' | slice: 0, n | join: '/'` returns the first `n` path segments (used to match a product page to a folder in a JSON config with `contains`). Platform-level. *Verified by test, 2026-11-18.*

**An empty snippet adds nothing to the page.** A snippet whose tags all use `{%- -%}` trimming, appended to the end of a hook with no surrounding whitespace, leaves the page byte-identical when it renders nothing (cart page compared before and after; only per-request tokens differed). *Verified by test, 2026-11-18.*

> **`preview` is reserved by the platform.** A storefront request carrying `preview` as a query parameter is taken over by the editor preview: `/?preview=new` and `/site/?preview=new` redirect to `/v1/editor?preview=new&target=%2Fsite%2F` and return 404. The CMS page never renders, so a switch such as `{% if request.params.preview == 'new' %}` is never evaluated. Any other name works (`/?v2=1` returns 200 and renders). When gating a new page version behind a query parameter for review, use a site-specific name, never `preview`. Platform-level, every storefront. *Verified by query, 2026-09-30.*

---

## ShippingOption

Contains information about a shipping option for the cart.

| Property | Description |
|---|---|
| `shipping_option.id` | Unique ID |
| `shipping_option.name` | Name |
| `shipping_option.code` | Code |
| `shipping_option.cost` | Cost. Use `currency` filter. |

---

## Template

Contains information about a product template.

**Filtering:** `id`, `code`, `name`, `category`, `custom.<field-name>`
**Sorting:** `id`, `custom.<field-name>`

| Property | Description |
|---|---|
| `template.id` | Unique ID |
| `template.code` | Code |
| `template.name` | Name |
| `template.description` | Description |
| `template.category` | Category |
| `template.min_page_count` | Minimum pages |
| `template.max_page_count` | Maximum pages |
| `template.default_page_count` | Default page count for new projects |
| `template.page_increments` | Pages added/removed per increment |
| `template.dpi` | Output DPI |
| `template.minimum_dpi` | Minimum DPI (used for low-res warnings) |
| `template.width` | Width of first page (variable width = minimum width; binding not included) |
| `template.height` | Height of first page (variable height = minimum height) |
| `template.is_cut_print` | `true` if cut print template |
| `template.min_cut_print_quantity` | Min prints required before add-to-cart (cut print only; `nil` otherwise) |
| `template.max_cut_print_quantity` | Max prints allowed (`0` = no limit; cut print only; `nil` otherwise) |
| `template.is_deleted` | `true` if deleted from admin |
| `template.preview_images` | Paginated collection of `Asset` preview images |
| `template.mapped_previews` | Paginated collection of `MappedPreview` objects |
| `template.custom` | `CustomFields` object |

---

## UploadedFile

Represents a file uploaded to a Pixfizz "File Upload" variant or template option.

**Filtering:** `id`, `code`
**Sorting:** `created_at`

| Property | Description |
|---|---|
| `uploaded_file.id` | Unique ID |
| `uploaded_file.filename` | Original filename |
| `uploaded_file.url` | File URL |
| `uploaded_file.created_at` | Creation datetime. Use `date` filter. |

**Resized delivery.** A Pixfizz-hosted file URL accepts a `thumbnail/{n}` path
segment, where `n` is the rendered size in pixels — `.../thumbnail/250/...`. It
is a **path** parameter, not a query parameter; `?height=N` has no effect. Use it
anywhere a full-size customer upload is displayed at thumbnail scale (cart lines,
gallery strips, review modals). On customer artwork the saving is typically an
order of magnitude. Shopify gallery previews use the same segment — see
**60_SHOPIFY_INTEGRATION.md**.

---

## User

Contains information about the current website user. Available globally as `user` in CMS, email/SMS templates, and fulfillment templates.

| Property | Description |
|---|---|
| `user.id` | Unique ID |
| `user.is_anonymous` | `true` if anonymous user |
| `user.is_logged_in` | Reverse of `is_anonymous` (also `true` for guest users) |
| `user.is_guest` | `true` if guest user |
| `user.is_admin` | `true` if admin |
| `user.external_id` | External ID (`nil` if not set) |
| `user.email` | Email |
| `user.first_name` | First name |
| `user.last_name` | Last name |
| `user.telephone` | Telephone |
| `user.category` | User category |
| `user.projects` | Paginated collection of saved `Project` objects |
| `user.all_projects` | Paginated collection of all `Project` objects (including unsaved and cart copies) |
| `user.signup_address` | Signup `Address` object |
| `user.addresses` | Paginated collection of stored `Address` objects |
| `user.orders` | Paginated collection of `Order` objects |
| `user.carts` | Paginated collection of `Cart` objects |
| `user.calendars` | Paginated collection of `Calendar` objects |
| `user.groups` | Paginated collection of `Group` objects the user belongs to |
| `user.impersonating_admin_user` | Admin `User` currently impersonating this user (`nil` if not impersonated) |
| `user.custom` | `CustomFields` object |

---

## Website

Contains general website information. Available globally as `website` in all rendering contexts.

| Property | Description |
|---|---|
| `website.title` | Website title |
| `website.hostname` | Public hostname |
| `website.pixfizz_subdomain` | The `*.pixfizz.com` subdomain |
| `website.currency_code` | Currency code (`USD`, `EUR`, etc.) |
| `website.currency_sign` | Currency sign (`$`, `€`, etc.) |
| `website.currency_formatting_settings` | `CurrencyFormattingSettings` object (renders as JSON) |
| `website.locale` | Two-letter default language code |
| `website.assets` | Access assets by name: `website.assets['logo.png']` |
| `website.collections` | Paginated collection of top-level `Collection` objects |
| `website.all_collections` | Paginated collection of all `Collection` objects ordered alphabetically by path |
| `website.design_products` | Paginated collection of all `DesignProduct` objects |
| `website.static_products` | Paginated collection of all static `Product` objects |
| `website.public_addresses` | Paginated collection of top-level public `Address` objects |
| `website.galleries` | Paginated collection of published public `Gallery` objects |
| `website.calendars` | Paginated collection of admin-created `Calendar` objects |
| `website.countries` | Paginated collection of all `Country` objects (default page size 300) |
| `website.custom_types` | `CustomTypes` proxy object |
| `website.dropbox_app_key` | Dropbox app key |
| `website.google_oauth2_client_id` | Google OAuth 2.0 client ID |
| `website.stripe_publishable_key` | Stripe Publishable Key |
| `website.square_application_id` | Square application ID (production or sandbox) |
| `website.square_location_id` | Square location ID |
| `website.square_sandbox_mode` | `false` if live Square; `true` otherwise |
| `website.authorizedotnet_api_login_id` | Authorize.net API Login ID |
| `website.authorizedotnet_public_client_key` | Authorize.net Public Client Key |
| `website.authorizedotnet_sandbox_mode` | `true` if Authorize.net sandbox mode |

**Never use `website.products`.** It is not a documented property. On live Shopper 24 sites `website.products | page_size: 2000` returned admin-only objects, and every logged-out visitor got `Liquid error: Object CMS::Objects::Admin::Product is only available to admin users` in place of the page body. **An admin session hides the error completely**: the page renders normally for anyone logged in as admin. Use `website.static_products`, `website.design_products` or a collection's lists, and test any page that lists products **logged out**. The parent `film/roll-builder` used it. The parent `film/roll-builder` fix is **pending** (Corrected 2026-10-06): on 2026-10-03 children without an override still showed the admin-only Liquid error to logged-out visitors (verified by query). Workaround and launch check: `52_SNIPPET_INVENTORY.md` § Known Parent Defects. *Verified by query (guest requests on several sites), 2026-09-25 and 2026-10-03.*

### Website Redirects — config shape

Confirmed correct by the core developer, 2026-09. The Website Redirects setting takes an
**array of `[regex, target]` pairs**. Each regex is anchored at both ends and allows an
optional trailing slash. **The regex is matched against the path including the query
string.** A rule ending in `/?$` misses `/about-us/?fbclid=...`, and the visitor gets a 302 to
`/site/404`. End rules in `/?(\?.*)?$` (in the JSON: `/?(\\?.*)?$`). Rules on root paths
return 301. The admin page is `/site/<site>/admin/pages/redirects`, and the form posts
`website_redirect_config[json_redirects]` to `/site/<site>/admin/pages/update_redirects`.
Platform-level. *Verified live, 2026-10-10 and 2026-10-11.* Examples (add the query-string
tail to each in practice):

```
[
["^/site/shop/photobooks/?$", "/site/shop/books"],
["^/site/shop/wallet-photo-prints/?$", "/site/shop/photo-prints-wallets"],
["^/site/shop/photo-prints/?$", "/site/photo-prints"],
["^/site/shop/stationery/?$", "/site/shop"]
]
```

Worth recording because a malformed set has previously taken a site down. Targets are
root-relative paths, same rule as navigation hrefs below.
*Config shape confirmed by Pixfizz; query-string matching verified live, 2026-10-10 and 2026-10-11.*

More behavior (platform-level):
- **Rules apply to `/site/...` storefront paths**, not only legacy root paths:
  `["^/site/shop/<old>/?$", "/site/<new>"]` redirected a fetch of `/site/shop/<old>`.
  *Verified by query on a client site, 2026-11-01.* A rule for a collection's product pages,
  `^/site/product/c/<collection>/?(\\?.*)?$`, affects only that collection
  (§ 25 of `50_SHOPPER_TEMPLATE_REFERENCE.md`). *Verified live, 2026-11-06.*
- **Never let a rule catch a platform route.** The redirect layer runs before the platform, so it wins. A rule `^/(cart|checkout|my-account)/?.*$` meant for old pages caught `/cart/add_print_product`, and Add to Cart in every design tool landed on the redirect target. Never redirect `/cart`, `/checkout`, `/v1/`, `/password/`, `/users/` or platform `/site/` routes, and never end a root rule with `/?.*$`: anchor it (`^/path/?(\?.*)?$`) and use `.*` only after a prefix no platform route can start with. After saving, run one real Add to Cart from a design tool. Read the live config and edit it in place; never paste a saved copy over it. *Verified on a client site, 2026-11-11.*
- **One rule can catch a collection and all its sub-collections:**
  `^/site/shop/<collection>[^?]*/?(\?.*)?$` (in the JSON, `\\?`) answered 301 for the
  collection, its sub-collections and a sibling path starting with the same name, so check
  that no other collection path starts with that name. *Verified by query, 2026-11-05.*
- **Create the target first.** A redirect to a page that does not exist yet lands on the 404.
  *Not verified (stated in a working note, 2026-11-01).*
- **A saved rule works within seconds.** To add one by script, append a pair to the existing
  list, check `JSON.parse` gives the old list plus one, post, and read back. *Verified by query,
  2026-10-30.*
- **Pending confirmation: redirecting one product by its query string.** A working note of
  2026-11-01 says a rule matches the path only, so a product whose identity is in the query
  string (`/site/product?product=<id>`) cannot be redirected per product. That conflicts with the
  query-string matching above and was not tested. Until settled, retire such a product without a
  redirect: `sold_out` and `hide_from_search` on, and `btn_add_to_cart` false. *Not verified.*

---

# FILTERS

---

## asset_url

Renders a URL to a website asset. Input: asset name string or `Asset` object.

```liquid
{{ 'logo.png' | asset_url }}
{{ website.assets['hero.jpg'] | asset_url: 800 }}
{{ 'logo.png' | asset_url: '300x150' }}
{{ collection.image | asset_url }}
{{ 'image.jpg' | asset_url: cdn: false }}
{{ 'image.jpg' | asset_url: 150, cdn: false }}
{{ 'mypic.png' | asset_url: size: 250 }}
{{ 'mypic.png' | asset_url: 500, format: 'webp' }}
```

**Parameters:**
- Size: single number or `'WxH'` string
- `format`: `"jpeg"`, `"png"`, or `"webp"` (images only)
- `cdn: false` — disable CDN (use for OG/metadata/ld+json URLs)

**A missing asset renders an empty string, with no error.** `{{ 'name.ext' | asset_url }}` for an asset that exists on neither the child nor the parent returns `""`, so an `<img>` gets `src=""` and silently shows nothing. Check every new asset name on the live page (empty `src` or `naturalWidth` 0). Platform-level. *Verified by query, 2026-10-08.* Seen again on 2026-10-21 in a child site's Pages `page_content`: an image named in the content had not yet been uploaded to the parent, and the page saved and rendered `src=""` with no error, placeholder or log. **Before saving** page content or a snippet that names a new asset, search the assets list of the site that owns it (`/site/<site>/admin/assets?search=<name>`) and confirm every name is there; **after saving**, assert on the live URL that no `img` or `source` has an empty `src` or `srcset`. *Verified by query, 2026-10-21.*

**`asset_url` resolves the child site's asset first, even inside a parent snippet.** A parent snippet calling `asset_url` (with a literal name or a keyword-argument variable) returns the child's asset when the child has one with that name, and the parent's otherwise. So a child can replace an image a parent snippet uses (for example the header logo `brand-logo.svg` read by `header/logo`) by uploading an asset of the same name, with no snippet override. Platform-level. *Verified live on a child site, 2026-10-13 and 2026-10-14.*

**When the child has no asset of that name, a Shopper 24 child falls back to the shopper24 parent's asset, in every child context checked.** Template-level (Shopper 24 parent and child). Three observations:

- inside a parent snippet rendered on a child page (a tool's script and 121 images uploaded only to shopper24 rendered on the demo site). *Verified by query, 2026-10-21.*
- inside a child site's Pages `page_content` (five assets uploaded only to shopper24, all returned 200 from `cdn.pixfizz.com` on the demo site). *Verified by query, 2026-10-21.*
- on a child's live page, for an image uploaded only to shopper24. *Verified by query on another child site, 2026-10-22.*

So an image shared by every child (for example a landing card used by all labs) is uploaded **once, on the parent**, and a child that needs a different one uploads its own under the same name. The lookup order is always child first, then parent; a name on neither renders an empty string (above).

**Never paste a rendered `cdn.pixfizz.com/fz/...` URL into source.** In any Liquid, HTML or CSS the CMS renders (snippets, Pages `page_content`, layouts, `custom_script` mounts, template option scripts), reference a site asset by name through `asset_url`. Platform-level. Reasons: a hardcoded URL cannot change size or format per placement; it keeps serving the old file after the asset is replaced in place (the hash in the URL changes); it bypasses the child-first, then-parent lookup above, so a child can no longer swap the image by uploading the same name; and `/fz/` URLs are host-signed, so one copied between hosts fails. *Standard stated by staff, 2026-11-19; the hash change and host signing are not verified here.*

```liquid
<img src="{{ 'hero-poster.webp' | asset_url: 1000, format: 'webp' }}"
     srcset="{{ 'hero-poster.webp' | asset_url: 600, format: 'webp' }} 600w, {{ 'hero-poster.webp' | asset_url: 1000, format: 'webp' }} 1000w, {{ 'hero-poster.webp' | asset_url: 1600, format: 'webp' }} 1600w"
     sizes="(max-width: 768px) 100vw, 50vw" alt="A photo wall calendar" loading="lazy" width="1000" height="667">
```

Exceptions: files the CMS does not render through Liquid (an uploaded `.js` or `.json` asset, an external app) get their URLs passed in from Liquid, for example a `<script type="application/json">` map built with `asset_url`; `cdn: false` for OG, metadata and ld+json URLs, still through `asset_url`; AVIF is uploaded pre-encoded and referenced through `asset_url` without `format:` (the filter does not emit AVIF). Delivery check: search every Liquid, HTML and CSS deliverable for `pixfizz.com/fz/`; any hit in rendered source is a fail.

---

## barcode_datauri

Returns a PNG data-URI of an EAN13 barcode for the given input number.

```liquid
{{ '978020137962' | barcode_datauri }}
```

---

## cms_url

Returns a URL to a CMS page. Used to build URLs for collection and product pages.

```liquid
{{ 'contact' | cms_url }}
{{ my_collection | cms_url }}
{{ my_collection | cms_url: page: 'kolekzion' }}
{{ my_design_product | cms_url, collection: my_collection }}
{{ my_product | cms_url: page: 'produkt' }}
```

**Input types accepted:** page name string, `Page` object, `Collection` object, `DesignProduct` object, `Product` object.
**Parameters:** `page`, `collection`, `product`, `design`, `design_product`

---

## currency

Formats a number as a price using website currency settings (configured in Admin → Website → Config → Currency Formatting).

```liquid
{{ 1234567890.50 | currency }}
{{ 1234567890.50 | currency: format: '%u %n' }}
{{ 1234567891.50 | currency: precision: 0 }}
{{ 1234567890.50 | currency: unit: '€', separator: ',', delimiter: '' }}
```

**Parameters:** `format` (`%u` = unit, `%n` = number), `negative_format`, `unit`, plus all `number` filter parameters.

**The rendered unit is not stable.** On a client store priced in Serbian dinar, `{{ 1234.5 | currency }}` printed `1.235 din.` on some renders and `1.235 rsd` on fresh renders the same day, while product pages showed `2.000 RSD`. Any script that parses or gates on the currency text must accept every variant (here `(?:din\.|rsd\b)`, case-insensitive), and must never hide UI because a format probe lacks an expected unit: a currency picker that returned early when the probe lacked `din` vanished on every page rendered with `rsd`. Seen on one site; likely platform-level, pending confirmation. *Verified live on a client site, 2026-11-19.* See *Display Currency Switching on Shopper 24* below.

---

## design_tool_url

Returns the design tool (editor) URL path for a given `Project`.

```liquid
{{ project | design_tool_url }}
{{ project | design_tool_url: cart: 't' }}
```

---

## escape_json

Escapes a string for use inside JSON by replacing double quotes, newlines, etc. with escaped versions. Still requires wrapping in double quotes in JSON.

```liquid
var json = ["{{ my_string | escape_json }}"];
```

There is **no `json` filter** to serialize a whole object or array (see KNOWN CMS LIQUID QUIRKS). Build JSON by hand: loop, quote each string with `escape_json`, join with commas. The same applies to arrays inside JSON-LD.

---

## page

Sets the current page of a `Paginate` object. Defaults to the `page` URL parameter, or `1` if absent.

```liquid
{% assign countries = website.countries | page: 1 %}
{% assign orders = user.orders | page: request.params['order-page'] %}
```

---

## page_size

Sets the page size of a `Paginate` object.

```liquid
{% assign lines = cart.orderlines | page_size: 1000 %}
```

---

## parse_json

Parses a JSON string into a Liquid object.

```liquid
{% assign json = json_string | parse_json %}
{{ json.a[1] }}
{{ json.b.c }}
```

---

## preview_url

Returns a preview URL path for a `Project`. Accepts optional keyword parameters added as query parameters.

```liquid
{{ project | preview_url }}
{{ project | preview_url: height: 250 }}
{{ project | preview_url: width: 100, ts: 123456 }}

{# For email use — requires share code: #}
{{ orderline.project | preview_url: height: 300, share: orderline.project.share_code }}
```

---

## push

Adds a single item to an array (similar to `concat` but for one item).

```liquid
{% assign colors = 'red green blue' | split: ' ' %}
{% assign colors = colors | push: 'pink' %}
```

---

## sort

Enhances Liquid's built-in `sort` to work with `Paginate` objects. Sorts efficiently in the database. Ascending by default; use `reverse` for descending.
```liquid
{% assign countries = website.countries | sort: 'code' %}
{% assign last_orders = user.orders | sort: 'created_at' %}
```

**Important limitation:** `sort` only works reliably when applied to a `Paginate` object (i.e. a collection returned directly from the platform, such as `website.custom_types[...]`, `user.orders`, etc.). It does **not** work reliably on plain arrays built via `push`. Nested dot-notation sort keys (e.g. `'custom.blog_date'`) fail silently on push-built arrays — the array is returned in unpredictable order with no error thrown.

**Rule:** Always apply `sort` at initial collection assignment. Never apply it to a push-built array.

---

## t

Translates a string using translations configured in the Pixfizz Admin.

```liquid
{{ 'Monday' | t }}
{{ 'Monday' | t: ns: 'phonetic' }}
{{ 'Monday' | t: locale: 'es' }}
```

---

## thumbnail_url

Returns a URL to a thumbnail version of an `Image` object. Defaults to 250px.

```liquid
<img src="{{ image | thumbnail_url | escape }}" />
<a href="{{ image | thumbnail_url: 1024 | escape }}">
```

---

## where

Enhances Liquid's built-in `where` to work with `Paginate` objects. Filters efficiently in the database.

```liquid
{% assign usa = website.countries | where: 'code', 'US' | first %}
{% assign confirmed_orders = user.orders | where: 'status', 'C' %}
```

Supports drill-down filtering: `'design.template.category', 'Canvases'`
Supports custom field filtering: `'custom.express_service', 'true'`

---

## Other standard filters (Pixfizz-extended)

| Filter | Description |
|---|---|
| `first` | Extended to work with `Paginate` objects |
| `last` | Extended to work with `Paginate` objects |
| `size` | Extended to work with `Paginate` objects |
| `map` | Extended to work with `Paginate` objects |
| `reverse` | Extended to work with `Paginate` objects (reverses sort order) |
| `convert_base` | Converts a number from one base to another |
| `hmac_sha1` | HMAC-SHA1 hash |
| `hmac_sha256` | HMAC-SHA256 hash |
| `md5` | MD5 hash |
| `sha1` | SHA1 hash |
| `sha256` | SHA256 hash |
| `number` | Formats a number with precision/separator/delimiter params |
| `pixfizz_asset_url` | Pixfizz internal asset URL variant |
| `json_parse` | Parses a JSON-formatted string into a Liquid object |

---

# TAGS

---

## snippet

Renders a CMS snippet by name. Additional keyword parameters become variables inside the snippet.

```liquid
{% snippet 'image-thumbnail', image_src: '/path/to/image.jpg', color: '#ffaabb' %}
{% snippet 'my-snippet', fallback_content: '' %}
```

**Note:** If the snippet is not found, an error is thrown unless `fallback_content` is provided.

**Scope.** In email templates a snippet receives only its named arguments plus the `website` global; variables assigned by the caller do not reach it (verified by query, 2026-10-03, see Notes on Contexts). Storefront snippets also see only what they are passed: a snippet does not see the caller's `collection` unless it is passed as an argument (verified live, 2026-10-14; Corrected 2026-10-17: this was "not verified"). Keep namespacing argument names (`50_SHOPPER_TEMPLATE_REFERENCE.md` § 21.2).

**A nested `{% snippet %}` call clears the calling snippet's params.** Inside a snippet called with `product: product`, calling another snippet (even inside `{% capture %}`, for example a checklist read) leaves `product` empty for the rest of the caller. Save and restore it: `{% assign keep = product %}` before the nested call, `{% assign product = keep %}` after. Any snippet that reads a checklist key after receiving params must do this, or it silently reads blanks. Platform-level. *Verified live, 2026-10-14.*

One storefront case is known to differ from both readings: inside a Pages Custom Type `page_content` field, values passed as keyword arguments also arrived empty in the called snippet (verified live, 2026-09-17), see `50_SHOPPER_TEMPLATE_REFERENCE.md` § 14.

**CMS import behaviour:** The CMS importer silently skips any snippet file that contains a Liquid syntax error. The snippet will simply not exist after import — no error is shown during the import process itself. This makes syntax errors in snippet files especially dangerous: they appear as mysterious "Snippet not found" errors at render time, even though the file was present in the tar.

---

## form

Wraps form submissions. The `form` object ([Form](/2f9228d5a61e4e9683f742facbcda109)) is available inside the block as `form`, giving access to `form.errors`, `form.values`, `form.captcha`, etc.

The tag renders the HTML `<form>` element with appropriate attributes. You are responsible for including control elements (`<input>`, `<textarea>`, `<select>`, ...) and buttons.

### Generic Parameters

All form types accept these optional parameters:

| Parameter | Description |
|---|---|
| `page` | CMS page name to redirect to after successful submission |
| `target` | Full URL path (with optional query string) to redirect to after success. Takes precedence over `page`. |
| `autosubmit` | When `true`, auto-submits on any contained element's `change` event |
| `async` | When `true`, submits asynchronously and updates HTML without page reload |
| `selectors` | CSS selector(s) for partial page update after async submission. Only use with `async: true`. |

Any other parameter is rendered as an HTML attribute on the generated `<form>` element.

### Form Types

**Contact & Auth**

| Form Type | Required Params | Description |
|---|---|---|
| `contact` | — | Contact form. Use `{{ form.captcha }}` inside. |
| `user_login` | — | User login form |
| `user_registration` | — | User registration form |
| `user_update` | — | User update form. Partial posts work: a form carrying only `user[telephone]` (also with `async: true, selectors: ...`) saves the phone and leaves name and email unchanged (verified by query, 2026-10-13). |
| `forgotten_password` | `reset_page:` or `reset_target:` | Forgotten password form. Points to the page containing the reset form. |
| `password_reset` | — | Password reset form |
| `locale_set` | — | Sets user session language. Include input with `name="locale"` and two-letter code value. |

**Cart**

| Form Type | Required Params | Description |
|---|---|---|
| `cart_add_product` | `product:` | Adds the given Product to the cart |
| `cart_set_shipping_option` | — | Sets the cart's shipping option |
| `cart_apply_promocode` | — | Applies a promocode to the cart |
| `cart_remove_promocode` | — | Removes the current promocode from the cart |
| `cart_update` | — | Updates the cart |
| `cart_payment` | *`gateway:`, *`onsuccess:`, *`oncancel:` | Cart payment form. Optional params are PayPal-only. |
| `cart_clear` | — | Removes all orderlines from the current cart. The cart stays assigned to the session; promocode, address and other cart properties are kept on the now-empty cart, and it remains in `user.carts`. |
| `cart_unset` | — | Removes the current cart from the session. The cart and its orderlines are NOT deleted and remain accessible under `user.carts`. |
| `cart_delete` | *`cart:` | Destroys a cart. With no `cart:` param it deletes the current session cart; pass an existing cart to delete that one instead. Deletion is asynchronous — the cart can take a moment to disappear from `user.carts`. |

**Cart teardown — clear vs unset vs delete**

These three forms are easy to confuse. Choose by what you want to keep:

- `cart_clear` — empties the cart (removes orderlines) but keeps the cart itself, including its promocode and address. Use when the shopper wants to start over but stay in the same cart.
- `cart_unset` — detaches the current cart from the session without deleting anything. A fresh cart is started on the next add-to-cart, and the old one is still listed in `user.carts`. Use for "save this cart for later / start a new one".
- `cart_delete` — permanently destroys a cart. Deletion runs asynchronously, so it may still appear in `user.carts` briefly after submission. On a "My carts" page, delete a specific saved cart by passing it in: `{% form 'cart_delete', cart: cart %}`.

**Writing cart custom fields**

`cart_update` is the form type that writes to `cart.custom`. Name the input
`cart[custom][<field_name>]`:

```liquid
{% form 'cart_update', async: true, autosubmit: true %}
	<input type="hidden" name="cart[custom][order_source]" value="{{ source }}">
{% endform %}
```

Three conditions apply:

- The field must already exist as a custom field on that site. Custom fields do
  not inherit parent to child. Admin → Custom Fields has **no Cart object type**:
  the definition is made on **Orders**, ticked **Public** where the storefront
  writes it. Without an Order definition the cart still stores the value (it
  re-renders after a reload), so a checkout re-render proves nothing; test with a
  placed order (see `20_SHOPPER_CART_RULES.md`). *Verified by reading admin on a
  client site, 2026-10-02.*
- Where the value comes from a helper snippet capture, always `| strip` before
  comparing. Helper snippets render with a trailing newline; an unstripped
  comparison never matches, which turns a guarded auto-submit into a submit loop.
- Guard on cart state before firing. A hidden auto-submitting `cart_update`
  against an empty cart is wasted work at best; gate on
  `cart.orderlines.size > 0` and on the stored value being absent or stale.

**Projects**

| Form Type | Required Params | Description |
|---|---|---|
| `project_create` | `product:`, `design:`, *`parent_orderline:` | Creates a project. Pass `parent_orderline` for child orderlines. |
| `project_update` | `project:` | Updates a project's attributes |

**Writing project custom fields from the product page.** Hidden inputs named `book[custom][<field_name>]` inside the `project_create` form store values on the new project's custom fields. Put them outside `<px-option-selector>` so they are not treated as options or written into the URL (`22_OPTION_VARIANT_RENDERING.md` § 6.2). Use for data the design does not render, such as generation prompts or metadata.

- The definition must exist on the Projects (PrintBook) object and be ticked **Public**. A non-public field is saved for admins only, so it works while you test logged in as admin and silently stores nothing for shoppers.
- All custom field data on one project is capped at 65,535 bytes in total (`51_CUSTOM_FIELDS_REFERENCE.md`).

*Confirmed by Pixfizz, 2025-05; not re-tested by query.* Platform form, template-level placement (Shopper `product/design-now`).

**Addresses**

| Form Type | Required Params | Description |
|---|---|---|
| `address_create` | *`assign_to_user:`, *`assign_to_cart:` | Creates an address. By default the new address is set on the current cart **and** saved to the user's saved addresses. Pass `assign_to_user: false` **or** `assign_to_cart: false` to suppress one of the two. Only one of them may be `false`. |
| `address_update` | `address:` | Updates the given Address |
| `address_delete` | `address:` | Deletes the given Address |

**Orders & Orderlines**

| Form Type | Required Params | Description |
|---|---|---|
| `orderline_update` | `orderline:` | Updates the given Orderline |
| `orderline_commit` | `orderline:` | Commits a draft Orderline. If it's the last draft in the order and order is "Draft", order moves to "Confirmed". |
| `orderline_delete` | `orderline:` | Deletes the given Orderline |
| `order_payment` | `order:`, *`gateway:`, *`onsuccess:`, *`oncancel:` | Pays the given Order. Optional params are PayPal-only. |

**Galleries & Images**

| Form Type | Required Params | Description |
|---|---|---|
| `gallery_create` | — | Creates a new gallery |
| `gallery_update` | `gallery:` | Updates the given Gallery |
| `gallery_delete` | `gallery:` | Deletes the given Gallery |
| `image_create` | `gallery:` | Uploads an image to the given Gallery |
| `image_delete` | `image:` | Deletes the given Image |

**Calendars**

| Form Type | Required Params | Description |
|---|---|---|
| `calendar_create` | — | Creates a new calendar |
| `calendar_update` | `calendar:` | Updates the given Calendar |
| `calendar_delete` | `calendar:` | Deletes the given Calendar |
| `calendar_date_create` | `calendar:` | Creates a new date in the given Calendar |
| `calendar_date_update` | `calendar:`, `date:` | Updates a CalendarDate in the given Calendar |
| `calendar_date_delete` | `calendar:`, `date:` | Deletes a CalendarDate from the given Calendar |

**Other**

| Form Type | Required Params | Description |
|---|---|---|
| `signin_token_renew` | `signin_token:` | Renews a soft-expired SigninToken |

*Parameters marked with * are optional.*

---

## redirect_to

Redirects to another URL.

- `{% redirect_to '/site/etsy-order' %}` and `{% redirect_to some_variable %}` both work in a page
  body, and both return a **real server redirect** (a `fetch` with `redirect: 'manual'` gets an
  `opaqueredirect`). A query string in the target is kept. Platform-level.
  *Verified live on a client site, 2026-10-29.*
- **The redirect is a 302 (temporary).** `curl -I` on a page using the tag returned `HTTP/2 302`.
  No permanent (301) option is known for the tag, so do not promise a 301 from Liquid.
  Platform-level. *Verified by query, 2026-11-26.*
- **It also works inside a snippet**, not only in a page body: a child override of
  `collection/shop-all` that starts with a guarded `redirect_to` redirected the page that
  renders it. *Verified by query, 2026-11-26.*
- Put it inside a condition at the very top of the page. A Liquid parse error in any branch
  breaks the page for every visitor, so try the tag on a gated test page before a live one.

---

## return_404

Returns a 404 response.

---

## signin_token / promocode / braintree_client_token

Specialized tags for authentication tokens, promo codes, and payment setup.

---

# GLOBAL VARIABLES SUMMARY

| Variable | Available In | Description |
|---|---|---|
| `cart` | CMS | Current user's cart |
| `user` | CMS, email, SMS, fulfillment | Current user |
| `website` | All contexts | Website object |
| `request` | CMS only | Current HTTP request |
| `order` | Email, SMS, fulfillment | Order that triggered the template |
| `collection` | CMS (collection URLs) | Current collection |
| `product` | CMS (`?product=<id>`) | Current product |
| `design` | CMS (`?theme=<id>`) | Current design |
| `form` | Inside `{% form %}` blocks | Form errors and submitted values |
| `orderlines` | Fulfillment templates | Orderlines being fulfilled |

---

## Notes on Contexts

- **CMS** (pages, layouts, snippets): Full access to all objects and filters.
- **Email/SMS templates**: `website` is global; the rest depends on the email. No `request`. (Corrected 2026-10-06: the earlier text said no `cart`, but Cart Abandoned receives `cart`.) Variables per email, verified by query in admin Preview on baseline, 2026-10-03:

  | Email | Variables |
  |---|---|
  | Order emails | `order`, `user` |
  | Orderline Fulfilled | `order`, `user`, `orderline` |
  | Cart Abandoned | `cart`, `user`, `sequence_number` |
  | Password Reset | `reset_url`, `user` |
  | User Signup | `user` |
  | Sign-in Token Renewed | `signin_token` (`signin_token.signin_url`, `signin_token.target_url`), `user` |

- **Snippets called from an email template receive only what is passed.** A variable assigned in the template Body before `{% snippet %}` does not reach the snippet; pass it as an argument: `{% snippet 'x', order: order, user: user %}`. Only `website` is global inside the snippet. *Verified by query, 2026-10-03.*
- **Other email-context behavior** (all verified by query, 2026-10-03): the Subject field runs Liquid, including `{% snippet %}` calls; `website.title` is blank, use the `website/contact/title` snippet instead, while `website.hostname` works; `asset_url` with `cdn: false` returns an absolute `https://<host>/fz/...` URL, so images load; a missing snippet prints `Liquid error: Snippet not found` into the sent email; admin Preview runs `{% promocode %}` and creates a real code.
- **Fulfillment templates**: `order`, `orderlines`, `user`, `website` available. `orderline.generated_files` only available here.
- Project previews in email **must include the share code**: `share: orderline.project.share_code`

---

# KNOWN CMS LIQUID QUIRKS

These behaviours differ from standard Liquid or Shopify Liquid. Confirmed through testing on the Pixfizz CMS.

| What doesn't work | Use instead |
|---|---|
| `!= blank` | `!= ''` or `.size > 0` |
| `== false` (explicit boolean comparison) | Use the truthy/falsy pattern: `{% unless var %}` |
| `nil == false` | `false` — nil and false are both falsy but not equal. Use `!= true` instead of `== false` |
| `== 'true'` on boolean Custom Type field | Use `{% if instance.custom.field_name %}` directly — boolean fields evaluate as truthy/falsy |
| `{% assign var = nil %}` | `{% assign var = '' %}` (then test with `!= ''`) |
| Checklist snippet capture without `strip` | Always pipe through `strip` after capture — snippet renders with trailing newline that breaks `== 'TRUE'` |
| `{{ 'file.pdf' \| asset_url }}` inside a quoted `{% snippet %}` keyword argument | The inner quotes end the string. Capture first and pass the variable: `{%- capture my_url -%}{{ 'file.pdf' \| asset_url }}{%- endcapture -%}` then `my_arg: my_url`. Template-level. *Verified by query on a live lab site, 2026-11-02.* See `26_CUSTOM_DESIGN_TOOLS.md` § Rules for a mount block |
| `{% if product != blank %}` to detect a nil object | Test an attribute that always exists on a real one: `{% if product.id %}`. Nil yields nil, which is falsy in every engine. `!= blank` is not portable and can take the "it exists" branch for an object that is nil |
| `product.custom.x != blank` to test whether a field was set | `{% assign v = product.custom.x \| default: '' \| strip %}{% if v != '' %}`. Comparing against the empty string behaves identically everywhere; `!= blank` does not |
| A filter inside an `{% if %}` condition — `{% if flag \| strip == 'TRUE' %}` | **Syntax error, not a no-op.** `{% assign %}` first, then compare. See *Authoring Traps in Parent Snippets* below (verified by test, 2026-09-08) |
| `{% if value.price != 0 %}` to test whether a value is free | `{% assign p = value.price \| plus: 0 %}{% if p > 0 %}`. Numbers arrive from Liquid as strings and `value.price` exports blank rather than zero, so `!= 0` passes and renders `+$0.00` on free values (verified by reading a variant export, 2026-08-20) |
| `\| json` to hand an object or array to JavaScript or JSON-LD | **There is no `json` filter.** An unknown filter does not error: it returns its input (or empty) and nothing on the page warns you. An array of hashes printed this way comes out as Ruby hash text run together (`{"code"=>"white", ...}{"code"=>"clear", ...}`), so `JSON.parse` fails; an array of strings comes out joined with no separator (`MondayTuesday...`), which made a whole JSON-LD `@graph` invalid. Write each value into its own escaped `data-` attribute, or loop and build the JSON by hand with `escape_json` on every string, joining items with commas. Platform-level. *Verified live on a child site, 2026-09-30* |
| `\| money` in an email template | Prints a bare number (`127.8`). Use `\| currency` (verified by query in email Preview, 2026-10-03) |
| A filter inside a `{% snippet %}` argument, such as `subject: 'Welcome to ' \| append: website.title` | The filter does not run. `{% assign %}` the value first, then pass the variable (verified by query in email templates, 2026-10-03) |
| A string literal containing `{` or `}` in an email template body | The body save fails silently. Build such strings with `{% capture %}` (verified by query, 2026-10-03) |
| `{% capture website %}...{% endcapture %}` using the name of a global object | **Redefines the global for the rest of the template.** In an order confirmation email, `{% capture website %}{% snippet 'website/brand' %}{% endcapture %}` replaced `website` with the snippet's output, so a later `{{ website.hostname }}` rendered empty. Never capture into `website`, `order`, `user`, `product` or another global name: use a distinct name such as `brand_html` (an `assign` to a global name is expected to do the same; not verified). Platform-level. *Confirmed by Pixfizz, 2026-10-16* |

---

# RECENT PLATFORM ADDITIONS

These are Liquid-related capabilities added to the platform recently. They are not yet
documented on the master reference and may still be evolving — confirm against
a live site before depending on specific syntax.

---

## Liquid objects are not constructed for orphaned projects (2026-09-02)

A platform change on 2026-09-02 stopped Liquid objects being constructed when a project's
**design or product is missing**. This explains a class of nil and attribute errors seen on
orphaned projects — a project whose design or product has since been deleted no longer yields
a half-built object for the template to trip over.

**Not verified — recorded from a commit message, no discussion.** Confirm the exact behaviour
before relying on it in a guard.

---

## Liquid scripts can set custom order fields

**Shipped, 2026-03-23.**

Liquid scripts can now write values into custom order fields. This allows a script to
compute something at order time (e.g. a production deadline, a routing key, a split
SKU) and persist it onto the order for downstream use — the order template, the
admin, exports, fulfillment transformations, etc.

**Use case seen in production:** a live client site — a Liquid script calculates the
production deadline from the product, shipping option, and current date, writes it
into a custom order field, and the value is then displayed on the order detail page
and used by the production workflow.

Treat this as a genuinely new Liquid capability: before this change, custom order
fields could only be set at add-to-cart time via form inputs or by the user at
checkout. They can now be written programmatically at any point a Liquid script
runs on an order.

Canonical snippet pending — capture from the reference site once stable.

---

## Product file-name Liquid templates

**Shipped, 2026-03-31.**

The product file-naming Liquid template (used when generating production file names
for a product) now supports:

- **Capitalization control** — force upper/lower/title case on substituted values.
- **Dynamic dash insertion** — insert separators between variable pieces without
  hard-coding them in the template literal.

Used on client sites for file naming that needs to match a specific
fulfillment partner's naming convention. Exact syntax to be captured from the TK
site and added here once confirmed.

---

## Configurable product display names via Liquid

**Shipped, 2026-03-03.**

Product display names can now be configured via Liquid, so the title shown in
product lists and on the product page can be generated dynamically rather than
stored as a static string.

**Primary use case:** dynamic inventory messaging. Combined with the new inventory
tracking feature, a product title can append `"Only 3 left"` or `"Out of stock"`
based on current stock level, without duplicating the product or maintaining
parallel copies.

Pair with the inventory tracking feature (see `18_ADMIN_NAVIGATION.md`) for the
complete pattern.

---

## Meta title inheritance — per-product disable checkbox

**Shipped, 2026-01-26.**

A new checkbox exists on the product admin to **disable design meta title inheritance**
for that product. Use this when a template's meta title is unintentionally overwriting
a product's SEO-facing title.

When hit: the symptom is a product whose `<title>` in the rendered head comes from
the associated design template rather than from the product's own SEO title. Tick
the checkbox to pin the product's own title.

---

## UTM capture snippet

**Shipped, 2026-03-24** (initial client deployment).

A reusable Liquid snippet that captures incoming UTM parameters (`utm_source`,
`utm_medium`, `utm_campaign`, etc.) into user state so they persist through the
session and can be pushed into analytics, order custom fields, or Meta Pixel /
GA4 events.

Use this whenever a site needs marketing source attribution that survives the
user navigating away from the landing URL. Final canonical version still
stabilizing — pull from the reference deployment when adding to a new site.

---

## Meta Pixel + GA4 — debug mode gotcha

**Recurring gotcha (2026-03-24).**

When setting up Meta Pixel alongside GA4 on a Shopper site, **remember to
disable GA4 debug mode** before going live. GA4 debug mode (enabled via the
GTM Preview or a `?gtm_debug=1` parameter) filters events out of the
production property, so launched sites can appear to be capturing zero
conversions even though everything else is wired correctly.

Checklist when adding analytics to a Shopper site:
- Meta Pixel base code injected via Custom JS or a head snippet.
- GA4 tag firing on page view, add-to-cart, purchase.
- `debug_mode: false` (or the debug parameter stripped) on production.
- Test a real transaction end-to-end and confirm events land in both the
  Meta Events Manager and the GA4 DebugView → then Realtime report.

For server-side GA4 tracking via webhook, see `18_ADMIN_NAVIGATION.md`
under Settings > Webhooks.

---

## Blog chronological sort — gotcha

Custom blog / listing pages built on top of a CMS collection **do not sort
chronologically by default**. This has been hit on multiple sites (most recently
a client site, 2026-03-12) and is an easy thing to miss because the admin list in
the CMS *is* sorted by date, so the issue only surfaces on the public page.

**Fix options:**
- Set an explicit sort order on the collection in the CMS admin, or
- Apply a Liquid `sort` / `reverse` filter on the listing loop (`sorted_by: 'created_at'`
  / reverse as appropriate).

Always verify the public page order after building a blog — do not trust that
"date-descending" is the default.

---

## Save-and-exit in add-to-cart for limited-option products

**Pattern, not a new feature.**

For products with a small number of customisable options (e.g. name-only cards,
single-photo prints), the "Save & Exit" action from the design tool can be wired
directly into the add-to-cart flow so the customer does not have to re-enter the
design tool to proceed. Used on a client site, 2026-03-12.

This is a Shopper UX pattern, not a platform capability — implemented at the
snippet level on the product page.

---

## Checkout column capture-block refactor

**Canonical deduplication pattern for Shopper checkout (2026-01-26).**

A refactor of the checkout-page columns removed duplicated markup between
the left and right columns by wrapping the shared regions in `{% capture %}` blocks
and rendering the captured content in both places.

This is the recommended way to deduplicate repeated block regions in checkout
templates. See `50_SHOPPER_TEMPLATE_REFERENCE.md` for the detailed pattern and
example markup.

## Translation Keys — How the `t` Filter Actually Behaves

Established 2026-08-24 by comparing a real shopper24 translations export against a
full scan of the template corpus, then confirmed against a live import.

### 1. The key is the source string, downcased

```liquid
{{ 'Saved Projects' | t: ns: 'account' }}
```

stores and looks up the key **`saved projects`**. Every one of the 346 keys in a
real shopper24 export is lowercase, without exception.

- **Two source strings differing only in case are the same key.** `'Contact Us'`
  and `'Contact us'` collide — harmless when the translation is the same, a silent
  overwrite when it is not.
- A translation file written with capitalised keys **matches nothing**. It imports
  cleanly and does nothing, the same failure shape as a trailing newline on a
  checklist value.
- When matching an external glossary onto Shopper keys, **match on the downcased
  English**. Doing so on one migration took the hit rate from 39 keys to 228.

### 2. `en` is an optional override, not the key

Fill the `en` column only where the displayed English differs from the key itself:

| namespace | key | `en` |
|---|---|---|
| `account` | `email` | `Email Address` |
| `general` | `proceed to payment` | `Proceed to Payment >>` |
| `general` | `january [month]` | `January` |
| `countries` | `finland` | `Suomi` |

Note `january [month]` — a bracketed disambiguator in the key that never reaches
the screen. That is the house pattern for two senses of one word.

### 3. An export is not the full key set — scan the corpus

One shopper24 export carried **346 keys across 9 namespaces**. Scanning 1,324
files (snippets, pages, layouts) for `| t: ns:` found **578 keys across 16
namespaces**; the union is **856 keys across 19 namespaces**. 510 keys used in code
were absent from the export, so nothing could translate them.

Nine namespaces used in code appeared nowhere in the export: `admin`, `faq`,
`home`, `image-adjust-tool`, `nav`, `photo-prints`, `products`, `upload`,
`upload-dialog`.

**A translations export tells you what has been touched, never what exists.**

Regex that catches the real variants (quoting, trailing filters, whitespace
control):

```python
LIT = re.compile(r"""\{\{-?\s*(?P<q>['\"])(?P<src>(?:(?!(?P=q)).)*)(?P=q)\s*\|\s*t\b(?P<rest>[^}]*)\}\}""", re.S)
NS  = re.compile(r"""ns:\s*(['\"])(?P<ns>(?:(?!\1).)*)\1""")
```

### 4. A key absent from Liquid is not necessarily dead

The scan only sees Liquid. `editor` (208 keys) belongs to the design tool, a
separate client-side app; `countries` / `country` are platform-rendered. **Never
prune a namespace on scan evidence alone.**

### 5. Two namespaces are catalogue-driven

```liquid
{{ orderline.product.name | t: ns: 'products' }}
{{ option.variant.name    | t: ns: 'variants' }}
```

`products` and `variants` are keyed by product, collection, design, option and
variant **names from the catalogue**. No code scan can enumerate them — the key set
only exists once the products do. Translate these last, by exporting the namespace
back out once the site has been browsed.

### 6. The import reads the namespace from the file, and two columns are enough

Confirmed by importing a hand-built file into a live admin.

- A file may carry **only the columns you care about**. `ar` + `en` imports fine;
  the other language columns need not be present and their existing values are not
  wiped.
- The **namespace comes from the file's top-level key**, not from the namespace
  selected on the Translations screen. So **one file can carry every namespace** —
  there is no need to split per namespace.
- Empty is written as `''`, and Ruby's Psych parses ordinary keys identically to PyYAML.
  **But a PyYAML `safe_dump` is not safe for long keys:** it writes any key over 128
  characters as a complex key (`? key` / `: value`), and an import of such a file loaded
  nothing at all, with no error shown. Write the file by hand with every key and value
  double-quoted (for example `json.dumps` per line), then count the filled values per
  namespace in admin (item 10). *Verified by query on a client site, 2026-11-19.*
  (Corrected 2026-11-21: was "a PyYAML `safe_dump` is safe to hand to the importer".)
- Leave `en` blank unless you want an override. With `en` empty the platform falls
  back to the literal in the template, so English rendering is unchanged.

### 7. `request.locale` is the language test in Liquid

```liquid
{% if request.locale == 'ar' %} ... {% else %} ... {% endif %}
```

Use it for long-form prose — terms, privacy, anything with apostrophes and markup —
rather than a second Custom Type instance per language, which doubles the page
count and the maintenance. Long-form copy does not belong in the string table.

### 8. Bidi authoring trap

An Arabic string containing a Latin or numeric run renders correctly in an editor
while being stored in the wrong logical order. A phone number typed inside an
Arabic sentence came out reversed in the file. **Check with codepoints, never by
eye** — a `+` appearing after a digit is the tell. Also assert placeholder parity
(every `{{count}}` / `{{size}}` in the key must survive into the translation).

### 9. Audit inherited translations before trusting them

Matching a legacy table onto Shopper keys fills a lot of cells quickly and quietly
imports bad content. On one table, 42 of 228 auto-matched strings were wrong —
`total` translated as "price", `error` translated as an order-status sentence,
`layer` and `layouts` sharing one word, `redo` sharing the word for `duplicate`,
unedited placeholders left in English, and the thousands separator used where the
sentence comma belongs. **Duplicated translations across two different English keys
is the fastest tell.**

### 10. Which locales exist, how the session language is set, and checking an import

Platform-level unless marked. *Verified on two client sites, 2026-11-17 and 2026-11-19.*

- **The accepted locales are the "Languages:" checkbox filter** (`locales[]`) on Admin >
  Translations (`/site/<site>/admin/translations`), with more behind "Show all". Read it
  before asking for a language to be "added". Seen there: en, af, ar, bs, bg, zh, hr, cz,
  nl, fi, fr, de, el, he, hu, it, ro, sr, sk, sl, es, sv. The shopper24 translations master
  only carries columns for locales that had data when it was made; a missing column does not
  mean the locale is unsupported.
- **Site default language:** Admin > General (`admin/site/index`), `website[locale]`.
  **Enabled languages:** Super Admin > Websites > website form,
  `website_settings[enabled_locales][]` (Apply Settings).
- **Import and export.** The import form on the same page posts `csv_file` to
  `admin/translations/import_translations` and accepts a YAML file
  (namespace > key > locale: value). Export is the "Download" link
  (`admin/translations/export_translations`). One key at a time: `POST /admin/translations`
  with `namespace` (free text; a new namespace is created), `tr_key` (the downcased source
  string) and `text[<locale id>]` per locale. Locale ids differ per site: read them from the
  form, never assume.
- **Checking an import.** `admin/translations?namespace=<ns>&locales[]=<xx>` shows the values
  inside `<textarea name="locale[xx]">`, so the page text looks empty even when the import
  worked. Read the textarea values, or test the storefront.
- **`t` without `locale:` uses the session language (`request.locale`).** A `?locale=` URL
  parameter does **not** change it; the session changes only through
  `POST /session/set_locale` with `locale=xx`. When the language comes from data (a URL
  parameter, an order line), pass it explicitly: `| t: ns: '<ns>', locale: page_locale`.
  - **Pattern for "domain X forwards to the main domain but must keep its language":** forward
    to the main domain with your own query parameter (for example `?lang=fr`). A body script
    reads it, stores the pick (localStorage) so client-side defaults do not undo it, POSTs
    `/session/set_locale` with that locale, then `location.replace()`s the same URL without the
    parameter. Skip the round trip when the locale already matches, and keep other query
    parameters. At the registrar, turn path forwarding off when the target URL carries a query
    string. *Verified live on a customer site, 2026-11-26.*
- **Storefront language switcher** (template-level, Shopper 24): render the active locale into
  JS with `"{{ request.locale | default: website.locale | escape_json }}"`, and switch with
  `POST /session/set_locale` then `location.reload()`.
- **Proving a conversion to `t` keys:** capture the page text, `alt` and `aria` values in the
  target language before replacing hand-written copy with keys, capture again after; zero
  differences proves keys and translations match.

## Display Currency Switching on Shopper 24

Established 2026-08-24 by diagnosing a switcher that loaded, stored its selection,
repainted its own control, and converted nothing.

### 1. There is no class hook on prices

Prices render through the `currency` filter into whatever markup the surrounding
component happens to use. From the shopper24 corpus, by frequency:
`<span class="ml-auto">` (25), `<span class="ml-auto font-size-xs">` (14),
`<span class="ml-auto font-size-sm">` (12), styled `<td>` in email templates (9),
`<span class="text-muted font-size-xs">` (7), bare `<span>` (5), plus bare `<s>`,
`<b>`, `<strong>` and `<div>`. **On a product card the price is a bare `<span>`
with no class at all.** A selector list will always miss one.

> Signature: the switcher script is on the page, `localStorage` holds the
> selection, the control repaints — and no price changes. No console error,
> because `querySelectorAll` matched zero elements and the loop never ran.

### 2. Find prices by format, wrap once, then work off the attribute

Learn the format by rendering one known number through the platform rather than
assuming a delimiter, separator or unit placement:

```liquid
var BASE_CODE    = "{{ website.currency_code | escape_json }}";
var BASE_SIGN    = "{{ website.currency_sign | escape_json }}";
var FORMAT_PROBE = "{{ 1234.5 | currency | escape_json }}";
```

Build a regex from that, walk text nodes with a `TreeWalker`, and wrap each match
once in `<span data-price data-base="14.40" data-original="$14.40">`. Everything
downstream reads the attribute, which is exact and idempotent — reconverting can
never compound, and switching back to the store currency restores the original
string byte for byte. Skip `SCRIPT`, `STYLE`, `TEXTAREA`, `INPUT`, `SELECT`,
`OPTION`, `IFRAME`, `SVG`, and any subtree already wrapped. Match those tag names
case-insensitively (`svg` is lowercase in an HTML document).

The probe's unit text can differ between renders on the same store (see the `currency`
filter above), so accept every variant the store prints, and never make mounting the
switcher depend on the probe.

### 2b. The headline product price is inside a shadow root

On a Shopper 24 product page the main price is the web component
`<px-product-price product-id=".." design-id=".." initial="..." formatting-settings="{...}">`,
and its rendered text lives in an **open shadow root** (`el.shadowRoot.textContent`), not
in light DOM. A `TreeWalker` on `document.body` never enters shadow roots, so a switcher
converts the size chips (`span.px-filter-price`, light DOM) and silently leaves the
headline price alone. Other `px-` elements on a product page: `px-design-preview`,
`px-option-selector`, `px-option`, `px-image-upload`.

Fix: collect `document.body` plus every open `shadowRoot`, recursively; wrap and paint each
root; attach the `MutationObserver` to each root (`observe()` accepts a `ShadowRoot`). Add
timed re-runs (about 500, 1500 and 3000 ms), because a component can fill its shadow root
without any light-DOM mutation. Anything appended inside a shadow root needs inline styles;
document CSS does not reach it. When the size or option changes, `px-product-price`
re-renders its shadow root and the per-root observer catches it. Template-level (Shopper 24).
*Verified live on a client site by injection, 2026-11-18.*

### 3. Wrapping is itself a mutation — disconnect the observer during the pass

The cart flyout, quick view and load-more inject prices after load, so a
`MutationObserver` is needed. But the wrap-and-rewrite pass mutates the DOM, so the
observer must `disconnect()` for the duration of its own callback and
re-`observe()` afterwards. Without that the first conversion feeds itself and the
callback never settles.

### 4. The store currency is whatever the platform says, not what the brand implies

A brand's Shopper site can be configured in a currency the brand's country does not
use. Read the base from `website.currency_code`, convert relative to it
(`amount * target.rate / base.rate`), and **refuse to convert at all** when the base
is absent from the rate table. Leaving prices exactly as the platform rendered them
is better than deriving them from a guessed base.

Conversion is **display-only** in every case. Checkout, invoices and fulfilment stay
in the website currency set in Website → Config → Currency Formatting. Changing what
the customer is charged is that setting, not a switcher.

### 5. The tell when debugging one of these

```js
document.querySelectorAll("[data-base]").length   // 0 = the pass ran and found nothing
```

If the script is present and that count is zero, the problem is element-finding —
not the conversion arithmetic and not the control.

## Authoring Traps in Parent Snippets (2026-09-09)

Every item here was hit while editing a snippet on the Shopper parent, where the blast radius
is every child site at once.

### 1. Filters are not allowed inside an `{% if %}` condition

```liquid
{% if option_panels | strip == 'TRUE' %}   {# syntax error #}
```

This is a **syntax error, not a silent no-op**. On a parent snippet that is every child's
product page down at once. Assign first, then compare:

```liquid
{% assign option_panels = option_panels | strip %}
{% if option_panels == 'TRUE' %}
```

*Verified by test — a python-liquid render of the parent snippet refused to parse the filtered
form, 2026-09-08.*

### 2. A checklist `{% capture %}` is appended to an existing line, never given its own

Put the capture for a checklist value **at the end of an existing line** in the snippet body.
On its own line it shifts the leading whitespace of every option's output on every child site,
and `{%- -%}` whitespace-control markers do **not** save it. Appended to the end of an existing
line it emits nothing at all.

This is a real, visible diff on sites that changed nothing, which is exactly what a gated
parent change is supposed to avoid. *Verified by test — byte-identical render comparison
across 14 option fixtures, 2026-09-08.*

### 3. Checklist bodies carry no trailing newline, and that is load-bearing

A checklist body on the parent is **exactly its own bytes**: `admin/checklist/search` is four
bytes, `TRUE`. `capture` does not trim, so a body saved as `TRUE\n` never equals `'TRUE'` and
the flag **fails silently and permanently while looking correct in admin**.

Two defences, and you want both:

- `| strip` the capture in any **new** checklist reader.
- Keep the bodies clean regardless — the existing readers in the parent do not all strip.

This is the Liquid-side statement of the rule recorded in full, with its signature and the
generator fix, in `50_SHOPPER_TEMPLATE_REFERENCE.md` §17 (*A trailing newline in a value
snippet silently breaks every flag*), and summarised in the quirks table above.
*Verified by reading source — shopper24 CMS backup, 2026-09-01.*

### 4. Numbers arrive from Liquid as strings — `| plus: 0` before any comparison

Coerce before you compare. `| plus: 0` turns both `''` and nil into `0`.

`value.price` is the case that bites: on an option whose unpriced values export as `''` rather
than `0`, the common idiom `{% if value.price != 0 %}` **passes**, and the page renders
`+$0.00` against every free value.

```liquid
{% assign qq_value_price = value.price | plus: 0 %}
{% if qq_value_price > 0 %}+{{ qq_value_price | currency }}{% endif %}
```

*Verified by reading a variant export — priced values carried `price: '2'`, free values carried
`price: ''`, 2026-08-20.*

### 5. Navigation hrefs must be root-relative

Every storefront link in a navigation snippet needs the leading slash: `/site/shop/<path>`,
never `site/shop/<path>`.

A relative href resolves against the **current directory**, not the site root. From the
homepage `site/shop/x/y` resolves to `/site/shop/x/y` and works. From a page already at
`/site/shop/x/y` the browser asks for `/site/shop/x/site/shop/x/y` and gets the error page.

**The signature is what makes it hard to find:** the first link works, every link between
siblings fails. It presents as a collection or routing problem and is neither. Reported by a
photo lab client as "the first sub-category works from the homepage but switching between
sub-categories gives Error Found".

Diagnosis is a grep, not a click-through:

```
grep -n 'href="[^/#][^"]*site/' snippets/navigation__*
```

Anything it returns is a bug. **Mixed files are the normal case** — one group of links written
by hand alongside groups that were generated correctly.
*Verified by reading source and by live diagnosis, 2026-09-09.*

### 6. Sorting a Custom Type by a numeric field

- Make the sort field **required** and use a **high sentinel** for "last" (`99`). Nil values
  sort unpredictably.
- Sort **once at assignment** — `website.custom_types.<type> | sort: 'custom.<field>'` — and
  never re-sort. This is the `sort`-on-a-`Paginate` rule in the FILTERS section above.
- Skip excluded records **inside the render loop** with `unless`. That preserves the sort order
  without building an array with `push`, which is where nested sort keys fail silently.
- **Instances sort by the custom field's declared type.** A text field sorts
  lexicographically — `1, 10, 11, 12, 13, 2, 3…` in the admin instance list. The fix is to
  change the field's type from text to number; admin ordering corrects immediately, though the
  front-end page can lag behind on cache.

*Verified by reading source (a live Custom Type render loop) for the sort pattern; the
lexicographic-ordering symptom is confirmed by Pixfizz, not independently verified.*

### 7. A `custom_script`-mounted tool may have no `product` in Liquid scope

A tool snippet mounted from a template option's `custom_script` custom field can render with
**no `product` object in scope at all** (`productSeen: false`). Every product-level custom field
then silently falls back to the site checklist, and a per-product override is **dropped with no
error anywhere**.

Two build rules follow, and both exist so the failure is visible:

- The tool emits a **`data-product-seen` marker** on its root element.
- The tool logs an **init diagnostic** naming, per value, where it was resolved from.

**Ask for that line first when a tool misbehaves.** It splits "the tool is broken" from "the
tool never saw the product" in one paste, and nothing else does.
*Verified by reading source (custom tool build specs), 2026-09-08.*

## Two Silent Liquid Failures (2026-11)

**No filters inside a `for` tag.** `{% for ol in cart.orderlines | page_size: 1000 %}` is a syntax error ("Expected end_of_string but found pipe"). Inside a shipping service formula it broke the whole cart page on every add to cart. Use `{% for ol in cart.orderlines %}`, or assign the filtered list first and loop over the variable. Shipping formulas render on the cart page, so test one cart on the live site after every formula save. Platform-level. *Verified on a client site, 2026-11-09.*

**`asset_url` on a missing asset renders `src=""`.** `{{ 'name.avif' | asset_url }}` for an asset not uploaded to the site prints an empty `src` with no error; the browser shows a blank box or the alt text. Before delivering a snippet that references assets, check every `asset_url` name against the site's asset list. Audit check on a live page: images whose `getAttribute('src')` is empty. Platform-level. *Verified live, 2026-11-11.*

## Changelog
- 2026-06-01: Noted Shopify IDs live in chosen_variants.
- 2026-06-15: Added json_parse filter to Pixfizz-extended filters. Added assign_to_user / assign_to_cart optional params to the address_create form.
- 2026-07-07: Documented cart_clear, cart_unset and cart_delete forms in the Cart forms table, plus a clear/unset/delete comparison note.
- 2026-07-28: Added file_upload accessor note on ChosenOption (`uploaded_file.url` / `.filename`; `value`, `asset.url`, `thumbnail_url` and the `preview_url` filter do not work), the `thumbnail/{n}` path segment on UploadedFile, and the `cart[custom][field]` write pattern for `cart_update`.
- 2026-08-21: Added FORMS section with address_create form options (assign_to_user, assign_to_cart).
- 2026-08-29: Added Translation Keys — the `t` filter key is the source string downcased (so case-only variants collide and a capitalised key file matches nothing), `en` is an optional override, an export is not the full key set (346 exported vs 578 in code, union 856), keys absent from Liquid are not dead, `products`/`variants` are catalogue-driven, the importer takes the namespace from the file's top-level key so one file can carry all of them, `request.locale` is the language test, plus the bidi logical-order trap and the auto-match audit. Added Display Currency Switching — there is no class hook on prices, so find them by rendered format and wrap once into a data attribute; disconnect the MutationObserver during its own pass; read the base from `website.currency_code` and refuse to convert on an unknown base; conversion is display-only.
- 2026-09-09: Added Authoring Traps in Parent Snippets — a filter inside an `{% if %}` condition is a syntax error not a no-op; a checklist `{% capture %}` must be appended to an existing line or it shifts every option's leading whitespace; checklist bodies carry no trailing newline and `capture` does not trim; `| plus: 0` before any numeric comparison because `value.price` exports blank rather than zero; navigation hrefs must be root-relative and the failure signature is first-link-works-siblings-fail; sorting a Custom Type by a numeric field (required field, high sentinel, sort once, skip with `unless`, and text fields sort lexicographically); and a `custom_script`-mounted tool may have no `product` in scope, so it must emit `data-product-seen` and an init diagnostic. Added the two matching rows to KNOWN CMS LIQUID QUIRKS. Added a note that one `OptionType` covers both product variant types and template option types, so the two cannot be told apart from the template tree. Added the Website Redirects config shape (anchored `[regex, target]` pairs with an optional trailing slash). Added the 2026-09-02 platform change stopping Liquid objects being constructed when a project's design or product is missing, marked not verified.
- 2026-09-19: Corrected the `address_create` form options. Only one of `assign_to_user` and `assign_to_cart` may be `false`; the previous text said the two were independent and described setting both to `false`, which the platform does not accept. Corrected in both the FORMS section and the Form Types table, and added the signature.
- 2026-09-24: Recorded that `order.user` does not exist and that the `user` global carries the order's user inside order and orderline custom fields scripts.
- 2026-09-29: Website object: never use the undocumented website.products (admin-only objects, error hidden from admins).
- 2026-10-06: KNOWN CMS LIQUID QUIRKS: no `json` filter (unknown filters pass input through silently), `money` prints a bare number in emails, filters inside snippet arguments do not run, `{`/`}` in an email string literal fails the save silently. escape_json: build JSON by hand. snippet tag: scope note (email snippets get only named arguments plus `website`; Pages `page_content` case). Notes on Contexts: CORRECTED email context (Cart Abandoned gets `cart`), per-email variable table, other email-context behavior. Writing cart custom fields: no Cart object type, definitions live on Orders, test with a placed order. Request: `preview` query parameter is reserved and redirects to the editor. Website object: CORRECTED the parent `film/roll-builder` fix to pending. Paginate: every `website.*` list defaults to 20, exhaustive loops must set `page_size`, truncated-list symptom and `.size` diagnostic.
- 2026-10-06 (later): Projects forms: writing project custom fields with `book[custom][<field>]` hidden inputs in `project_create`, with the Public requirement and the 65,535-byte total.
- 2026-10-09: asset_url: a missing asset renders an empty string with no error.
- 2026-10-17: String Quoting: a literal `{` directly before a tag opens an output tag. Website Redirects: regex matches the path including the query string (end rules in `/?(\?.*)?$`), admin routes. asset_url: resolves the child's asset first, even in a parent snippet. snippet: CORRECTED storefront snippets do not see the caller's `collection`; a nested `{% snippet %}` call clears the caller's params (save and restore). Form Types: `user_update` accepts a partial post.
- 2026-10-22: String Quoting: the typographic apostrophe (`’`) can sit inside a single-quoted string (not verified by test). asset_url: missing asset seen again in a child's Pages `page_content`, with the check-before-save and assert-after-save steps; a Shopper 24 child falls back to the shopper24 parent's asset in a parent snippet, in Pages `page_content` and on a child page (one parent upload for images every child shares). Orderline: `is_draft` row names the API `draft` field and the admin "(Draft)" label. KNOWN CMS LIQUID QUIRKS: capturing into a global name (`website`) redefines it for the rest of the template.
- 2026-11-09: Pitfalls table: `asset_url` inside a quoted snippet argument (capture first). Website Redirects: rules apply to `/site/` paths, one rule for a collection and its sub-collections, create the target first, rules work within seconds, per-product query-string redirect pending confirmation (retire with `sold_out` and `hide_from_search`). redirect_to: literal and variable targets, real server redirect keeping the query string, top-of-page and parse-error caution.
- 2026-11-13: Website Redirects: never let a rule catch a platform route (/cart, /checkout, /v1/ ...), anchor root rules, test a real design tool Add to Cart after saving. New section Two Silent Liquid Failures: no filters inside a for tag (broke a cart page via a shipping formula); asset_url on a missing asset renders an empty src.
- 2026-11-21: asset_url: never paste a rendered `/fz/` URL into source (reasons, responsive example, exceptions, delivery check). currency: rendered unit text varies between renders, never gate UI on it. Request: `request.params` works in snippets and page Liquid with no query-string cache; `slice` on arrays; an empty trimmed snippet adds nothing. Translation Keys: CORRECTED item 6 (PyYAML `safe_dump` writes keys over 128 characters as complex keys and the import loads nothing); new item 10 (accepted locales list, default and enabled languages, import, export and per-key routes, textarea check, `t` follows the session not `?locale=`, `POST /session/set_locale`, switcher pattern). Display Currency Switching: new 2b (`px-product-price` renders in a shadow root; walk and observe every open root), case-insensitive skip list, probe variants.
- 2026-11-27: Form object: `form.recaptcha` needs every live domain on the key and falls back to hCaptcha with the keys cleared. redirect_to: answers 302 (no 301 known) and works inside a snippet. Translations: keeping a language when another domain forwards to the store (own query parameter, then `/session/set_locale`).
- 2026-12-21: CustomFields: `multitext` is a list (loop, never split). Orderline: `orderline.custom` row (public Order Line fields render in the cart). Project: `orderline.project.theme` is empty, use `orderline.project.design.id`.
