# Photo Book Studio: tool settings

_Part of the Pixfizz Tool Settings Reference. How the mount works, what Yes / With care / No mean and how to change a setting safely: `28_TOOL_SETTINGS_REFERENCE.md` sections 1 to 5. Template-level (Shopper) unless a row says otherwise._

_Last updated: 2026-12-21_

## Current version
4.0.5 live on the Shopper parent since 19 Nov 2026; 4.0.6 (Serbian wording) on one site only.

As recorded on 3 Nov 2026: Status: live, version 3.4.4 (as of the CHANGELOG). Snippet: `product/photo-book-studio`. Mount: not a template option. The studio sits on its own Pages page, whose page content is the snippet tag, optionally followed by a `pbs-config` block. Prefix: `pbs_`.

*Notes up to 21 Nov carried over; not re-checked on 24 Nov 2026.*

## Settings

Verified against the tool source on 3 Nov 2026, with later corrections dated in the changelog of `28_TOOL_SETTINGS_REFERENCE.md`. Where the section above disagrees, the section above is newer.

A full-page photo book wizard for Marathon Press books: the shopper picks a book type, size and cover design, adds photos, arranges the pages, reviews the book and orders it, or finishes in the design tool.

Example mount (page content of the studio page):
```liquid
{% snippet 'product/photo-book-studio',
	pbs_collection: 'photo-book-studio',
	pbs_products: '00000,00000,00000',
	pbs_types: 'hardcover,softcover,layflat',
	pbs_default_product: '00000',
	pbs_default_style: 'gallery',
	pbs_default_softcover: '00000',
	pbs_default_layflat: '00000',
	pbs_skin: 'atelier',
	pbs_look: 'paper',
	pbs_editor_on_mobile: 'true',
	pbs_crop: 'true',
	pbs_title_standins: 'true',
	pbs_landing: 'true',
	pbs_login_url: '/site/login',
	pbs_exit_url: '/',
	pbs_loader: 'cover' %}
```
Replace each `00000` with a book product id on your site.

| Setting | What it controls | Accepted values | Default | Can you change it? |
|---|---|---|---|---|
| `pbs_collection` | Design collection(s) holding the studio designs (codes `<w>x<h>-design-<style>-<hc/sc/lf>`) | Collection name(s), comma separated (for book types kept in separate collections) | none | **With care**: must name collections on your site that hold the studio designs |
| `pbs_products` | Book products shown, in display order | Product ids, comma separated | none | **With care**: ids must be your real book products. **Removing an id is also how you take a size off sale** — see below |
| `pbs_types` | Book types shown, in order | Any of `hardcover`, `softcover`, `layflat`, comma separated | `hardcover` | **Yes**: only types you have products and designs for |
| `pbs_default_product` | Product the studio opens on | A product id from `pbs_products` | first product | **Yes** |
| `pbs_default_style` | Design the studio opens on | A design style key, or `gallery` to open on the design gallery | `gallery` | **Yes** |

**Taking a book size off sale, reversibly.** Remove that size's product id from `pbs_products` on the
site's book create page. The size disappears from the studio; no product, design or saved customer
project is deleted, and the studio version does not change. Put the id back to bring the size back.
This is the method used across 25 studio sites in December 2026 while book production moved between
suppliers, and it is the right method whenever a lab loses a size temporarily. Two things to check
when you do it:

- **A site whose create page carries its own price script may hold the size's id in that script too.**
  On at least one site both id lists had to be updated, not just `pbs_products`. Grep the page content
  for the id, do not assume one list.
- **Saved customer projects in a hidden size survive and are now unreachable through the studio.** Nine
  existed across six sites in the December 2026 case. A customer who returns to finish one will not
  find the size. Decide what to tell them before hiding, not after.

*Done live across 25 sites, 10 Dec 2026.*
| `pbs_default_hardcover` | Hardcover product picked when the shopper switches type | A product id | none | **Yes** |
| `pbs_default_softcover` | Softcover product picked when the shopper switches type (when softcover is listed) | A product id | none | **Yes** |
| `pbs_default_layflat` | Layflat product picked when the shopper switches type (when layflat is listed) | A product id | none | **Yes** |
| `pbs_skin` | Look of the studio | `atelier`, `noir`, `fresh` | `atelier` | **Yes** |
| `pbs_look` | Card look in the gallery | `paper` | `paper` | **No**: only one value in this version |
| `pbs_editor_on_mobile` | Offer finishing in the design tool on phones | `true`, `false` | `true` | **Yes** |
| `pbs_crop` | Photo crop in the studio | `true`, `false` | `true` | **Yes** |
| `pbs_title_standins` | Extra title layout suggestions when a design has few. They have no layout id, so the design tool does not offer them | `true`, `false` | `true` | **Yes** |
| `pbs_landing` | Show the landing before the gallery | `true`, `false` | `true` | **Yes** |
| `pbs_login_url` | Sign-in help link | A site path | `/site/login` | **Yes** |
| `pbs_exit_url` | Where Exit goes | A site path | `/` | **Yes** |
| `pbs_loader` | Loading animation | `cover` (the cover is pressed), `pages` (pages turning) | `cover` | **Yes** |

