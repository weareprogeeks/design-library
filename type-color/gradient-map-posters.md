# Gradient maps: two poster looks from one engine

A gradient map replaces every pixel's colour with a colour taken from a ramp, chosen by that pixel's brightness. Black goes to the ramp's first stop, white to its last, every grey to something between. It is one adjustment layer in Photoshop or After Effects, one SVG filter on the web, and it is the engine under both looks below. Once you see it, the two reels read as the same move with different inputs: one maps a blurred shape, the other maps a photograph.

Sources, both by charles.unemployed, studied 2026-12-19. Engagement figures are the action column as rendered at read time; they move, and saves are not shown on the web view so no save figure is recorded.
- `DhD7Uv7x8cS`, 13.9s: 2,991 likes, 32 comments, 44 reposts, 582 shares. Caption: "This look is called grainy gradient, and you can make it from one black shape: blur it, add grain, then gradient map the greys into a sunset".
- `DhBdNUJRpIV`, 14.9s: 4,566 likes, 86 comments, 83 reposts, 914 shares. Caption: "This look is called ethereal, and the glowing hair is just her hair inverted under a teal gradient map".

Related: `type-color/gradient-recipes-4.md` (four named ramps and the three conditions that keep a field from turning to mud), `sections/brutalist-layered-poster.md` (duotone grade as one layer of a poster).

## Look A: the grainy gradient, from one black shape

### What the reel shows
- t=2: a panel with a soft grey cloud and one small outlined rectangle, labelled "Gaussian blur". The starting point is a single black shape on white, blurred until its edge is a long gradient rather than an edge.
- t=6: the panel has gone warm: grey field, an amber-to-red core, a selection box around it. Grain and the ramp are being applied.
- t=11: the finished poster, captioned "the small print". A full-bleed field that runs neutral grey at the top through amber, orange, red and near-black to teal at the bottom; a vertical block of mono caps on the left edge; a giant outlined double circle bottom right.

### The ramp, sampled
Eleven-by-eleven patch medians down the centre of the poster at t=11.6, from the video's own frame (1080x1920 source). Approximate, because of video compression and the grain layer:

`#C4C4C4` neutral grey → `#C5C0BA` → `#CFB196` → `#DB945A` amber → `#E4682A` orange → `#E03413` red → `#BE190C` → `#75130A` → `#32120E` → `#161815` near-black → `#113636` → `#0C6A6D` → `#0C8B8F` teal → `#15969C` → `#1FA1A6` bright teal

Across the width at mid-height the same ramp runs diagonally: grey at the left, red at the centre, near-black at the right (`#C4C4C4` → `#C76B5B` → `#A31B0F` → `#4A1109`). At the top the frame is almost flat neutral grey; at the bottom almost flat teal. So the field is one ramp mapped onto a blurred shape whose centre sits low and slightly right, not a linear gradient at all.

### Build order
1. One shape, black on white. Any shape: a blob, a rectangle, a letter.
2. Blur it hard. The radius should be large enough that the middle stays saturated and the edges fade over most of the frame, so the shape's outline is gone.
3. Grain over the whole frame, fine and low-contrast. It goes under the ramp, not over it, so the ramp colours the noise and the noise becomes the print texture rather than a filter on top.
4. Gradient map the greys into the sunset ramp above. Everything neutral in the source becomes the warm core; the blurred falloff becomes the teal and grey ends.
5. Poster furniture last: mono caps, a giant outlined numeral, one line of small print.

### Why it works
- The ramp does two jobs at once: it supplies the palette and it supplies the light, because the shape's blurred centre is the brightest input and therefore the hottest colour. You get a light source without painting one.
- The neutral grey at one end and the black at the other keep the loud middle from floating. That is the same "darkest colour anchors the blend" condition recorded in `type-color/gradient-recipes-4.md`.
- Grain under the ramp is what makes the whole frame read as one printed surface instead of a coloured shape on a background.

## Look B: the ethereal glow, from an inverted photograph

### What the reel shows
- t=7.5: a poster on a near-black ground, a woman's head bowed, her hair the brightest thing in the frame. Her hair reads pale lavender-white (`#BAB5D2` sampled), her body deep violet (`#483462`), the ground cool near-black (`#1E2021`).
- t=13: the same frame, later in the reel. The hair is now warm cream (`#B8A488`), the body still violet (`#504370`). Nothing else moved: the photograph is identical, the ramp has shifted.
- Poster furniture: "STILL AWAKE" in small caps at the top centre, one photographic subject, nothing else.

