# Print simulation: screening the photo, overprinting a second ink, and the paper

Source: two reels, both studied 2026-12-22/23.
- `Dg8Ah3JSKdr`, 16.3s, posted 14 Dec 2026. Action column as rendered: 63.7K likes, 8,628 comments, 1,536 reposts, 18.4K shares. Caption: "the halftone at the end is the step that does the most. it's what makes the photo look printed instead of pasted on". He builds one poster, "HUSH", in five numbered steps.
- `Dg-fLcfyG6j`, 14.0s, posted 15 Dec 2026. As rendered: 6,159 likes, 79 comments, 151 reposts, 1,141 shares. Caption: "Hard edge or grain, which version of this neo-Swiss poster would you print?" Tags include `#overprint` and `#spotcolor`.

Related: `sections/halftone-poem-poster.md` (the same halftone step used as an edge dissolve into paper), `sections/neo-swiss-photo-poster.md` (the neo-Swiss build order), `type-color/gradient-map-posters.md` (grain as a layer under a ramp).

## Why it matters
A photo dropped onto a page reads as pasted. A photo screened into dots, sitting under a second flat ink, reads as printed. That difference is most of what separates a premium poster or hero from a template, and it is one filter plus one layer, not a redesign. Both reels are the same lesson from two directions: the type stays flat and hard, the photo and the second ink carry the texture.

## Build 1: five steps to a screened poster ("HUSH")
The numbered steps are on screen as he goes, so this is the order, not a reconstruction.

1. **Start tiny ("way bigger").** The card begins with a small label and the photo as a small red square near the right edge. The first move is scale: the title goes from a caption to the width of the card.
2. **Set it in heavy serif ("in heavy serif").** White field, the word in black at cap height around a third of the card, two mono couplets above it, the photo as a red band below. At this point it is a clean editorial card and nothing more.
3. **Cut the subject out of the photo ("from the photo").** The flower leaves the photo and becomes a free-standing cut-out with a hard edge and a real shadow.
4. **Tuck the title and put the subject in front ("Tuck the title", "behind the subject").** The word is set so the first and last letters run off the left and right edges of the card, and the word turns red; the cut-out flower then sits in front of the letters, so the type is occluded by the subject. Tucking is what makes it a poster rather than a layout: the word is too big for the sheet, deliberately.
5. **Screen the photo ("a halftone effect").** The photo band gets a visible dot screen, so the red ground and the flower read as ink on paper. The type is untouched by the screen: it stays flat, hard and vector.
6. **Repeat the steps.** The last beat is the instruction to run the same template with another subject. The system is the card; the subject and the word are the variables.

Finished card, as read from the frames: white field; mono couplet top-left ("softness stays / where the light falls."), a second couplet mid-right ("a quiet bloom, / a world at rest."), a small thumbnail of the untouched photo top-right labelled `ORIGINAL`, the giant red serif word cropped by both edges, the cut-out flower in front of it, and the screened photo band along the bottom.

## Build 2: neo-Swiss overprint, and the one decision at the end
- Field: black. Inks: black plus one red. Type: white mono for the micro, heavy grotesque for the headline.
- The list is drawn as three stacked white outlined rectangles, not as text: placeholder blocks that read as a list at a glance.
- Red enters as a wedge from the bottom-left, then black is overprinted on top of it ("Then overprint black"), so the two inks share one boundary.
- The headline builds in three lines ("SPRING / POSTER / MARKET"), then a number ("02") goes top right, then a mono block ("SATURDAY 14 MARCH / 11.00-18.00 / FREE YARD / FREE ENTRY"), CJK `デザイン` as a shape, and a micro credit line ("PRINTED BY ODDEN PRESS, LEEDS, ON UNCOATED") with a year mark.
- **The decision: the edge.** The same poster is shown twice, once with a hard diagonal where red meets black, once with that edge sprayed into grain. The caption asks which you would print. Everything else is identical, which is the point: at this level the whole personality of the piece is one edge treatment.

## Mechanics that transfer
- **Screen the photo, never the type.** The halftone belongs to the image layer. Screening a headline makes it look like a filter; screening the photo makes the sheet look printed.
- **Two inks plus paper.** Black and one spot colour, with the photo pushed into one of the inks' families. Three inks reads as a poster; five reads as a graphic.
- **One hard boundary, one soft boundary.** Keep the type edges hard and let exactly one edge dissolve (the photo's top edge into paper, or the overprint boundary into grain). Two soft edges and the piece goes muddy.
- **Crop the word.** A title that runs off both edges signals a poster. A title that fits with margins signals a slide.
- **Occlude.** The subject in front of the type is what gives flat artwork a sense of depth without any 3D.
- **Micro type is content.** Date, venue, printer, paper stock, edition number. The "PRINTED BY ... ON UNCOATED" line is what makes the piece feel like an artefact.
- **Series, not one-offs.** Both reels end by telling you to repeat the template. Build one card, run four subjects.

## Web build (Builder extension, untested)
- **Halftone screen on a photo.** Cheapest version: a `radial-gradient` dot tile at 4 to 6px pitch in `mix-blend-mode: multiply` over the image, at 30 to 45 percent opacity. Better version: an SVG filter that turns luminance into dot size, applied only to the `<img>`:

```html
<filter id="halftone"><feColorMatrix type="saturate" values="0"/>
<feComponentTransfer><feFuncA type="discrete" tableValues="0 .5 1"/></feComponentTransfer></filter>
```
  In practice the reliable route is a small canvas pass at build time: draw the image, sample a dot grid, output a PNG or WebP. It bakes the screen, costs nothing at runtime, and avoids the filter support gaps.
- **Grain on the second ink.** One `feTurbulence` tile (`baseFrequency` around .8, two octaves) used as a mask on the coloured layer with a threshold, which gives the sprayed edge. Hard edge: plain `clip-path` polygon.
- **Paper.** Warm off-white field plus a fine noise overlay at low opacity. If the design is presented inside a mockup, the crumpled paper belongs to the mockup, not the artwork.
- **Do not animate the screen.** A halftone that shimmers as the page scrolls reads as a bug. If anything moves, move the subject or the mask, not the dots.

## Where it belongs, where it does not
- Belongs: editorial heroes, posters, menus, invitations, product pages that want one object to feel printed; anywhere the brand can carry two inks. Strong for luxury because it reads as craft and restraint.
- Does not belong: dashboards, dense product grids, small thumbnails (a fine screen disappears below about 200px wide, so scale the dot pitch with the card), or any place where the photo has to look like a photograph rather than a print.

## Checks
- Squint at the card: does the photo read as ink and the type read as type? If both are textured, the screen is on the wrong layer.
- Does the title run off the edges, or does it sit politely inside them?
- Is the second ink overprinted with a shared boundary, or floating as a shape on top?
- Is exactly one edge soft?
- Does the micro type hold real specifics (date, venue, printer, stock)?
- At 200px wide, does the screen still read, or has it turned into noise?
