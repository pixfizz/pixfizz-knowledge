# 83 — AI Imagery and Video Production

**Authority Scope:** Guidance for producing AI-generated marketing imagery and video to support a Pixfizz storefront, using Higgsfield AI. This file documents a third-party tool and general production practice. Nothing in it changes Pixfizz CMS, Shopper, or Shopify integration behavior. Vendor capabilities change frequently and are tagged as such.

_Last updated: 2026-12-21_

---

## Purpose

Print labs, photo gifting brands, and school/sports photography businesses need a constant supply of marketing imagery: lifestyle shots for category pages, hero banners, social posts, seasonal campaigns. Traditional product photography is slow and expensive, and most Pixfizz customers do not have a studio budget for it.

AI generation closes that gap for *marketing context* imagery. It does not replace product photography for *the product itself*. That distinction is the single most important rule in this file and it is covered in the next section.

This file covers three things:

1. The rules that must not be broken when using AI imagery on a commerce site.
2. The durable production fundamentals, which stay true regardless of which model is current.
3. The Higgsfield tool landscape as of the date above, quarantined into one clearly dated section so it can be updated without touching the rest.

For storefront SEO and AI-search visibility see `81_SEO_AND_GEO_REFERENCE.md`. For where images are uploaded and referenced in a Shopper site see `50_SHOPPER_TEMPLATE_REFERENCE.md` and `18_ADMIN_NAVIGATION.md`.

**Layer tags used below:**
`[RULE]` = non-negotiable, brand or compliance risk if ignored.
`[GENERAL]` = production practice, not vendor-specific, stable over time.
`[VENDOR]` = a claim about a third-party product. Verify against the current product before relying on it.
`[PIXFIZZ]` = touches Pixfizz platform or Shopper behavior.
`[CONFIRM]` = not yet verified by Pixfizz.

---

## Part A — Non-Negotiable Rules

### A1. Never let AI generate the product itself `[RULE]`

Generate the *scene*. Composite the *real product*.

A generative model does not know what your 210gsm lustre paper looks like, how your canvas edge wrap folds, what your photo book hinge does when it lies flat, or how your foil finish catches light. It will produce something plausible and wrong.

If a customer buys a canvas based on an AI-rendered image that shows a finish, thickness, edge treatment, or colour the lab does not actually produce, that is a misrepresented product. Depending on the market this is an advertising-standards and consumer-protection problem, not just a quality problem. It is also the fastest route to refund requests and chargebacks.

**The correct workflow in every case:**

1. Generate the background, room, table, hands, or lifestyle context with AI.
2. Composite a real photograph of the real product into that scene.
3. Never use image-to-image or video generation to "clean up" or re-render the product region.

**Where AI-only imagery is acceptable:**

- Abstract or atmospheric hero banners with no product visible.
- Seasonal and mood backgrounds behind overlaid text.
- Category tile backgrounds where the product is represented generically rather than as a specific SKU.
- Social content where the product is out of frame or clearly incidental.

**Where it is not:**

- Any image on a product page.
- Any image a customer could reasonably read as "this is what I will receive".
- Any image showing paper stock, finish, binding, frame moulding, mounting, or edge treatment.

### A2. Do not generate identifiable real people without consent `[RULE]`

Trained character models and likeness tools make it trivially easy to produce imagery of a real person. Do not do this with customers, staff, or members of the public without written consent. This applies with particular force in school and sports photography, where the subjects are minors.

Use synthetic characters for lifestyle work, or licensed stock talent, or your own staff with a signed release.

### A3. Do not generate children for school or sports marketing `[RULE]`

Even synthetic. The reputational risk to a school photography business of being seen to use AI-generated children in its marketing outweighs any production saving. Use real, released photography, or frame the shot to avoid faces (hands holding a book, a desk scene, a wall display).

### A4. Check disclosure requirements in your market `[CONFIRM]`

nano_banana / Gemini image output carries an invisible **SynthID** provenance watermark. That is a fact, not something to confirm: assume every still generated through the Nano Banana family is watermarked. It is harmless on a preview plate, which never reaches production. Disclosure obligations for AI-generated advertising content vary by jurisdiction and are actively changing. Pixfizz does not provide legal advice on this. Confirm your own position before running AI imagery in paid advertising.

### A5. Keep AI imagery out of production files `[PIXFIZZ]` `[RULE]`

This file is about *marketing* assets only. Nothing generated by these tools should ever enter a **production output file**, a **design tool asset library that customers can place in their own projects**, or any **template set that contributes to fulfillment**. Licensing of AI-generated content for downstream commercial resale by a third party (your customer) is a separate and unresolved question.

A scene image inside a set marked `preview="true" fulfillment="false"` **is permitted**, because it renders only the on-screen preview and never reaches production. A1 still applies in full: the product, the frame, the paper, the binding and the finish are never generated, only the room around them.

*Verified by reading source (template definition semantics, `19_XML_TEMPLATE_REFERENCE.md`). Wording approved by the owner, 2026-09-03.*

**Generated artwork in Pixfizz-made templates is allowed** (owner decision, 2026-10-26; resolves the open conflict recorded 2026-10-22). Generated artwork may be placed as image elements in template designs that Pixfizz makes (greeting cards, notepads, notebook covers, postcards), and those templates may reach production. `26_CUSTOM_DESIGN_TOOLS.md` § Generated template art covers how. A5 still applies in full to imagery passed off as a real product or real premises (A1, A6) and to design tool asset libraries that customers place in their own projects, unless the owner says otherwise.

