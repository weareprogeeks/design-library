# The layered brutalist poster: six layers, in order

Source: reel Dg0WQMtxyRg, 16.3K likes, sampled 2026-12-12 with frames at t=0.5, 2.0, 5.1, 8.2, 11.2, 14.3 and 16.9 of a 17s reel. His own caption is the framing: "Which layer would you have stopped at?" The layer order and the on-screen words are his; the mechanics and the web translation are Builder extension.

This is the most directly buildable thing in the library: a poster (or a hero section) assembled in six passes, where each pass is a decision you can stop at. Related: `sections/poster-and-paywall-craft.md` (art direction of the poster itself), `sections/poster-page-anatomy.md` (how the poster becomes a page).

## Layer 1 - the grid, not a grid system

On screen: "the grid". A white field with black hairline cells of deliberately unequal sizes: a wide band across the top, a narrow tall column of three stacked cells on the left, one big square cell centre-right, a bottom band split roughly 2:1.

Mechanics:
- Eight to ten cells, three sizes only. Equal 12-column grids read as a website; unequal cells read as print.
- One cell is the hero (about 40-45% of the width and height). Everything else is 10-25%.
- Rules are 1px solid black at full strength, no gaps, no rounded corners. In CSS: `display:grid; gap:1px; background:#0a0a0a;` with white children, which gives perfect hairlines at any zoom.
- Build the grid empty first and look at it. If the empty grid is boring, no content will save it.

## Layer 2 - repeat one subject three times

On screen: "3 times". The same photograph placed into three different cells at three different crops: a wide environmental crop in the top band, a tight detail crop in a small cell, the hero crop in the big cell.

Mechanics:
- One subject, three crops, never three different photos. Repetition is what makes a stock photo read as an art-directed series.
- Crops that work: full frame, a detail (hands, eyes, an object), and an extreme close-up that is almost abstract.
- In CSS the same image element, `object-fit:cover` with different `object-position` and `scale`.

## Layer 3 - the giant display word across the grid

On screen: "headline". A single word set at 30-35% of the poster width per line, spanning three cells, with one letter knocked out white over the photo and the rest solid black.

Mechanics:
- The word breaks the grid: letters sit on the rules rather than inside cells. That tension is the whole brutalist move.
- Type: heavy condensed grotesque, tracking -0.03em, line-height 0.85. Two words maximum.
- One letter or word switches colour where it crosses the photograph, so type and image interlock instead of stacking.
- Size it off the poster width, not the viewport: `font-size: clamp(48px, 18vw, 200px)` on a hero, or a container-query unit if the poster is a component.

## Layer 4 - one duotone grade

On screen: "Now color grade". All three crops become a single violet duotone.

Mechanics:
- One hue for the whole piece. The grade does the colour work, so you never need to add a second or third colour to the palette.
- Violet read off the frame, approximate: shadows around #4B2A8A, highlights around #CBB8F0. Treat the hexes as a direction, not a sampled value.
- In CSS: `filter: grayscale(1) contrast(1.1)`, then a solid hue layer over it with `mix-blend-mode: color` (or `multiply` for a heavier print feel).
- The grade is the biggest single jump in perceived quality in the whole build, and it is the cheapest to do.

## Layer 5 - micro-meta blocks and one giant numeral

On screen: "is called". A top-left block of three lines of small caps ("Festival voor fotografiedag Harlingen"), a bottom-left "Editie" label with a numeral four times its size, and a bottom-right block of four lines (dates, hours, address, price) separated by hairlines.

Mechanics:
- Sizes: meta text 8-10px equivalent, tracking 0.08em, uppercase, with hairline rules above and between blocks.
- One numeral at 3-4x the meta size, aligned to the baseline of its label, filling its cell edge to edge.
- Real information only. Invented catalogue numbers are fine on a poster; on a real site the equivalent is the actual date, price, address, and one index ("01 / 04").
- Do not skip this layer. It is what separates a poster from a wallpaper: the micro-text is the credibility.

## Layer 6 - the variants wall

On screen at 16.9s: fourteen smaller variants of the same poster surround the chosen one, which sits centred and larger.

Mechanics:
- Generate 10-20 variants changing only the grid proportions and the crop. Keep type, grade and meta blocks fixed, so the comparison is honest.
- Pick by squint test: the winner is the one whose shape reads at thumbnail size.
- This is a selection step, not a design step. It is the cheapest way to raise the floor of a concept site.

## The stop rule

His question is the useful part. Layers 1-3 are structure, layer 4 is mood, layer 5 is credibility, layer 6 is selection.

- Stop after 3 if the piece must stay quiet and typographic.
- Never stop before 5 if the piece has to sell something. Without meta text it reads as a mood board.
- Layer 4 is the optional luxury. Skipping it gives you a black and white piece, which is a valid and often better answer.
- Layer 6 is never skipped when you are picking between options for a client.

## Building it as a web hero

- Reveal the layers in this order on load or on scroll, 2s total: grid rules draw (400ms) -> photos fade in 200ms staggered -> type mask-wipes 500ms -> grade cross-fades 600ms -> meta fades 300ms. Scrub the same sequence on scroll if the section is tall.
- Under `prefers-reduced-motion`, show the finished poster and drop the sequence.
- Keep the poster to one viewport on mobile: stack meta blocks under the hero cell, drop the display type to 16-20vw, keep the hairlines.

## Checks

- Squint test: the shape of the cells must be recognisable at 10% zoom.
- Count colours: field, ink, one grade. A fourth colour means the grade is not doing its job.
- Read the micro-text out loud: if it says nothing real, the layer is decoration.
- Never reuse a real festival, venue or event name, and never lift the original poster's copy or image. The layer order and the ratios are the reusable part.
