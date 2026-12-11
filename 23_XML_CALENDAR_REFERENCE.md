# 23 — XML Calendar & Planner Template Reference

**Authority Scope:** XML definition structure for calendar and planner products — date sequence vocabulary, set parameters, and annotated real-world examples. Platform-level — not Shopper-specific.

_Last updated: 2026-11-27_

---

## What this file covers

Calendar and planner products use an extended XML vocabulary beyond the standard page parameters documented in `19_XML_TEMPLATE_REFERENCE.md`. This file covers:

- `<definition>` root attributes
- `<set>` parameters
- The dates system — full element reference
- `<foreachdate>` — iteration over date sequences
- Named date sequence patterns (month grid, weekly, daily, etc.)
- Three annotated real-world examples

For standard page parameters (`width`, `height`, `bleed`, `margin`, `snap`, `hinge`, `gutter`, `output-name`), see `19_XML_TEMPLATE_REFERENCE.md`.

---

## 1. `<definition>` Attributes

The root element of every XML template definition.

| Attribute | Description |
|---|---|
| `unit` | Unit system for all dimension values. Common values: `inch`, `mm`. |
| `dpi` | Target resolution for production output. |
| `output` | Output file format. Common value: `pdf`. |
| `minimum-dpi` | Minimum acceptable image resolution. Used for image quality warnings in the Design Tool. |
| `add` | Minimum number of pages a user can add to the project. |
| `max` | Maximum total page count for the product. |

**Sample:**
```xml
<definition unit="inch" dpi="200" output="pdf" minimum-dpi="36" add="2" max="241">
```

---

## 2. `<set>` Parameters

A `<set>` groups one or more `<page>` elements that are treated as a unit. Sets can be repeated via `foreachdate`.

| Attribute | Values | Description |
|---|---|---|
| `count` | `false` / omit | `count="false"` excludes this set from the page count defined in `<definition>`. Commonly used for covers. Omit to include in count. |
| `grow` | `true` / omit | `grow="true"` marks this set as the one used when the end user adds new pages to a project. Typically used for interior pages in a book or planner. Only one set should have this. |
| `fulfillment` | `false` / omit | `fulfillment="false"` excludes this set from production artwork generation. Omit to include. |
| `editor` | `false` / omit | `editor="false"` hides this set from the end user in the Design Tool. Omit to show normally. |
| `preview` | `true` / omit | `preview="true"` designates this set as the project preview — the thumbnail shown to users in cart and saved projects. Not to be confused with a design preview. |
| `foreachdate` | Named date sequence | Repeats the set once for each date in the named sequence. See section 5. |

**Sample — hidden preview set:**
```xml
<set fulfillment="false" editor="false" preview="true">
	<page type="preview" bleed="0" width="10" height="10" />
</set>
```

---

## 3. Page Attributes Specific to Calendars

Two `<page>` attributes are specific to calendar/planner products:

| Attribute | Description |
|---|---|
| `dates` | Space-separated list of named date sequences to make available on this page. The design tool uses these to populate calendar grid elements. |
| `autofill` | **Legacy — no longer does anything. Ignore if seen in existing templates.** |

**Sample:**
```xml
<page type="calendar-month" dates="calendar-month previous-calendar-month next-calendar-month" bleed="0.125" width="11.25" height="8.75"/>
```

---

**The page that prints is the template page whose name matches a `<page type>` in the definition**, not the one called `calendar-month`. A definition that names only `calendar-month3` prints that page; an older `calendar-month` page on the same design is unused. Read the definition's page types before judging a calendar design. Platform-level. *Verified by reading source, 2026-11-23.*

## 4. Dates Vocabulary

Date sequences are defined at the top of the `<definition>` block using a dedicated vocabulary. They are named and then referenced by pages and `foreachdate` iterations.

### `<dates name="...">`
Defines a named date sequence. The sequence is built by the child elements inside it.

### `<date />`
Adds a single date to the sequence. Accepts offset attributes: `day`, `month`, `year`.

```xml
<date day="+1" />
```

### `<defdate>`
Calculates a date and stores it under a name for later reference. Does not add it to the sequence — it is a named anchor only.

| Attribute | Description |
|---|---|
| `name` | The reference name to store the date under. |
| `day` | Day offset (e.g. `-1`, `+41`). |
| `month` | Month offset (e.g. `-1`, `+1`). |
| `year` | Year offset (e.g. `+1`). |
| `weekday` | Jump to that weekday inside the Monday-to-Sunday week of the current date (not the nearest occurrence): `SU`, `MO`, `TU`, `WE`, `TH`, `FR`, `SA`. So a Sunday-start grid needs `<dateshift day="-6">` around `weekday="SU"`, and a Monday-start grid takes `weekday="MO"` with no shift; adding `day="-6"` to the Monday version starts the grid a week early whenever the 1st is not a Monday. (Corrected 2026-10-17: previously described as the nearest occurrence.) *Verified by render, 2026-10-14.* |