### The move
1. Take a photograph with one high-contrast feature: hair, smoke, fabric, water spray.
2. Invert that feature. Highlights become the darkest input and shadows the brightest, which puts the feature at the far end of the ramp instead of the middle.
3. Gradient map the whole image with a ramp that has a bright, slightly cool head and a dark violet base.
4. Animate the ramp, not the image. Between the two frames the hair travels from lavender to cream while the subject stays put. In a still poster this step is choosing one end of the travel; in motion it is the whole effect.

The caption calls the ramp teal. At 7.5s the sampled ramp reads violet to lavender, at 13s it reads warm cream, so the ramp is moving through the wheel across the reel. Treat "teal" as the family it starts in, not the only colour it takes.

### Why it works
- Inverting before mapping is what turns an ordinary portrait into a light source: the brightest input in the frame is now the feature you chose, so the ramp's top stop lands exactly there.
- The ground is a cool near-black (`#1E2021`), not pure black. A slightly coloured black lets the glow read as light rather than as a hole cut in the page.
- One subject, one line of type. The restraint is doing half the work; a busy frame would bury the glow.

## The shared poster anatomy
Both looks sit on the same small card, and it is worth copying as a unit:
- A near-black or neutral ground filling the frame.
- One title in small caps, at the top or rotated along an edge, never centred and large.
- One giant outlined numeral or glyph, drawn in outline rather than filled, sitting in a corner and overlapping nothing important.
- Mono metadata: on Look A, four short lines of rotated caps that read like an event billing (a name and a year, a string that looks like a venue, a club name, a stage list). The exact words are not legible at video resolution and are not the point; the texture is.
- One line of real information at a readable size, if the poster needs to say anything at all.

## Building it on the web
Builder extension, ours and untested:
- **The map itself.** SVG is the honest way: `feColorMatrix` to `saturate 0`, then `feComponentTransfer` with `feFuncR/G/B` as `tableValues` holding the ramp's stops, applied as a filter on the image. Three stops per channel is usually enough; add a fourth where the ramp turns hard.
- **The cheap version.** `filter: grayscale(1) contrast(1.15)` on the image, then a gradient overlay with `mix-blend-mode: color` for the palette and a second pass of `overlay` for the light. Two elements, works everywhere, loses some of the mid-tone separation the real map keeps.
- **Grain.** One `feTurbulence` tile as a repeating `background-image` under the ramp, `soft-light` at low opacity. Generate it once at a fixed size; a full-screen noise PNG is the usual weight mistake.
- **Animating the ramp.** Animate the gradient's colour stops with CSS custom properties and `transition`, or put the overlay inside a wrapper with `filter: hue-rotate()`. Animate the ramp, never the photograph: a moving image with a fixed ramp reads as a video, a still image with a moving ramp reads as light.
- **Performance.** Both looks are one image plus one filter plus one tile. Keep the filter off anything that scrolls at 60fps on a mid-range phone, or pre-render the mapped image and ship a static WebP.

## Where to use it, and where not
- **Grainy gradient:** a hero field for a club night, a launch, an editorial cover; a section background behind a single short line; anywhere you need atmosphere with no photography budget.
- **Ethereal glow:** beauty, fragrance, music, anything selling a mood rather than a product. It is the strongest option when the only asset is one portrait.
- **Where not:** behind body copy or form fields (a ramp under small type is a contrast gamble); on a page that already has a strong accent object (two atmospheres compete); and as the default purple hero, which is the exact thing `craft/unslop-pipeline-5-tools.md` exists to remove. Both looks work because the ramp is specific and the furniture is spare. A ramp picked at random plus a headline is the slop version.

## Checks
- Is the ramp doing the lighting as well as the colour, with its hottest stop where the subject or shape is brightest?
- Is the darkest stop anchoring an end of the ramp, and is the ground a coloured near-black rather than pure black?
- Is the grain under the ramp, over the whole frame, and fine enough to read as print?
- Is there exactly one giant outline numeral and one line of readable information?
- If it animates, is the ramp moving while the image stays still?
