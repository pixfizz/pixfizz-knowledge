# 01 --- Code Governance

**Authority Scope:** Formatting and delivery rules for all CSS, JS,
Liquid, and HTML.

*Last updated: 2026-11-09*

------------------------------------------------------------------------

## Block Boundary Requirement (MANDATORY)

All code must include clear START and END headers for safe maintenance.

Example:

``` liquid
{% comment %}===== START: Product Form ====={% endcomment %}
...
{% comment %}===== END: Product Form ====={% endcomment %}
```

Note: Use `{% comment %}...{% endcomment %}` for block markers in Liquid files — not `/* ... */`, which renders as visible text.

------------------------------------------------------------------------

## Full Block Replacement Rule (MANDATORY)

When adjusting or troubleshooting code:

-   Always return the **full updated block**.
-   Never return partial edits.
-   Never ask the user to manually merge fragments.

This prevents accidental regressions and broken snippets.

------------------------------------------------------------------------

## Code Change Output Rule

Scale the format of code changes to the size of the edit:

-   **Small/targeted changes** (a few properties, a single attribute, a minor logic tweak): give numbered change instructions with exact find/replace detail (e.g. "Change 1: find `X`, replace with `Y`"). Do not return the full block for minor edits.
-   **Larger changes** (structural changes, new sections, multiple modifications across a block): provide the full updated block for copy/paste.

Never default to full blocks for minor edits — it forces unnecessary manual review of unchanged code.

-   **Any instruction that names a checklist or value snippet must name the parent site
    first and the child second, and must state the parent's off value.** An instruction that
    names only the child is not a shorter version of the right instruction — it is an
    instruction that silently does nothing. See the Checklist Snippet Creation Rule below.

### Install-Step Gate — Run It on Every Set of Install Instructions (MANDATORY, P0)

Before any install, deployment or setup instructions are sent, to the team or to a customer, check every step:

1. **Does any step say "create a snippet", "new snippet" or "add a snippet", or name a snippet path that does not already exist on shopper24?** (Check `52_SNIPPET_INVENTORY.md`.)
2. **If yes, is the target site `shopper24.pixfizz.com`?** Every other Shopper site is a child, and every client storefront on Shopper is a child. If the answer is no, or unknown, the step is wrong and must be rewritten.
3. **Rewrite it as one of these, in this order:**
   - **Override Snippet** on an existing parent snippet built to be overridden: `style/custom.css`, `integrations/custom-body-scripts`, `website/homepage`, the active navigation snippet, `header/logo`, a checklist snippet created on the parent with Allow Override ticked.
   - A **`pages` Custom Type instance** for page content (`50_SHOPPER_TEMPLATE_REFERENCE.md` § 14).
   - **Template options or variants** on the product, which are product data and are created on the child.
   - If a new snippet is truly required: it is created on **shopper24** by the Pixfizz team, as a paste block, never a tar. **For a customer the instruction is "contact Pixfizz support", never "create it yourself."**
4. **Any step that creates a snippet names `shopper24.pixfizz.com` in the same sentence.**

Why this is a gate and not another restatement: the rule below was already written in four files and in project memory, and it was still broken on 2026-09-24, when an install began "On the child site, create a snippet". A customer following that instruction gets a snippet that saves in admin and renders blank forever with no error. Knowing the rule does not stop the mistake; checking the draft does.

------------------------------------------------------------------------

## Dynamic Snippet Rule (AJAX / `{% dynamic %}` / `async: true` forms)

Snippets rendered via AJAX, `{% dynamic %}`, or inside `async: true`
forms may be injected into the DOM **after page load** — including every
time the user switches delivery options or submits an async form.

### Scoping Rule — Keep `{% dynamic %}` Blocks Narrow

Only wrap the parts of a page that access user-specific data (e.g. `user.is_anonymous`, `user.custom.*`, `user.category`) inside `{% dynamic %}` blocks. Do not wrap entire page sections (nav, content, footer) in a single large `{% dynamic %}` block.

If a large `{% dynamic %}` block encounters any rendering issue, it silently suppresses **all** content inside it — including nav, page content, and footer. The page appears blank or partially blank with no error message.

**Correct pattern:** one narrow `{% dynamic %}` block around the login gate or user-conditional logic, then render nav/content/footer outside it.

**Visitor-specific Liquid outside a `{% dynamic %}` block breaks the CMS page cache.** The page cache serves the same render to every visitor, so anything that differs per visitor (sign-in state, the cart count, account details, anything read from `user` or the cart) must sit inside a narrow `{% dynamic %}` block. When it does not, the page stops being served from the cache and loads more slowly for everyone. AI assistants editing Shopper Liquid often skip the block; the core developer fixed several sites broken this way in November 2026. Rule for any AI or developer edit: before saving, list every `user.*` and cart reference the edit adds and confirm each one is inside a narrow `{% dynamic %}` block. To check a page afterwards, fetch it twice and read the `x-cms-cache-hit` response header (`50_SHOPPER_TEMPLATE_REFERENCE.md`, page cache header). Platform-level (Pixfizz CMS stores, including Shopper; not Shopify + Pixfizz). *From the core developer, 9 Nov 2026 technical call; not verified by query.* Customer article: help.pixfizz.com, Faster store pages.

