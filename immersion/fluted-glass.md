# Fluted glass: the rib as a lens, and the type above it

Source: one reel, `DhQo62AxUX4`, 17.3s, posted 22 Dec 2026, studied 2026-12-23. Action column as rendered: 6,622 likes, 5 comments, 88 reposts, 1,979 shares (one frame read 6,620 likes; the og meta said 6,617 likes and 5 comments, so the rendered column is what is logged). Caption: "fluted glass = ribbed glass, the kind on a shower door. put it over a photo and each rib works like a tiny lens, so the picture breaks into strips but you can still tell what it is. the text sits on top so it stays sharp". Tags include `#flutedglass`, `#reededglass`, `#glasseffect`, `#posterinspo`.

Related: `immersion/hover-and-reveal-effects.md` (liquid glass, the draggable lens), `type-color/print-simulation.md` and `sections/halftone-poem-poster.md` (the other two ways to give flat artwork a physical surface), `sections/serialized-series-unit.md` (the five-card set at the end).

## What it is
A sheet of ribbed glass laid over finished artwork. Each vertical rib behaves like a narrow cylindrical lens, so the image behind it is chopped into strips that no longer line up with each other: inside a rib the picture is slightly wider, slightly shifted, and the seams between ribs step. The artwork still reads, because the distortion is one axis only and the subject is a single centred shape. The type layer sits above the glass, so the type stays vector-sharp while everything underneath goes soft and striped.

That contrast is the whole effect: sharp type, optical image. It reads as a physical object photographed, not a filter applied.

## The build, in his five numbered steps
The steps are on screen as he goes, so this is the order rather than a reconstruction.

1. **1/5 "of the poster".** A plain card: teal field, one grapefruit half cut out and centred, nothing else. This is the control.
2. **2/5 "Then colour grade it".** A single thin white vertical line splits the card and the right half is graded deeper and more saturated than the left. The line is the reel's way of showing before and after in one frame (it is also a usable reveal device on its own).
3. **3/5 "big title".** A serif word builds across the lower third, far too wide for the card, so it runs to both edges.
4. **4/5 "tiny text" / "in the corners".** The title drops to a modest serif line and the corners fill: a four-line block of micro caps top left ("A STUDY OF FAMILIAR / AND SWEET ORANGE VARIETIES / AND THEIR TRADITIONAL USES"), a serif `01` top right, and a species line `CITRUS × PARADISI` directly above the title.
5. **5/5 "over the photo" / "fluted glass".** The ribbed sheet goes over the card and the whole thing turns into glass. The closing beat holds the plain card beside the finished one and captions it "this".

Then the same template runs as a set of five cards on one wall: grapefruit on teal (`01`), sunflower on navy, sun over a face on orange, poppy on red, jellyfish on blue. One subject, one field colour and one number change per card; the frame, the type positions and the glass are identical.

## What the glass is actually doing
Measured on the finished card at t=13s (native video frame, 1080 wide; card about 475 by 636 px, so roughly 3:4):

- **Rib count: about 38 to 40 ribs across the card width.** Rib pitch is about 12 px on that 475 px card, i.e. **roughly 2.5 percent of the card width**. That is the number to carry: pick 38 to 40 ribs per card, not a pixel pitch, and the effect scales.
- **Ribs run edge to edge, top to bottom**, full bleed, no border, no frame, no falloff at the edges.
- **Each rib is one strip with two edges.** One edge carries a bright specular line, the other a soft dark line. That pairing is what the eye reads as curvature; a stripe of light alone reads as a stripe of light.
- **Neighbouring strips disagree at the seam.** The white pith of the grapefruit steps sideways at every rib boundary and the field colour shifts a shade across the seam. This is the part that cannot be faked with a gradient: the image has to be genuinely cut and re-laid.
- **The field stripes too, not only the photo.** The teal ground is itself banded vertically, which is why the card reads as one sheet of glass over one printed card rather than a photo with an effect on it.
- **One axis only.** Vertical distortion, horizontal composition. The subject stays legible because nothing is displaced up or down.
- **Type above.** `01`, `CITRUS × PARADISI`, `GRAPEFRUIT` and the micro block are all sharp, no rib structure in the glyphs. The caption states this explicitly.

