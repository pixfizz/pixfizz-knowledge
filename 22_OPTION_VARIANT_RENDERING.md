# 22 — Option & Variant Rendering

**Authority Scope:** Variant rendering behavior only.

_Last updated: 2026-12-21_

---

# Option / Variant Types and how Shopper renders them

This doc explains **what option/variant “types” exist in Pixfizz** and **how the Shopper template renders them** (based on the `product/px-options` and `product/px-option-cart` snippets you shared).

> Terminology note: Pixfizz UI calls these “Variants”, but the Liquid/snippets often treat them as generic `options` and render them via the same machinery.

---

## 1) The core `option.type` values (admin dropdown)

From the admin UI, these are the supported types:

- **Multiple Choice**
- **Text**
- **Number**
- **Color**
- **Font**
- **Image Upload**
- **File Upload**

In Shopper Liquid, those appear as `option.type` values (e.g. `'text'`, `'number'`, `'color'`, `'font'`, `'image_upload'`, `'file_upload'`). **Multiple Choice** is the default “else” path (typically rendered as radio buttons / tiles) unless an `option.custom.selector` overrides it.

---

## 2) Shopper entry points: where options are rendered

Shopper commonly renders options in two places:

- **On product pages** (static + design products):
	- Design product flow often renders:
		- Template options: `options: design.template_options` with `parameter_name: 'template_options'`
		- Product variants: `options: product.variants` with `parameter_name: 'variants'`
	- Static product flow renders product variants only.
	- Template options render **above** product variants on the product page. Platform-level. *Observed 2026-10-22; evidence method not recorded, not verified by query.*

- **In cart** (cart line item editing / display):
	- Cart uses a cart-specific snippet (commonly `product/px-option-cart`) to render option controls more compactly.

---

### 2.1 Options in the photo prints flow

**In the photo prints flow, options render per size and only on Cropping & Options.** A print size product's variants and template options appear only on the second screen of `/site/prints`, one block per size that has prints, never on the size-selection screen. Only `multiple_choice` options are listed (a chosen value's triggered children follow). The control is `option.custom.selector` when set, else image buttons when the values have images, radio buttons under 5 values and a dropdown otherwise (`product/photo-prints-option`). Defaults come from `is_default`. **`custom.hidden` is not passed to the photo prints component, so a variant hidden on the product page still shows in the flow.** Platform-level (photo prints component). *Verified by reading the live CMS bundle and the Shopper 24 backup, 2026-11-02.* See `50_SHOPPER_TEMPLATE_REFERENCE.md` § 25.

**Cut print products never use a Layout template option or element substitution.** Not for border vs full bleed, not for anything else: in the photo print flow an element substitution can swap the element and break the customer's crop. Finish (for example Luster, Glossy) and border vs full bleed live on the **Product Attribute** as variants, and production reads them through a value custom field such as `channel`. Correct structure: a visible Finish variant, then one child "Layout Options" variant per finish value (triggered by that value), **visible**, each value carrying its production code. A visible top-level Layout variant without codes beside a hidden coded child is wrong: the customer's border choice never reaches production, because the hidden child stays on its default. When adding a size to a lab's cut print range, list the structure on **every** existing cut print product of that site first (code, published, parent, production code), pick one that is right, not the nearest size, and copy its variant set by export so the codes match (§ Variant Type Exports). Platform rule for the cut print workflow. *Stated by Pixfizz, 2026-11-16; the doubled structure was found on 20+ sizes of one client site and copied to 13 new sizes before it was caught.*

## 3) Global display gating and nesting

### 3.1 Kiosk-only options
Options can be conditionally displayed based on kiosk mode:

- If `option.custom.kiosk_mode_only` is truthy:
	- Shopper checks kiosk mode (`helpers/is-kiosk-mode`)
	- Only displays the option if `is_kiosk_mode == 'TRUE'`
**Trap: a missing boolean definition hides the option on the website.** On a site with no boolean custom field definitions for the option flags (`kiosk_mode_only`, `edit_from_cart`, `hide_label`, `hide_pricing`, `hide_value_labels`), an imported option stores them as the text `"false"`, which Liquid reads as truthy, so `product/px-options` drops the option with no error. Seen on a custom-script mount option that was stored (visible in `/v1/themes/<id>`) and never rendered. Check: `JSON.stringify(option.custom.kiosk_mode_only)` must return `false`, not `"false"` in quotes. Fix: create the boolean definitions on the site's option object; the values then read as booleans. Platform-level (definitions per site) meeting template-level (Shopper 24 `product/px-options`). *Verified by query and by reading source (Shopper 24 parent), 2026-09-28.* See § Unset Booleans Export as the String `'false'`.

**The same trap arrives with a template export from another site.** An export carries the source site's option custom keys (seen: `kiosk_mode_only`, `hide_label`, `hide_pricing`, `edit_from_cart`, `hide_value_labels`, `fill_placeholder_text`, all `false`). A target site with no definitions for those keys stores each as the string `"false"`, so the option, including a `custom_script` mount, renders in kiosk mode only and the tool never mounts on the website, with no error anywhere. Two ways out:

- **Clear the keys:** post the option's custom form with each key blank (`template_option_type[custom][<key>]=`), plus `_method=patch` and the page token. A blank value deletes the key; in the verified case the other keys (`custom_script`) were kept. Unconfirmed: `18_ADMIN_NAVIGATION.md` § Bulk Update Tools says fields left out of this form are blanked, so read the option back after posting.
- **Prevent it:** before importing a template or option export, strip every option custom key the target site has no definition for. The site's definitions are listed at `/site/<site>/admin/custom_field_definitions?type=TemplateOptionType`.

*Verified by query on a shopper24 child, 2026-10-05.*

**Product custom keys carry the same trap.** A template export also carries the source products' custom keys, for example `hide_design_options: 'false'` and `prepay_only: 'false'`. On a site with no Product definition for them they store as the string `"false"` (visible in `/v1/products/<id>.json`). `product/design-now` renders template options only `unless collection.custom.hide_design_options or product.custom.hide_design_options`, so **no design options render** (an upload "does nothing" because it is not on the page), and `pages/checkout2` forces prepay. Symptom: `/v1/themes/<id>` lists the option but the product page has zero `px-option` elements. Check that `JSON.stringify(product.custom.hide_design_options)` returns `false`, not `"false"`. Fix: create the boolean definitions under Settings → Custom Fields → **Product Attributes** (URL type `Product`) and save the product; prevent it by stripping false product custom keys before import. Platform-level (definitions per site) meeting template-level (Shopper 24). *Verified by query and by reading source, 2026-10-14.*

### 3.2 Triggered / child options (conditional logic)
Options can have children (`option.children`), and child options can be shown based on a trigger:

- Parent option may include `option.trigger_value`
- Child option rendering can include `trigger="{{ child_option.trigger_value.code }}"`

Shopper renders children recursively, e.g.:

```liquid
{% snippet 'product/px-options',
	options: option.children,
	chosen_options: chosen_options,
	parameter_name: parameter_name,
	design: design %}
```

**What the server renders.** A child variant triggered by a parent value is rendered as
`<px-option code="CHILD" trigger="PARENT_VALUE_CODE">` nested inside the parent's
`<px-option>`, after the parent's own controls. Every branch is in the HTML, each with its own
default radio checked (`checked` = default value). A tool finds the tree with
`host.querySelectorAll('px-option[trigger]')` filtered to direct children
(`o.parentElement.closest('px-option') === host`). When pricing alternatives through
`price_forecast`, drop every child of the tree from the query and add only the chosen parent's
own child, or the platform prices a mixed selection. Platform-level (Shopper product page).
*Verified by reading server HTML, 2026-11-22.* Not verified: whether inactive branches' inputs
are disabled at runtime or only hidden.

---

## 4) The important “selector” overrides (`option.custom.selector`)

Even when `option.type` is the same, Shopper can render **very different UI** via `option.custom.selector`.

These are the selectors explicitly handled in the snippet you provided:

### 4.1 `textarea` (Text option rendered as textarea)
- Applies when `option.type == 'text'` and `option.custom.selector == 'textarea'`
- Renders `<textarea ... rows="4">`
- **Defect seen in the parent `product/px-option` (2026-10-13):** the textarea branch printed indentation and newlines between `<textarea ...>` and `</textarea>`, so every textarea started with whitespace as its value (length 72 on an "empty" field). `required` then never blocks an empty textarea and the placeholder never shows. Fix: no whitespace between `>` and `</textarea>`. If an empty textarea passes `required`, check this first, including any child override of `product/px-option`. Template-level (Shopper). *Verified by reading source and live DOM, 2026-10-13; whether the parent fix has shipped is not verified.*

### 4.2 `color` (Multiple choice rendered as swatches)
- Applies when `option.custom.selector == 'color'`
- Renders radio buttons with SVG swatch tiles
- Uses `value.custom.hex` for the swatch color
- **`admin/checklist/hide-color-label` did not reach this branch** until a parent fix on 2026-10-08. The checklist capture ran only inside the `option.type == 'color'` branch; this branch tested the same variable without setting it, so value names always showed. The parent fix repeats the capture right after `{% elsif option.custom.selector == 'color' %}`. A child with its own override of `product/px-option` keeps the defect: list the child's snippets before calling a parent fix done. `option.custom.hide_value_labels` does not reach this branch. Hover names already work (`title` plus `data-toggle="tooltip"` on the swatch). Template-level (Shopper 24). *Verified by reading source and by query, 2026-10-08.*

- **Variant label images are served as PNG.** Shopper 24 renders a variant value's label image as `cdn.../thumbnail/300/~/<name>.png` with no `format/webp`, so a photo swatch costs about 180 KB at 300 px whatever the asset's own format. Product gallery images already use `format/webp`. Keep label images small and simple. Template-level (Shopper 24). *Verified by reading the live HTML, 2026-10-26.*

> Separate from `option.type == 'color'`, which can render either a palette picker (`option.color_palette`) or an `<input type="color">`.

### 4.3 `checkbox` (Multiple choice rendered as checkbox)
- Applies when `option.custom.selector == 'checkbox'`
- Uses the **first value** for checked/unchecked logic
- Renders `<input type="checkbox" ...>`