| What A5 protects against | Preview-only scene |
|---|---|
| AI imagery reaching a production output file | Cannot. The set is `fulfillment="false"` |
| A customer placing AI assets into their own project | Cannot. It is a fixed page background, not an asset-library item |
| Unresolved resale licensing downstream | Not engaged. It is a backdrop behind the customer's own photo |

Worked example — a framed print 8x10 vertical. The generated room scene sits in the second set only, and production receives the plain print page:

```xml
<set>
    <page type="print" margin="0" width="8" height="10" />
</set>
<set preview="true" fulfillment="false" editor="false">
    <page type="preview" width="10" height="10" />
</set>
```

The reason this is worth stating rather than deciding case by case: preview-only room scenes are the highest-value legitimate use of generated imagery on this platform. Every wall-art product wants one, few labs can photograph a room per SKU, and the compositing pattern in A1 is exactly what the template renderer already does.

### A6. Never pass off a generated room or lab as the client's premises `[RULE]`

Do not use a generated image of a whole room, shop or lab as a storefront hero or section image for a real business. It reads as the client's premises, it can show equipment the client does not own, and customers who know the shop see that it is fake. Use close-ups that are not location-specific instead: film strips, hands, prints, materials, textures. The same test applies to copy: do not claim "everything done in-house" when some lines are outsourced. *Confirmed by Pixfizz, 2026-09-25.*

Labs and production spaces are never shown at all, even as a close-up or a mood shot: a generated lab interior reads as "this is our lab". *Confirmed by Pixfizz, 2026-12-16.*

- No lab rooms, darkrooms, drying lines, film processors, light tables, chemistry shelves, printers, or staff "at work" in a workplace.
- People or hands holding a print, a book or a product: plain seamless backdrop or a neutral home surface only, with nothing behind them that suggests a workplace.
- Lifestyle still lifes (a table with film rolls and prints, a home wall) are fine.
- A1 still applies: no visible edge treatment, paper texture, finish or mounting on any generated print.

This does not conflict with A5: a preview-only room scene behind the customer's own product is a product visualization, not a claim about where the business is.

---

## Part B — Durable Fundamentals

These hold regardless of which model or platform is current.

### B1. Still first, then animate `[GENERAL]`

Image-to-video beats text-to-video for commercial work, every time. Generate a strong still frame, approve it, then animate it. Text-to-video gives the model control over composition, product placement, and lighting all at once, and it will get at least one of them wrong.

Practical consequence: never animate from a low-quality or "close enough" starting frame. Everything downstream inherits its faults.

### B2. Prompt in short focused sections, not paragraphs `[GENERAL]`

Break the prompt into segments of roughly six to ten words, each describing one element. Dense paragraph prompts cause models to drop or blend instructions.

**Text-to-video** (no starting frame) needs all five elements:

```
[subject description], [setting], [lighting], [action], [dialogue or "no dialogue"]
```

**Image-to-video** (starting frame supplied) needs only three. The model already knows the subject and the environment from the frame. Re-describing them creates conflicts and degrades the result:

```
[action], [camera movement], [audio, or "no dialogue"]
```

This is the most commonly ignored rule and the most reliable single improvement to output quality.

### B3. Always state audio intent `[GENERAL]`

Audio-capable video models will invent speech, music, or ambient noise if the prompt is silent on the subject. Write `no dialogue` explicitly when you do not want a voice. Write the specific sound when you do (`soft ambient room tone`, `paper rustling`).

### B4. Describe subject motion in any moving-camera shot `[GENERAL]`

A tracking or following shot with no described subject action produces a frozen subject and a moving camera. If the camera follows someone walking, say that they are walking.

### B5. Keep clips short and cut them together `[GENERAL]`

Five to eight seconds per clip holds quality. Lip-sync and physical coherence degrade past roughly ten to twelve seconds in most models. Build a thirty-second ad from four to six clips rather than attempting one long generation. Stitching is cheaper than regenerating.

### B6. Never regenerate the whole image for a small change `[GENERAL]`

Regeneration changes the parts you wanted to keep. Use targeted editing, region-level tools, or dedicated single-purpose apps. This is both a quality rule and a credit-cost rule.

### B7. Capability classes, not model names `[GENERAL]`

Model names and version numbers churn every few weeks. Think in capability classes and map them to whatever is current. The mapping table lives in Part D and is the only part of this file that should need regular updating.

| Class | What it is for |
|-------|----------------|
| **Still — photoreal** | Hero frames, product context stills, base frames for animation |
| **Video — realistic physics** | Natural object and hand movement, page turns, pouring, lip-sync |
| **Video — emotional performance** | Character acting, dialogue, warmth, reaction shots |
| **Video — candid / organic** | UGC and social-native content, smartphone aesthetic |
| **Video — heavy motion / VFX** | Action, dynamic reveals, multi-reference composites |
| **Character consistency** | Keeping the same face across an entire campaign |

### B8. Aspect ratios by destination `[GENERAL]`

| Destination | Ratio |
|-------------|-------|
| Instagram feed | 1:1 |
| Instagram portrait, Pinterest | 4:5 |
| Stories, Reels, TikTok | 9:16 |
| Website hero banner | 16:9 |
| Shopper category tile | Match the tile aspect in your theme `[PIXFIZZ]` |

