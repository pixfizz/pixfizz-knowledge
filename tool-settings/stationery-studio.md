# Stationery Studio: tool settings

_Part of the Pixfizz Tool Settings Reference. How the mount works, what Yes / With care / No mean and how to change a setting safely: `28_TOOL_SETTINGS_REFERENCE.md` sections 1 to 5. Template-level (Shopper) unless a row says otherwise._

_Last updated: 2026-12-21_

## Current version
0.5.1 reserved 10 Dec 2026. Previously 0.4.0, live on the Shopper parent since 19 Nov 2026.

_Notes below mention 0.7.1; release status on the live parent not checked in this update (see the tool CHANGELOG)._

**New in 0.5.1 — a page mount, as well as the per-template option mount.** A second snippet,
`product/stationery-studio-page`, mounts the studio on a Pages page instead of on a product template.
It takes three arguments:

| Setting | What it does | Change it yourself? |
|---|---|---|
| `ss_product` | The stationery product the page sells | **With care**: must be a real product id on your site |
| `ss_theme` | The design theme the page opens on | **With care** |
| `ss_collection` | The collection the page loads designs from | **With care**: must name a collection on your site |

Use it where a lab wants a stationery landing page (for example a notebooks page) rather than the
studio sitting behind one product template. The existing `ss_mount` option install is unchanged.
Tool-level. *From the release reservation, 10 Dec 2026; not verified live.*

As recorded on 3 Nov 2026: Status: live, version 0.3.3 (as of the CHANGELOG; the snippet header reads 0.3.0 and loads the 0.3.3 asset). Snippet: `product/stationery-studio`. Mount option: `ss_mount` (hidden Text template option, one per stationery template). Prefix: `ss_`.

*Not re-checked setting by setting on 24 Nov 2026.*

## Settings

**Notes (2026-12).**

- **A new design needs a studio release.** The studio ignores designs whose slug is not in its own design list, so publishing a design to the collection is not enough. *Verified by reading source, 0.7.0.*
- **Two-sided postcards print as two pages.** The production PDF of a two-sided 5x7 postcard is two pages, front then back, bleed kept, nothing cut. *Verified from a saved project (not a paid order), 0.7.0, 2026-12-17.*
- **Long names.** From 0.7.1 the studio measures each text and sends its size (point size and kerning) to the print text, so a long name that fits one line on screen no longer breaks onto two lines in print (`19_XML_TEMPLATE_REFERENCE.md` § Text Elements). *Verified in the production PDF of a saved test project, 4x6 horizontal, 2026-12-21; older postcard designs not tested.*

Verified against the tool source on 3 Nov 2026, with later corrections dated in the changelog of `28_TOOL_SETTINGS_REFERENCE.md`. Where the section above disagrees, the section above is newer.

Notepads, notebooks and postcards. The shopper picks a design, adds photos or a logo, changes the words and cover color, picks binding, pages and quantity, approves a proof and adds it to the cart, or customizes further in the design tool. On notebooks, Make your own opens Creative Studio inside the same page.

Example mount (one per template; this one is an 8.5 x 11 notebook):
```liquid
{% snippet 'product/stationery-studio',
	ss_family: 'notebook',
	ss_size: '8.5x11',
	ss_dpi: '300',
	ss_min_dpi: '150',
	ss_collection: '',
	ss_editor: 'true',
	ss_step: '1',
	ss_money: '$1,234.50',
	ss_creative: 'true',
	ss_bleed: '0.125' %}
```

| Setting | What it controls | Accepted values | Default | Can you change it? |
|---|---|---|---|---|
| `ss_family` | Kind of stationery this template is | `notepad`, `notebook`, `postcard` | required: none | **No**: must match the template and its design codes |
| `ss_size` | Size of this template, as written in the design codes | `4x5`, `5x5`, `4x10`, `5.5x8.5`, `8.5x11`, `4x6-2s` | required: none | **No**: must match the template and its design codes |
| `ss_dpi` | Resolution of the template XML definition | A number, the dpi in the XML definition | required: none | **With care**: must equal the dpi in the template XML definition |
| `ss_min_dpi` | Photo low resolution warning below this | A number | `150` | **Yes** |
| `ss_collection` | Collection path holding the designs | A collection path, or blank to use the collection in the page URL | blank | **Yes**: must exist on your site |
| `ss_editor` | Offer Customize more in the design tool | `true`, `false` | `true` | **Yes** |
| `ss_step` | Quantity step, for example 4 for postcards sold in fours. The minimum is the product minimum | A number | `1` | **With care**: must match how your pricing sells the product |
| `ss_money` | Money format sample for prices shown in the studio | A formatted amount, for example `$1,234.50` | `$1,234.50` | **Yes**: match your store currency format |
| `ss_creative` | Notebooks only: add the Make your own card (Creative Studio) | `true`, `false` | `false` | **With care**: the collection must hold the design `pxt-notebook-in-<size>-creative` |
| `ss_bleed` | Bleed of the XML definition in inches, for the Make your own print file | A number in inches | `0.125` | **With care**: must equal the bleed in the template XML definition |

`ss_family`, `ss_size`, `ss_dpi`, `ss_min_dpi`, `ss_editor` and `ss_step` must be in every mount; one that is left out is listed in `data-config-missing` on `#ss-root`. Never put an apostrophe in a value or in the mount.

Things that are not set here:
- Designs: found in the collection by code `pxt-<family>-in-<size>-<design>`.
- Binding, pages, paper and their prices: the product variants and pricing.
- Cover colors: built into the designs.
- Print size and bleed: the template XML definition. `ss_dpi` and `ss_bleed` only repeat it for the studio.

## Changelog

- 2026-11-24: Page created from `28_TOOL_SETTINGS_REFERENCE.md` section 6 (one page per tool). Current version and changes since 3 Nov added from the tool source and CHANGELOG.
- 2026-12-11: Current version 0.5.1 (reserved 10 Dec 2026): new page mount snippet `product/stationery-studio-page` taking `ss_product`, `ss_theme` and `ss_collection`, for a Pages instance instead of a product template.
- 2026-12-21: Notes: new designs need a studio release, two-sided postcard production PDF, long names fixed in 0.7.1 by sending the measured size.