### 4.4 `dropdown` (Multiple choice rendered as select)
- Applies when `option.custom.selector == 'dropdown'`
- Renders `<select>...</select>`
- Can display:
	- `value.custom.price_label`, else
	- `value.price` formatted via `currency`
	- Supports negative pricing display (minus sign formatting)

### 4.5 `slider` (Multiple choice rendered as range input)
- Applies when `option.custom.selector == 'slider'`
- Renders `<input type="range" ...>`
- Uses a JS map of `value.code -> value.name` to show a friendly label

### 4.6 `quick-quantity` (Multiple choice rendered as per-value quantity inputs)
- Applies when `option.custom.selector == 'quick-quantity'` **and** `support_quick_quantity` is true
- Renders a grid of numeric inputs (one per `option.values`)
- Uses `data-parameter-name` and `data-value-code` so JS can transform them into the expected param structure

This selector is crucial for “matrix style” purchasing (e.g., multiple sizes/finishes at once) without forcing the customer to add multiple separate line items manually.

**The chosen size never reaches `px-option-selector`, so the button price is wrong.**
Verified live, 20 August 2026, on an apparel client's product. The branch renders its
number inputs with **no `name` attribute** by design — `handleAddToCart` synthesises
`variants[<code>]` onto the FormData at submit time. `px-option-selector` only tracks
named form controls, so the size is never part of its selection set, and
`px-product-price` therefore prices the product as though no size were chosen: base
× quantity, with no value-price adjustment, whatever the shopper picks.

**The cart is unaffected.** The project is created with `variants[<code>]` set, so the
orderline prices correctly. Verified on that site: adult sizes billed at the higher rate
while the button showed the base. Say this plainly to a client before it reads as a
revenue bug — it is a display fault, not a revenue bug.

**Three hardening rules for any quick-quantity add-to-cart handler.** Verified by
debugging, 20 August 2026.

1. **`evt.currentTarget`, never `evt.target`.** `<px-product-price>` sits inside the
   button, so clicking the price makes `evt.target` that element and `evt.target.form`
   `undefined`. `new FormData(undefined)` throws *after* `preventDefault()` has already
   fired, so the click silently does nothing.
2. **Scope the input query to `button.form`,** not `document`. A duplicate button or a
   sticky bar otherwise collects the wrong set of inputs.
3. **Post the cart adds sequentially (`for … await`), never `Promise.all`.**
   Simultaneous `/cart/add_print_product` calls are a read-modify-write race on the cart
   session. Cost is N serial round trips instead of N parallel, and it cannot lose a
   line. Also guard on `book.id` being present and re-enable the button in a `catch`, so
   a failure is visible rather than a silent redirect.

**The cloned-button trap.** A sticky add-to-cart bar produced with `cloneNode` carries
the `add-to-cart-button` class and the live `px-product-price` element but **not the
click listener** — listeners are not cloned. Clicking it submits the form natively:
one orderline, quantity equal to the grid total, and the size falling back to the option
default.

**Diagnostic.** DevTools console only — `getEventListeners` is not available to page
scripts:

```js
[...document.querySelectorAll('button')]
	.filter(b => /add to cart/i.test(b.textContent))
	.map(b => ({ cls: b.className, inForm: !!b.form, listeners: Object.keys(getEventListeners(b)) }))
```

More than one entry means a second add-to-cart button exists, typically a sticky bar.
One entry with no `click` in `listeners` means binding never ran, or a fragment reload
replaced the button after `bindCartButtons`. One entry with `click` present means the
handler is fine and the parallel posts are racing.

**Translation gap.** The quick-quantity branch prints `{{ value.name | escape }}` while
every other selector uses `{{ value.name | t: ns: 'variants' | escape }}`. Size names do
not translate on a multilingual site. Verified by reading source.

### 4.7 Text option input constraints (`min_length`, `max_length`, `pattern`)

Applies when `option.type == 'text'` (and `option.custom.selector` is not `textarea`).

The platform exposes three validation properties on the `OptionType` object that map directly to HTML input attributes:

| Liquid property | HTML attribute | Notes |
|---|---|---|
| `option_type.min_length` | `minlength` | `nil` if not set |
| `option_type.max_length` | `maxlength` | `nil` if not set |
| `option_type.pattern` | `pattern` | `nil` if not set; value is a regex string |

These are configured in the admin under the option type's settings (Max Length field + Pattern field). The Pattern field tooltip confirms it is applied as an HTML `pattern` attribute, which triggers native browser validation.

**Pattern format notes:**
- The value is a standard HTML pattern regex (anchored implicitly to the full input value by the browser).
- Do not wrap in `/` delimiters — the value is used directly as the `pattern` attribute string.
- Example allowing upper and lowercase letters, digits, whitespace, and common punctuation: `[A-Za-z0-9\s&,.']*`
- The original parent template default (uppercase only) is: `[A-Z0-9\s&,.']*`

**Rendering note:** Whether `min_length`, `max_length`, and `pattern` are passed through as attributes on the rendered `<input>` in cart context (`product/px-option-cart`) has not been confirmed — verify against the live snippet if this matters for a specific implementation.

### 4.8 `toggle` (2-value Multiple choice rendered as an animated switch)

- Applies when `option.custom.selector == 'toggle'` **and** `option.values.size == 2`.
- Renders two visually-hidden radio inputs (first value = off side, second value = on side) plus a CSS-only switch control. No JavaScript is used, so it survives AJAX re-injection without a `style onload` re-init.
- Radios always submit a value, so the off side is never an empty submission (a lone checkbox would submit nothing in its off state).
- The active state is driven entirely by `:checked ~` sibling rules in CSS:
	- knob slides via `transform: translateX(...)`
	- track border and knob recolour to the site primary
	- the active flanking label is emphasised
- ON-state colour comes from `{% snippet 'style/color-primary' %}` referenced inside `style/custom.css` (custom.css is Liquid-processed, so the snippet resolves there). Note the snippet is `style/color-primary`, not `style/primary-color`.
- Click-to-flip is achieved with two overlapping empty `<label>` click targets that swap `pointer-events` by state — no script needed.
- Each radio carries an `aria-label` from its value name, so accessibility is preserved even when visible labels are hidden.

**Fallback / guard:**
- If values != 2, the branch is skipped and the option falls through to the default radio rendering. It cannot break the form.
- Mark one of the two values as **default** in admin so the initial state is predictable.

**Optional bare switch (no flanking labels):**
- Boolean custom field `option.custom.toggle_hide_labels`: when set, adds the `px-toggle-no-labels` class to the wrapper, which hides the value names (`.px-toggle-name`) and shows just the switch.
- Test as a real boolean (`{% if option.custom.toggle_hide_labels %}`), not a string comparison.
- Custom fields are site-specific and do not inherit parent → child, so set this on the site where the option lives.

**Pricing display note:** unlike `dropdown`, this selector does not show price deltas next to the values by default. If a toggle value carries a price, append it to the value name in the branch (or use `dropdown`).

**Where it lives:** `toggle` is a branch added to the Shopper snippet `product/px-options` (template layer). Add it on the parent (`shopper24`) to make it available everywhere, or override `product/px-options` on a single site to scope it. The CSS belongs in that site's `style/custom.css`.

### 4.9 `hide_value_labels` (hide the text under image thumbnails)

Template-level (Shopper 24 `product/px-options`). *Verified by reading source, 2026-09-10.*

`product/px-options` renders a value label under every thumbnail on an image-based multiple choice option. The per-option boolean custom field `hide_value_labels` (Variant Options object) hides those labels. Ticked hides them; unticked (default) shows them. No effect on options whose values have no image: there the label is the control.

- `option.custom.hide_label` hides the option title, not the value labels. `option.custom.hide_pricing` hides the price overlay only.
- `admin/checklist/hide-color-label` (site-wide, `TRUE`) covers only the two color branches (`option.color_palette` swatches and `option.custom.selector == 'color'`; the second only since the 2026-10-08 parent fix, and not on a child that overrides `product/px-option`, § 4.2). An option whose code contains "color" but whose values are asset images renders through the generic image branch, inherits the color font sizing, and is not reached by the color checklist. Use `hide_value_labels` there.
- Read it as `option.custom.hide_value_labels and option.custom.hide_value_labels != 'false'` (§ Unset Booleans Export as the String `'false'`).
- The custom field definition must exist on the site's option object before it can be ticked. An Override Snippet of `product/px-options` on a child site pins the old snippet and never receives the parent change.
- **Value labels under image tiles truncate at about 6 characters.** Keep value names short and distinct in their first few characters; two values that both showed as "Gold" was the failure seen. *Observed live, 2026-10-14.*

Snippet Description (for the custom field): "Hides the text label under each thumbnail on an image-based multiple choice option. Ticked hides the labels, unticked (default) shows them. Has no effect on options whose values have no image."

---

## 5) Upload-specific behaviors

### 5.1 `image_upload` (`option.type == 'image_upload'`)
Shopper renders a `<px-image-upload>` web component with:
- sources: `local galleries qr` (varies; multi-upload group uses `local qr`)
- optional crop: `crop-aspect-ratio="{{ option.crop_aspect_ratio }}"`
- optional DPI: `minimum-dpi="{{ design.template.minimum_dpi }}"`
- optional accept: `accept="{{ option.custom.accept }}"`
- optional “no element substitutions”: `data-px-no-element-substitutions`
- optional “no pricing”: `data-px-no-pricing`
- optional image adjustments driven by admin checklist:
	- `enable-image-filters-image-upload`
	- `enable-image-color-image-upload`
	- When either key is TRUE, `product/px-option` puts `image-adjust-tool-image-filters` / `image-adjust-tool-image-color-adjustments` on **every** image upload on the site; the attribute's presence enables the control, its value is ignored. Template-level. *Verified live, 2026-10-24.*
	- `px-image-upload` copies every `image-adjust-tool-*` attribute onto the crop modal at the moment Adjust is clicked. A tool that removes the two attributes before that click gets crop and rotate only for that one upload, without changing the site setting. Platform-level. *Verified by reading source (cms_bundle 20261023172211) and live, 2026-10-24.*