```xml
<defdate name="last-day-of-previous-month" day="-1" />
```

### `<dateshift>`
Shifts the current date context before executing child elements. All child date generation happens relative to the shifted position.

| Attribute | Description |
|---|---|
| `day` | Shift by N days. |
| `month` | Shift by N months. |
| `year` | Shift by N years. |
| `weekday` | Same rule as on `<defdate>`: that weekday inside the Monday-to-Sunday week of the current date, not the nearest occurrence. (Corrected 2026-10-17.) *Verified by render, 2026-10-14.* |
| `to` | Jump to a previously stored `defdate` reference name. |

```xml
<dateshift to="sunday-of-first-week">
	<dategen freq="daily" count="42" />
</dateshift>
```

### `<dategen>`
Generates a sequence of dates and adds them to the current sequence.

| Attribute | Description |
|---|---|
| `freq` | Frequency: `daily`, `weekly`, `monthly`. |
| `count` | Number of dates to generate. |
| `until` | Generate dates up to and including this named `defdate` reference. |
| `interval` | Step interval (e.g. `interval="2"` = every 2 days). Default: `1`. |
| `tag` | Marks generated dates with a label. Used to identify out-of-range dates for styling. |

```xml
<dategen freq="daily" count="42" />
<dategen freq="daily" until="last-day-of-previous-month" tag="out-of-range" />
```

### `<deldategen>`
Removes dates from the current sequence. Accepts the same attributes as `<dategen>`.

### `<datesfrom name="...">`
Reuses another named date sequence inline. Avoids duplication when multiple sequences share the same base logic.

```xml
<dates name="calendar-year-month3">
	<dateshift month="3" day="1">
		<datesfrom name="calendar-month"/>
	</dateshift>
</dates>
```

### Tags
The `tag` attribute on `<dategen>` marks dates with a label. The most common use is `out-of-range` or `out-of-current-month` — marking dates that fall outside the current month so the design tool can style them differently (e.g. greyed out).

Element-level date tags (`cal:<series>:idx:<n>`, `cal:<series>:fill:<what>`) and what calendar transformations can reach: § Calendar Element Tags, Fills and Transformations.

---

## 5. `<foreachdate>`

Two forms — both iterate over a named date sequence.

### As a `<set>` attribute
Repeats the set once per date in the sequence.

```xml
<set foreachdate="by-month">
	<page type="image" bleed="0.125" width="11.25" height="8.75"/>
	<page type="calendar-month" dates="calendar-month" bleed="0.125" width="11.25" height="8.75"/>
</set>
```

### As a wrapping block
Repeats everything inside it (multiple sets) once per date in the sequence. Used when a repeating unit contains more than one set.

```xml
<foreachdate name="by-month-3">
	<set>
		<page type="monthly-left" dates="calendar-month" width="7.4375" height="10.5625" />
		<page type="monthly-right" dates="calendar-month" width="7.4375" height="10.5625" />
	</set>
	<set foreachdate="by-day-monthly">
		<page type="daily-left" dates="calendar-day" width="7.4375" height="10.5625"/>
		<page type="daily-right" dates="calendar-day" width="7.4375" height="10.5625"/>
	</set>
</foreachdate>
```

`<foreachdate>` blocks can be nested — the inner `foreachdate="by-day-monthly"` on the set above generates a daily spread for every day within each iterated month.

---

## 6. Named Date Sequence Patterns

### Monthly grid — Sunday start
Generates 42 dates (6 weeks) starting from the Sunday of the first week. Marks dates outside the current month with `out-of-range`.

```xml
<dates name="calendar-month">
	<dateshift day="-6">
		<defdate weekday="SU" name="sunday-of-first-week"/>
	</dateshift>
	<dateshift to="sunday-of-first-week">
		<dategen freq="daily" count="42" />
	</dateshift>
	<defdate day="-1" name="last-day-of-previous-month"/>
	<dateshift to="sunday-of-first-week">
		<defdate day="+41" name="last-generated-date"/>
	</dateshift>
	<dateshift to="sunday-of-first-week">
		<dategen freq="daily" until="last-day-of-previous-month" tag="out-of-range"/>
	</dateshift>
	<dateshift month="+1">
		<dategen freq="daily" until="last-generated-date" tag="out-of-range"/>
	</dateshift>
</dates>
```

### Monthly grid — Monday start
Same logic but anchors to `weekday="MO"` instead of `weekday="SU"`.

