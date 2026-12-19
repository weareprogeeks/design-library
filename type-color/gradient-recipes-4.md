# Four gradients, and the aesthetic each one fits

Source: reel `DhBdZE6RpKu` by charles.unemployed, studied 2026-12-18. 17.8s. At read time the action column read 16.2K likes (rounded by the UI), 39 comments, 524 reposts, 3,337 shares. Caption: "4 gradients, each w/ the aesthetic it fits best. which one would you try first? - butter, raspberry, eggplant = Japanese Swiss - aqua, ultramarine, black = space age - lime, fuchsia, forest green = neo-Swiss - ice blue, violet, midnight = ethereal. what makes any of them work: the darkest colour anchors the blend, the lightest fades out softly, and grain on top so it never bands. Photos: noctilucent clouds by NASA (public domain), Waimea Bay surf by Ian Masterson (NOAA Photo Library, public domain) and the sky by Frantzou Fleurine (CC0)."

The reel names colours, not hex values. The hexes below were sampled from the reel's own frames and are approximate (video compression plus grain); they are marked as sampled, not as the author's values.

Companion to `type-color/palette-recipes.md` (palettes by subject) and to `craft/ai-trends-20.md`, where the gradient is a trend with a craft condition and a slop condition. This file is the craft condition, worked out four times.

## What the reel does, beat by beat
- t=0.4: talking head with a sticker title, "Gradient effects to steal", and a soft grey-to-white blurred gradient block above him.
- t=2, 6, 10, 15: four beats, one per gradient. Each is a full-bleed gradient covering the whole frame with heavy grain, and a small poster card floating in the centre of it. The caption underneath completes one sentence ("for a" ... "ethereal aesthetic").
- t=17.4: the four posters as a row of thumbnails, then "Follow for more".

The structure is the transferable part: the gradient is the environment, and the card is the artifact. The gradient is never the design by itself.

## The four recipes
| Aesthetic | Colours as named | Sampled stops (approximate) | The poster it was shown on | When to use |
|---|---|---|---|---|
| Japanese Swiss | butter, raspberry, eggplant | `#F7D17F` butter → `#DF676F` → `#D8476F` raspberry → `#7A2645` deep | Cream card, vertical mono metadata ("22DEC26 / 11:00", "TOKYO"), a huge outlined "22" | Editorial and cultural posters, event and print announcements, anything with a date and a place |
| Space age | aqua, ultramarine, black | `#04070E` near-black → `#0D173C` → `#1D2D76` ultramarine bloom, with a thin aqua horizon line | "NOCTILUCENT" in white heavy caps over a black card, one small paragraph, a credit line | Science, optics, sky and space subjects; a dark world that still has one luminous band |
| Neo-Swiss | lime, fuchsia, forest green | `#B6D16C` lime → `#2F6839` forest → `#A1236B` fuchsia | "LIGHT NEEDS SHADOW." heavy caps, "03" top right, a small caps list of four words, Japanese "光と影", a credit block | Graphic, loud, print-referencing work: type-led posters, club and culture programming |
| Ethereal | ice blue, violet, midnight | `#0D0A1C` midnight edge → `#512B90` → `#633BA8` violet core → `#150C2A` | Script "sea sparkle" over a wave photograph, mono metadata, a photo credit | Beauty, fragrance, water, softness; a luxury world that should glow rather than shout |

Two of the four are radial in practice, not linear: space age blooms from a band across the middle, and ethereal glows from a violet core. The sampled columns show it: the colour rises to a maximum around 60 to 70 percent down the frame and falls back at the bottom edge. A flat linear gradient would read as a colour ramp; the bloom is what makes it read as light.

## The three conditions, and why each one
1. **The darkest colour anchors the blend.** The dark end sits at one edge and stays dark, so the whole field has a floor. Without it, three colours of similar value mix into mud in the middle, which is the actual failure of most generated gradients.
2. **The lightest fades out softly.** The bright end is spread over a large area rather than stopping at a hard edge. A bright colour at full strength against a hard edge reads as a shape, not light.
3. **Grain on top so it never bands.** Wide, low-contrast gradients band on 8-bit displays, especially on large screens and in dark values. A fine noise layer breaks the steps. The reel puts it over the entire frame, poster card included, which is also what makes the whole frame read as one printed surface rather than a gradient with a card pasted on it.

## The card, since it carries the content
Every one of the four uses the same card anatomy, and it is the same plate as `craft/unslop-pipeline-5-tools.md` describes:
- A single heavy display line at the top, set in caps, with tight leading and a full stop.
- One micro paragraph of three to five short lines, in mono or small caps, set at a fraction of the display size.
- A metadata row: a date, a place, an edition or a number, in mono.
- A credit line at the bottom, small and dim. Photographs are credited to their source (NASA, NOAA, CC0 in this reel), which is also what keeps the poster usable.
- One graphic device: an outlined numeral, a small circle, a crosshair, a Japanese line.
- The card is the only crisp, ungrained-ish element, and it is small: about a third of the frame width. The gradient does the atmosphere; the card does the information.

## Build recipe
Builder extension, ours and untested:
- Two layers: a radial gradient for the bloom and a linear gradient for the ramp, on the same element, the radial at 50 to 60 percent height. Keep the hue of both from the same family so the blend stays clean.
- Grain: an SVG `feTurbulence` tile as a `background-image` over the whole section, `mix-blend-mode: overlay` or `soft-light`, at low opacity. Generate it once at a fixed size (200px or so) and repeat; a full-screen noise PNG is the usual weight mistake.
- Keep the card on a solid or near-solid fill, so the text has a stable contrast base. Never set body copy straight onto the gradient.
- Test the gradient at 100 percent brightness on a cheap panel: banding shows there first, not on the machine you build on.

## Where not to use it
- As a hero background behind the headline with no object: that is the purple-gradient default the same account spends another reel telling you to remove (`craft/unslop-pipeline-5-tools.md`).
- Behind UI text or form fields. A gradient under small type is a contrast gamble on every screen.
- On a page that already has a strong accent object. Two atmospheres compete; pick one.

## Checks
- Is the darkest colour anchoring one end, or do all three sit at the same value?
- Does the bright end spread over area, or stop at an edge?
- Is there grain, and is it over the whole surface rather than only the gradient?
- Is the card on a solid fill, with the text contrast measurable rather than eyeballed?
- Is the gradient doing atmosphere while something else carries the information?

> A fifth treatment lives in `type-color/gradient-map-posters.md`: a field built from one black shape, blurred, grained and gradient-mapped into a sunset ramp, with the ramp sampled stop by stop.