**Value and crop (platform-level, the `px-image-upload` web component):**
- The upload lives in the component's `value` attribute as `db:<image id>`, optionally followed by crop data `@{l:..,t:..,r:..,z:..}`; no crop is plain `db:<id>`. `px-multi-image-upload` carries it the same way. The option code differs per template (`photo`, `upload-image`), so find the control by tag, scoped to its `px-option` where there are several. `px-option-selector` fires a bubbling `change` after an upload. *Verified by query and by reading source, 2026-09-26 and 2026-09-29.*
- Setting `value` to `db:<existing image id>` from script updates the hidden input and fires that `change`, which tests an upload flow without the dialog. *Verified by query, 2026-09-26.*
- **`crop-aspect-ratio` is an observed attribute.** Setting it on the page (`8in/10in`, `10in/8in`) changes the Adjust dialog's crop box at once, with no reload. One upload option can therefore serve several placeholder shapes (orientation, presentation) with the ratio set from the page; one upload option per shape loses the photo when the customer switches. A crop made for the old ratio stays in the value: reset it to `db:<id>` when the shape changes. *Verified live, 2026-09-29.*
- **With no Crop Aspect Ratio on the option, Adjust shows no crop box at all**: the customer can only filter, rotate and reset, and the photo fills the placeholder centered. *Verified live, 2026-09-29.*
- The Adjust dialog copies every `crop-*` attribute of the upload onto `px-image-adjust-tool` (prefix stripped) when it opens. `crop-rotation-mode` is also observed; its values are unknown.
- Not verified: a crop moved by hand after a ratio change, end to end into the production file.
- **`crop-aspect-ratio` on a template option belongs to the template**, so every design on it shares one ratio. Designs whose photo windows differ (a round window on one design, a rectangle on another) need the page or tool to set the ratio per design (above: the attribute is observed). *Verified live, 2026-10-24.*
- **What the crop value means** (platform-level; read from cms_bundle 20261023172211 and checked against the real bundle in a test harness, crop box within 0.6% over ten cases, 2026-10-24):
  - Keys: `l`, `t`, `z`, `r`, each omitted when 0; color keys `crop:0`, `gry`, `sep`, `brt`, `sat`, `cnt` may follow.
  - Crop box: the largest box of `crop-aspect-ratio` that fits inside the rotated image, divided by `1 + z/100` when `z > 0`. `z < 0` is shrink to fit (only when enabled).
  - Box centre = image centre + (`-W*l/100`, `-H*t/100`) in the image's own axes (W, H unrotated), rotated with the image. A positive `l` moves the box left.
  - `r` is 0, 90, 180 or -90 in image rotation mode. Rotate adds 90, wraps 270 to -90, and resets `l`, `t` and `z`.
  - The geometry is relative, so any resolution of the same image gives the same crop.
- **`px-image-upload` fires no event of its own on upload or on crop Submit**: watch its `value`, `img-src`, `img-width` and `img-height` attributes (`px-image-adjust-tool` fires `confirm` and `cancel`). After an upload `img-src` is the largest thumbnail and `img-width`/`img-height` are the original pixels; the full-resolution URL is only in the upload-success result (`detail.files[0].result.url`). *Verified by reading source, 2026-10-24.*
- **Putting a photo back by script.** The `value` setter writes the hidden input but fires no event and draws no thumbnail. To restore a photo: set `img-src`, `img-width` and `img-height`, set `value = 'db:<id>'`, call the element's `refreshThumbnail()`, then dispatch a bubbling `change`. **The thumbnail shows only when the element has the `thumbnail` attribute**; a product page whose element lacks it shows no thumbnail even after a real upload. For a guest's own upload, `GET /v1/images/<id>.json` on the storefront answered **500** (403 for a library image), so read the photo's size from `img-width` / `img-height` instead. Platform-level. *Verified by query on a client storefront, 2026-10-30.*
- **An `image_upload` design option value `db:<site image id>`** set at project create (`POST /v1/books.json`) is placed into the target `<image>`; the stored project drops `placeholder` and `crop` from that element. A **text** design option fills every text element with its target name on every page (front and back from one value). *Verified by production render, 2026-11-03.*
- **The crop modal re-renders its crop box on every change.** `.px-image-upload-crop-modal-overlay` is prepended to `body`; anything added inside `.px-crop-box` is wiped, while a `::after` rule on `.px-crop-box` survives. *Verified by reading source, 2026-10-24.*
- A `px-image-upload` outside `px-multi-image-upload` is not touched by `px-option-selector`, but its hidden input still posts with the form unless its `name` is removed. *Verified by reading source, 2026-10-24.*

- **An image upload option crops the customer's image to fill, whatever the element says.** With no crop props on the `db:<id>` value, the server crops to fill even when the page XML element has `crop="false"`. To keep a logo whole, add a hidden multiple-choice option whose single default value carries an `image_crop_flag` element substitution with cropping off; image upload options have no substitution panel of their own. Whether the option's Crop Aspect Ratio field also drives this is not tested. Platform-level. *Verified on a Pixfizz test site, 2026-10-05.* Details: `17_DESIGN_TOOL.md` § Image crop flag.

**A `pdp_layout` size or orientation switch clears the uploaded photo.** A Size or Orientation filter switch (or Back / Forward) on a `pdp_layout` page resets every template option to its default. `px-image-upload` declares `pxNoRerender = "children"`: the morphdom swap of `main` keeps its children but copies its attributes from the server HTML, so `value` and `img-src` are cleared. Fix pattern: `26_CUSTOM_DESIGN_TOOLS.md` § 4 Rules for a mount block. Template-level. *Verified by query and by reading the live cms_bundle, 2026-11-19.*

### 5.2 `file_upload` (`option.type == 'file_upload'`)
Shopper renders a `<px-file-upload>` component.
- Accept is `image/*,.pdf` unless `option.accept` is set. (Corrected 2026-10-13: was "unless overridden".) **`option.custom.accept` is ignored on `file_upload`** (`product/px-option` reads `option.accept`), while `image_upload` does read `custom.accept` (§ 5.1). The platform itself accepts other types (a .docx uploaded by script). *Verified by reading source and by query, 2026-10-13.*
- Can display existing uploaded file name / URL.
- **Programmatic injection:** `px-file-upload` exposes a real
  `input[type=file]`, so a script can inject a File via a `DataTransfer`
  object (`input.files = dt.files; input.dispatchEvent(new Event('change'))`).
  `px-image-upload` does **not** — it is built for interactive gallery/QR
  selection, exposes only a hidden `input[type=hidden]` and an "Upload"
  button, and creates its file input lazily inside the dialog. To attach a
  script-generated file to an option, use `file_upload`, not `image_upload`.
- **Read-only vs hidden:** for a script-injected upload the option must be
  `hidden: true` (invisible to the customer) with `read_only: false`. A
  `read_only: true` upload renders a hidden value input plus a read-back chip
  with no file input to inject into.
- **Markup printed after the component lands inside it.** `product/px-option` prints `<px-file-upload ... />` self-closing; HTML ignores a self-close on a custom element, so everything printed after it in the same option (the help text div, `product/px-pdf-detection` output, any added snippet) ends up **inside** the element. Target it accordingly.
- **The required check sits on the component's own internal button** (custom validity "Please upload a file"). If the component is hidden or restyled, the browser has nowhere to show the bubble and Add to Cart silently does nothing. Catch the `invalid` event in the capture phase on the form, filter to the component, `preventDefault()`, and show your own message. See § A Required File-Upload Option Behind a Trigger Silently Kills Add to Cart.
- A script-injected file (DataTransfer, above) sets `value` to `db:<id>` plus `file-name` and `file-url`, exactly like a picked file.
*Verified live, 2026-10-13.*
- **A file option's value must be `db:<file id>`.** `px-file-upload` posts to `/upload/file` (field `data`) and stores `db:<id>`. A tool that writes a file option itself must use the same form: a bare id is saved on the project but its uploaded file stays empty, so the orderline preview and checkout ignore it. Platform-level. *Verified by reading source (cms_bundle 20261023172211) and by query, 2026-10-26.*
- **Filling a file option the way the component does.** `px-file-upload`'s own success handler sets the element's `value` attribute to `db:<id>`, then `file-name` and `file-url`; the `value` setter writes and enables the hidden input `variants[<code>]`. A tool that already has a file URL (for example from the upload dialog, which sends a PDF to `/upload/image`) can get the `id` by copying it with `POST /upload/file` and `url=<url>&name=<filename>` (`61_PIXFIZZ_API.md` § 6, *Upload a file*), then set the attributes in that order, with no second upload. *Verified by reading source (Shopper 24 bundle, 2026-11-04); copy route verified by query, 2026-11-04.*
- `px-file-upload`'s default maximum size is `150m` (`DEFAULT_MAX_SIZE` in the element), unlike `px-image-upload`'s 50 MB. Platform-level. *Verified by reading source, 2026-11-04.*
- **A file option can be set after the project is saved:** `PUT /v1/books/<id>.json` with `book[template_options][<code>]=db:<id>`. The cart line follows the project, so a line already in the cart picks it up. *Verified by query, 2026-10-26.*
### 5.2b Targeting a specific upload by option code
Every option is wrapped in `<px-option code="...">`. When a product has more
than one upload option, scope any DOM query to the wrapper —
`document.querySelector('px-option[code="X"] px-file-upload')` — rather than
grabbing the first upload on the page. When a code is given and no match is
found, return null rather than falling back to the first upload, or an
injected file lands in the wrong option.

### 5.2c Input names differ between the product page and project-edit
The same variant or option is submitted under a different input name depending
on which page the shopper is on:

- **Product page:** `variants[<code>]`
- **Project-edit:** `book[options][<code>]`

Any script that reads or writes an option value must therefore **suffix-match**
the input name (`name.endsWith('[' + code + ']')`) rather than matching the full
string. An exact match on `variants[<code>]` works on the product page and
silently finds nothing on project-edit. The user-visible symptom is a saved
project opening with its settings reset when the customer edits it.

Hidden inputs count. A read-back routine that only inspects checked radios and
selects will miss values that project-edit renders as `input[type=hidden]`.

