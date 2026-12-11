# The page as a printed poster

Source: three of his accent builds sampled 2026-12-11, one frame each: a theatre season page on bottle green (reel DfzqwB3y0vS), a gig poster page on cream paper (DgA1lE8xWcG), a ski resort page on glacier blue (DfuhfgpRQxa). The skeleton below is read off those frames. The build rules are Builder extension.

## The skeleton (nine bands, top to bottom)

1. **Brand line.** Wordmark in small letterspaced caps, top left. No logo lockup, no tagline under it.
2. **Nav row.** Four to six items in 10-11px caps with wide tracking, right aligned. On the commercial page one pill action sits at the far right of that row.
3. **Display block.** One to three words at 15-20% of the page height, sitting slightly above the vertical middle or straddling the subject. The two big words are often split: one set in the foreground colour, one knocked back or outlined.
4. **The subject.** Exactly one photographic object, cut out or masked, crossing the display block so type and object interleave. A gondola, a saxophone, a dancer mid-turn.
5. **Micro-meta strip.** Dates, times, prices in monospace caps at 9-10px, usually a row of three to five items separated by hairlines or dots.
6. **Badge.** One rotated sticker in the accent colour, 12-16% of the page width, holding a two-word promise ("SKI PASSES", "BOOK NOW").
7. **Footer meta.** Two to four rows of tiny caps: address, season line, a fake catalogue number, a print-year line.
8. **Index.** A small counter ("01 / 04") or page-position marker in the same tiny caps.
9. **One action.** A pill button, 10-11px caps, accent fill or accent outline. There is never a second competing button.

## Why it works

- The type-size ratio carries it. Everything except the display block sits between 9 and 12px, so the display block looks roughly twenty times larger than the smallest type. That gap is the poster feeling; a page with 14px body and 48px headlines has no gap.
- One object, one accent. Three colours on the card, and the accent touches at most three things: the object, the badge, one word.
- The micro-text does the luxury work. Tiny caps, hairlines and invented catalogue rows read as provenance, the way a museum label does.
- Type over object, not beside it. Overlapping the edge of the subject gives depth without 3D.

## How to build it as a real page

- Grid: 12 columns, 24-32px gutters, content max 1440px, 40-64px side padding.
- Display type: `clamp(56px, 13vw, 220px)`, line-height 0.85, letter-spacing -0.02em. Condensed grotesque for the loud version, editorial serif for the quiet version, never both in one display block.
- Meta strips: CSS grid of 2-4 columns, hairline `border-top: 1px solid currentColor` at 20% opacity, values in tabular figures, `font-size: 10px; letter-spacing: 0.12em; text-transform: uppercase`.
- Badge: `position: absolute`, `transform: rotate(-8deg)`, accent background, 10px caps centred, one line.
- Motion: the poster itself does not animate on load beyond a 600-800ms fade-and-rise of the display block; the object can drift 2-4px on pointer move. Anything more turns a poster into a banner ad.
- Mobile: keep the display type at 14-18vw, stack the meta strip under the object, collapse the nav row to wordmark plus one action. The badge shrinks to 22% width.
- Sections after the hero: start each one as a new poster with its own meta strip, so the page reads as a series of printed sheets rather than one long scroll.

## Checks

- Squint test at 10% zoom: one word, one object, one accent should still be visible.
- Delete the micro-text and the page should feel about a third cheaper. If it does not, the micro-text is decoration rather than craft.
- Count the accent appearances. More than three and it stops reading as an accent.
- Never use a real venue, resort, festival or brand name, and never reuse a real poster's copy or artwork. The skeleton and the ratio are the reusable part.

Cross-links: `sections/poster-and-paywall-craft.md` (art direction of the poster image itself), `type-color/palette-recipes.md` (temperature rule for the three colours), `sections/section-patterns.md`.