Generate at the destination ratio where the tool supports it. Outpainting from a square master is a fallback, not a default, because it invents content at the edges.

**Widening an existing image with the Nano Banana family.** Edit mode ignores the requested aspect ratio and resolution: a 21:9 request came back about 1376 x 768 with the whole scene redrawn. What works: one 16:9 canvas per side, half the original and half flat grey, prompt "paint only the grey half, keep the other half pixel for pixel". Register each output to its canvas (OpenCV ECC, `MOTION_AFFINE` on the overlap; one side came back squeezed and the affine warp corrects it), keep only the new area, and put the original back exactly with a soft blend (about 160 px smoothstep) inside its edge. The seam is invisible and the original artwork stays untouched. *Used on a live hero, 2026-10-11.* Outpainting a taller wall for a preview room is in B12.

### B9. Consistency across a campaign `[GENERAL]`

Three levers, in order of effectiveness:

1. **Trained character model** for a recurring person. Requires a set of reference images across varied angles.
2. **Reference image conditioning** for a recurring product, environment, or prop.
3. **Consistent prompt scaffolding**: same lighting vocabulary, same lens language, same colour direction across every prompt in the set.

Without at least one of these, a batch will drift noticeably in tone and palette across ten images.

### B9a. Branded product shots — one fictional brand, reused `[GENERAL]`

For corporate or promotional pages that need logos on products, invent **one fictional but believable brand** and reuse it across the whole set; abstract geometric marks read as fake, and a real company's brand is never used. Generate the flat logo first. Generate the first product shot in generate mode with the logo as the reference (editing an existing photo returned a lower resolution and kept the old mark). Generate every later shot with two references, the logo and the first product shot, asking for the brand exactly as it appears on the products in the second reference. Check every crop for garbled text on background items. *From one production session, 2026-09-21; not re-verified.*

### B10. An automated measurement that disagrees with itself cannot settle a question `[GENERAL]`

If an automated detector or measurement script returns values that are inconsistent with a manual
measurement **and** inconsistent with each other between runs, it has reached its ceiling. Declare it
so and hand the question to a human eye. Iterating on a measurement that cannot agree with itself
produces confident numbers and no knowledge — and each further iteration makes the wrong number
look better sourced than it is.

The rule generalizes past imagery: name the tool that would do the job properly rather than
tuning the one that has already failed. *Stated as working practice, not independently verified.*

### B11. A seamless hero loop from one still `[GENERAL]` `[PIXFIZZ]`

For slight motion behind a hero, pass the **same image as start frame and end frame** to an image-to-video model; the clip returns to its first frame and loops without a jump. Kling 3.0 kept the input aspect ratio even when a different `aspect_ratio` was requested (a 5:4 start frame came back 5:4), so the loop matches the still exactly and the still can sit underneath the video with no shift. MP4 files uploaded to the Pixfizz site asset store serve through `asset_url` and play in a `<video autoplay muted loop playsinline>` element. Hide the video under `prefers-reduced-motion` so the still shows instead. *Verified by ffprobe and by query on a live site, 2026-09-25.*

**A ping-pong loop for a reveal (lift a page, turn a sheet).** Generate only the forward move (start still to the middle keyframe), then build the loop as clip + reversed clip. It needs no crossfade and halves the credits. Do not freeze at the turn: models slow down and hold for about 0.7 s before an end keyframe, which reads as a stutter. Measure motion per frame (mean absolute frame difference), cut the forward clip while motion is still clearly above zero, and append the reverse without the cut frame. `[GENERAL]`

**Keyframe discipline.** Build the middle keyframe in two still edits (first the revealed state, then the lifted sheet with a blank back); asked in one edit, the model printed the new content on the lifted sheet. Fix product geometry (wire, hanger, pin) in the stills before any video: after video exists the same fix is a full regeneration. Do not patch the middle of a bad clip with a new clip ending on an old frame; end frames are treated loosely. Check any clip with hands at 2-frame steps through the grip: models swap or re-grip mid-move. Prompt the grip explicitly and generate several takes. `[GENERAL]`

**Model notes** `[VENDOR]`: a model that turns start and end images into references cannot hold exact keyframes (seen with Seedance 2.5); FLUX 3 Video held them. Re-encode HEVC outputs to H.264 yuv420p with `+faststart` for the web.

*From generated clips with frame-difference measurement, 2026-10-16 and 2026-10-17.*

### B12. Product plates and preview scenes with the Nano Banana family `[GENERAL]` `[PIXFIZZ]`

Plates are the blank product photos and room scenes that previews draw the customer's own
design onto (`27_LIVE_FINISH_AND_3D_PREVIEWS.md` § 2.10 and § 2.11). A1 still applies: the
plate shows a product shape for a preview, never a finish claim, and the compositing, masks and
scale math live in 27. *From plate and scene production sessions, 17 to 22 Oct 2026, unless
marked.*

**Edit mode returns low resolution.** A Pro edit comes back at about 930 to 1200 px wide
whatever resolution is asked, and it re-lights the region it keeps (10 to 25% brighter). Never
paste an edit into a 4K plate: generate the blank natively at full resolution, and use edits
only to build masks or patch a small region back into the original.