```xml
<dates name="calendar-month">
	<defdate weekday="MO" name="monday-of-first-week"/>
	<dateshift to="monday-of-first-week">
		<dategen freq="daily" count="42" />
	</dateshift>
	<defdate day="-1" name="last-day-of-previous-month"/>
	<dateshift to="monday-of-first-week">
		<defdate day="+41" name="last-generated-date"/>
	</dateshift>
	<dateshift to="monday-of-first-week">
		<dategen freq="daily" until="last-day-of-previous-month" tag="out-of-range"/>
	</dateshift>
	<dateshift month="+1">
		<dategen freq="daily" until="last-generated-date" tag="out-of-range"/>
	</dateshift>
</dates>
```

### Week start is in the date rule, not a setting

In templates built so far the week a grid starts on (Sunday or Monday) is baked into the
template's date rule (the two patterns above); no product or design option that flips it is
known (not verified). A calendar product that
offers both week starts needs **two templates per size**, identical except for the date rule
(a twin, for example coded `-sun` and `-mon`), and a storefront tool picks the twin when the
customer changes the week start. Plan the import set for two templates per size. Build pattern
(tool-level), resting on the platform date rules above. *Not verified: that a twin's date rule
renders correctly in the design tool and in production; to be tested on a Pixfizz test site.*

### 12-month iteration sequence
Used with `foreachdate` to repeat a set or block once per month across 12 months.

```xml
<dates name="by-month">
	<dateshift day="1">
		<dategen freq="monthly" count="12" />
	</dateshift>
</dates>
```

### Previous and next month grids
Used when a calendar page displays the previous and next month in small mini-calendars alongside the current month.

```xml
<dates name="previous-calendar-month">
	<defdate name="end-of-pre-previous-month" month="-1" day="-1" />
	<defdate name="beginning-of-current-month" />
	<dateshift month="-1" day="-6">
		<dateshift weekday="SU">
			<defdate name="final-date" day="+37" />
			<dategen freq="daily" until="final-date" />
			<dategen freq="daily" until="end-of-pre-previous-month" tag="out-of-current-month" />
			<dateshift to="beginning-of-current-month">
				<dategen freq="daily" until="final-date" tag="out-of-current-month" />
			</dateshift>
		</dateshift>
	</dateshift>
</dates>

<dates name="next-calendar-month">
	<defdate name="end-of-current-month" month="+1" day="-1" />
	<defdate name="beginning-of-next-next-month" month="+2" />
	<dateshift month="+1" day="-6">
		<dateshift weekday="SU">
			<defdate name="final-date" day="+37" />
			<dategen freq="daily" until="final-date" />
			<dategen freq="daily" until="end-of-current-month" tag="out-of-current-month" />
			<dateshift to="beginning-of-next-next-month">
				<dategen freq="daily" until="final-date" tag="out-of-current-month" />
			</dateshift>
		</dateshift>
	</dateshift>
</dates>
```

### Year-at-a-glance — 24 named month sequences
For products that display many months simultaneously. Each named sequence reuses `calendar-month` via `<datesfrom>`, shifted to the target month.

```xml
<dates name="year-at-a-glance">
	<date/>
</dates>
<dates name="calendar-year-month1">
	<dateshift month="1" day="1">
		<datesfrom name="calendar-month"/>
	</dateshift>
</dates>
<!-- ... repeat for month2 through month12 ... -->
<!-- For a second year, use year="+1": -->
<dates name="calendar-year-month13">
	<dateshift year="+1" month="1" day="1">
		<datesfrom name="calendar-month"/>
	</dateshift>
</dates>
```

The `year-at-a-glance` sequence is a single date (`<date/>`). When used with `<set foreachdate="year-at-a-glance">`, it causes the set to run exactly once. The page inside it receives all 12 (or 24) month sequences via its `dates` attribute.

---

## 7. Annotated Examples

### Example A — Standard 12-month wall calendar

The most common calendar type. Cover + 12 × (image page + calendar grid page) + back cover.

```xml
<definition output="pdf" unit="inch" dpi="300">

	<dates name="calendar-month">
		<!-- Sunday-start monthly grid — see section 6 -->
	</dates>

	<dates name="by-month">
		<dateshift day="1">
			<dategen freq="monthly" count="12" />
		</dateshift>
	</dates>

	<dates name="previous-calendar-month">
		<!-- See section 6 -->
	</dates>

	<dates name="next-calendar-month">
		<!-- See section 6 -->
	</dates>

	<set>
		<page type="cover" bleed="0.125" width="11.25" height="8.75"/>
	</set>

	<set foreachdate="by-month">
		<page type="image" bleed="0.125" width="11.25" height="8.75"/>
		<page type="calendar-month" dates="calendar-month previous-calendar-month next-calendar-month" bleed="0.125" width="11.25" height="8.75"/>
	</set>

	<set>
		<page type="back-cover" bleed="0.125" width="11.25" height="8.75"/>
	</set>

</definition>
```

**Key points:**
- No `count="false"` on the cover set — cover is counted here.
- `by-month` generates 12 dates so the `foreachdate` set repeats 12 times, producing 24 interior pages total.
- `previous-calendar-month` and `next-calendar-month` give the calendar page mini-calendars for the surrounding months.