**Do not rely on a `{% dynamic %}` block reading snippet parameters or variables assigned before it.** In a live test on 2026-10-14, `product.custom.production_time` printed 3 just before the block and nothing inside it. A follow-up test the same day found a second cause in the same snippet: a nested `{% snippet %}` call clears the calling snippet's parameters (see `50_LIQUID_REFERENCE.md`, `{% snippet %}`), so whether `{% dynamic %}` on its own empties outside variables is not settled. Either way, do everything that needs page data outside the block, or print it into data attributes and finish the work in the browser. Platform-level. *Observed live with debug comments, 2026-10-14; cause not verified.*

**Still pending confirmation with the core developer:** whether variables set inside a `{% dynamic %}` block are accessible after it. If not, the gate condition and gated content must stay co-located, which limits how far you can split.

Why: Discovered when a Shopper site's home-page-login-form gate wrapped the entire index page in {% dynamic %}, causing logged-in users to see blank pages.

Because of this:

-   **`<script>` tags inside re-injected snippets do not re-execute.**
-   Inline JS inside such snippets must use the `style onload` pattern instead.

### Correct Pattern — `style onload`

Use `{% capture %}` + `<style onload>` for any JS that must run on both
initial load and every subsequent AJAX re-injection:

``` liquid
{% capture my_init_script %}
(function() {
	// init logic here
	// use {{ liquid_variable | escape }} to bake in server values
})();
{% endcapture %}

<style onload="{{ my_init_script | escape }}"></style>
```

Why it works: the `onload` attribute on a `<style>` element fires every
time the element is inserted into the DOM, including after AJAX
re-injection. `<script>` tags do not behave this way.

### Critical placement rule

`{% capture %}` + `<style onload>` blocks must sit **outside** any
`<script>` tag. Placing them inside a `<script>` block causes a syntax
error and breaks all JS on the page.

### Direct init call (MANDATORY)

Always call the init function directly at the end of the IIFE — do not
rely solely on `DOMContentLoaded` or event listeners:

``` javascript
(function() {
	// ... setup, event listeners ...

	// Call directly so it fires on every DOM injection:
	initMyThing();
})();
```

`DOMContentLoaded` does not re-fire on AJAX re-renders. A direct call
ensures the function runs immediately on every injection.

### When to use a plain `<script>` instead

Use a standard `<script>` with `DOMContentLoaded` only for logic that
should run **once** on full page load and does not need to survive
AJAX re-injection (e.g. OneMap postcode lookup, unit number checkbox
validation).

### Marker element pattern (alternative for simpler cases)

If the snippet only needs to signal presence to a global script, output
a marker element instead:

``` html
<div id="px-rush-sameday-marker"></div>
```

Global JS watches for the marker and triggers behavior. Use this for
simple triggers; use `style onload` when the snippet needs to carry
Liquid-baked values into JS.

------------------------------------------------------------------------

## Shared Snippet Contract Rule

If a snippet is reused across multiple live storefronts:

-   Do **not remove existing variables**
-   Do **not remove IDs or classes used by JS**
-   Avoid renaming existing hooks
-   Add new logic defensively

Breaking a shared snippet can affect many production sites
simultaneously.

------------------------------------------------------------------------

## Front-End Conventions

-   Bootstrap **4.6** assumed.
-   Prefer `<b>` over `<strong>`.
-   Use **hard tabs** in code examples.
-   Use `currency` filter (not `money`).
-   Use Pixfizz `asset_url` conventions for images.

------------------------------------------------------------------------

------------------------------------------------------------------------

## CMS Backup Tar Packaging Rule (MANDATORY)

Pixfizz CMS backup tars must contain files at the **tar root level**:
`asset_files/`, `assets/`, `layouts/`, `pages/`, `snippets/`.

**Never wrap files in a subdirectory** (e.g. `v2kiosk/pages/...`). The
CMS importer does a full wipe-and-replace on upload. If files are nested
in a wrapper directory, the importer sees zero content and every page and
snippet disappears.

**When creating a tar:**
```bash
cd /path/to/site-directory
tar cf output.tar asset_files/ assets/ layouts/ pages/ snippets/
```

**Always verify before distributing:**
```bash
tar tf output.tar | head -5
# Must show: asset_files/..., NOT: v2kiosk/asset_files/...
```

### A CMS backup tar is always the full current backup

**A CMS tar is the complete current backup with the changes applied, even when only one file changed.** The importer does a full wipe-and-replace, so a tar that carries only the changed directory (for example only `layouts/main`) deletes everything else the site had. A real incident removed `pages/__home` this way and the site returned *Not found*. "Only the files that changed" governs chat attachments and paste blocks; it never describes a CMS tar. **Before shipping, diff `tar -t` of the new tar against `tar -t` of the backup it was built from: every file in the backup must still be present.** *Verified live, 2026-09-23.* It happened twice more, on 2026-10-07 and 2026-10-08: a changed-files-only tar removed every other child override and the home page fell back to the parent's demo content. Products, variants, prices and collections live in the database and are not touched by a CMS import. Recovery is the last full backup with the fixes merged in; afterwards re-check the `admin/checklist` flags.

**A Shopper child's CMS backup does not hold its landing page content.** A child backup carries snippets, layouts, assets and the `__home` page only. Every `/site/<slug>` landing page built as a `pages` Custom Type instance (`50_SHOPPER_TEMPLATE_REFERENCE.md` § 14) lives outside it. A site-wide redesign or audit needs the Custom Type instance export as well as the CMS backup. Platform-level (Pixfizz CMS) and template-level (Shopper 24). *Verified on a live child site and its backup, 2026-09-29.*

### Front matter is a database row, not metadata

