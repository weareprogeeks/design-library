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

## Brutalist type poster: the stacked block and the weight ladder (reel DhV7YOyx_dr)

Source: reel `DhV7YOyx_dr`, 18s, posted 24 Dec 2026, studied 2026-12-26. Action column as rendered: 2,223 likes, 3 comments, 40 reposts, 449 shares. Caption in full: "brutalism = graphic design named after raw concrete buildings, so it's blunt on purpose (ex: huge condensed type built into hard blocks, a black and white photo at harsh contrast, a loud colour). this one's a remake of alex socoloff's soft power poster, w/ the pink swapped for lime. it's a study in type weight: 強弱 = strong/weak, and the a's in the corner go from thinnest to heaviest". Credit "IB: Alex Socoloff".

This is a remake, and he says so, so read it as a worked example of a principle and build your own. What transfers is the mechanism, not the composition.

The five-step build, as numbered on screen:
1. **1/5 the photo.** A tight crop of a leopard's head at high contrast, already close to black and white, sitting as a rectangle on a plain field. It is not decorative background; it is a block with an edge.
2. **2/5 stack the title.** Two words, one per line, condensed and very heavy, filling the top right as a solid typographic mass.
3. *(not captured in the frames read: the step that interlocks photo and type)*
4. **4/5 in Japanese.** A small square block of Japanese characters (強弱, "strong / weak") dropped into the composition, with a mono caption under it and a run of tiny tick marks beside it.
5. **5/5 background and** the finish: a lime field replaces the white, the photo screens into halftone dots where it overlaps the colour, and the poster gains a caption line "A STUDY IN TYPE WEIGHT", a small "08/10", and the weight ladder.

### The two mechanics worth taking

**The stacked block.** Title words stack one per line and set as a rectangle of ink, not as a line of type. The block's edge becomes a compositional element: it butts against the photo, and the photo's edge cuts into it. Bluntness here is a property of shape, not of font choice. On the web, set the block in a grid cell with no leading slack and let the image overlap its corner by 10 to 20 percent.

**The weight ladder.** The letter `a` repeated six or seven times in a row, from hairline to black, used as a decorative rule at the foot of the poster. It is the whole concept in one device: the poster is about weight, so weight is shown as a scale. Build it with one variable font and a step list rather than several families: `font-variation-settings: 'wght' 100` through `'wght' 900` in even increments, one glyph per step, in a flex row with no gaps. It costs nothing and it reads as authorship, which is exactly the kind of detail that separates a real poster from a generated one.

Two smaller habits from the same poster: Japanese characters used as a graphic block with a translated caption underneath (so the meaning is legible to a client who does not read Japanese), and micro-marks (ticks, a fraction like 08/10) that give the print an editioned feel.

The closing frame shows the system as a four-up: the same treatment applied to TEXT WRAP, ORPHAN, LINE and ALL CAPS, each with its own loud colour (red, blue, yellow, lime) and its own halftone photo. That is the variant wall from layer 6 above, and it is the argument that the treatment is a system and not a one-off.

### Where it does not fit
Brutalism at this weight is loud by design; it fights the restraint a luxury brief usually asks for. Two usable translations: keep the stacked block and drop the loud colour to paper and one ink, or keep the weight ladder as a small detail inside an otherwise quiet page. Do not run the full treatment on a resort or restaurant concept.

### Limits
Step 3 was never on screen in the frames read (2, 4.7, 6, 10, 14, 17s), so the interlock is described from the finished poster rather than from the step. The hex of the lime was not sampled; read it as a high-chroma yellow-green. The reel names no tools or fonts.