---

### Example B — Year-at-a-glance product

A single-page product displaying all 12 months of a year simultaneously.

```xml
<definition unit="inch" dpi="300" output="pdf">

	<dates name="year-at-a-glance">
		<date/>
	</dates>

	<!-- 12 named month sequences, each reusing calendar-month via datesfrom -->
	<dates name="calendar-year-month1">
		<dateshift month="1" day="1"><datesfrom name="calendar-month"/></dateshift>
	</dates>
	<!-- ... month2 through month12 ... -->

	<dates name="calendar-month">
		<!-- Sunday-start monthly grid — see section 6 -->
	</dates>

	<layers>
		<layer name="artwork" visibility="on"/>
		<layer name="background" visibility="on"/>
		<layer name="photo" visibility="on"/>
	</layers>

	<!-- Hidden preview set — not fulfilled, not shown in editor -->
	<set fulfillment="false" editor="false" preview="true">
		<page type="preview" bleed="0" width="10" height="10" />
	</set>

	<set foreachdate="year-at-a-glance">
		<page type="product"
			dates="calendar-year-month1 calendar-year-month2 ... calendar-year-month12"
			bleed="0" width="11" height="8.5" />
	</set>

</definition>
```

**Key points:**
- `year-at-a-glance` is a single date — `foreachdate` runs the set exactly once.
- All 12 month sequences are passed to the single page via the `dates` attribute.
- The hidden preview set uses `fulfillment="false" editor="false" preview="true"` — a common pattern for products that need a custom project thumbnail without it appearing in the editor or production output.
- Layers defined here are assigned to elements in the admin design tool.

---

### Example C — 3-month planner (complex nested structure)

A planner product with fixed front/back matter, a year-at-a-glance spread, and a 3-month repeating block containing monthly and daily pages.

```xml
<definition unit="inch" dpi="200" output="pdf" minimum-dpi="36" add="2" max="241">

	<!-- Date sequences: year-at-a-glance, 24 named month sequences,
	     calendar-month, previous/next month, by-month-3,
	     by-day-monthly, calendar-day — see section 6 -->

	<!-- Cover — not counted -->
	<set count="false">
		<page type="cover" width="10.3" height="12" />
	</set>

	<!-- Fixed front matter -->
	<set>
		<page type="profile" width="7.4375" height="10.5625" />
	</set>
	<set>
		<page type="logo" width="7.4375" height="10.5625"/>
		<page type="intro" width="7.4375" height="10.5625"/>
	</set>

	<!-- Year-at-a-glance — runs once, receives all 24 month sequences -->
	<set foreachdate="year-at-a-glance">
		<page type="holidays2" width="7.4375" height="10.5625" />
		<page type="at-a-glance"
			dates="calendar-year-month1 ... calendar-year-month24"
			width="7.4375" height="10.5625" />
	</set>

	<!-- Growable contacts section -->
	<set grow="true">
		<page type="contacts-left" width="7.4375" height="10.5625" />
		<page type="contacts-right" width="7.4375" height="10.5625" />
	</set>

	<!-- Vision board spread -->
	<set>
		<page type="vision-board-left" width="7.4375" height="10.5625" bleed="0.125" margin="0.125" snap="0,0.125,0.125"/>
		<page type="vision-board-right" width="7.4375" height="10.5625" bleed="0.125" margin="0.125" snap="0,0.125,0.125"/>
	</set>

	<!-- 3-month repeating block — repeats 3 times -->
	<foreachdate name="by-month-3">

		<set>
			<page type="intentions-left" width="7.4375" height="10.5625"/>
			<page type="intentions-right" width="7.4375" height="10.5625"/>
		</set>

		<set>
			<page type="monthly-left" dates="calendar-month previous-calendar-month next-calendar-month" width="7.4375" height="10.5625" />
			<page type="monthly-right" dates="calendar-month zodiac-quote-date" width="7.4375" height="10.5625" />
		</set>

		<set>
			<page type="health-left" width="7.4375" height="10.5625" />
			<page type="health-right" width="7.4375" height="10.5625" />
		</set>

		<!-- Daily spreads — one set per day in the month -->
		<set foreachdate="by-day-monthly">
			<page type="daily-left" dates="calendar-day" bleed="0" width="7.4375" height="10.5625"/>
			<page type="daily-right" dates="calendar-day" bleed="0" width="7.4375" height="10.5625"/>
		</set>

	</foreachdate>

	<!-- Fixed back matter -->
	<set><page type="passwords-left" width="7.4375" height="10.5625" /><page type="passwords-right" width="7.4375" height="10.5625" /></set>
	<set><page type="mood-left" width="7.4375" height="10.5625" /><page type="mood-right" width="7.4375" height="10.5625" /></set>
	<set><page type="notes-left" width="7.4375" height="10.5625" /><page type="notes-right" width="7.4375" height="10.5625" /></set>

</definition>
```