The importer writes `name`, `description` and `renderer_type` straight into
columns. A snippet, page or layout file missing `renderer_type` aborts the whole
upload with a generic application error naming no file:

| Field | Value |
|---|---|
| Type | `Mysql2::Error` |
| Extra Info | `Column 'renderer_type' cannot be null` |

```yaml
---
name: style/color-background
description: Page base colour.
renderer_type: 1
---
```

- The `description` **value** may be empty, but the **key** must exist.
- `renderer_type` must be present and an integer. Snippets and pages `1`,
  layouts `0`.
- Take the value from the seed backup for that exact file rather than guessing.

### Asset and snippet YAML must parse: no ": " in an unquoted description

Platform-level (Pixfizz CMS backup import). The `description:` value in `assets/<name>.yml` (and in snippet front matter) is a plain, unquoted YAML scalar. A colon followed by a space inside it ("negatives: dunes, ...") breaks the import with `Psych::SyntaxError: mapping values are not allowed in this context at line 3 column N`.

- Write alt descriptions without ": " (use "showing ...", commas, "and"). Do not hand-quote the value to work around it unless quoting has been verified on baseline first.
- Before delivering any tar, parse every `.yml` and every snippet front matter block with a YAML parser (for example `yaml.safe_load`) and fail the build on any error.

**A failed load is not atomic.** *Verified by query, 2026-10-04.* The snippets in the tar were applied (the live homepage carried the new markup) but the new assets were not created, so their `asset_url` rendered as `src=""`. Existing assets stayed and served 200.

Recovery: fix the YAML and load a corrected tar built from the backup taken **just before** the failed load. A backup taken after the failed load already contains the half-applied snippets, so anchor-based edits will not find their targets.

### Packaging is one atomic command

tar → validate → distribute, never hand-assembled across separate shell steps.
A tar older than the build tree **imports cleanly, reports success and changes
nothing**. There is no error anywhere, and it reads to the customer as the
platform ignoring them rather than as a packaging mistake. Assert the tar is
newer than every file in the build tree before it leaves:

```bash
tar -tvf dist/site.tar | grep <expected-asset>
stat -c '%y %n' dist/site.tar build/snippets/<edited-file>
```

Ruled out and worth recording, because both are plausible theories for "the
import did nothing" and both are wrong: CMS backup imports **do** carry
`asset_files/` and `assets/` correctly, and the CDN derives its URL from a
content hash, so re-uploading a changed image under an unchanged filename does
**not** hit a stale cache. Check tar freshness first.

### The seed backup is the Liquid vocabulary

A known-working export of the target site is the only verified corpus for that
site. Any tag, filter or quoted expression appearing nowhere in it is an
unverified guess, and an unverified construct in a shared element (header,
footer, layout) takes down every page at render time. Prefer an idiom the site
already uses: a site whose footer uses
`{% dynamic %}{{ 'today' | date: '%Y' }}{% enddynamic %}` should not receive
`{{ 'now' | date: '%Y' }}`, even though `date` is valid in both.

Related: overwriting a **value-bearing** `admin/checklist/*` snippet with a
boolean produces a render-time failure on every page. See
`50_SHOPPER_TEMPLATE_REFERENCE.md` §5.

------------------------------------------------------------------------

## Custom Type Instance Archive Packaging Rule

A different format on a different import path (Custom Types index,
`https://admin.pixfizz.com/site/<site>/admin/custom_types` → *type* → Import). Confirmed against a real export and a real re-import.

```
./assets/  ./fonts/  ./glb_files/  ./images/  ./pdfs/     (all empty)
./__custom_type_instances.yml
```

```yaml
---
custom_type_instances:
- custom:
    page_path: sample-path
    admin_only: false
    page_title: Sample Page Name
    page_schema: any page schema
    page_content: the page content in html
    page_description: this is where the meta description goes
__asset_map: {}
__image_map: {}
__pdf_map: {}
__font_map: {}
```

- **gzip it** (`.tar.gz`), unlike the CMS backup which is a plain `.tar`.
- The five media directories must exist even when empty.
- All four `__*_map` keys must be present, even as `{}`.
- Emit `page_content` as a **literal block scalar** (`|-`). Shopper markup is
  hard-tab indented and YAML permits tabs inside block content; only the leading
  space prefix is structural. Quoting or folding mangles it.
- Double-quote titles and descriptions — apostrophes are common and plain
  scalars are fragile.
- Round-trip the YAML and assert byte-identical content before shipping.
- `page_content` renders Liquid: `{{ 'x' | asset_url }}` and `{{ 1234.5 | currency }}` resolve inside a Pages instance's `page_content` on a Shopper 24 child (verified by query, 2026-10-04). Variables set there did not reach a called snippet in a separate test (2026-09-17); see `50_SHOPPER_TEMPLATE_REFERENCE.md` § 14, "Liquid inside page_content". (Corrected 2026-10-06) Inside `page_content` itself, `assign`, `split`, `for` loops and `asset_url: 500, format: 'webp'` applied to a variable also render (verified on the demo site, 2026-10-19), so a page can build an image list from one assigned string. `asset_url` there falls back to the shopper24 parent's asset when the child has none (`50_LIQUID_REFERENCE.md` § asset_url).

The **per-product export archive** uses the same five-empty-directory `.tar.gz`
convention and carries `__product.yml`. See `51_CUSTOM_FIELDS_REFERENCE.md` for
its verified behaviour as a bulk-creation format.

------------------------------------------------------------------------

## Master Shopper Delivery Rule (MANDATORY)