The card's own anatomy is worth copying separately: one centred cut-out subject, one field colour that the subject's complement needs (deep teal behind a red fruit), micro caps block top left, number top right, species line over the title, serif title in the lower third, everything inside a wide even margin.

## When to use it
- A single poster or a small card as the hero of a page, where the physicality of glass is the point.
- A set of editioned prints or a drop, where the glass is a constant across the set and the subject is the variable.
- A product page for anything glass, liquid, spirit, perfume, skincare, where the material is the story.
- Anywhere the artwork is one strong shape on one flat field. The effect needs a simple image; a busy photo through ribs turns to mush.

## Where it does not work
- Full-bleed hero photography behind a headline. Forty ribs across a full-width image at 1440 px means a 36 px pitch, which reads as venetian blinds and fights any paragraph set on top of it.
- Over body copy. The type has to be above the glass, so any text in the distorted layer is illegible by design.
- Anywhere the glass has no reason. It is on the trend list next to frosted cards; used as surface styling across a UI it reads as 2021 glassmorphism with stripes.

## Web build (Builder extension, untested)
Three routes, cheapest first. The middle one is the one that actually looks like the reel.

1. **Strip re-lay (no filter).** Duplicate the image layer into 38 to 40 vertical strips with `clip-path: inset()` or a `repeating-linear-gradient` mask, scale each strip `1.02` to `1.06` horizontally, and offset alternate strips by 1 to 3 px in opposite directions. On top, a `repeating-linear-gradient` at the same pitch carrying a white highlight at 8 to 12 percent alpha on one edge and a black line at 6 to 10 percent on the other. The type sits in a sibling layer above. Cheap, works everywhere, and gets the seam step right because the strips are real.
2. **Real refraction on the image layer only.** An SVG filter with `feTurbulence type="fractalNoise" baseFrequency="0.9 0.002"` (high frequency across, near-zero down) into `feDisplacementMap scale="6"` to `14`, applied to the artwork group and not to the type group. For exact rib spacing use a `feImage` stripe as the displacement map instead of turbulence. Test Safari and Firefox: filter regions and displacement cost real frames on large images.
3. **Photographic overlay.** A real photo of fluted glass on white, set over the artwork with `mix-blend-mode: overlay` or `soft-light`, plus `backdrop-filter: blur(0.5px)` on a thin layer to kill the digital edge. Highest fidelity, heaviest asset, and it locks the rib pitch to the asset's resolution, so it needs one asset per card size.

Rules for all three:
- **Rib count, not pixel pitch.** 38 to 40 across the card. A fixed px pitch looks right on one card and like blinds on another.
- **Distort the image, never the type.** Separate stacking contexts; the type layer above must have no filter and no transform.
- **Stripe the field as well as the photo**, or the card reads as a photo with an effect.
- **One moving version, if any:** shift the strip offsets by 2 to 4 px on scroll or on hover, 200 to 300 ms ease-out, so the glass appears to slide across the print. Any more than that and it becomes a transition rather than a surface.
- **Grade before you glaze.** Step 2 is doing work: deepen the field, saturate the subject, then put the glass on. Glass over an ungraded photo goes grey.

## Checks
- Type legible at 200 px card width. If `GRAPEFRUIT` closes up, the rib count is too high for the size.
- Strips must step at the seam. If the seams are smooth, you built frosted glass, which is a different and cheaper look.
- The field must band, not just the subject.
- Look at it at the size it ships. At 1440 px full width this becomes blinds; at 400 to 700 px it becomes glass.

## Limits of this evidence
He does not name a tool or a stack anywhere in the reel or the caption. What is on screen is a finished card and a sheet of glass; whether the ribs were produced optically, in a 3D render, or in Photoshop is not shown. The numbers above are measured from the finished card in the video (native 1080x1920 frame, rib pitch by luminance peaks across the card's top band), so treat them as accurate to about a rib. The colour values are not recorded: the field reads as a deep teal and the fruit as a saturated red, and no hex is printed anywhere in the reel.