**Key points:**
- `<foreachdate name="by-month-3">` wraps multiple sets — all repeat 3 times.
- `foreachdate="by-day-monthly"` is nested inside the outer `foreachdate` block. It generates a daily spread for every day of each of the 3 months.
- `grow="true"` on the contacts set allows users to add more contact pages.
- `count="false"` on the cover excludes it from the page count.
- The 6-month and 12-month planner variants in the original definition are commented out — they represent alternative structures (6-month daily, 12-month weekly) that can be swapped in by uncommenting and commenting out the 3-month block.

---

## 8. Legacy Attributes

The following attributes appear in older template definitions and should be ignored — they no longer do anything:

| Attribute | Notes |
|---|---|
| `autofill` | Was intended to auto-populate image zones. No longer functional. |
| `reorder` | No longer functional. |

---

## Calendar Transformation Triggers

Calendar transformations (the admin configuration that maps calendar dates to outputs/designs) can be triggered on:

- a specific date or date range, and
- **a specific week number in the year** (added June 2026).

Week-number triggering fires a transformation on a given week (for example week 1 or week 52) rather than a fixed calendar date.

---

## Per-Month Backgrounds and Colors Are Calendar Transformations, Not XML

Swapping a background image, a text color or a line color month by month is done with
**calendar transformations** in the admin, not in the template definition. The XML declares the
elements; the transformations decide what each element carries in each month.

Example from a pre-made spiral calendar: monthly artwork changes with `set-image-src` on the elements named `month` (dates page) and `image` (photo page), one per month. The date grid is one shared bitmap (`pdf_layer="grid"`) with the weekday words in its first row of cells; a sixth week shares the last-row cell through two "split" images. *Verified by reading the export, 2026-11-25.*

### The four steps

1. **Name every element that changes.** Give each one an element name, in the Design Tool
   element settings or as a `name` attribute in the XML. Names used on a working 12-month wall
   calendar: `background`, `month`, `notes`, `url`, `line`, `text`. One name can be shared by
   several elements that should always change together.

2. **Turn on "Dates" on each of those elements** in the element settings. An element without it
   ignores date-based transformations entirely, and that is the usual reason a correctly
   configured transformation appears to do nothing.

3. **Create one transformation per month per element.** Use **Set Image** to swap a background,
   **Element Color** to change a text or shape color.

4. **Fill each transformation in** with the element name from step 1, the **date series name
   exactly as configured on that template page**, and the date (`date month January`,
   `date month February`, and so on), then the image asset or color value.

### There is no odd/even or bulk shortcut

Every month needs its own entry. January is one entry, February is another. Build the first one
completely, then duplicate and edit it for the remaining eleven.

### Multi-page calendars: the date series name is per page

Where a template has more than one page and each page carries its own date series
(`calendar-month-1` on page one, `calendar-month-2` on page two), a transformation must name the
series belonging to **its own page**. A transformation pointing at a generic `calendar month` on
a page whose series is `calendar-month-2` fails with:

```
Could not find definition for dates on calendar month two
```

Fix it either by standardizing every page on one series name, or by pointing each page's
transformations at that page's own series.

### Two working tips

- **Bulk naming.** On a template with many elements to name, export the XML, add the `name`
  attributes in one pass, and re-import, rather than clicking through the Design Tool element by
  element. Attribute order in an export is alphabetical, so match the tag and edit inside it
  rather than anchoring a pattern on a neighboring attribute. See
  `19_XML_TEMPLATE_REFERENCE.md` § Editing an Exported Template Definition.
- **Asset format.** Use WebP at quality 90 for swapped backgrounds. A full-page calendar
  background typically drops from 2 to 3 MB as PNG to under 1 MB with no visible loss, and there
  are twelve of them.
- **Check a calendar product's pages without placing an order.** POST `/v1/books.json` on the
  storefront with the product page form's hidden fields plus `book[start_year]`,
  `book[start_month]`, `book[start_day]` (and `book[calendars][]`), then GET
  `/v1/books/<id>/pages.json`. The pages come back with month names, dates and holidays already
  resolved in the template's language, and only the page types the definition uses for that
  product (unused old page types in the design do not appear). Render a page as production will
  with `/v1/pages/<page id>.jpg?fulfillment=true&sitename=<site>`. `variants[<code>]` sent on that
  create is stored on the project and `price_forecast` honors it. Platform-level. *Verified by
  query, 2026-11-23.*

*From a 2026-09-14 walkthrough; not independently verified in admin.*

---

## Calendar Element Tags, Fills and Transformations

Platform-level (Pixfizz CMS).

