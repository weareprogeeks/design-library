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

Rules read off these frames (Builder extension):
- The accent is the colour of the thing that carries the story, not a brand default.
- Base and type come from the same family as the product material.
- Three swatches maximum on screen. Name colours like a material (saffron gold, petrol blue, iron brown, raw clay, celadon); naming forces specificity.
- Dark worlds: glow or metallic accent with particles. Light worlds: one deep, earthy dark for type and button.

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