**The number of input images decides the mode.** With the Nano Banana tool used here, one input
image puts it in edit mode: output 1024 x 1024 whatever resolution is asked, and it tends to add
a frame. Two or three input images put it in generate mode, where the output follows the aspect
ratio and resolution (2048 x 2048 at 2K, 6336 x 2688 at 4K 21:9). To get a 2K product photo from
a single design, pass the same reference twice (inputs 1 and 2): the design is kept as well as
in edit mode. Pad each reference to a square on white first, and when a reference is a scene
preview say "use the attached image only for the card itself, ignore its background". Tool
behavior. *Verified by test, 2026-11-01 and 2026-11-06.* With the mode set to generate
explicitly, Pro tier, 4K and an explicit aspect ratio, one or two reference images return native
4K (3584 x 4800 at 3:4, 5056 x 3392 at 3:2); the low edit-mode size holds only for edit mode
without an aspect ratio (Corrected 2026-11-21: "one input image puts it in edit mode" and the low
edit-mode size above hold only when the mode is not set to generate). To remaster a 2K piece, pass it as the only reference with "Recreate
this exact artwork as a clean high-resolution master, same composition"; the composition held in
27 of 27. For a style family, pass two pieces of the style with "Use the reference images ONLY
as a style guide ... completely new composition". *Verified by output size, 111 runs,
2026-11-17.*

**A register that worked for paper goods:** a premium online print shop hero style, warm oat
linen, three-quarter view, real paper thickness, one or two props, almost shadowless soft
daylight, specific short real-looking text (names, addresses), Pro tier. For a landing hero,
"the LEFT 45 percent empty linen" left room for the copy on a 21:9 4K output, cropped to
2.3576:1 and saved at 2400 x 1018 WebP (about 290 KB). On a textured, continuous background this
worked; on the holiday sign run below a "right 45% plain" request gave a seam, so check for a
seam either way. *Verified by test, 2026-11-01.*

**Library art with a cut-out background: generate on flat magenta.** Drawings generated on white
keep white in every enclosed gap (handle holes, wheel spokes, between items), because a
silhouette cut only clears white joined to the outside. Generate on flat `#FF00FF` and key that
color everywhere: enclosed gaps clear too; despill the edges. On magenta the Pro model also
rarely draws a sticker border. An automatic "pure white enclosed" clear also removes drawn
highlights (a teapot, a glass): review every cleared region against the drawing before upload.
*Found in a test run of 17 drawings, 2026-11-06.*

**Transparent print art: matte a white and black pair.** The model returns no alpha, and a white
key alone turns pale petals see-through (dark muddy roses on a black product). Generate the art on
pure white, then edit it with "replace the white background with pure black, keep everything
identical", and matte the pair: `alpha = 1 - mean(white - black) / 255`, `color = black / alpha`.
Firm the alpha (`(a - 0.06) / 0.8`, clipped) when the print has a white underbase. A white-only
matte can keep pale petals opaque: take as background only near-white pixels connected to the
border plus flat pure-white regions above 0.06% of the image (gaps between stems, the center of a
wreath), with soft alpha only in a thin edge band. That works for colored flowers; big white
petals (daisies) still need the white and black pair. *Verified by reading the results on black,
white and pink, 2026-11-17.*

**Recolor plates from one blank.** Generate one Pro blank per view, then make "recolor only" edits
per color: the geometry held within 3 px (8 colors, two views), so one green mask and one shade
map serve every color of a view. *Verified by query (bounding boxes), 2026-11-17.*

**Scene prompts:**
- Ask for scale in frame terms. With a scale cue alone, scene shots put a 12 x 18 in garden flag
  at about 15% of the frame; "medium-wide, flag fills about 40 percent of the image height"
  fixed it.
- Generate scenes straight-on (one-point, camera parallel to the wall), with nothing hanging in
  front of the empty wall (no pendants, sconces) and **no text anywhere**: unprompted, the model
  adds newspaper mastheads and table numbers.
- An "abstract" request can come back as art hung in a room; say "full frame, not shown on a
  wall, no interior".
- A taller wall for oversize pieces: pad the original onto a mid-grey canvas at the same pixels
  per inch, bottom-centered, and ask for an outpainted taller wall with a ceiling line; then
  paste back only the furniture (27 § 2.11). For widening a hero image see B8.
- Stand or holder mockups need a slightly high three-quarter camera (about 15 degrees), or the
  slot reads as a plain block. Flat products need a camera at least about 25 degrees above the
  desk, or the design is unreadable.

**Object geometry:**
- The first pass often ignores aspect and proportion. Check the product ratio on the output and
  fix it with a second edit ("make the card exactly 5 x 7, keep everything else").
- "Rough" wood gives reclaimed pallet wood. Ask for "lightly rough-sawn, faint saw marks, clean
  square edges intact", with rustic, reclaimed, chipped, gouges in the negative prompt.
  "Lightly eased edges" adds visible bevels: for a square block ask for sharp square 90-degree
  edges, with bevel, chamfer, rounded edges in the negative prompt.