Settings left out are listed in `data-config-missing` on `#pbs-root` and in a console error. Never put an apostrophe in a value. Add `?pbs_debug=1` to the page link to see the studio log; that is a link, not a setting.

Your own books (advanced). A store that sells its own book lines and designs instead of the standard Marathon Press set switches this on with a JSON block on the same page, after the snippet tag: `<script type="application/json" id="pbs-config">{"collections":{"source":"collections", ...}}</script>`. Inside `collections`, the studio reads `ranges` (required: `<range>:<product ids>` separated by `;`), `rangeNames` and `rangeLines` (separated by a vertical bar), `exclude`, `blankFrom`, `unit`, `moneyDecimals` (`true` or `false`) and a few layout keys. Own books are **self-serve for labs** (decided by Pixfizz, 2026-11-25): set these **with care**, following "Own books: how collections mode works" below. From 4.0.4, a store whose own books are page books (`cover`, `page01`, `page02` ...) rather than lay-flat spreads also has `"layflat":"false"` in the `collections` block; without it the page stays on "Setting up your studio" (default: lay-flat). Each own design also needs its Linked Layouts, or the studio has no layouts. *Verified live on a client site, 2026-11-19.* The same block can switch on the 3D landing hero (`hero3d`), also set up by Pixfizz. *Corrected 2026-11-09: from 4.0.1 the 3D hero needs no page block; see "Landing hero" below.*

**From 3.4.0, collections settings work only in `#pbs-config`.** The parent snippet no longer passes collections-mode params (`pbs_source`, `pbs_ranges`, `pbs_range_names`, ...) to `#pbs-root`; params given in the snippet call are silently ignored. Symptom: the page shows "The studio could not load. Please refresh the page." and the console says the mount is missing `pbs_collection, pbs_products, pbs_types, pbs_default_style` and "pbs_collection and pbs_products are required", because the source never became `collections` and the standard book layer ran. Fix on the site, with no parent change: put the settings in the `#pbs-config` block in the Pages page content. Keys are the camelCase dataset names (`source`, `ranges`, `rangeNames`, `rangeLines`, `exclude`, `blankFrom`, `defaultProduct`, `skin`, `look`, `editorOnMobile`, `crop`, `titleStandins`, `landing`, `loginUrl`, `exitUrl`, `moneyDecimals`, `sampleTitles`, `demoTitle`, `demoCaptions`, and others); the 3.4.0 prelude copies each one into `#pbs-root` only where the snippet left it empty. Check: the console ready line reads `source collections` and lists your types. Tool-level. *Verified by query on a live client site with the block placed before the snippet tag, 2026-11-03 (hand-off to the design tool and add to cart not tested).* Whether the block also works after the snippet tag, as written above, is pending confirmation.

**Landing hero: 3D only.** The 2.x CSS hero animation is retired on every site; the 3D landing hero is the only hero. Since 4.0.1 its images and three.js come from the parent mount itself (`pbs-assets`: `three`, `heroPlate`, `heroPlateM`, `heroPoster`, `heroPosterM`), so no per-site `#pbs-config` block is needed to switch it on; the block may still override the images, and `heroPlay()` returns at once. With no WebGL or a renderer failure the page shows the 3D hero's own still (table and closed book) or the hero photo, never the CSS animation. Install check: the live page console logs `[photo-book-studio] hero {mode: 3d}`; a site still showing the old animation is running an older build or a page set up before 4.0.1. A console line `no 3D hero images (heroPlate)` means the shared parent mount snippet is older than the studio asset (seen 18 Nov 2026); ask Pixfizz to bring it level. Tool-level. *Decided by Pixfizz, 2026-11-03; seen on a pack install the same day.*