What project-edit renders (`/site/project-edit?cart=t&project_id=<id>`), platform page form meeting template-level (Shopper 24), *verified by query 2026-10-13 and 2026-10-16*:
- The form is `form#project_update`: action `/v1/books/<id>`, hidden `_method=put`, target `/site/cart`. Variants post as `book[options][<code>]` (hidden when the variant is hidden), template options as `book[template_options][<code>]`, both carrying the saved values. There is no `#project_create` and no `.product-single` row.
- File options render `px-file-upload` with value `db:<id>`, `file-name` and a public `file-url` the page can fetch.
- The template option `custom_script` mount renders here too, so a tool mounted on the product page also boots on project-edit (cart Edit).
- The submit is `.save-to-cart-button` ("Save and return to cart") inside the form; a tool can hide it and call `form.requestSubmit(button)` after writing its values, and the cart line stays the same project.
- **A tool that writes its defaults on mount overwrites the saved values before the customer touches anything.** Read the server values first, then write.
- What the page lacks (no price, no `product_id`) and how a tool reopens its own state: `26_CUSTOM_DESIGN_TOOLS.md` § 6.

### 5.3 Multi-upload groups (`option.custom.multi_upload_group`)
This is a key advanced behavior.

If `option.custom.multi_upload_group` is set, Shopper:
- Opens a wrapper `<px-multi-image-upload ...>`
- Groups multiple upload options under a single upload experience. **The group value is shown to the customer as the group heading**, exactly as typed (a value `grid` showed as a lowercase "grid"), so use a customer-readable word such as `Photos`. *Observed live, 2026-10-24.*
- Starts the wrapper when the group changes vs `previous_option.custom.multi_upload_group`
- Closes the wrapper when the group changes vs `next_option.custom.multi_upload_group`

This allows “upload many images” flows while still storing each uploaded image against a distinct option code.

- The grouped control shows one "Upload N images" button; each slot then gets a drag handle, a thumbnail, Upload Image and Adjust, and slots can be reordered by drag. *Observed live, 2026-10-24.*
- **Grouped options must be adjacent in option order**: the wrapper opens and closes whenever the group value changes between neighbours, so a different option between two members splits the group.
- A design with two or more photos needs `multi_upload_group` on **every** upload option, same value; without it Shopper renders separate Upload Image buttons (`19_XML_TEMPLATE_REFERENCE.md` § Drawing Order, Groups and Other Elements).
- **Upload progress** (platform-level, `px-upload-dialog` progress screen): the progress card is the upload dialog itself, `<dialog class="px-upload-dialog" data-screen="progress" open>` (non-modal), in light DOM. Markup `.px-ud-progress > .px-ud-spinner + .px-upload-info`, text labels `upload-info-text` ("Uploading...") and `upload-info-extended-text` ("Uploading {{count}} of {{total}}..."), close button `.px-ud-close`. Platform CSS fixes it to the bottom (`position:fixed; bottom:16px`). Restyle from Shopper CSS with `html body .px-upload-dialog[data-screen=progress]`. *Verified by reading source (cms_bundle 20261023172211) and live with a scripted 4-file upload, 2026-10-24.*

---

## 6) Pricing and substitutions flags (important for rendering + behavior)

Shopper passes these flags into many inputs/components:

- `option.has_element_substitutions`
	- If false: `data-px-no-element-substitutions`
- `option.has_pricing`
	- If false: `data-px-no-pricing`

Meaning: **an option can exist purely for substitutions**, purely for pricing, both, or neither, and Shopper can explicitly tell Px components to ignore certain behaviors.

### 6.1 `data-px-no-element-substitutions` keeps an input out of preview URLs

When the attribute is on an option input, the preview widget does not use that input to build `/preview.svg` URLs. Shopper adds it when `option.has_element_substitutions` is false. To force it per option (for example long text the preview pages do not render), check a boolean custom field on the template option first, in `product/px-option`:

```liquid
{% if option.custom.skip_for_previews %}
	data-px-no-element-substitutions
{% else %}
	{% unless option.has_element_substitutions %}data-px-no-element-substitutions{% endunless %}
{% endif %}
```

- Create the boolean `skip_for_previews` definition on Template Options on the site first. The field name in admin must match the Liquid exactly: a near-miss name stores a value nothing reads.
- Prefer this to intercepting the preview request to strip parameters.

Template-level (Shopper `product/px-option`) over platform preview widget behavior. *Confirmed by Pixfizz, 2025-05; not re-tested by query.*

### 6.2 Selected options are written into the page URL

`<px-option-selector onchange="storeOptionSelectionIntoURL(this)">` in `product/design-now` writes every selected option into the page URL on change. This is what carries values across a product switch on the same product form.

- Long text values (for example generated story paragraphs) make the URL too long: the product page crashes and the project can be saved corrupted. Short values are harmless (`27_LIVE_FINISH_AND_3D_PREVIEWS.md` observes it with `lf_mount`).
- Do not remove the handler if shoppers switch products on the form. Exclude the long-value options from it (an ignore list in `product/design-now`), keep those values in a client store or in project custom fields (`50_LIQUID_REFERENCE.md` § Projects), and refill the inputs on `pageshow` and `px.fragmentsReloaded` (`17_DESIGN_TOOL.md` § Restoring Input Values After a Product Switch).
- A text option value is capped at 1,024 characters regardless (`51_CUSTOM_FIELDS_REFERENCE.md` Key Notes).
- **`pushState` on custom domains, `replaceState` on `*.pixfizz.com`.** `product/design-now` branches on `request.host contains 'pixfizz.com'`: on a `*.pixfizz.com` address every write replaces the history entry; on a lab's own domain each write adds one. A custom design tool that writes options programmatically can add several long entries per upload, so Back steps through copies of the same page, and reloading one of those URLs prefills the form from stale values. The fault never shows on a `*.pixfizz.com` test site: **test tool Back behavior on a custom domain**. *Verified by reading source (shopper24) and live on a client custom domain, 2026-10-23.*
  - Fix pattern (template-level, no platform change): `storeOptionSelectionIntoURL` returns early when any template option or variant code on the product contains `_mount` (a tool product never switches products on its form). A tool can also set `window.storeOptionSelectionIntoURL` to a no-op while it owns the page and strip `template_options[`/`variants[` params on load. The parent's `product/design-now` carries the skip (verified 2026-11-28) and excludes the preview mounts (next bullet). Pending confirmation: a platform-side `replaceState` everywhere.
  - **Preview mounts are not tool mounts.** The parent's `product/design-now` skips the URL write for tool mounts, but a test on any code containing `_mount` also caught the preview mounts `lf_mount` (Live Finish), `lfp_mount` (Live Finish Plates) and `p3d_mount` (3D preview). The product page's photo upload must still be written to the URL, or a size switch loses the customer's photo. The parent rule now excludes those three; tool mounts such as `facefan_mount` still skip the write. Add any new preview mount to that exclusion list (better: mark tool mounts explicitly rather than matching on `_mount`). Template-level (Shopper 24). *Verified by query and live test, 2026-11-28.*
- **A tool must not write internal state into an option before real artwork exists.** Template option values are mirrored into the product page URL as they change, so a spec JSON written into an option early shows up in the address bar. *Verified live, 2026-10-22.*

Template-level (Shopper `product/design-now`). *Confirmed by Pixfizz, 2025-05; not re-tested by query.*

### 6.3 A variant type's admin name is on the product page, hidden or not

On the Shopper 24 product page every variant renders as `px-option > div.select-box`, also when it is hidden (`custom.hidden`). Its first child `div.px-title` holds the variant type name as named in the admin (for example "Paper"), followed by the value inputs named `variants[<code>]`. A custom design tool can read its step labels from there (`input.closest('.select-box, px-option').querySelector('.px-title')`) instead of hard-coding them, so a lab renames a step in the admin with no code change. Template-level (Shopper 24). *Verified by query, 2026-11-30.*

---

## 7) Cart rendering differences (`product/px-option-cart`)

In cart context, the rendering is simplified:

- `option.type == 'text'` becomes `<input type="text">`
- Otherwise, defaults to `<select>` for values
- Value price display in the `<option>` label:
	- e.g. `{{ value.price | currency }}` if non-zero
- Still supports nested options (children) via recursion:
	- `option.children` + `trigger` relationship

> Note: the `toggle` selector is implemented in `product/px-options` (product-page context). It is not wired into `product/px-option-cart`, where a 2-value option falls back to the default `<select>`. Add it there separately if a toggle is needed in cart.

---

## 8) Practical “recognize and document” list (what matters when reading a site)

When you see a variant/option behaving “special” in Shopper, check these first:

- `option.type` (text/number/color/font/image_upload/file_upload vs multiple choice default)
- `option.custom.selector` (textarea, color swatch, checkbox, dropdown, slider, quick-quantity, toggle)
- `option.custom.toggle_hide_labels` (bare switch with no flanking labels, toggle selector only)
- `option.custom.multi_upload_group` (multi-image wrapper)
- `option.custom.kiosk_mode_only` (kiosk-only display)
- `option.custom.hidden` (completely hidden)
- `option.trigger_value` + `option.children` (conditional display / nesting)
- `option.custom.accept` (upload constraints)
- Admin checklist toggles affecting image upload adjustments
- `option.custom.custom_script` (inline scripts—dangerous but real)

That’s the set that needs to be “muscle memory” when debugging option rendering in Shopper.

---

## A Single-Value Variant Type Renders as a Selected Button

Found 2026-08-24 on a print product page.

When a Shopper variant type has exactly one value, that value is auto-selected, so
it picks up the theme's **selected** state:

```css
.variant-selector label.field-label input:checked + .label-text { background:#3b3b3b; color:#fff; }
```

The result is a large dark pill that looks like an interactive choice, cannot be
changed, and is not in the site palette. On a title with four fixed specifications
(cover paper, content paper, cover finish, binding) that is four stacked blocks of
roughly 190 px each, which pushed quantity and Add to order below the fold on a
1512 px viewport.

**This hits any print product whose specification is fixed per SKU, which is most
web-to-print.**

The markup:

```
div.select-box
  div.px-title
    label                      "Select Cover Paper"
  div.row
    div.col-4.col-md-3         one per value
      label.field-label
        input                  radio, visually zero-sized
        div.label-text         "230 gsm"
```

The value columns are the light-DOM children of `px-option-selector`, whose shadow
root is only a `<slot>`, so `style/custom.css` reaches them normally. No `::part()`
needed.

**The fix** — detect the single-value case with `:only-child` and render the group
as a spec row instead of a button:

```css
.select-box:has(.row > div:only-child) {
	display: flex; align-items: baseline; justify-content: space-between;
	padding: 11px 0; border-bottom: 1px solid var(--brand-line);
}
.select-box:has(.row > div:only-child) .label-text,
.select-box:has(.row > div:only-child) .field-label input:checked + .label-text {
	background: transparent !important; color: var(--brand-ink) !important;
	border: 0 !important; border-radius: 0 !important; padding: 0 !important;
	font-size: 14px !important; font-weight: 600 !important; text-align: right;
}
```

Measured: each group drops from about 190 px to 54 px. Two properties worth
keeping: **it reverts itself** — add a second value and `:only-child` stops
matching, so the buttons come back with no code change — and **it fails in the
right direction**, since a browser without `:has()` keeps the old appearance rather
than a broken one.

**Not fixable in CSS.** The variant type names read "Select Cover Paper". For a
fixed specification the verb is wrong; rename the variant types in admin. The Add
to cart label is literally uppercase in the theme markup, not `text-transform`, so
it cannot be sentence-cased from `style/custom.css`.

## Unset Booleans Export as the String `'false'`

An unset boolean in a YAML export comes back as the **quoted string** `'false'`,
which Liquid reads as truthy. This affects `hidden`, `read_only` and
`hide_from_cart` — all of which live **inside** `custom`, not at the top level.

**After importing any option archive, re-check both flags in admin.** An option
intended as `read_only: false` can import as effectively read-only, and
`read_only: true` renders a hidden value input plus a read-back chip with no file
input, so a script-injected upload lands nowhere.

The `'false'` trap bites values that are not real booleans: a field with **no definition** on
the site (an imported value only) or a field typed as text comes through as the string `'false'`.
A field with a genuine boolean definition on the site is safe with
`{% if collection.custom.x %}`. (Corrected 2026-10-22: previously said the trap bites string
fields only.)

**In JavaScript, never test a custom flag by truthiness when the definition cannot be
guaranteed.** A product custom field declared boolean was also seen arriving at a tool as the
string `"false"` (a `spreads_as_pages` product field on a demo site, 2026-10-21; whether that site
had the boolean definition was not checked, pending confirmation). Tool code must test
`=== true || === 'true'`. The definitions a tool mount needs on a child site:
`26_CUSTOM_DESIGN_TOOLS.md`.

## A Required File-Upload Option Behind a Trigger Silently Kills Add to Cart

**Class: platform bug, not site misconfiguration.** Verified in-browser and independently
reproduced in admin, 8 September 2026, on a copy-shop client's product. Affects any
product with a `required` file or image upload option behind `trigger_value`.

### Symptom

Add to Cart does nothing. **No network request is issued.** Other static products on the
same site add to cart normally. The console shows unrelated noise — on the site where
this was found, a `gtag is not defined` ReferenceError — which sends you chasing
analytics. Uploading a valid file for the chosen size does not help.

### Cause

Three `Upload File` options, one per paper size, each `required: true`, each gated by
`trigger_value_code`. Only one is displayed at a time.

The upload component sets a **custom validity message** and **does not clear it when the
option is hidden by its trigger**. The two branches the shopper did not choose stay
permanently invalid. The browser refuses to submit, and because those controls sit inside
a `display: none` `PX-OPTION`, Chrome cannot focus them to show a validation bubble.
Silent failure.

### Evidence

Clean page load, single pass, resolving each invalid control to its enclosing
`PX-OPTION`:

| Stage | Form valid | Invalid options |
|---|---|---|
| Fresh load | false | `file-11x17` (hidden), `file-8.5x14` (hidden), `file-8.5x11` (visible) |
| After satisfying only the **visible** option — what uploading a file does | **false** | `file-11x17` (hidden), `file-8.5x14` (hidden) |

**Independently confirmed from the other direction:** uploading a file to *all three*
sizes allowed Add to Cart to succeed. That is also the shape of the bug — a shopper
would have to upload their document once per size they are not buying.

### `disable_required_form` does NOT fix this

**Correction to the obvious assumption.** The `disable_required_form` boolean product
custom field was ticked and Add to Cart was still dead.

The field is documented as bypassing HTML5 required-field validation, and it does what it
says — it deals with the `required` **attribute**. This fault is not a `required`
attribute. It is a `setCustomValidity()` string set by the upload component, which
survives the field being ticked. A `required`-attribute switch cannot clear a custom
validity string.

So `disable_required_form` is not a workaround here, and any text implying it is a
general "unblock Add to Cart" lever needs qualifying: it covers `required`, not custom
validity.

### Workarounds, in order

1. **`required: false` on every one of those upload options.** Most likely to work,
   because the component's custom validity is presumably raised off the option's required
   flag. It must be **all** of them — leaving any one required re-creates the fault
   whenever that branch is not selected. Cost: no upload enforcement on any branch, so a
   shopper can reach the cart with no file. Test before relying on it.
2. **The platform fix, and the correct one:** the option renderer must clear custom
   validity, or disable the control, whenever a triggered option is not displayed.
   Benefits every lab.
3. **Collapse the per-branch uploads into one always-visible upload.** Removes the
   precondition and keeps enforcement. **Check fulfillment first** — the file
   currently lands on a size-specific option code and production may key off it. Option
   codes resolve outside the tar and nothing can detect the break.

### Two debugging techniques worth keeping

**When Add to Cart does nothing and no network request is issued, it is form validation.**
Not JavaScript, not pricing. Go straight to `form.checkValidity()` and enumerate
`[...form.elements].filter(el => el.willValidate && !el.checkValidity())`, resolving each
to its enclosing `PX-OPTION`. Console errors at that moment are usually a red herring.

**`setCustomValidity()` mutations persist for the life of the page.** A first pass that
clears the hidden options' validity poisons the next test, which then shows only one
invalid control and appears to exonerate them. Reload before every re-test and run the
whole before/after comparison in a single call.

### Related cart-side defect on the same orderline

The cart line rendered the same child option label once per hidden per-branch child. Those
children carry `custom: {hidden: true}`, which hides them on the product page but **not**
in the cart. They need `hide_from_cart` set. Customer-facing quality issue, unrelated to
the validation bug, fix it in the same variant pass.

---

## `value.price` Exports Blank, Not Zero

**Verified by reading source — a variant export, 20 August 2026.**

A variant export carries `price: '2'` on priced values and **`price: ''`** on unpriced
ones — an empty string, not `0`.

The idiom used throughout `product/px-options` for the dropdown, checkbox, swatch and
segmented branches is:

```liquid
{% if value.price != 0 %}+{{ value.price | currency }}{% endif %}
```

A blank string is not equal to `0`, so on any option whose unpriced values export as `''`
this test passes and renders `+$0.00` against every free value. Normalise first:

```liquid
{% assign qq_value_price = value.price | plus: 0 %}
{% if qq_value_price > 0 %}+{{ qq_value_price | currency }}{% endif %}
```

`| plus: 0` coerces both `''` and nil to `0`.

**Not verified — pending confirmation:** whether the Liquid `value.price` accessor
returns the raw `''` or coerces it to `0` before the template sees it. If it returns
`''`, every existing `!= 0` branch in `product/px-options` renders `+$0.00` on free
values across every site, which would be a visible and long-standing fault nobody has
reported — so coercion somewhere is likely. Confirm on a dropdown-selector option
with a mix of priced and free values before rewriting the other branches.

---

## Grouped Value Bands Must Be Order-Independent and Opt-In

**Verified by test, 8 September 2026**, while porting a grouped size grid onto the Shopper
parent.

A grouped value grid — bands of values under a group heading, driven by a value-level
custom field — has two rules, and both were learned by breaking them:

- **Collect distinct group names on first appearance.** Do not open a new band whenever
  the group name differs from the previous value. That version is order-dependent: values
  ordered Youth, Adult, Youth produce three bands, two of them labelled Youth. Sizes get
  reordered in admin routinely and nothing warns you.
- **Stay on the flat grid until at least one value carries the group field.** A version
  that fires with nothing grouped opens one band on every existing quick-quantity product,
  which on a parent snippet is a visual change to every apparel site at once.

**Record of the worse variant, caught by test rather than by reading.** An earlier draft
tested `value.custom.group == blank` and **silently dropped ungrouped values while still
rendering bands** — a size visible on the product but impossible to order, with no
error anywhere.

Values left ungrouped while others are grouped belong in a **final untitled band** —
visibly odd rather than invisibly missing.

---

## `collection_filters` Has Two Syntaxes

**Verified live, 8 September 2026.** Neither syntax was previously recorded.

| Page | Consumed by | Fields |
|---|---|---|
| Standard shop page | `collection/collection-filters` | three |
| `pdp_layout` | `product/details-filter-dual-mode` | five |

The five-field form is:

```
label | url_name | filter_attribute | default_value | snippet_args
```

`snippet_args` is `key: value` pairs joined by pipes, consumed by
`product/filter-controls`. With `asset_images: true` the field value must be an **asset
filename**, not a label.

**Filtering on an array product custom field.** A filter line can point at a custom field whose value is an array, for example `Thickness | style | product.custom.style | 1/8 in | control_type: radio` with product values `["1/8 in"]` and `["1/4 in"]`; it switches products correctly. The storefront sends the parameter as `style[]=...`; a hand-typed URL with `style=...` (no brackets) is ignored, so test a filter by clicking, not by typed parameters. Template-level (Shopper 24). *Verified by query, 2026-10-27.*

---

## Template Option Substitutions: Target Elements, Types and Limits

Platform-level (Pixfizz CMS). Applies to template options and design options alike.