The CMS importer does a full wipe-and-replace. On the master Shopper parent
(`shopper24.pixfizz.com`) that is unacceptable risk — every child site inherits
from it, so one bad or stale tar takes all of them down at once.

-   **Never deliver a tar for the master Shopper.** Not as a convenience, and
    not as an option offered alongside paste blocks.
-   Deliver parent changes as **paste-ready blocks**, one per target file.
-   Tars remain acceptable for child sites and new site builds.

**Indentation exception.** The hard-tabs convention below applies to new code.
When editing an existing file on the master Shopper, match that file's own
indentation — many legacy pages use spaces. A block that reindents surrounding
lines produces a noisy diff and invites a bad paste.

The same caution applies to any tar produced in an earlier session: never modify
and re-issue an old backup. Always request the current backup before making
changes.

------------------------------------------------------------------------

## Parent CSS Must Scope Platform Components (MANDATORY)

Template-level (Shopper 24 parent), applies to every child site. Added after a parent CSS block
with a bare platform class broke photo print cropping on every child, web and kiosk
(`50_SHOPPER_TEMPLATE_REFERENCE.md` § 21.8). *Reported and fixed, 2026-11-03.*

1. Parent CSS that touches a platform component (any `px-*` class from `cms_bundle.css` or
   `px-shopper.css`) is always scoped to the one context it is meant for: a wrapper class, the
   tool root or a page body class. Never the bare component class.
2. Never `!important` on a platform component class unless the selector is scoped per rule 1.
3. Before shipping, grep the live `cms_bundle.css`, `px-shopper.css` and `cms_bundle.js` for
   every class in the block and list every context that uses it. Test every context on that
   list, not only the one being changed.
4. **Shopper 24 parent regression set**, run after any parent CSS or JS change: Photo Prints
   (tiles and cropping overlay, desktop and phone), `px-image-upload` Adjust, cart, checkout,
   kiosk mode.
5. Parent changes go to one test child first, get the regression set there, then go to the parent.

## Liquid String Quoting Rule (MANDATORY)

Pixfizz Liquid does **not support backslash escaping** inside strings.
`\'` inside a single-quoted string causes a Liquid syntax error.

-   Never use apostrophes or contractions in Liquid string literals.
-   Rephrase: `we will` instead of `we'll`, `do not` instead of `don't`.
-   Or, for a name that must keep its apostrophe ("Season’s Greetings"),
    use the typographic apostrophe `’` (U+2019), which does not close a
    single-quoted string. See `50_LIQUID_REFERENCE.md` § String Quoting
    Rules (not verified by a test render).
-   **CMS import silently skips** snippet files with syntax errors — the
    file will not exist after import, with no warning during the import
    process. This makes the error appear as a missing snippet at render
    time, not as a syntax error.

------------------------------------------------------------------------

## Checklist Snippet Creation Rule (MANDATORY)

Pixfizz child sites can only **override** snippets that already exist on
the parent template (`shopper24.pixfizz.com`). A child site cannot create
a net-new snippet.

Because of this, all new checklist-style feature flag snippets must be:

1.  **Created on the parent template first**, with empty content (or a
    brief comment explaining purpose).
2.  **Documented** in the relevant knowledge file alongside the feature
    they control.
3.  **Overridden on the child site** with `TRUE` (or the appropriate
    value) to activate the behaviour on that site only.

Never instruct a client or developer to create a new snippet directly on
a child site — it will not exist and the `{% snippet %}` call will return
blank, silently failing with no error.

### Parent first, stated at the point of use

The rule above is about the platform. This is the same rule in the form it has to be
**written into an instruction**, which is where it actually gets broken.

| Step | Site | Body |
|---|---|---|
| 1 | **Parent template** | Create the snippet. Body = the **off** value, normally `FALSE`. Tick **Allow Override**. |
| 2 | **Child site** | Override the same path. Body = `TRUE`. |

- **Without Allow Override ticked on the parent, step 2 is impossible and the flag is dead.**
  There is no second route to it and no error to say so.
- **`FALSE` on the parent is what keeps every other child unchanged.** The parent value is
  the value every child that never overrides it will read.
- **A net-new snippet pasted into a child appears to save, then resolves blank forever**,
  with no error anywhere. Nothing in admin distinguishes it from a snippet that is working.

**This rule already existed in three files and was still missed.** The gap was not coverage —
it was that none of the three stated the rule **at the point of use**. The place it gets
broken is when writing *deployment instructions*, not when writing Liquid, so it has to be
stated where instructions are written, which is here. Verified by reading source (the failure
was reproduced and corrected in a live build, 2026-09-01).

### A checklist value is the exact token, never the label

