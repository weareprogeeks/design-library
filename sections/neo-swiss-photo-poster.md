# Neo Swiss photo poster: plain photo to poster in one pass

Source: frames of reel Dg2lv45x6c4 (read 2026-12-14), caption "Turning a plain flower photo into a neo-Swiss poster, and it's mostly just type". Duration 15.6s, so the whole build is a handful of moves on one card. The neo Swiss traits themselves are in `type-color/graphic-styles.md`; this file is the build order and the numbers.

## What it is
A photograph is turned into a poster by keeping the photo, killing its colour, and letting type do the composition. The subject stays photographic (a flower, a product, a face), the field goes black, the headline goes white and stacked, and one piece of non-Latin type works as a shape. It reads as a poster because of the type ratio and the grid, not because of effects.

## Build order (as the reel builds it)
1. Start with the plain photograph on a tinted ground. No treatment. This is the "before" state and it is on screen for about a second.
2. Drop a black card under it, full bleed. The photo now sits on black instead of grey-blue.
3. Set the headline in white caps, stacked over three lines, top-left, flush to the left margin, tight leading. In the reel: "CULTURE CREATES CONTEXT", one or two words per line.
4. Add a small outlined box in the upper right: four lines of tiny caps in a single-line-each stack, address and coordinate style. Hairline 1px outline, no fill.
5. Add a vertical line of CJK characters as a graphic element: 文化 set vertically on the right side, sized to the headline's cap height. Type as shape, not as a word to read.
6. Grade the photo: greyscale, then inverted so the flower turns pale and the ground goes dark, then grain over the whole card. This is what makes the flower sit in the same value range as the white type.
7. The last frame is a wall of variants: a dozen posters in the same template with different headlines ("INVISIBLE PRESENCE", "FASHION WORLDS", "LAST DAYS OF HEAT", "GARY BUILT..."), the black flower poster centred. The template carries the system; the photo and the three words carry the subject.

## Mechanics
- Type ratio: the headline cap height is roughly a sixth of the card height, and the micro box is about 40 times smaller. That gap is the whole effect. If the small text grows, the poster becomes a layout.
- Alignment: one left margin for the headline, one right margin for the vertical type and the micro box. Two guides only.
- Value structure: black field, white type, mid-grey photo. Three values. No accent colour anywhere.
- The micro box is content, not decoration: it holds place, date, edition, coordinates. Filling it with real specifics is what makes the card read as a real poster rather than a template.

## Builder extension: the web version
- Card: `aspect-ratio: 3 / 4` or `4 / 5`, black field, `padding: 6% 7%`, a CSS grid with two columns (headline column about 62 percent, right rail 38 percent).
- Headline: white caps, `line-height: .92`, `letter-spacing: -.02em`, size via `clamp()` against the card width, not the viewport.
- Micro box: `border: 1px solid rgba(255,255,255,.55)`, four lines at about 9 to 10px equivalent, `text-transform: uppercase`, `letter-spacing: .14em`.
- Vertical CJK: `writing-mode: vertical-rl; text-orientation: upright;` and a real character, never a rotated Latin string.
- Grade: `filter: grayscale(1) invert(1) contrast(1.05)` on the image, with the subject shot on a light ground so the invert lands it dark. Grain as an SVG `feTurbulence` overlay at low opacity, blended with `mix-blend-mode: overlay`, never a tiled PNG.
- Keep the grade in one filter so the photo and the type stay in the same value range; if the inverted photo goes muddy, raise contrast rather than adding a second effect.

## Checks
- Squint: is the headline still the first thing, and the photo the second?
- Is there exactly one loud element? Here it is the type block; if the photo is also loud, the grade is wrong.
- Does the micro box hold real specifics rather than placeholder text?