- **`target_element_name` is a 255-character column.** A longer comma list fails the **whole template import** with `Mysql2::Error: Data too long for column 'target_element_name'`. Keep element names short when one upload fills many elements (`t1,t2,...`). *Verified by query, 2026-10-05.* A failed import leaves a partial template behind; see `16_PRODUCT_HIERARCHY.md` § Import Behavior.
- **An image upload's Target Element Name accepts several names separated by commas** (admin help text).
- **Substitution keys can target tags:** `name@[tag1,tag2]`, with the name optional. Elements carry `tags="a,b"` in page XML. Works in the storefront editor (verified 2026-10-08, `17_DESIGN_TOOL.md` § Substitutions bind by element name); the production render is not verified.
- **A substitution that names a missing element does nothing, silently.** If an option value's substitution targets an element name found on no page of the design, the option renders, can be chosen and is saved on the order, and nothing changes: not the product preview, not the editor, not the print file (renders for two values were byte-identical). Before any preview work, check every design option's substitution targets against the element names on that design's pages. *Verified by query, 2026-10-07.*
- **An `image_upload` design option only places the photo if a page element carries its target name.** The option's `target_element_name` (for example `image`) must match the `name` of an `<image>` element in the design's page XML (`name="image"`). With an unnamed element the option still renders, the upload succeeds and the value travels in the URL, but the preview and the production file show the empty design, with no error. Check fast: request `/v1/themes/<design id>/preview.jpg?product_id=<id>&width=600` with and without `template_options[image]=db:<id>` in the uploader's own browser session (uploads are session-scoped); the same byte size means the option was not applied. *Verified by preview byte comparison and by reading each design export (`__print_theme.yml`), 2026-10-21.*
- **Copying an option to other sizes copies its `crop_aspect_ratio`.** Every size then carries the first size's ratio; re-set it per size (`19_XML_TEMPLATE_REFERENCE.md` § Canvas Wrap Geometry). *Verified by reading design exports, 2026-10-21.*
- **Text template options are written into the page XML when the project is created** (`POST /v1/books.json`): `template_options[name]=X` writes X into `<text name="name">`. An empty value empties the element; a missing value keeps the design default. *Verified by query, 2026-10-20.*
- **Narrowed 2026-12-14: which template options a new project (`POST /v1/books.json`) applies to its pages.** `image_upload` options are applied at create (the photo and its zoom land in the target element). A text option changes the page only when the design is built for it: an element named or worded for the option (an element whose text is the option's token, such as `YEAR` for option `year`). Designs whose text elements are named `text1`, `text2` and hold sample words keep their sample words, in the theme preview too, and the value is only stored on the project. Multiple choice options with layout substitutions (colorways) and a photo option value such as "same image" are also only stored at create. A tool that must change words or colorways sets them in the hidden editor (set the layout, update the text elements by name, save), and sends only image options at create. Full API notes: `61_PIXFIZZ_API.md`. Platform-level. *Verified by query, 2026-12-14.*
- **A color wrap can be a design option.** A child option with `value_type: color` and `trigger_value_code: <wrap value code>`, carrying a `background_color` element substitution with element `<implicit>` on the canvas page, sits next to a layout substitution on the wrap value. It imports inside a template export and the server render shows the picked color on the sides. *Verified on experience.pixfizz.com, 2026-10-20.* Live Finish reading it: `27_LIVE_FINISH_AND_3D_PREVIEWS.md`.
- **A variant and a template option on the same product must not share a code.** `variants[x]` and `template_options[x]` both end in `[x]`, so a script matching input names by suffix finds either. Template-level (Shopper 24 form names).
- **Copy design options between sites with their values:** `GET /site/<a>/admin/templates/<t>/options/export_all?print_theme_id=<design>`, then POST the tar as `exported_file` to `/site/<b>/admin/templates/<t2>/options/import?print_theme_id=<design2>`. Values, value custom fields and element substitutions travel; the custom field definitions must already exist on the target site. *Verified by query on 60 designs, 2026-10-08.*
- **Element substitution types offered by the admin form:** `image`, `image_mask`, `image_color`, `image_effect`, `image_crop_flag`, `image_border_width`, `image_border_color`, `image_border_radius`, `text`, `text_color`, `text_font`, `text_font_size`, `qrcode_content`, `shape_color`, `shape_border_width`, `shape_border_color`, `shape_border_radius`, `inline_page_mask`, `inline_page_border_radius`, `element_opacity`, `element_blend_mode`, `background_color`, `layout`, `page_mask`.
- **A `color` option applies the customer's color to every substitution it carries**; the substitution's own content is not used (read from the editor bundle). Color substitutions on a color option import with their color intact, not reset to black. *Verified by query, 2026-10-05.*
- **An element's own `opacity` attribute beats an `element_opacity` substitution.** A shape with `opacity="0"` in the page XML stayed invisible when the chosen value set 1. Leave the attribute off and let the option's default value set it. `element_opacity` content is 0 to 1 (step 0.01), and value-level substitutions on a multiple choice option apply in the server preview by value code. Platform-level. *Verified by preview render, 2026-11-24.*
- **A text template option fills an element only through a `text` substitution on the option** (owner the option, element name, content `{{ value }}`). Its edit form has no target element field, and an import with `target_element_name` sets nothing. *Verified by query, 2026-11-24.*
- **`text_font` content is the site font id** (a number); a font name as content made the text element disappear from the render. *Verified by query, 2026-11-24.*
- A template options import sets `control_type: dropdown` on multiple choice options; Shopper 24 still renders them as tiles. *Seen 2026-11-24.*

---

## Template-Options Import: Blank Ids Create New Records

**Verified live, 9 September 2026 — two templates on one site, first attempt, no
error.**

The standalone `__template_options.yml` archive — the export produced from a
template's options alone, not the whole `__print_product.yml` — accepts a blank
`id:` and creates new records. The two traps in reusing an options export taken from
another site, and the still-untested duplicate question, are in
`51_CUSTOM_FIELDS_REFERENCE.md`.

**Write `description: ''` in every options import, never leave it empty.** A template option
whose description is null (not an empty string) comes back as the literal string
`description` from the admin options JSON (`/site/<site>/admin/templates/<id>/options`) and
from `option.description` in Liquid. Shopper 24's `product/px-option` (which shows the info
popup whenever `option.description != blank`) then shows an info button whose popup says
"description", in every language, and sets `title="description"` on text inputs, while the
admin edit form shows the field empty. Cause: a `__template_options.yml` with `description:`
left blank. Check by fetching the options JSON and looking for `description == "description"`.
Fix: save the option's admin edit form with the description left empty; it then stores `""`
and the popup goes away (every other field read back unchanged). Deleting the option's model
translation for the description attribute does not fix it. Platform-level. *Verified by query,
2026-11-24 and 2026-11-25.*
**Option trees with layout substitutions import in one go.** A `__template_options.yml` archive imported at the template's options import can hold a parent option with `children` (each with `trigger_value_code`) and values carrying `element_substitutions` of type layout; the whole tree is created. The option value edit page in admin has no element substitution UI, so import is the route for adding layout substitutions to template option values. The import answered with a 500 error but created everything: check the result with the option's own export, not the response. *Verified by use and by export, 2026-09-29.*

---

## Variant Type Exports

**Verified by reading source — a Finish variant type export, 2 September 2026.**

**Corrected 2026-09-20.** A variant type belongs to **one Product Attribute** and is **not shared** across products. Two products on the same site can carry the same variant code at different prices. It is created at **Products Attributes → Product: `<name>` → New Variant** (`/admin/products/<product_id>/variant_types/new`). Fields: Name, Code, Description, Image, Type, Page Names, Required, Published. Types: Multiple Choice, Text, Number, Color, Font, Image Upload, File Upload. Hidden, Read only and Hide from cart are set in admin. A product's variant types export (`/admin/products/<id>/variant_types/export_all`, returns `__variant_types.yml`) **does** carry them, in `custom` (`hidden`, `read_only`, `hide_from_cart`). *Verified by query, 2026-09-29.* (Corrected 2026-10-06: previously said they do not appear in the export.) A variant type set imports onto one product at `/admin/products/<id>/variant_types/import`; blank ids create new records.

The earlier text here called a variant type a shared object with one price list for every product using it. That was read from the shape of an export file and was wrong: an export's shape is not proof of how the platform uses it. Confirm against the admin screen. *Verified by reading source (admin) and confirmed by Pixfizz, 2026-09-20.*

The export format is its own shape, not the template shape:

```
./assets/  ./fonts/  ./glb_files/  ./images/  ./pdfs/
./__variant_types.yml
```

with `__asset_map`, `__image_map`, `__pdf_map` and `__font_map` at the end. The file holds
one `variant_types` list; each entry carries `variant_values`. Type-level keys seen:
`id`, `name`, `code`, `value_type`, `required`, `order`. Value-level keys seen: `id`,
`name`, `code`, `default`, `order`, `price`, `image`. Unpriced values export `price: ''`
— see the blank-price section above.

**Settled 2026-09-20: a variant-type import never updates in place.** A code collision appends `-1` to every code and value code in the imported set, the same create-only behavior as every other import (`01_CODE_GOVERNANCE_UPDATED.md` § Never Re-Import to Update). An export → edit → re-import round trip is not a bulk price-editing route. *Confirmed by Pixfizz.*
**Variant codes are not guaranteed to match across a size range.** Because variant types are per product, one range can use one set of codes on most sizes and different codes on another (seen: 54 sizes on one set, one size on different codes, one size with no mounting variant). A script, preview or mount keyed on variant codes must read the codes of every product in the range, not one sample. *Verified by query, 2026-09-28.*

In a template export (`__print_product.yml`), each product's variant types carry `published` at type and value level, and `custom.hidden`; unpublished types and values travel with the rest. *Verified by reading source, 2026-09-29.* **All three flags survive a template import too:** a template import whose product carried `custom.hidden`, `custom.read_only` and `custom.hide_from_cart` on its variant types had all three set on the new product (read back after import). So a hand-built template export with the product inside may rely on them; still read back. Platform-level. *Verified by query, 2026-11-05.*

