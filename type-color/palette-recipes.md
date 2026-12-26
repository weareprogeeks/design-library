# Palette recipes (product-led)

Source: frames from his accent series (reels DfsTwyAxO_N, DfzqwB3y0vS, DgA1lE8xWcG, DfuhfgpRQxa), observed 2026-12-04: swatch names shown on screen, with the example site he built for each. We record the palette logic only, not those sites' layouts or copy. Names are his. Hex values were unreadable at full frame; on 2026-12-10 they were recovered by scaling the video element in the browser (see "Reading a swatch card" below).

| Subject | Base (60) | Support (30) | Accent (10) | Logic |
|---|---|---|---|---|
| Earbuds | Black `#020106` | White `#F2EFEA` | Hot pink `#FF2E8A` (+ lime CTA) | Neutral pair, one loud hue matching the product's glow, a second small hue only on the button |
| Seaside sunbeds (warm page) | Sand | Terracotta | Terracotta text and button | Warm page: deep warm text; accent is the darker sibling |
| Kintsugi bowl (cool page) | Indigo | Celadon | Gold | Cool page, warm metallic accent on the one thing that carries the story (the cracks) |
| Pottery | Raw clay | Iron brown | Iron brown type | Earthy: base and accent from the same material, dark one for type |
| Rhythmic gymnastics | Petrol blue | Ivory | Saffron gold | Dark teal base, warm gold ribbon, ivory type |
| Coffee | Deep teal | Cream | Bean brown (photo) | Complement of the product (brown beans) as the base, cream for type |
| Sneakers | Violet `#3F066D` | White `#F4F2F6` | Acid yellow-green `#C3F53A` | Complementary pair at full saturation, brutalist |
| Theatre season (dark page) | Bottle green `#0F372B` | Bone `#EFE7DA` | Vermilion `#EB392B` | Cool, deep page with one warm accent at full strength; the accent is the only warm thing on screen, and it sits on the one moving object |
| Gig poster (paper page) | Cream paper `#F8DBC1` | Riso teal `#1D646C` | Fluorescent pink `#EA4F88` | Warm paper base, cool ink for the type, hot pink kept inside the halftone photo |
| Ski resort (sky page) | Glacier blue `#62A7EA` | Navy `#0C1B48` | Lemon `#F2EA1E` | Light cool base, deep navy for type, one high-energy accent on the product and the badge |
| Photo festival (duotone poster) | White `#FFFFFF` | Black ink `#0A0A0A` | Violet duotone, approx `#4B2A8A` shadows to `#CBB8F0` highlights | Two inks plus one graded photo; the grade carries all the colour so no third flat colour is needed |

Rules read off these frames (Builder extension):
- The accent is the colour of the thing that carries the story, not a brand default.
- Base and type come from the same family as the product material.
- Three swatches maximum on screen. Name colours like a material (saffron gold, petrol blue, iron brown, raw clay, celadon); naming forces specificity.
- Dark worlds: glow or metallic accent with particles. Light worlds: one deep, earthy dark for type and button.

## The temperature rule

Source: reels DfzqwB3y0vS (theatre), DgA1lE8xWcG (gig poster), DfuhfgpRQxa (ski resort), all three sampled 2026-12-11. His one-line version: a warm page takes a cool accent, a cool page takes a warm accent.

Mechanics:
- Judge the page temperature first, then pick the accent from the opposite side of the wheel. Bottle green and navy are cool fields, so the accents are vermilion and lemon. Cream paper is warm, so the type and the accent are cool teal and pink.
- The accent stays at full saturation even when the field is muted. The theatre page is a desaturated dark green; the vermilion is not muted to match it. Muting both is what makes a palette look muddy.
- Keep the ratio roughly 60 field / 30 paper or ink / 10 accent (his caption: 60/30/10 works on landing pages too). The accent is allowed to be a photographic object rather than a flat fill; the dancer in red and the pink saxophone both do the accent's job.
- Two cool colours plus one warm accent, or two warm plus one cool. Three colours on the card, and the third one is the only loud one.

## One layout, accent swapped (the family trick)

Source: same reel DfsTwyAxO_N, three product cards shown side by side at 15s. Three products, one template, three accents: black with hot pink, orange with blue, violet with acid lime. The layout, the type scale, the nav and the micro-label row do not change between them; only the base hue and the accent hue change, and the accent lands on the product.

Mechanics:
- Keep one neutral pair (near-black and off-white) and let the accent carry the product. Swapping the accent alone is enough to make the page feel like a different world.
- Match the white to the accent's temperature. The earbuds page sits on `#F2EFEA` (warm, with hot pink); the sneaker page sits on `#F4F2F6` (cool, with violet and lime). Two off-whites a designer would not normally bother with; it is what stops the pink page and the violet page looking like the same site recoloured.
- Accent goes on the thing being sold. In the earbuds hero the accent is on the product and its glow, the headline stays serif in off-white. In the sneaker hero the accent is on the type and the outsole line, the base is the violet.
- Two accents are allowed if one is tiny: hot pink as the world, lime only on the primary button.

Builder extension (ours, untested): build a concept site with a colourway switcher that swaps the base and accent pair but keeps the layout fixed, so the client sees one system rather than three designs.

## Reading a swatch card

Method, for when a colour is on screen but too small to read: pause the video, then set `transform-origin` on the swatch region and `transform: scale(4.5)` on the video element before screenshotting. Hexes recovered this way: `#020106`, `#F2EFEA`, `#FF2E8A`, `#3F066D`, `#F4F2F6`, `#C3F53A`.

Card format worth reusing on our own pages: colour name in sentence case, a thin rule under it about a third of the card width, hex in monospace caps, all on the colour itself with the label in whichever of black or white stays legible.

Gradients by aesthetic, with sampled stops and the grain rule: `type-color/gradient-recipes-4.md`.

## How he presents a palette (reel DfSbrNrR3Gu)

Source: reel `DfSbrNrR3Gu`, 23s, posted 3 Nov 2026, studied 2026-12-27. Action column as rendered: 18,181 likes, 1,134 comments, 70 reposts, 1,215 shares. Caption: "Shoutout @niki.aroca for the format!!", tags `#tech #design #ai #uidesign #claude`.

The device, not the colours, is the useful part: each palette appears as a **swatch chip with the colour's name and its hex**, floating beside a card that shows the palette **already applied to a finished surface**, with a one-word or one-line caption naming the mood. Three that were captured:

- **Dusk Blue / Midnight Navy** over a hero reading "Done by morning." on a deep navy field with a pale sky gradient, a halftone cloud and a city skyline along the bottom. Caption: "It's calm."
- **Oxblood Red / Apricot Glow** over a red halftone portrait poster with a damask pattern behind the subject. Caption: "and apricot glow."
- **Chalk White** alone over a near-white card holding a photograph of a metal object, no colour at all. The point being that "no accent" is a palette.

The hex values on the chips were too small to read at full frame and no zoom crop was taken, so no hex is logged here. The colours are described qualitatively instead. Read `type-color/palette-recipes.md` above for sampled hexes from other reels.

**Why the format works, and how to use it.** A named colour with a hex is a specification; a colour name alone is a mood. Showing the pair on a real surface answers the question a client actually has ("what will it look like?") without a style guide. For our concept work: name every colour in the palette, print the hex beside the name, and show each palette on one finished section rather than on a row of chips. Add the one-word mood caption; it does more work than a paragraph.

The pairing rule visible in two of the three: one dark, saturated field colour plus one warm light accent, and nothing else. Chalk White is the third case, where the absence of an accent is the choice.