- The model will not remove bevels or rounded corners with an edge-only edit; it keeps the old
  geometry. Ask it to **replace** the object ("a perfect rectangular box, all 12 edges
  knife-sharp 90-degree corners, zero bevel"), then put the design on that new plate, so every
  variant shares one object.

**Thin paper stacks (prints, cards):** a flat 2D paste onto an angled scene always looks fake,
and editing an existing scene fights the size and thickness (sheets drawn about 3x too big, or
as a thick notepad block). A Blender render with the camera solved from a known object was also
rejected as still looking wrong. What worked: **one fresh generation** (generate mode, not
edit) with the flat page as input 1 and the approved scene as a style reference as input 2,
asking for "a small loose pile of 12 printed 5x7 pages, thin like a short stack of postcards,
about 3 mm". Try a fresh generation before any compositing or 3D. *Decided by review,
2026-10-18.*

**Exact designs cannot be generated.** Given a text-dense page (a calendar grid, dates,
labels) as an input, the model redraws the layout and invents the photo, month, year, grid and
holiday names. For a tile or mockup that must show the real design, place the exact page on a
generated blank plate at measured corners with a multiply blend; this works when the surface
faces the camera (a wall sheet, a card in a block), and the perspective comes from the plate.
For a showcase image of a loose object, the model may print the page onto the blank plate
itself (natural perspective, lighting and type weight), but check every date and the photo
afterwards: it can swap them. The live studio preview always uses the blank plate plus a
CSS or canvas perspective transform at the measured corner points. *2026-10-18 and
2026-10-19.*

**Reserving space for a name or photo.** Asking for an area "completely empty, reserved for a
name or photo" often produces a visible flat box or a lighter or darker panel there (6 of 12
images in one run), and "the right 45% plain" produced a hard seam between two halves. What
works: describe "ONE continuous seamless background, no panels, no columns, no boxes", say where
the lettering sits, and that "everything else is plain". Regenerate rather than patch when a
seam crosses the whole canvas. A small leftover box can be patched with an edit (which returns
about 1200 px wide): upscale the edit and composite only the box region over the 4K original
with a feathered mask. Pro at 4K returns 4800 x 3584 (4:3). *From a holiday sign art run,
2026-10-26.*

