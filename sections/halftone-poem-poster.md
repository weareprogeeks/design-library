# Halftone poem poster: a photo dissolving into paper, one giant word behind the subject

Source: frames of reel DhLlZLVxGcj (read 2026-12-21), posted 20 Dec 2026, 15.4s, caption "A halftone poem poster is way simpler than it looks: a photo dissolving into paper, one giant serif word behind the subject and the original in the corner". The poster appears two ways in the reel: as a full-frame mockup while he narrates the three moves, and as a printed card in his hands at the end. Neighbours: `sections/poster-and-paywall-craft.md` (build-up order), `sections/neo-swiss-photo-poster.md` (photo to poster with type doing the work), `type-color/gradient-map-posters.md` (photo treatments that read as print).

## What it is
One photograph is placed on warm paper and its top edge dissolves into the paper through a halftone fade, so the image looks printed on the sheet rather than pasted onto it. One enormous serif word is set behind the subject and clipped by it. A two-line poem sits small in a corner, a credit line and a numbered badge fill the remaining corners, and the untouched original appears as a tiny thumbnail. It reads as a printed poetry broadside, not as a social post.

## Anatomy, in the order the reel builds it
1. **Paper first.** Full field of warm cream, no border, no shadow, no mockup frame. Sampled `#F8F8E8` (approximate: read off the print held in frame, so video compression applies).
2. **Photo in the lower two thirds**, full bleed to the left and right edges, sitting directly on the paper. Not framed, not rounded, no drop shadow.
3. **Halftone dissolve on the top edge.** The image fades up into the paper through halftone dots that shrink as they climb, until the top of the frame is only paper. This is a mask with a dot pattern in it, not a blur. It is the single move that makes the whole thing read as print.
4. **The word behind.** One serif word in deep green (sampled `#083828`, near-black green), set enormous, cap height roughly a third of the card, baseline low enough that the photo's subject crosses the letters. The birds occlude the type, so the word sits in the same physical space as the photograph instead of on top of it.
5. **Poem top-left.** Two short lines of small italic serif, ragged right, at roughly a twenty-fifth the size of the word. It reads as a caption to the image, never as a headline.
6. **Credit and badge.** A hairline credit line mid-right (legible as "...ce: Studio Sedayu") and a small dark-green numbered badge top-right, both at micro size.
7. **The original in the corner.** A small thumbnail of the untouched photo sits top-right inside the poster, so the before and after are on the same sheet.

## Mechanics
- **Three sizes, nothing between them.** Word cap height about a third of the card; poem about a twenty-fifth of the word; badge and credit smaller again. The gap is the poster. Any fourth size in the middle turns it into a layout.
- **One word, five letters, one weight.** A phrase breaks it. The word is the composition, so it has to be a single object you can set large.
- **Two colours plus the photo.** Cream paper, near-black green type, photo in its own colours. The green sits in the same family as the photo's teal water (water sampled around `#389898`, approximate), which is why the type looks like it belongs to the image. Reading that as the green being mixed from the photo is an inference, not something the reel says.
- **Depth comes from occlusion.** Type behind the subject only works with a subject that has separable edges crossing the word. A flat backdrop or a subject that hugs the frame gives you a caption instead.
- **The halftone is in the mask, not the photo.** The dots only exist where the image meets the paper. The photo itself stays photographic in the middle of the card.
- **No call to action, no logo block.** The only text is poem, credit, badge. That is what makes it feel like an object rather than a page.

## The set: "taste is learnable"
The last beat holds seven prints at once: the CLOSE poster centred, six variants around it as a mosaic (GARDEN with sunflowers, DAWN with a red rose, MUSE with a portrait, SPRING with a portrait, GRAZE with sheep, OPEN with red flowers). Same paper, same one-word serif, same dissolve, different photo and different word. Subtitle: "Taste is learnable". The template is the system; the word and the photo are the variables. This is a cheap way to show range: build one system, run seven subjects through it, show them as a set.

## Web build (Builder extension, untested)
- Card: `aspect-ratio: 4 / 5`, background `#F7F6EC`, `overflow: hidden`, no border radius.
- Photo: `<img>` in the lower 62 percent, `object-fit: cover`, masked with `mask-image: linear-gradient(to top, #000 58%, transparent 88%)` and the dot texture added through the same mask (an SVG `feTurbulence` plus a repeating dot pattern, or `mask-composite` with a radial-gradient dot tile). Keep the dots inside the mask so they scale with the card instead of with the viewport.
- Word: absolutely positioned, `font-size: clamp(64px, 17vw, 210px)`, `line-height: .8`, `letter-spacing: -.02em`, colour `#0A3A2A`, `z-index: 1`; the subject layer sits above it at `z-index: 2`.
- Subject cut-out is the hard part on the web. Options in order of cost: a PNG with alpha cut by hand, a `clip-path` polygon on a simple silhouette, or a segmentation pass at build time. Do not fake it with a second copy of the photo at low opacity; the effect depends on the edge being crisp.
- Poem: 14 to 16px italic serif, `max-width: 22ch`, `text-wrap: pretty`, inset 6% from the top-left.
- Badge: 11px mono, uppercase, `letter-spacing: .12em`.
- If animated: hold the plain photo for about a second, then let the mask resolve upward over 600ms; the word rises 8px and fades in 400ms after the mask lands, `cubic-bezier(.2,.7,.1,1)`; the poem fades last. The reel does exactly this order (photo, then the word behind, then the original in the corner).

## Where it belongs, where it does not
- Belongs: a property, gallery or single-object product hero where one photograph carries the story; an editorial or poetry brand; a menu or invitation cover; a "one thing, well made" landing page. It suits luxury because the restraint is the luxury: two colours, one photo, one word.
- Does not belong: product grids, dashboards, anything that needs a CTA hierarchy, or any page where the photo has to change on interaction. Adding a button or a nav breaks the object.

## Checks
- Squint: is the word still legible where the subject crosses it? If the subject is busy, drop the word's baseline rather than shrinking the word.
- Does the photo's top edge dissolve, or does it still read as a soft-edged rectangle? If you can see the rectangle, the mask is wrong.
- Is it exactly one word? Two words and it is a headline again.
- Does the poem say something about the photograph rather than describing the brand?
- Would the sheet still work printed at A3? If it only works as a screen, the halftone is too fine.