**Conditional (child) variant types in a per-product archive.** A variant type that shows only for one value of another type sits **inside its parent type's `children:` list**, with `trigger_value_code: <parent value code>` placed after `custom: {}` and before `variant_values:`. `order` counts across parents and children together, and a value with no price is `price: ''`. Read from the storefront, the child carries `parent_id` and `trigger_value_id`, and `price_forecast` adds the parent value's price and the child value's price. Generated archives with children import cleanly (8 products, 111 price checks, 0 mismatches). Platform-level. *Verified by query against a real export, 2026-10-05.*

**A priced number variant must ship with a default value.** A number variant's price formula sits on the variant type (`price: value * 20.99`, `variant_values: []`). With a formula and no `default_value`, a template import and a product-only import both answered 500 and left a partial product holding only the variants before the first number variant. The same types with `default_value: '0'` import cleanly, through `variant_types/import` and inside a full template tar. Likely cause: the formula is validated with the default, and `nil * 20.99` is invalid. Platform-level. *Verified by query, 2026-10-06.* Pricing behavior: `30_PRICING_ENGINE.md` § Number Variant Price Formulas.

**Copying a product's variant set to another site** (for example onto a product published from a supplier template, which arrives with no variants: `16_PRODUCT_HIERARCHY.md`). Platform-level. *Verified by query, 2026-10-19 and 2026-10-22.*