The value written to an `admin/checklist/*` snippet must match, case included, the token the storefront code compares (`MM` not `mm/dd/yyyy (US)`, `v2` not `Version 2`, `authorizedotnet` not `Authorize.net`). A label is display only. Every admin control must write the snippet the storefront actually reads: grep the template for the key before shipping a control. The manage/* pages broke both halves of this rule for at least 17 keys; the token table is in `50_SHOPPER_TEMPLATE_REFERENCE.md` § 5 and the wrong-key list in § 15. Template-level (Shopper 24). *Verified by reading source (shopper24 backup 2026-09-28) and by query on live sites, 2026-09-30.*

### Byte-exactness applies at the point of use too

Checklist bodies are **byte-exact and carry no trailing newline**. `capture` does not trim, so
a body saved as `TRUE\n` never equals `'TRUE'`, and the flag **fails silently and
permanently while looking correct in admin**. This applies to a body typed into admin exactly
as it applies to one written by a generator — see *Value Snippets in a CMS Tar Must Be
Byte-Exact* below for the full signature and the generator fix.

### A site-level key set on the parent moves for every child

A site-level checklist key is read by every child that does not override it. **Setting one on
the parent changes behaviour on every site inheriting from it**, which is almost never what a
single site's requirement calls for.

So a site-level key belongs **on the child, or on the product**, unless the value is genuinely
the house default for every site. Ask which of the two it is before writing the instruction,
and say so in the instruction. Verified by reading source (a parent-level tool setting found
governing every child, 2026-09-09).

## Value Snippets in a CMS Tar Must Be Byte-Exact

**A value snippet written into a CMS tar must match the parent byte for byte,
including its trailing newline or the absence of one.** Checklist and other value
snippets on shopper24 carry **no** trailing newline: the body of
`admin/checklist/search` is exactly `TRUE`, four bytes.

The parent reads them by capture-and-compare, and Liquid's `capture` does not trim.
A generator that writes `"TRUE\n"` produces a capture of `TRUE\n`, which never
equals `'TRUE'`, so **every comparison of that flag fails silently and permanently**
while the tar imports without error and the snippet looks correct in admin.

Interpolated values are unaffected, because a trailing newline in printed output is
invisible. Only compared values break. **If the brand colours took and the flags did
not, this is the bug.**

Generator fix — carry the seed's own trailing whitespace rather than deciding:

```python
seed_tail = seed_body[len(seed_body.rstrip("\r\n")):]
body = body.rstrip("\r\n") + seed_tail
```

Any generator that writes CMS snippets should **error**, not warn, when an
overridden snippet's trailing whitespace differs from the seed's. See
50_SHOPPER_TEMPLATE_REFERENCE.md §17 for the full signature.

## Archive Emission — Use Psych, Not an Imitation of It

Verified 2026-08-24 against a full Collections → Export All (24 collections, 371
publish rows, 3,118 lines), reproduced byte for byte by a generator.

The documented nil habit is confirmed live: a nil emits as `key: ` with **one
trailing space**, an empty string emits `key: ''`, and a mapping or sequence key
emits `key:` with no space. The distinction survives inside nested maps.

**New, and it changes the advice:** the platform runs a Ruby whose Psych writes that
trailing space. **Ruby 3.3 does not.** So "just use Ruby" is no longer sufficient on
its own — a modern Psych needs a post-pass to restore the space, distinguishing a nil
from a nested structure by whether the following non-blank line is indented deeper
than the column the key starts at, or is a `- ` sequence item at or beyond it.

**Ruby is still the right emitter, and this corrects the Python approach.** Two
further Psych habits appear in this export that a Python emitter does not reproduce:

- **Psych quotes ambiguous scalars.** `product_code: '0408-pro'` and
  `print_theme_code: '0808-cut-print'` are quoted; `4x6-bordered` is not. PyYAML
  quotes none of them.
- **Psych folds long double-quoted scalars at different break points**, and without
  PyYAML's continuation marker.

Measured: a Python emitter with the documented nil fix left **87 differing lines out
of 3,118** — 50 from folding, 37 from quoting. Ruby's Psych plus the nil post-pass
produced a **byte-identical** round trip.

Keep the existing discipline of proving the emitter against a real export and
refusing to run otherwise. It is what caught both of these.

## The Collections Export Format

Fourth member of the archive family alongside the CMS backup, the Custom Type
instance archive and the per-product archive, and it follows the same
five-empty-media-directory convention.

```
./assets/  ./fonts/  ./glb_files/  ./images/  ./pdfs/
./__theme_categories.yml
```

gzipped `.tar.gz`, media directories first in the archive, YAML last.

- Export: Manage Products → Collections → Export All.
- Import: Manage Products → Collections → Import, `enctype: multipart/form-data`,
  file field `exported_file`, accepts `.gz`.
- **The import keeps `custom:` values** written in `__theme_categories.yml` when the field has a
  definition on the target site (`unpublished` and `url_path` came through). Route:
  `POST /site/<destination>/admin/theme_categories/import`, multipart `exported_file`, no
  `authenticity_token` needed. Exported collections imported onto another site whose products
  carried the same product codes. *Verified by query, 2026-11-06.*
- **A hand-written `__theme_categories.yml` failed with a 500 and created nothing**, even with one
  row; the cause was not found. Consistent with *Never Hand-Author an Export Archive* below.
  Fallback that worked: create the collection with the admin collection form, then publish each
  template into it with the publish form (`18_ADMIN_NAVIGATION.md`). *Verified by query,
  2026-11-06.*

**Record shapes — the platform's key order, do not reorder.**

- **theme_category** — `id`, `product_id`, `name`, `asset_name`, `description`,
  `display_name`, `custom`, `linked_assets`, `product_themes`, `static_products`,
  `translations`. `name` is the URL path segment, `display_name` is the label.
  `product_id` on the collection itself marks a product-specific collection and was
  nil on all 24.
- **product_theme** — a design published against a product — `id`, `product_id`,
  `print_theme_id`, `order`, `published`, `product_code`, `print_theme_code`.
- **static_product** — the same minus `print_theme_code`; `print_theme_id` is nil.
- **linked_assets** — `id`, `thing_type` (`ThemeCategory`), `order`,
  `mapped_preview`, `glb_blob_hash_key`, `asset` (the filename).

**A populated media directory, first time observed in this family.** Binaries are
named by **bare numeric asset id, no extension** (`assets/390591`), and the filename
lives in `__asset_map`, keyed by that id as a quoted string, with **Ruby symbol keys**
inside:

```yaml
__asset_map:
  '390591':
    :name: Cardstock-Prints.jpg
    :description: ''
```

All four maps sit at the **end** of the YAML file, not in separate files; empty ones
emit `{}`.

**Resolved for template imports, 2026-09-26:** the template importer does create assets from a
populated `assets/` directory, and it reuses any `__asset_map` id that already exists on the site
instead of copying it. See `16_PRODUCT_HIERARCHY.md` § Import Behavior. Other archive families
(collections, per-product archives) were not re-tested. *Verified by query.*

**What a collections export cannot tell you.** No record carries a site or owner
field — no `site_id`, no `website_id`, no hostname, no URL anywhere in the archive,
confirmed by grep across the whole file. A collections export therefore **cannot
answer whether a product or design is owned by the site or inherited from a parent**.
It records what is published where, not where the record lives. Go to Products in
admin (inherited records show but are not editable) or compare exports.

Also unverified: whether a blank `id:` is accepted by the collections importer
(verified for the per-product importer only); whether IDs are global across sites
(the gaps in one export point that way, and if it holds, intersecting theme IDs
between two sites' exports is a definitive inheritance test); how sub-collections are
expressed (all 24 paths were single-segment yet four collections had
`sub_collections: true`); and whether re-importing an archive whose collection `name`
already exists updates in place or duplicates.

*Partly resolved 2026-11-09:* a site inheriting Products from another returned byte-identical collections, with the same collection ids and products, as its parent, so identical ids on two sites do mean shared records under Products inheritance (`18_ADMIN_NAVIGATION.md` § Website Management (Super Admin)). *Verified by query, 2026-11-05.* Whether ids are globally unique across unrelated sites is still not verified.

## Never Hand-Author an Export Archive

**Every export is seeded from a working site.** Where a corrected archive is needed, the
corrected archive already exists — it is what a correctly configured site would export. Export
it, diff it against what is wanted, prune, and ship that. Do not type one.

The same rule covers anything displayed *beside* an archive. **A generated preview must be
generated from the archive at build time.** A hand-written preview beside a generated file
drifts, and it drifts invisibly: the file is right and the description of it is wrong, so
whoever reads the description is misled by something that looks authoritative.

Observed instance: a distribution page listed, for one object, eleven field names that appear
nowhere in the archive it serves, and a count badge that was off by one against another. The
preview had been hand-written from a documentation table rather than read from the file.
Verified by reading source, 2026-09-09.

### Long plain scalars fold differently under Ruby 3.3 Psych

Long **plain** (unquoted) scalars are affected as well as long double-quoted ones: Ruby 3.3 Psych emits a long plain scalar as a `>-` block scalar where the platform's export keeps it inline. Keep generated strings short, or force double quoting (a string ending `\r\n` is always double-quoted, which matches the platform's HTML descriptions), and assert that the output contains no `: >-` or `: |-`. In a Ruby post-pass, read regex captures before calling `String#index` with a regex: the call resets `$~` and can silently drop an edit. *Verified by byte-exact round trip against a real export, 2026-09-22.*

**A folded scalar can fail an import silently.** A generated per-product archive whose long double-quoted description Ruby `to_yaml` had folded across lines did not import: the request redirected back to the referring page and no product was created, with no error. Re-emitted with `to_yaml(line_width: -1)` it imported. Emit generated archives with no line folding. *Verified by query, 2026-10-05.*

## Never Re-Import to Update

**A re-import of a corrected archive creates a suffixed duplicate. It does not update the
original.** There is no upsert.

**The suffix lands on the code as well as the name.** That is what makes this a governance
rule rather than a housekeeping annoyance: any Liquid, collection path, fulfillment rule or
integration that references the original code now references a code that the duplicate does
not carry, and the reference resolves outside the tar where nothing can detect the break.

**A correction means deleting the old object first, then importing.** In that order, checked,
on a site where a mistake is affordable. See `16_PRODUCT_HIERARCHY.md` and
`51_CUSTOM_FIELDS_REFERENCE.md` for the per-object behaviour and for what is still untested.

**Applies to every import type, including product variants and template options.** A code collision on a `__variant_types.yml` or `__template_options.yml` import appends `-1` to every code and value code in the imported set. Never plan an import that relies on matching an existing record by code. *Confirmed by Pixfizz, 2026-09-18 and 2026-09-20.*

**Staging does not make an import safer.** Staging and production share one database (`80_ONBOARDING.md` § Staging and Production Share One Database). An import on staging is an import on live data.

## A Product Rename Must Never Trigger a Code Rename

Renaming a product, a collection or a design is a **display change**. The code namespace stays
exactly as it is, **and must**.

**The last namespace rename took a site's home page down.** That is the whole argument. Codes
are referenced by Liquid, by collection paths, by fulfillment templates and by external
systems, none of which are visible from inside the object being renamed.

**This is the one way to make a free decision expensive.** A rename that touches only display
names costs nothing; the same rename carried into the code namespace can take a storefront
down, and the two look identical in the admin screen where the decision gets made.

This aligns with the standing rule against bulk-renaming any string that references platform
data — Custom Type names, custom field names, option, variant and product codes, and
collection paths. Those resolve outside anything a diff can see.

## A Snippet Description Is a Real Column, Never Blank

Every snippet ships with its **Description** alongside its path and content. It is a real
column in the admin, not a comment, and it is never left blank and never left for someone else
to invent.

- One line, sentence case, full stop.
- State what the snippet does.
- **For a value-bearing checklist key, list every accepted value and mark the default**,
  matching token case exactly.

Concrete instance, and it is why this is restated here: in a set of six checklist keys shipped
together, **five carried full Descriptions and the sixth shipped blank**. That is a defect in
its own right — an unlabelled key in a labelled set reads as an internal or deprecated one,
and the next person either leaves it alone or guesses at its values. Verified by reading
source, 2026-09-09.

**Exception: a child override of an inherited snippet carries no Description.** The Description of an inherited snippet cannot be edited on a child site, by design; Descriptions are editable only on the master (parent) site. For a child override, deliver the path and the paste body only. The rule above applies to snippets created on the shopper24 parent and to site-only snippets on a standalone site. If a parent Description is wrong or no longer fits, flag it as a change on the parent. Platform-level (parent/child snippet inheritance). *Confirmed by Pixfizz, 2026-09-28.*

## Customer-Visible Strings in a Parent-Level Tool Must Come From a Snippet

A tool that lives on a parent and serves more than one storefront **must read every
customer-visible partner, printer or supplier name from a snippet**, the same way its numeric
settings already do.

Three such strings were found burned into a parent-level tool's source, all of them reaching
the screen, at the point that tool was about to serve a second storefront. Verified by reading
source, 2026-09-09.

The rule is not only about embarrassment. A hard-coded name is a per-client value in a shared
file, so the second client's deployment cannot be a configuration change — it becomes an edit
to a file every other site inherits, which is precisely the change the parent-first and
gated-upgrade rules exist to prevent.

## Verification

Three formulations, in ascending order of how much they prove. The strongest is the only one
that has ever caught everything.

1. **A local render verifies the file, not the site.** Rendering a snippet through a Liquid
   engine and screenshotting it says nothing about a live storefront. Load the live URL and
   assert the expected DOM before reporting anything as done.
2. **A save proves the validator accepts the string, not that the engine prices it.** A price
   formula that saves has passed a syntax check and nothing else. Runtime behaviour needs a
   cart.
3. **Place one real order end to end before handing over.** **Every defect found on this
   platform so far survived every check short of that** — validator, local render, live DOM
   assertion, admin screenshot. One order exercises pricing, options, fulfillment file
   generation, notification and the order record in the only combination that matters.

Label every claim with which of these it rests on, or as not verified.

## A Byte-Identical Render Harness Needs Marker Assertions

A harness that renders two versions of a file and compares the output **proves nothing on its
own**. The first version of one such harness passed every fixture as byte-identical while
**every fixture was silently falling through to the same branch** — the comparison was true,
and it was true about nothing.

The four-step method:

1. **Confirm each anchor occurs exactly once, by script**, before editing anything. An anchor
   that appears twice patches in the wrong place; one that appears zero times patches nowhere,
   and both can still produce identical renders.
2. **Render the current parent against the patched parent across fixtures covering every
   branch.** One fixture per branch, not one fixture that happens to work.
3. **Assert a per-fixture marker proving the intended branch was reached.** This is the step
   that was missing. Without it, identical output is equally consistent with the patch being
   correct and with the patch never executing.
4. **Assert div balance on any new markup.** An unbalanced container renders visibly wrong on
   the site and is invisible in a diff of the block that introduced it.

## Publication Gate — Anything Published to a Public Repo

Everything in a public repo is public the moment it is pushed. Run this before every push, and
treat it as a gate rather than a review.

**Grep for, at minimum:**

- internal channel names
- internal repo names
- internal documentation paths
- the internal baseline test host
- any `*.pixfizz.com` subdomain that is not a genuinely public one

```bash
# expect zero hits for internal identifiers, and only public hosts in the second list
grep -rniE "<internal channel|repo|doc-path patterns>" . --exclude-dir=.git
grep -rnoE '[a-z0-9-]+\.pixfizz\.com' . --exclude-dir=.git | sort -u
```

**Then read the diff by eye for company names.** A grep will not catch a name it has never
seen, and a customer name is exactly the class of string nobody has written a pattern for.

**Never publish:** named customers or customer site URLs (use `yoursite.pixfizz.com`),
internal identifiers, commercial information of any kind — pricing, tiers, packaging, margin,
contract terms — unreleased platform behaviour, or the source of tools that are sold or
licensed.

**Always fine:** platform behaviour a customer can observe in their own admin, patterns that
stop them breaking their own site, and anything already published on the public help site.

## Required Closing Step for Every Knowledge Base Sync (MANDATORY)

**Every sync ends by verifying that every route in `02_RETRIEVAL_MAP.md` resolves to a file
that exists.** Not the sync that touched the retrieval map — every sync, including the ones
that did not go near it, because a file renamed anywhere breaks a route recorded elsewhere.

```bash
grep -oE '[0-9]{2}_[A-Z0-9_]+\.md' 02_RETRIEVAL_MAP.md | sort -u \
  | while read f; do [ -f "$f" ] || echo "MISSING: $f"; done
```

**Why this one file gets its own step.** A retrieval map is the one file whose errors are
invisible from inside itself. It reads as complete precisely when it is lying: a route to a
file that no longer exists looks exactly like a route to one that does, and the failure only
surfaces later, as a reader concluding the knowledge base has no answer on a subject it
covers fully.

It is also demonstrably not self-correcting. **Two dangling routes sat in it for three
months**, because the audit that would have caught them was not run. The check above takes a
second; the alternative is trusting that nobody renamed anything.

## Changelog

- 2026-03-12: Expanded Dynamic Snippet Rule with `style onload` pattern, placement rule, direct init call requirement, and `{% comment %}` block marker convention.
- 2026-03-21: Added Code Change Output Rule — scale output format to edit size.
- 2026-04-05: Added CMS Backup Tar Packaging Rule and Liquid String Quoting Rule.
- 2026-04-09: Added Checklist Snippet Creation Rule — parent template must originate all snippets before child sites can override them.
- 2026-07-28: Added Master Shopper Delivery Rule — never deliver a tar for the parent template site; parent changes ship as paste-ready blocks matching each target file's existing indentation.
- 2026-08-11: Hardened the CMS Backup Tar Packaging Rule — front matter is a database row and a missing `renderer_type` aborts the import with a generic error naming no file; packaging must be one atomic command with a freshness assertion, because a stale tar imports cleanly and changes nothing; the seed backup is the authority for Liquid vocabulary. Recorded that `asset_files/` transfer and CDN content-hash cache-busting were both ruled out as causes. Added the Custom Type Instance Archive Packaging Rule (gzipped, five empty media directories, four `__*_map` keys, literal block scalar for `page_content`).
- 2026-09-09: Stated the parent-first snippet rule at the point of use — create on the parent with the off value and Allow Override ticked, then override on the child — with the governance requirement that any instruction naming a checklist or value snippet must name the parent first, the child second, and the parent's off value, and the note that the rule already existed in three files and was still missed. Added that checklist bodies are byte-exact at the point of use and that a site-level key set on the parent moves for every child. Added: never hand-author an export archive and generate any preview from the archive at build time; never re-import to update, because a re-import creates a suffixed duplicate and the suffix lands on the code; a product rename must never trigger a code rename; a snippet Description is a real column and never blank, with the blank-in-a-set-of-six instance; customer-visible partner and printer names in a parent-level tool must come from a snippet; the three verification formulations, ending in placing one real order end to end; the four-step marker-assertion method for a byte-identical render harness; the publication gate for a public repo; and a mandatory closing step for every knowledge base sync verifying that every route in `02_RETRIEVAL_MAP.md` resolves.
- 2026-08-29: Added the byte-exact value snippet rule for CMS tars — `capture` does not trim, so a trailing newline makes every compared flag fail silently while the tar imports cleanly; includes the generator fix and the instruction to error rather than warn. Added Archive Emission — the platform's Psych writes a trailing space after a nil scalar and Ruby 3.3 does not, so a modern Psych needs a post-pass; Psych also quotes ambiguous scalars and folds long double-quoted scalars differently from PyYAML (measured 87 differing lines in 3,118 for a Python emitter, byte-identical for Psych plus the nil post-pass). Added the Collections export format — archive shape, import path, the four record shapes in platform key order, the bare-numeric-asset-id convention with `__asset_map` Ruby symbol keys, and the fact that a collections export carries no site or owner field and so cannot answer inheritance.
- 2026-09-24: Added the Install-Step Gate (P0): every install instruction is checked for a "create a snippet" step before it is sent; unless the site is shopper24 it is rewritten as Override Snippet, a pages Custom Type instance, product data, or "contact Pixfizz support". Added "A CMS backup tar is always the full current backup". Widened "Never Re-Import to Update" to variant and template-option imports and to staging. Added the Ruby 3.3 Psych plain-scalar folding note.
- 2026-09-29: Resolved the untested asset-import question for template imports. Snippet Description rule: child overrides carry no Description (parent-only column). A child CMS backup does not contain Custom Type landing pages; audits need the instance export too.
- 2026-10-06: CMS Backup Tar Packaging Rule: asset and snippet YAML must parse (no ": " in an unquoted description); a failed load is not atomic, recover from the backup taken before it. Archive Emission: a folded long scalar makes a per-product archive import fail silently; emit with `to_yaml(line_width: -1)`. Checklist Snippet Creation Rule: a checklist value is the exact token, never the label. Custom Type Instance Archive: CORRECTED, `page_content` renders Liquid.
- 2026-10-09: CMS tar rule: two more changed-files-only incidents; the database (products, variants, prices, collections) is untouched by a CMS import; re-check checklist flags after recovery.
- 2026-10-17: Scoping Rule for `{% dynamic %}`: do not rely on a dynamic block reading snippet parameters or earlier variables (observed live 2026-10-14; a nested snippet call was a second cause, so the dynamic-only cause is not verified). Whether variables set inside are visible after it stays pending.
- 2026-10-22: Liquid String Quoting Rule: the typographic apostrophe as an alternative to rephrasing. Custom Type Instance Archive: `page_content` also renders `assign`, `split`, `for` and `asset_url` with size and format on a variable, with the parent asset fallback.
- 2026-11-09: The Collections Export Format: identical collection ids mean shared records under Products inheritance (partly resolves the ids question); the import keeps `custom:` values that have a definition on the target (no token needed); a hand-written collections YAML returned 500, with the form fallback. New section: Parent CSS Must Scope Platform Components (scope every `px-*` selector, no unscoped `!important`, list every context, regression set, one child first).
- 2026-11-30: Custom Type Instance Archive: import path given as the confirmed Custom Types index URL.
- 2026-12-01: Scoping Rule for `{% dynamic %}`: visitor-specific Liquid outside a dynamic block breaks the CMS page cache, common in AI edits; check every `user.*` and cart reference before saving (core developer, 9 Nov call).