**Moving baked-in lettering.** Pixel patching (moving boxes or glyph alpha with inpainting)
left ghosts and smudges on textured or framed art, and regenerating with the old image as
reference plus "move the lettering lower" barely moved it. What worked: a fresh generation
that states positions as percentages of the height ("top of the first word at 30%, bottom of
the last at 55%") plus "the area above is plain". On a plain, uniform background a full-width
row shift, with filler rows taken from a plain band below the text, is clean. *2026-10-26.*

**Wall art library pieces: edge to edge, and sets as separate panels.** From a catalog run of
wall art, 2026-11-17:
- The model often adds a paper edge, a white margin or a thin frame line, sometimes on one side
  only, most often on panels of a drawn set. Every catalog artwork must run to the edge. Trim each
  side on its own (a flat light band or a thin line ending in a straight edge), never only when
  all four sides carry a frame.
- Edge check that catches what a per-side trim misses: for each side, walk inward line by line
  while the line is flat along its whole length (standard deviation under 9 at quarter scale) and
  report the depth and the color step after it. A light band 0.2 to 3% deep with a big step after
  it is a leftover border; a deep band with no step is a ground that belongs to the art.
- Asking for a "triptych" usually draws three panels with gaps. Either ask for it on purpose ("a
  matching set of three separate vertical artworks ... separated by narrow plain white gutters")
  and split on the gutters, or ask for one continuous panorama without the word triptych and cut
  it in equal parts. Drawn gutter sets come back with framed panels, and equal-part splits can
  carry a drawn gutter as a dark line on the inner edges; the cleanest route is each panel as its
  own full-bleed image (9:16, cropped to 1:2) with "the artwork fills the entire canvas edge to
  edge, no paper margin, no frame lines, no panels".
- Round shapes ("sun" discs) sometimes come back as ellipses: measure their bounding box before
  accepting a geometric piece.
- Op art and any pure geometry: draw it in code, not with an image model. A scalar field per piece
  (stripes = `frac(f) < 0.5`) with analytic antialiasing (distance to the edge divided by the
  field's gradient, bands under 2 px faded to their average) renders 4500 x 6000 in seconds, exact
  at any size. Take the gradient by wrapped differences (`d - round(d)`) so integer jumps never
  show.
- Wall views of light artwork: show a plain gallery-wrap canvas, not a white floater frame; the
  frame and its gap read as a border.

**Flat products from one top-down photo.** For a product that lies flat (notebook, card,
print, coaster, mouse pad), generate a top-down photo with a plain matte white face, square to
the frame, so no perspective warp is needed. The compositing (white-face mask, multiply) is in
`27_LIVE_FINISH_AND_3D_PREVIEWS.md` § 2.10. *2026-10-26, headless render only.*

**Tall product art (growth charts, banners, bookmarks).**
- Nano Banana 2 takes `aspect_ratio` 1:4 and at 4k returns 2048 x 8256 px; Pro does not offer 1:4. Prompt for no text, no numbers and no ruler, a calm top area for the photo and name, and a plain lighter strip along one edge for the scale; give a few drawings in the house style as input images to hold the style. Then lay the name, photo and scale on top in real units (SVG viewBox in mm) so the marks are print-accurate and the art carries no type. Print quality at 40 cm wide is about 130 dpi before upscaling. *Verified by rendering 8 designs, 2026-11-23.*
- A growth chart never measures from the floor: its bottom edge hangs above the baseboard and the scale starts there (for example 30 cm, scale 30 to 190 cm; US 12 in, 1 ft to 6 ft).
- A tall product on a wall needs a room with a clear wall and the floor in view, the product centered and cropped close; furniture in the middle of the room pushed the chart to the side. When height is what the product is about, calibrate vertically from a standard door (2032 mm / 80 in).

---

## Part C — Pixfizz Product Type Routing

Capability classes from B7. Model names deliberately omitted so this table does not go stale.

| Product | Still class | Animate class | Shot types that work | Notes |
|---------|-------------|---------------|----------------------|-------|
| Photo book | Photoreal | Realistic physics | Cover reveal, pages opening to a spread, gifting hands | Composite the real cover. Page-turn physics is the hardest thing to fake, so a slow dolly-in on a static open book is safer than an animated turn. |
| Canvas print | Photoreal | Realistic physics or candid | Wall placement, room context, slow pull-back to reveal scale | Edge wrap and depth must come from a real photo. Generate the room only. |
| Framed print | Photoreal | Realistic physics | Gallery wall, hands holding, gift handover | Frame moulding profile is product-specific. Never generate the frame. |
| Personalised mug | Photoreal | Realistic physics or heavy motion | Steam, hands wrapping, morning table, extreme macro | Print wrap and handle geometry must be real. Steam and warmth animate well. |
| Phone case | Photoreal | Candid / organic | Hand-held, pocket pull, casual context | Case cutouts and camera bump are device-specific. Composite. |
| Calendar | Photoreal | Realistic physics | Desk placement, wall context, seasonal setting | Page turn animates acceptably. Binding must be real. |
| Photo gifts, general | Photoreal | Emotional performance | Unwrapping, reaction, handover | Strongest emotional category. Keep the product mostly out of focus during the reaction beat. |
| Sports photography | Photoreal | Heavy motion | Locker room, field-side, team display context | Do not generate athletes who resemble real clients. See A2. |
| School photography | Photoreal | Emotional performance | Parent viewing a print at home, desk display, wall arrangement | See A3. No generated children. Frame around them. |

---

## Part D — Higgsfield Tool Landscape

> **This section is dated and volatile.** Everything below is `[VENDOR]`. Model lineups, app names, and subscription structure change frequently. Verify against the current product before relying on any specific claim. Last reviewed 2026-07-26.

### D1. What Higgsfield is

Higgsfield AI is an **aggregator**, not a model developer. It provides access to multiple third-party frontier models under a single subscription and credit balance, alongside its own workflow tooling and a Model Context Protocol connector.

This is the actual reason to recommend it to a Pixfizz customer: one subscription, one credit pool, one interface, instead of five separate accounts. It is not because it has better models than the model developers themselves.

**Correction to earlier internal notes:** Higgsfield does not own Nano Banana. Nano Banana is Google DeepMind's image model family, marketed under the Gemini Image name (Gemini 2.5 Flash Image, then Gemini 3 Pro Image as "Nano Banana Pro", then Gemini 3.1 Flash Image as "Nano Banana 2"). Higgsfield resells access to it. Similarly, Kling is Kuaishou's, Veo is Google's, Sora is OpenAI's, Seedance is ByteDance's.

**Spelling note:** the video model is **Kling**, not "Cling". Earlier Pixfizz internal drafts carried this error throughout, introduced by audio transcription of video tutorials.

### D2. Capability class to model mapping, July 2026 `[VENDOR]`

| Class (Part B7) | Current model on Higgsfield |
|-----------------|------------------------------|
| Still — photoreal | Nano Banana family (Google Gemini Image) |
| Video — realistic physics | Kling (Kuaishou) |
| Video — emotional performance | Veo (Google) |
| Video — candid / organic | Sora (OpenAI) |
| Video — heavy motion / VFX | Seedance (ByteDance) |
| Character consistency | Soul ID / Soul Characters (Higgsfield) |

Model version numbers move too fast to pin usefully here. Check the current lineup in the product, or via the connector's model discovery tool.

### D3. Higgsfield's own tooling `[VENDOR]`

The aggregated models are commodity. Higgsfield's own layer is the differentiator and is worth understanding:

- **Cinema Studio** — camera control expressed as film language rather than prompt text: format, lens type, aperture and resulting depth of field, plus movement presets (dolly in, dolly out, orbit, crash zoom, tracking, static) and custom camera commands.
- **Soul ID** — trains a persistent character from a set of reference images so the same face survives across an entire campaign.
- **Shots** — generates multiple camera angles from a single image in one pass. Useful both for building a Soul ID training set and for producing product b-roll.
- **Transitions** — morphs between a start frame and an end frame with cinematic transition styles.
- **Outfit Swap** — changes clothing while holding pose, face, and background.
- **Popcorn** — multi-shot storyboarding. Write several scene actions, get the starting frames for a sequence.
- **What's Next** — takes one image and proposes several onward scene directions. Useful when a base frame is strong but the follow-up shot is not obvious.
- **Color Transfer** — applies a reference image's palette to the output. Remove all colour and lighting language from the text prompt when using it, or the prompt overrides the tool.
- **Reference elements** — reusable characters, environments, and props saved per workspace.

### D4. Access paths: web app versus Claude connector `[VENDOR]` `[CONFIRM]`

This distinction matters and is easy to get wrong. Higgsfield can be driven from its own web application or from Claude via a Model Context Protocol connector. **They do not expose the same feature set.**

Observed connector surface as of the date above:

**Available through the connector**

- Image generation, video generation, 3D generation, speech generation
- Model discovery and preset browsing
- Motion control (apply motion and camera movement from a reference clip to a still)
- Image and video upscaling, background removal, outpainting, reframing to a new aspect ratio
- Saved Soul Characters and reference elements (selection and use, not training)
- Media upload and import, browsing past generations
- Dubbing, voice replacement, voice library
- Shorts Studio, clip generation, video analysis
- Marketing Studio (DTC ad generation)
- TikTok publishing chain
- Credit balance and transaction history
- A generic marketplace app search / describe / invoke path

**Web app only, or not confirmed on the connector**

- Cinema Studio
- Soul ID *training* (assembling and training a new character)
- Shots, Popcorn, What's Next, Outfit Swap, Transitions, Color Transfer as named tools

The marketplace invoke path may cover some of the named apps. This has not been verified by Pixfizz. `[CONFIRM]`

**Practical recommendation for customers:** set up both. Use the connector inside Claude for prompt construction, generation, iteration, upscaling, and reframing, which is where the conversational loop genuinely helps. Use the web app for Cinema Studio and for training a Soul ID. Do not tell a customer they can run the full campaign workflow from Claude alone, because at present they cannot.

**Naming quirk:** the connector may appear under a misspelled namespace (`Higgsield` rather than `Higgsfield`) depending on how it was registered. Not an error on the customer's part.

### D5. Credits and cost discipline `[VENDOR]`

Higgsfield runs on a paid subscription plus a credit balance. Some capabilities are gated to higher tiers. Pixfizz does not quote, resell, or guarantee Higgsfield pricing. Customers should check current plans directly.

Cost discipline that holds regardless of the rate card:

- Explore composition with the cheapest available image generation before committing credits to video.
- Use single-purpose editing tools instead of full regeneration for small changes.
- Generate one strong still and animate it, rather than running text-to-video repeatedly.
- Run the same image-to-video prompt across two or three models only when the shot matters. They produce noticeably different results, but testing three models on every clip triples the spend.

---

## Part E — Prompt Templates

### E1. Product still `[GENERAL]`

```
[product type] on [surface], [environment], [lighting],
[lens or shot descriptor], [mood]
```

Example, for a scene into which a real photo book will be composited:

```
Empty light oak dining table, soft morning kitchen behind,
diffused window light from the left, 35mm shallow depth of field,
calm domestic mood, no products on the table
```

Explicitly excluding products from the generated scene is what makes the composite clean.

### E2. Image-to-video, product `[GENERAL]`

```
[action, six to ten words], [camera movement], [audio state]
```

Examples:

```
The photo book opens slowly to a family portrait spread, dolly in, no dialogue
Steam rises gently from the ceramic mug, extreme macro, soft ambient room tone
Hands lift the framed print from the wrapping, slow tracking, no dialogue
```

### E3. Lifestyle and UGC `[GENERAL]`

```
[action] + [setting] + [lighting] + [vibe]
```

Examples:

```
Unwrapping a photo book at a kitchen table, warm lamp light, delighted expression, cosy home
Holding an open photo book showing a team portrait, locker room behind, natural light, quiet pride
```

### E4. Cinematic vocabulary that works `[GENERAL]`

| Element | Terms |
|---------|-------|
| Lens and focus | `extreme macro`, `shallow depth of field`, `anamorphic`, `35mm prime`, `70mm`, `bokeh background` |
| Lighting | `golden hour`, `diffused overcast`, `practical lamp light`, `studio softbox`, `rim light`, `window light` |
| Shot type | `close-up`, `medium shot`, `wide establishing`, `low angle`, `overhead flat lay` |
| Movement | `dolly in`, `dolly out`, `orbit`, `slow tracking`, `static` |

---

## Part F — Common Mistakes

| Mistake | Why it fails | Fix |
|---------|-------------|-----|
| Letting AI render the product | Wrong finish, stock, binding, edge treatment. Misrepresents what the customer receives. | Generate the scene, composite the real product. See A1. |
| Paragraph-length prompts | Models drop or blend instructions | Six to ten word sections, one element each |
| Re-describing subject and setting in image-to-video | The frame already carries that information, so re-description creates conflicts | Action, camera, audio only |
| No stated audio intent | Model invents speech or music | Always write `no dialogue` or the specific sound |
| Moving camera with no described subject action | Subject freezes while camera moves | Describe the subject's motion in the same prompt |
| Clips over ten to twelve seconds | Lip-sync and physical coherence break down | Five to eight second clips, stitched |
| Regenerating everything for a small fix | Loses the parts that were working | Targeted edit tools |
| Colour terms used with a colour-transfer tool | Prompt overrides the tool | Strip all colour and lighting language |
| Animating from a weak still | Every fault is inherited and amplified | Approve the still first |
| No consistency mechanism across a batch | Palette and tone drift visibly across ten images | Trained character, reference conditioning, or fixed prompt scaffolding |

---

### Start from the real product, at the real scale (2026-11)

- Before generating any image that shows a lab's product, load the product's live preview, save it and pass it to the image model as an input image; describe the shape from that preview, not from the product name. A planter described by name came out tapered and glossy when the real one is a short straight cylinder on a saucer.
- Scale is part of accuracy: state real dimensions, place outdoor products where they actually stand, and give a size anchor. A 12 x 18 in garden flag on a 36 in stand was drawn as a tabletop flag.
- With an input image, Nano Banana nb2 defaults to edit mode and returns about 1376 px; pass mode "generate" for full 2K output.

*Seen on a client page, 2026-11-10.*

## Part G — Recommending This to Customers

Positioning that is accurate and does not overpromise:

- This is a marketing content tool, not a product photography replacement. Lead with that, because it manages expectations and it is also the honest framing.
- The value of the aggregator is one subscription instead of five, plus the conversational loop when the connector is set up in Claude.
- The compositing rule (Part A1) is the difference between this being a useful capability and a refund generator. It should be the first thing any customer is told, not a footnote.
- Pixfizz does not resell, endorse commercially, or provide support for Higgsfield. Customers subscribe directly. Any commercial arrangement between Pixfizz and Higgsfield would need to be stated explicitly and is not in scope for this file. `[CONFIRM]`

Suggested delivery: a short setup walkthrough on `help.pixfizz.com` covering subscription and connector setup, linking here for the production practice. This file is written as AI-assistant context; the help article is the human-facing front door.

---

## Pending Confirmation

- Whether the Higgsfield marketplace app invoke path exposes Shots, Popcorn, Outfit Swap, Transitions, What's Next, and Color Transfer, or whether those remain web-app only.
- Whether Soul ID training can be initiated through the connector or only in the web app.
- Whether Pixfizz has or wants any commercial relationship with Higgsfield, and whether this file should carry a referral link.
- Disclosure and provenance-watermark obligations for AI-generated advertising imagery in the markets where Pixfizz customers operate (US, UK, EU, CA, ZA).
- Whether an equivalent file is wanted for still-image-only tooling, given several Pixfizz customers will not need video at all.

---

## Changelog

- 2026-07-26: Initial version. Consolidated from two internal drafts (`HIGGSFIELD_EXPERT_REFERENCE.md`, `AI_IMAGERY_MASTER_INDEX.md`, both April 2026) into a single Higgsfield-focused file. Corrections applied: "Cling" renamed to **Kling** throughout (Kuaishou; transcription error in the source drafts); Nano Banana attribution corrected from "Higgsfield's own model" to **Google DeepMind Gemini Image** (verified against Google DeepMind and Kuaishou sources). Weavy and Midjourney content dropped, since only Higgsfield is being recommended and the source index referenced two files that do not exist in this repo. Restructured so volatile vendor detail is isolated in Part D and the durable production practice in Parts A to C and E to F does not need touching when model lineups change. Added Part A (product misrepresentation, consent, minors, disclosure, production-file boundary), which was implicit at best in the source drafts. Added Part D4 mapping the connector surface against web-app-only features. Removed the source YouTube link list (unverified URLs, low durability).
- 2026-09-09: Narrowed rule A5 — the prohibition now names production output files, customer-placeable design tool asset libraries and any template set that contributes to fulfillment, and states explicitly that a scene image inside a `preview="true" fulfillment="false"` set is permitted, with the three-column reasoning and a worked template example. A1 and the resale-licensing sentence are unchanged. Stated the SynthID provenance watermark on nano_banana / Gemini output under A4 as fact rather than as a thing to confirm. Added B10, an automated measurement that disagrees with itself cannot settle a question.
- 2026-09-24: Added B9a branded product shots with one fictional brand.
- 2026-09-29: A6 never pass off a generated room or lab as the client's premises. B11 seamless hero loop (same start and end frame), Kling keeps input aspect, MP4 assets play via asset_url.
- 2026-10-17: B8: widening an existing image with Nano Banana (per-side grey canvases, ECC registration, original blended back). B11: ping-pong reveal loops (forward clip plus reverse, cut before the end-keyframe hold), keyframe discipline (two-step middle keyframe, fix geometry in stills, check hand grips), vendor notes on keyframe-holding models and web re-encode.
- 2026-10-22: New B12 product plates and preview scenes (edit-mode resolution and re-lighting, scale and straight-on scene prompts, outpainted walls, camera angles, object geometry and bevels, thin paper stacks by one fresh generation (the Blender route was rejected), exact designs placed on a blank plate rather than generated). B8 pointer to B12. Pending: A5 and generated template motif art. A5: pointer to the open conflict with `26_CUSTOM_DESIGN_TOOLS.md` § Generated template art.
- 2026-10-29: A5 open conflict resolved by owner decision (26 Oct): generated artwork is allowed in Pixfizz-made template designs that reach production; customer-placeable libraries and A1/A6 unchanged; pending item removed. B12: reserving space for a name or photo, moving baked-in lettering, flat products from one top-down photo.
- 2026-11-09: B12 input count decides edit or generate mode (pass one reference twice for 2K), paper goods register and hero space, library art generated on flat magenta and keyed.
- 2026-11-13: Part F: start generated product imagery from the real product preview, state real scale, nb2 with an input image defaults to edit mode.
- 2026-11-21: B12 explicit generate mode with one or two references returns native 4K (corrects the edit-mode size as a general limit), remaster and style-family prompts; transparent print art by matting a white and black pair, white-only matte for colored flowers; recolor plates from one blank; wall art library pieces edge to edge (per-side trim, edge check, sets as separate full-bleed panels, ellipse check, geometry drawn in code, gallery wrap for light art).
- 2026-11-27: B12 tall product art (Nano Banana 2 at 1:4, art without type and the scale laid on in mm, growth chart scale starts above the floor, tall wall scenes calibrated from a door).
- 2026-12-21: A6: labs and production spaces are never shown (no lab rooms, darkrooms, drying lines, processors, light tables, printers or staff at work; people holding products on a plain backdrop or home surface only; lifestyle still lifes fine).