- Export: `GET /site/<provider>/admin/products/<id>/variant_types/export_all` returns a gzipped tar holding `__variant_types.yml` plus value images under `assets/`. The product page's **Export All** button is this route; **Import Variants** posts to `/site/<site>/admin/products/<id>/variant_types/import`.
- Import: `POST /site/<site>/admin/products/<new id>/variant_types/import` with the tar as `exported_file`. The form carries no authenticity token.
- What survives: every type and value code, child types with their parent and trigger value (`parent_id`, `trigger_value_id` when read back), value images (served from cdn.pixfizz.com on the target site), descriptions and defaults.
- The YAML: `variant_types[]` with `name`, `code`, `value_type`, `required`, `order`, `published`, `custom` and `variant_values[]` (`code`, `price` as a quoted string, `default`, `order`, `published`), plus empty `__asset_map`, `__image_map`, `__pdf_map` and `__font_map` when there are no images. Ids are present in an export; blank every `id:` for an import file.
- **A variant import reuses an existing asset.** A `__variant_types.yml` whose value image names an asset already on the site, with an empty `__asset_map`, reuses that asset; no duplicate is created. Element substitutions can be left empty. *Verified by query, 2026-11-17.*
- **A new `image_upload` template option has no target element field on the New form.** Save first, then set `target_element_name` on the edit page. Two options with `page_names` `front` and `back` and the same target element give a separate upload per side. A template with no `image_upload` option shows no upload on the product page, so Add to Cart orders a blank product unless the customer opens the editor. *Verified by query, 2026-11-17.*
- To reprice, edit the `price: 'N'` lines and blank the ids before import. The tar can be rebuilt in the browser (DecompressionStream, rewrite one entry's size and checksum, CompressionStream).
- **The import is additive.** Run it only on a product with no variants, or the set is added a second time (compare the `-1` code suffix on collision above). An export is also a reusable seed: build an import tar from one instead of adding variant types and values by hand.

**Rolling a changed template option or variant set across a live range:** configure it on one template, then copy it to the others with the admin Bulk Update Tools (Advanced tab). Never hand-edit dozens of templates and never delete and re-import. See `18_ADMIN_NAVIGATION.md`. *Confirmed by Pixfizz, 2026-09-26 and 2026-09-29.*

### More export and rendering behavior (2026-11)

- **Variant value custom fields travel in the export.** `GET /site/<site>/admin/products/<id>/variant_types/export_all` keeps custom fields on each value (for example a lab's own production code per paper value). Copying variants to a new product by export, blank ids and import keeps them exactly; never retype such codes, and compare every value after import. *Verified by query, 2026-11-09.*
- **Imports append.** Importing template options or variant types adds to what is there; it does not replace an option with the same code. *Verified 2026-11-12.*
- **An unpublished variant is not rendered on the product page**, so page script cannot read it. *Verified by query, 2026-11-11.*
- **An empty published multiple-choice variant** (no values) renders an empty heading. Unpublish it. *Verified live, 2026-11-11.*
- **A required multiple-choice variant with `custom.read_only = true` renders as one hidden input with an empty value.** The default value is not filled in. Add to cart then posts `variants[<code>]=` and `/v1/books` answers 422 "Variant '<code>' trying to be set with invalid value". A custom tool that drives that variant (for example a sticker shape) finds no radios or select to read, skips it and never writes a value. Fix: untick Read only on the variant; Hidden can stay on (the tool hides the control itself). Never set Read only on a variant that a custom tool drives; use Hidden. Variant flags are not writable through the Pixfizz connector: change them on the variant type in the admin. Platform-level. *Verified live, 2026-11-27.*

## Pricing and POS-Relevant Choices Belong on Variants, Not Template Options

Anything that affects price, needs a customer choice, or would have to be entered by hand on a point of sale belongs on a **Product Attribute variant**. Manual and POS orders placed through the Order API pull **product variants only, never template options**, so a custom tool built only on template options cannot be re-created at a counter. Template options remain the right place for design-side inputs (photos, text) that do not change the price. *Confirmed by Pixfizz, 2026-09-21 and 2026-09-22.*

A Product Attribute links to **one** template; one template can be used by **many** Product Attributes. *Confirmed by Pixfizz, 2026-09-22.*
OrderHub custom orders read the same way: variants only. Production choices a counter has to re-create, such as canvas edge or wrap and mounting, must therefore be Product Attribute variants, not design or template options. *Confirmed by Pixfizz on a call, 2026-09-29.*

**`pos_hidden`** is the standard boolean custom field on the VariantType for hiding a variant in the POS: choice variants leave it unchecked, tool-written values (a tool's price, page count, spec and mount) have it checked. A site needs the `pos_hidden` and `hidden` definitions on VariantType before it can take a product built this way. Detail in `26_CUSTOM_DESIGN_TOOLS.md` § Every customer choice on a variant. *Confirmed by Pixfizz, 2026-09-26.*

## A Non-Additive Finish x Size Price Matrix Is One Variant With Combined Codes

A variant price formula cannot read another variant's value, so when the price depends on two choices and the matrix is not additive (one finish dearer than another at small sizes and cheaper at large), two priced variant types cannot express it. Use **one** multiple-choice variant with a value per combination, code `<finish>-<size>` (for example `canvas-14`), and the price on each value. The cart line reads the value name at the right price. A page can still draw finish cards and size tiles from a Liquid loop over `option.values` and tick the native `variants[<code>]` radio with `.click()`, so `px-option-selector`, `px-product-price` and Add to Cart follow; hide the native tiles only after the script has taken over. Child variants behind a Finish trigger are not the answer: triggered children carry the cart and validation faults in § A Required File-Upload Option Behind a Trigger Silently Kills Add to Cart. Platform-level. *Verified by cart, 2026-10-13.*

**Converting existing products:** edit values in place (`PATCH /admin/variant_values/<id>`) and add the rest (`POST /admin/variant_types/<id>/variant_values`). Do not re-save the variant type form just to rename it: its `control_type` select has no blank option, so a save turns an unset `control_type` into `dropdown`. *Verified by reading the admin form, 2026-10-13.* Values can be renamed, re-coded, re-priced and unpublished in place through `/admin/variant_values/<id>` (the PATCH form from `/edit`), but those edit forms have no reorder control: new values append. When the list order matters, either repurpose existing values in the order you need (*verified by query, 2026-11-03*) or post the variant values table's own reorder route, `data-rearrange-url` with `variant_values[]=<id>` in the target order (`61_PIXFIZZ_API.md` § 13h, *verified by use and read-back, 2026-10-31*).

## Findings 2026-12 (substitutions, layouts, filters)

- **One color option recolors every page of a book.** Template option type Color (default `#ffffff`) with one substitution of type Background color whose Page Name lists every page type in the definition, comma-separated (`page01,page02,...`); Color left implicit. The Page Name is required: blank fails with "Element name can't be blank". The product page shows a swatch; picking black gave black on every page, pages added later in the editor came in black too, and the editor's Product Options panel changes all pages at once. Without the option, the editor's Backgrounds tool changes only the current page. *Verified in the storefront editor, 2026-12-02; production file not rendered.*
- **A design option can switch the design's own layouts.** Create layouts from the page (`POST print_theme/layout_from_page/<design>`); the page carries `layout_id` of the default layout and its elements `layout="true"`. Each option value gets one substitution of type `layout`, `element_name` = the page name, content = the layout name (route: `GET /site/<site>/admin/element_substitutions/new?owner_id=<value id>&owner_type=TemplateOptionValue&substitution_type=layout`, POST the form). Server preview, project create (the stored page gets that layout's elements and `layout_id`) and the production render all follow the value; no value sent = the page's own layout. *Verified by query, 2026-12-07.*
- **Design copy and design import do not remap `layout_id`.** `print_theme/copy/<id>` and `import_print_theme/<template>` create new layouts with new ids, but the page XML keeps the source design's `layout_id`. Layout substitutions still match by name; rewrite the page `layout_id` to the new default layout after any copy or import. Import also renames the design `<name>-1` when the name exists anywhere on the site. *Verified by query, 2026-12-07.*
- **`element_opacity` cannot reveal a frame that has `opacity="0"` in the design XML.** A substitution with content `1` only removes an opacity it set itself. Project create (`POST /v1/books.json`) applies a design option's default value even when the option is not sent. Frames stacked and switched by `element_opacity` are not safe: an editor path that skips option substitutions shows every frame with its sample photo. Use one frame per design, or one frame per layout switched by a layout substitution. Unpublishing a required design option removes it from the product page and project create still works. *Verified by query, 2026-12-04.*
- **The server preview of an empty photo frame is blank.** `/v1/themes/<id>/preview.jpg` draws no placeholder image; pass `template_options[<photo option>]=db:<image id>` to check placement. *Verified, 2026-12-07.*
- **Collection filter values are case-sensitive.** `20X16` and `20x16`, or `1.5 Inch` and `1.5 inch`, split into separate filter options. Keep product filter values in one spelling. *Seen 2026-12-02.*
- **A multiple-choice variant type with no value images** renders in the prints flow options step as radio rows with "(+$x)" per value, after the image-tile variants. *Verified, 2026-12-02.*
- **A paid text option behind a trigger keeps its old text when switched off.** With a No / Yes option whose Yes value shows a priced child text option, switching Yes to No on project-edit removes the price but keeps the old text in the project: the hidden child input is disabled and not posted. Fix: on the "No" value add a `text` element substitution on the same element with a single non-breaking space (U+00A0) as its content. Empty content does nothing, and Liquid such as `{{ '' }}` prints literally on an option value. *Verified both ways in the cart, 2026-12-15.*
- **Saving project-edit with an empty image upload option does not remove a photo placed in the design tool.** A photo the customer placed in the editor stays after the project-edit form is saved unchanged. An empty text option, by contrast, is dropped from `template_options` on that save. *Verified by query, 2026-12-17.*
- **A page script or tool that reads `[name="quantity"]` needs `select_quantity`.** When `select_quantity` is off on the product and not set on its collection, the product form renders no quantity control and the reading code falls back to its own default (a sticker tool opened at 50 for a 5 to 100 range). Set `select_quantity = true` on the product or collection, then reload with a `?v=` parameter to skip the cached page. *Verified live, 2026-12-17.* Do not make a variant `read_only` to hide it (rule above, Corrected 2026-11-27): use hidden only.
- **The admin order page shows every variant, including the hidden ones.** `/site/<site>/admin/orders/<code>` prints every product variant on each line, including Number variants at 0 and variants with `custom.hidden` and `custom.hide_from_cart` set to true: those flags do not filter this screen, and a lab can read a `0` line as an ordered item. Order emails built on the email kit skip `hide_from_cart` variants. Not checked: OrderHub. Platform-level (admin screen). *Verified by query, 2026-12-17; emails verified by reading source.*
- **PDF uploads in `px-image-upload`:** a one-page PDF works; a multi-page PDF uses page 1 only, with no warning (`26_CUSTOM_DESIGN_TOOLS.md` § 3, Open the platform upload dialog standalone). *Verified live, 2026-12-17.*

## Changelog
- 2026-06-19: Added section 4.8 `toggle` selector (2-value animated CSS-only switch on `product/px-options`), including the `toggle_hide_labels` bare-switch option, guard/fallback behavior, and primary-colour sourcing. Added cart-context note (7) that toggle is product-page only. Added `toggle` and `toggle_hide_labels` to the recognize-and-document list (8).
- 2026-07-28: Added 5.2c — option input names differ between the product page (`variants[code]`) and project-edit (`book[options][code]`); scripts must suffix-match and must handle hidden inputs.
- 2026-08-29: Added the single-value variant type gotcha — one value is auto-selected and inherits the theme's selected-button styling, producing a large fixed pill that costs roughly 190 px per group; includes the markup tree, the `:only-child` CSS fix that reverts itself when a second value is added, and the two things that need an admin change rather than CSS. Added: unset booleans export as the quoted string `'false'` and read truthy in Liquid, affecting `hidden`, `read_only` and `hide_from_cart` inside `custom` — re-check both flags in admin after importing any option archive.
- 2026-09-09: Added the platform bug where a required file-upload option behind a trigger silently kills Add to Cart — symptom, cause, evidence table, the independent confirmation, the correction that `disable_required_form` does not fix it, the three workarounds and the two debugging techniques. Extended §4.6 `quick-quantity` with the no-`name` consequence for `px-option-selector` and `px-product-price` (display fault, cart correct), the three add-to-cart handler hardening rules, the cloned-button trap, the `getEventListeners` diagnostic and the missing `t: ns: 'variants'` translation filter. Added that `value.price` exports blank rather than zero, so `!= 0` renders `+$0.00` on free values, and the `| plus: 0` normalisation. Added the two rules for grouped value bands (order-independent collection, opt-in on the group field) and the recorded test failure where `== blank` dropped ungrouped values. Added the two `collection_filters` syntaxes. Added that blank ids in a standalone template-options import create new records. Added the variant type export shape and the shared-object price constraint, with the unverified update-in-place claim flagged.
- 2026-09-24: Corrected "Variant Type Exports": variant types belong to one Product Attribute and are not shared; variant-type imports never update in place. Added "Pricing and POS-Relevant Choices Belong on Variants" and the one-template-per-Product-Attribute rule.
- 2026-09-29: `px-image-upload` value format, live crop-aspect-ratio, no crop box without a ratio. Kiosk_mode_only stored as text hides the option. Option trees with layout substitutions via options import. Variant codes differ per product in a range; template export carries published/hidden; bulk update pointer. OrderHub custom orders read variants only.
- 2026-10-06: § 3.1: the string "false" trap arriving with a template export from another site, the blank-key clearing fix and the strip-undefined-keys prevention. New § Template Option Substitutions: Target Elements, Types and Limits (255-character `target_element_name`, comma-separated targets, tag targeting, substitution type list, color option behavior). § Variant Type Exports: conditional child variant types in a per-product archive. New § 4.9 `hide_value_labels`. § 5.1: an image upload crops to fill regardless of `crop="false"`, with the hidden `image_crop_flag` option fix. CORRECTED § Variant Type Exports: a variant types export does carry `hidden`, `read_only` and `hide_from_cart`; added the per-product variant types export and import routes. § Pricing and POS-Relevant Choices: `pos_hidden` pointer.
- 2026-10-06 (later): § 6.1 what `data-px-no-element-substitutions` does (keeps an input out of preview URLs) and the per-option `skip_for_previews` override. § 6.2 options written into the page URL by `storeOptionSelectionIntoURL`, the long-value crash and the ignore-list fix.
- 2026-10-09: § 4.2 and § 4.9 the hide-color-label checklist did not reach `selector == 'color'` swatches until the 2026-10-08 parent fix; child overrides keep the defect. Template Option Substitutions: tag targeting works in the editor; a substitution naming a missing element does nothing silently; a variant and a template option must not share a code; copying design options between sites. Variant Type Exports: a priced number variant needs `default_value: '0'` to import.
- 2026-10-17: § 3.1 product custom keys (`hide_design_options`, `prepay_only`) stored as `"false"` hide every design option and force prepay. § 4.1 textarea whitespace defect defeats `required`. § 4.9 value labels under image tiles truncate at about 6 characters. § 5.2 corrected: `file_upload` reads `option.accept`, not `custom.accept`; markup after `px-file-upload` lands inside it; the internal required check and the capture-phase `invalid` fix; injected files carry `db:<id>`, `file-name`, `file-url`. § 5.2c what project-edit renders (`form#project_update`, `book[template_options]`, file URLs, the mount boots there, `.save-to-cart-button`, read before writing defaults). New § A Non-Additive Finish x Size Price Matrix Is One Variant With Combined Codes.
- 2026-10-22: § 2 template options render above variants. § 6.2 a tool must not write internal state into an option early (values mirror into the URL). Template Option Substitutions: an `image_upload` option needs a page element with its target name (silent failure, preview byte check), copied options carry the first size's `crop_aspect_ratio`, text options written into `<text name>` at project create, color wrap as a child design option with `background_color`. Unset Booleans: CORRECTED which fields give the string `'false'` (no definition or typed as text; a real boolean definition is safe); test flags with `=== true || === 'true'` in JavaScript when the definition cannot be guaranteed. Variant Type Exports: copying a variant set across sites (`export_all` tar, import route, what survives, YAML keys, repricing, additive import).
- 2026-10-29: § 4.2 variant label images served as PNG. § 5.1 site checklist keys put color controls on every upload; removing the attributes before Adjust; crop ratio is per template; crop value geometry, no upload event, crop modal re-render, standalone upload posts. § 5.2 file option value must be `db:<id>`; setting it after save via `/v1/books`. § 5.3 group label shown as heading, reorder, adjacency, upload progress markup. § 6.2 pushState on custom domains only, `_mount` early-return fix. `collection_filters`: array custom field filters send `name[]`.
- 2026-11-09: § 5.1 restoring a photo on `px-image-upload` by script (`thumbnail` attribute needed; guest image JSON 500); `image_upload` and text design option values at project create. Variant Type Exports: hidden, read_only and hide_from_cart survive a template import; variant value edit forms have no reorder control (use the table's reorder route). § 5.2 filling a file option the way the component does, `px-file-upload` default max size. § 2.1 options in the photo prints flow (Cropping & Options only, multiple_choice only, control order, `custom.hidden` ignored).
- 2026-11-13: Variant Type Exports: value custom fields travel in export_all; imports append; an unpublished variant is not rendered on the PDP; an empty published variant renders an empty heading.
- 2026-11-21: § 2.1 cut print products never use a Layout template option or element substitution; finish and border are Product Attribute variants with production codes, correct child structure, list every existing product before copying a set. § 5.1 a pdp_layout size or orientation switch clears the uploaded photo. Variant import reuses an existing asset; a new image_upload option gets its target element after the first save.
- 2026-11-27: § 3.2 what the server renders for triggered child variants and pricing them. Substitutions: element `opacity` beats `element_opacity`, text options fill only through a `text` substitution, `text_font` takes the font id, imports set `control_type: dropdown`. Template-options import: a null description shows the word "description" (write `description: ''`). A read-only variant posts empty and blocks Add to cart (use Hidden).
- 2026-11-30: § 6.2 preview mounts (`lf_mount`, `lfp_mount`, `p3d_mount`) excluded from the tool-mount URL skip. New § 6.3 the variant type name in `div.px-title`, hidden variants included.
- 2026-12-11: New § Findings 2026-12: book page color option, design option switching layouts, layout_id not remapped on copy/import, element_opacity limits and stacked frames, blank empty frame in server preview, case-sensitive filter values, radio rows for imageless variants.
- 2026-12-21: Template Option Substitutions: which template options a new project applies (image yes; text only when the design is built for it; layout substitutions stored only). § Findings 2026-12: trigger text option keeps old text (U+00A0 substitution fix), empty image upload on project-edit keeps the placed photo, `select_quantity` for scripts reading the quantity, the admin order page prints hidden and 0 variants, PDF uploads pointer.