**Element tags.** Date-bound elements in the page XML (`print_themes[].templates[].data` in a template export) carry a `tags` attribute with two comma-separated parts, in either order:
- `cal:<series>:idx:<n>`: which date of the named series the element shows. **1-based**: idx 1 to 42 for a 6-week grid; `idx:0` is never filled or deleted.
- `cal:<series>:fill:<what>`: what to write. Fills available: `day`, `month` (a number, not zero-padded), `month-name`, `year`, `weekday-name`, `week-number`, `any-calendar`, `website-calendar` (the site holiday calendar), `user-calendar` (the customer's personal dates). There is no uppercase or zero-padded fill: use `set-text` per month.
- **The language of the `month-name` fill is not verified.** For a non-English calendar do not rely on it: name the element and send the month names as `set-text` transformations, so the glyph check also covers accented letters (č ć š ž đ). *Not verified, 2026-11-17.*

**Fills and transformations apply at render.** The text inside a filled element is a placeholder (exports and project XML show stale values such as 2022 or SEPTEMBER) and is replaced at render; it is not a baked year.

**Transformations in a template export.** Each print theme carries `calendar_transformations` with fields `action`, `value`, `element_name`, `date_series`, `date_tag`, `date_year`, `date_month`, `date_weekday`, `date_day`, `date_week`, `calendar_type`, `website_calendar_code`, `calendar_date_type`, `order`. Actions seen:
- `delete` with `date_tag` (for example `out-of-range`, `out-of-current-month`) and optional `date_series`: removes elements whose date carries that tag (empty grid cells, mini-month overflow). Image elements with an idx tag are removed like text cells.
- `set-image-src` / `set-image-mask` with `element_name` and value `db:<image id>`: per-month artwork or mask.
- `set-text` with `element_name` and a literal value: per-month text (JAN to DEC). A `set-text` with literal years is a baked year and expires; avoid it.
- `set-color` works on `<shape>` as well as text. Conditions include `date_month` and `date_weekday` (`date_weekday SU` colors every Sunday whatever its column).

**What transformations reach.**
- **Calendar transformations only reach elements that carry a date (idx) tag**, shapes included. A named shape with no date tag ignores `set-color`.
- **When a calendar transformation and a design-option element substitution hit the same element, the transformation wins.**
- **Holiday captions (`fill:website-calendar`) and website-calendar conditions only apply when the project is created with `book[calendars][]=<site calendar id>`.** In Shopper the snippet `product/select-website-calendars` renders those checkboxes when `website.calendars` is not empty. Recurring calendar dates apply every year.

**Site holiday calendars (admin Calendars).** Platform-level (Pixfizz CMS).
- Route: `/site/<site>/admin/calendars`. **New Calendar** takes Name and Code only; dates then come from **Import Dates CSV** on the calendar's edit page (field `file[csv]`). Header `date,caption,recurring`; ISO dates; `recurring` 1 shows as "1 Jan" (every year), 0 keeps the year. Captions in quotes may contain commas. *Verified by reading the edit table back, 2026-11-22.*
- **Check the dates after every CSV import, not only the captions.** On a site set to UTC-5 the import stored every date one day early (2027-01-11 became 2027-01-10, a recurring 1 January became 31 December), so every holiday printed a day early and a 1 January holiday appeared on the December page as next year's date. Open `edit_date` for a few dates, compare the stored year, month and day with the CSV, and make one test project. Cause not confirmed (the site timezone is the likely factor). *Verified by query, 2026-11-23.*
- **Editing one date by hand stores it exactly as given.** The date form (`/site/<site>/admin/calendars/<id>/edit_date?calendar_date_id=<n>`, saved by `update_date`, fields `calendar_date[start(1i)]`, `start(2i)`, `start(3i)`) is the reliable fix for a wrong date. *Verified by query, 2026-11-23.*
- **`fill:website-calendar` writes one line per ticked calendar**, joined with a newline, duplicates kept: two national calendars that both mark 1 January give the caption twice on two lines. Size the box for the number of calendars a shopper can tick, or de-duplicate in the tool. *Verified by query, 2026-11-26.*

**Cover year without `set-text`.** A page that fills from a series needs that `<dates name="...">` declared in the template definition (one export used `selected-year` on a cover without declaring it). Working pattern: `<dates name="selected-year"><date day="1"/></dates>`, `<set foreachdate="selected-year">`, page `dates="selected-year"`, text tags `cal:selected-year:idx:1,cal:selected-year:fill:year`.

*Export fields read from three calendar template exports, 2026-10-13. Index base, fills, transformation reach and the cover-year pattern verified by render on a test site, production PDFs read back, 2026-10-14.*

**Order of operations at render.** The order that reproduces production renders: the date fill; then a
"Colors" design option (`shape_color` by element name, `text_color` by element tag); then the
calendar transformations (`set-text`, `set-color`, `delete`). So `set-color` wins over the Colors
option on the same element, and grid day elements outside the month are dropped by
`delete out-of-range`. A Colors design option recolors whole calendar pages this way, dark
palettes included. A browser preview that draws calendar pages from the page XML must apply the
same order. *Colors option verified by query (production renders), 2026-10-19; the order as
modelled in a preview renderer and compared against production PNGs, 2026-10-19.*

---

## Per-Page Photo Layouts on Calendar Templates

Platform-level (Pixfizz design tool and calendar rendering). *Verified by production renders on
a Pixfizz test site, 2026-10-20.*

- **A calendar project stores the design's pages with their `cal:` date tags already resolved.**
  Elements that arrive through a layout keep raw `cal:` tags and are **not resolved at render**:
  date fills print their placeholder text ("Month", "1"). Never put date-filled or date-tagged
  elements in a calendar layout.
- **Calendar transformations are also written into the project.** When the project is created
  (a new book with `start_date` and calendars), the platform writes the template's `set-text` per
  month, date fills and holidays into the project's own page XML as plain text
  (`GET /v1/books/<id>.json` → `layout.pages.set[].print_page[].data` shows for example
  `<text name="mname">Januar</text>`, with no date tag and no pending `set-text`). *Verified by
  query, 2026-11-25.*
- **So text changed afterwards and saved is what prints.** The template's `set-text` does not
  re-apply to saved pages: the platform page render and the production PDF follow the saved text.
  A tool can therefore translate month names, weekday headers or fixed labels at hand-off without
  renaming elements and without one template per language. *Verified on a production PDF,
  2026-11-25.* Not verified: whether changing the start month inside the design tool rebuilds the
  pages from the template.
- **Editor autofill fills only placeholder image frames, in page order.** Other images on the page
  (for example decorative grid-cell images) keep their source. With fewer photos than placeholder
  frames the last frames stay placeholders: a calendar with a front and back cover given a cover
  photo and 12 month photos leaves the back cover as the placeholder, which prints white.
  *Verified by query, 2026-11-24.*
- Applying a layout (`page.setLayout` in the editor, the layout picker) removes only the page's
  elements marked `layout="true"` and inserts the layout's elements; everything else on the
  design page stays (`17_DESIGN_TOOL.md` § Text, image and layout calls).
- **Working pattern:** on each design page mark only the swappable photo frames `layout="true"`,
  and make every layout carry only photo frames (plus any free text such as a caption). Month
  names, grids, holidays and every `set-text` / `set-color` target stay on the design page.
- A design theme import accepts layouts with a blank `id:`; they are created and listed by
  `/v1/themes/<id>/layouts.json` with name and tags.
- **Adding an image to a calendar grid page by editor script (prints).** In the hidden editor:
  clone an image element from the photo page (`photoPage.image_elements[0].clone()`; `clone()`
  ignores overrides passed to it), add it with `gridPage.actions.addElement.call(gridPage, el)`
  (the action needs the page as `this`), then `el.update({x})`, `({y})`, `({width})`,
  `({height})`, `({name})` one key per call; register the image
  (`galleries.project._addDbImage(json); images.register(id, data)`), then `el.update({id})`,
  `el.update({placeholder: false})`, and `saveProject()`. Saved XML:
  `<image name="..." src="db:..." x y width height zoom="1"/>`. The element printed in the
  production PDF, and a transparent PNG kept its transparency on the day cell. Platform-level
  (editor, bundle 20261023172211). *Verified by render, 2026-10-29.* General pattern:
  `17_DESIGN_TOOL.md` § Text, image and layout calls.
- There is no platform fill for a per-day user image: never import templates carrying a per-day
  image slot tagged with an invented fill such as `cal:calendar-month:fill:user-calendar-image`
  (seen in one tool build). *Not verified beyond one tool build.*

---

## Reaching Elements Hidden Behind a Calendar Grid

Calendar and planner pages stack a lot of elements in the same place, and a grid
or overlay element will often sit on top of the element that actually needs
editing, making it unselectable in the design tool.

The fix is the layer mechanism already defined for the template. Layers can be
toggled off temporarily in the admin design tool purely as an editing aid —
hiding the blocking layer exposes the element underneath, and visibility is
restored afterwards. Layer visibility toggled this way is an editing convenience
only and does not change what is fulfilled; production output follows the
`visibility` and `separate-file` attributes declared in the `<layers>` block.
See `19_XML_TEMPLATE_REFERENCE.md` § PDF Layers for the attribute reference.

**After editing, refulfill manually.** Editing a calendar element on an order
that has already generated production files does **not** regenerate those files.
The order must be force-refulfilled from the admin order detail page, and the
existing generated file has to be deleted before a new one can be requested
(see `40_PLAYBOOK_UPDATED.md` § Production File Regeneration). Skipping this
step means the lab prints the pre-edit version with nothing to indicate the
edit was ever made.

## Read the Lab's Production File Before Building a Calendar

Template-level (calendar templates and Calendar Studio). Before building a calendar for a lab, open
one of the lab's real production files and count its pages and page size. "Wall calendar" covers
different products:

- **Spread:** photo page and date page are separate pages (cover + 12 x 2 + back, 26 pages). This is
  the Calendar Studio wall kind.
- **Sheet:** one page per month with photo and dates on it (cover + 12, 13 pages), for example an A4
  portrait sheet.
- **A tall page with photo on top and dates below** (for example 235 x 470 mm) can be either a
  one-sheet product or just the **file layout** of a normal middle-coil wall calendar (photo page and
  date page joined in one file). Check the lab's product photos for the coil position before
  deciding the kind.

A spread template sent to a sheet printer gives the wrong file.

**"Bleed" in a lab spec sheet may be the safe zone.** One lab's bleed guide (a red 5 mm line) was the
safe zone; the real bleed (3 mm on square, 2 mm on rectangular) was only visible in the TrimBox of
their print files (`pdfinfo -box`). Read the boxes of a real file rather than the spec drawing.

*From a photo lab onboarding (the lab's print files and spec sheet read), 2026-11-17.*

## Holiday Red Days Without a Caption Field, and Calendar Ids After a Site Move (2026-12)

- **No `fill:website-calendar` element is needed for a red day.** A `set-color` calendar transformation with `calendar_type: website` and `website_calendar_code: <code>` (element_name `day`) colors the day number on its own. It applies only when the project is created with `book[calendars][]=<site calendar id>`, and only at render: the saved page XML keeps the template color. *Verified by production render, 2026-12-09.*
- **Calendar ids are per site and do not travel with a CMS move.** Admin calendars (`/site/<site>/admin/calendars`) have per-site ids. A CMS backup imported onto another site keeps every hard-coded id from the source, so a studio page or `book[calendars][]` value then points at the old site's calendar: no holidays, nothing printed, no error. After any CMS move, compare every hard-coded calendar id with the target site's list. *Verified by query, 2026-12-03 and 2026-12-09.*

## Changelog
- 2026-04-03: Created from platform documentation and annotated real-world examples provided by Pixfizz. Covers definition attributes, set parameters, full dates vocabulary, foreachdate, named sequence patterns, and three annotated examples.
- 2026-06-30: Documented week-number triggering for calendar transformations.
- 2026-08-14: Added the layer-visibility technique for reaching calendar elements blocked by an overlapping grid, and the rule that a manual refulfill is required after any such edit before production files reflect it.
- 2026-09-19: Added per-month backgrounds and colors as calendar transformations rather than XML: element naming, the Dates flag on each element, Set Image and Element Color, the date series name having to match the page exactly (with the "Could not find definition for dates" error it produces on a multi-page calendar), the absence of any odd/even shortcut, and the bulk XML naming and WebP quality 90 tips. Source: loom-video (2026-09-14).
- 2026-10-17: Corrected `weekday` on `<defdate>` and `<dateshift>` (the weekday inside the Monday-to-Sunday week, not the nearest occurrence; Sunday-start needs `day="-6"`, Monday-start does not). Added Calendar Element Tags, Fills and Transformations: 1-based `idx` tags, the full fill list, `calendar_transformations` fields and actions in an export, transformations reach only date-tagged elements, transformation beats design-option substitution, website-calendar captions need `book[calendars][]`, the cover-year pattern.
- 2026-10-22: § 6 Named Date Sequence Patterns: week start is in the date rule, a twin template per week start (twin rendering not verified). § Calendar Element Tags, Fills and Transformations: order of operations at render (date fill, Colors design option, transformations) and Colors options on calendar pages. New § Per-Page Photo Layouts on Calendar Templates (`cal:` tags in layouts are not resolved, `setLayout` replaces only `layout="true"` elements, the photo-frames-only pattern, blank layout ids on import).
- 2026-11-09: Per-Page Photo Layouts: adding an image to a calendar grid page by editor script (prints, transparency kept); no platform fill for a per-day user image.
- 2026-11-21: Calendar Element Tags, Fills and Transformations: `month-name` language not verified, use `set-text` for non-English months. New § Read the Lab's Production File Before Building a Calendar (spread vs sheet vs joined file layout, spec-sheet bleed may be the safe zone, read the TrimBox).
- 2026-11-27: The printed page is the one named in the definition's page types. Example of per-month artwork in a pre-made spiral calendar. Site holiday calendars: admin route, CSV import format, check stored dates after import (one-day-early dates seen, cause not confirmed), hand edit of one date, one caption line per ticked calendar. Calendar transformations are written into the project as plain text, so saved text is what prints; editor autofill fills placeholder frames only. Check a calendar product's pages without an order.
- 2026-12-11: New § red days via set-color without a caption field; calendar ids are per site and break after a CMS move.