**Own books: how collections mode works** (4.0.5, verified by reading source 2026-11-25). There is no design collection. The studio reads `/v1/theme_categories.json` and takes every published design of the products in `ranges`, from every collection not in `exclude`. Design key = the design code without its size suffix (`-<w>x<h>`, optional letters after). Blank canvas only from `blankFrom`. Size from `custom.ga_size` or the product name; unit `in`, `cm` or `mm`.
- **Use `include` (an allow-list, 4.0.7 and later) for every own-books store.** With only `exclude`, the studio breaks as soon as anyone adds a collection on the brand that holds a book design. *Seen 2026-11-24.*
- The first product id in `ranges` is the default type and must carry the default style, or the studio stops on load (before 4.0.7). Put the main size first.
- The studio's gallery thumbnail draws masked photo frames as rectangles; the real render and the editor apply the mask.

**Title and Subtitle fields and cover text.** Up to 4.0.7 the Title and Subtitle fields only fill a cover text whose words are exactly "Your title here" (or one of the `titleTexts` values in `#pbs-config`, default "Book title|Name your photobook") and "Your subtitle". Translating those words in a design, or a cover built with its own words, silently cuts the link: the fields still show and typing changes nothing on the cover. *Verified by reading source, 2026-11-26.* From 4.0.8 the studio finds cover texts by position: editable texts on the front half of the cover, largest first, then top to bottom. *Verified live, 2026-11-26.* Before translating or renaming cover placeholder text on a store on 4.0.7 or older, add the new words to `titleTexts` and test typing in the cover step.

**Page order follows the design's template definition** (4.0.10 and later): sets in order, a `count="false"` set skipped, and in a `grow="true"` set each slot walks its own list of page types, filtered to the page names the design has. *Verified by query, 2026-11-26.*

Things that are not set here:
- Page limits, book sizes and book types: the templates and design codes.
- Cover and paper options and their prices: the product variants and pricing.
- Designs and layouts: the design collection and its themes.

Not yet confirmed: The default of `pbs_default_product` and the exact meaning of `pbs_look` are not confirmed.

## Known issues

- **A tab opened before the designs were published keeps an old read.** The studio caches its collection read in `sessionStorage` (`pbs-cfg:<version>:<collections>:<product ids>`), so a tab that loaded the page before the designs were published keeps "no product in pbs_products has studio designs" after a reload. Clear that key, or use a fresh tab, before judging an install. *Verified by query, 2026-12-16.*
- **The studio frame can sit off the header edge.** The frame is `.pbs-wrap{max-width:var(--pbs-container,1180px)}`, while Shopper 24 headers use the Bootstrap container widths, so the studio's left edge can be up to about 110 px off. Child fix without overriding studio CSS: set `--pbs-container` on `.pbs-wrap` per breakpoint to the header container widths. *Verified live at six widths, 2026-12-16.* A parent default is a candidate fix.
- **Cover designs carry a "Cover color" design option.** Without `hide_from_cart` it prints "Cover color: <name>" in the cart. Printed covers should hide it from the cart; only material covers show it. Set it in the cover design exports so it travels with them. *Verified live, 2026-11-23.*
- **The studio does not yet read photos inside a group (`<g>`) or a page background (`src` on `<page>`).** Designs that use either show in the studio without them. Check designs for groups and page backgrounds before installing. *Verified by reading source, 2026-11-26.*

## Page script hooks (2026-12)

- `window.PBS.state()` returns the live studio state. Setting `pagesMode = 'manual'` and `pages = N` from page script before the Pages step makes the studio start at N pages and price it. Hard pages and lay-flat count `pages` in sheets (spreads), not pages. Read the studio's `.pbs-range` line for the page step before hard-coding steps. *Verified by query, 2026-12-04.*

## Changelog

- 2026-11-24: Page created from `28_TOOL_SETTINGS_REFERENCE.md` section 6 (one page per tool). Current version and changes since 3 Nov added from the tool source and CHANGELOG.
- 2026-11-27: Own books are self-serve (CORRECTED from "set up by Pixfizz"); how collections mode finds designs, `include` allow-list, default product first; Title and Subtitle matching (exact words to 4.0.7, by position from 4.0.8); page order from the template definition (4.0.10). New Known issues: Cover color in the cart, groups and page backgrounds not read.
- 2026-12-11: `pbs_products`: removing an id is how a book size is taken off sale reversibly — new note on the method used across 25 studio sites on 10 Dec 2026, including the site whose create page holds the id in its own price script as well, and the saved customer projects left unreachable in a hidden size.
- 2026-12-11: New § page script hooks: `PBS.state()`, manual page count, sheets for hard pages.
- 2026-12-21: Known issues: `sessionStorage` cache of the collection read (fresh tab after publishing), frame width against the header container (`--pbs-container`).
