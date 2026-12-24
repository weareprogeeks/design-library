# Twenty design tips, with the CSS each one is

Source: reel `DgIYTG0xNrM`, 62.3s, posted 24 Nov 2026, studied 2026-12-25. Action column as rendered: 7,111 likes, 2,375 comments, 95 reposts, 2,243 shares (the og meta said 6,020 likes and 2,169 comments, so the page had moved on since it was scraped). Caption: "20 Practical Design Tips (in under 60 seconds)" and credits: 12 of the 20 come from Dan Liu's two threads ("10 practical tips for improving your text layout" and "10 practical tips for choosing colors"), the other 8 from Emil Kowalski. He offers a Claude skill for all 20 in exchange for commenting "TIPS".

Related: `craft/polish-audit-17.md` (the audit pass, same territory from the other end), `type-color/typography-css-rules.md`, `interaction/micro-interactions.md`.

## How the reel is built (worth copying as a teaching format)
A title card, then a numbered list that fills in live in two columns (1 to 10 left, 11 to 20 right), a red LED timer counting to 60.00, one spoken subtitle line per tip, and a Before/After UI card that demonstrates the tip with the exact CSS on a chip at the bottom. Several Before cards carry a small purple `Agent` tag: his frame is that these are the mistakes an AI agent makes by default. The list filling in is the retention device; the code chip is what makes it usable rather than a vibe.

## The twenty
Chips are quoted where they were legible on screen. Where a tip showed only the card and no chip, that is said.

1. **Left-align long text.** The Before card is centred body copy with `text-align: center` struck through; the After is the same paragraph ranged left. Centred copy is fine for two lines and unreadable at six, because every line starts at a different x.
2. **Text fills about half the button.** Before, the label fills the button edge to edge. After, `.btn { padding: 10px 20px }` leaves the label occupying roughly half the width. Same words, reads deliberate instead of cramped.
3. **Keep body text regular.** `p { font-weight: 500 }`: a settings card with body copy at regular weight instead of bold. Long paragraphs at 600 or 700 read as shouting.
4. **Tint your grays blue.** `gray-100: #f4f4f5`: the near-white has a slight blue cast, not a dead neutral. Pure gray next to a saturated brand colour looks dirty; a tinted neutral belongs to the same family.
5. **Keep Delete far from Save.** The Before dialog is `Delete | Cancel | Save` sitting next to each other; the After pushes Delete away with `.delete { margin-right: ... }`. This is the one tip here that is about consequence rather than looks.
6. **Tight headline line height.** `h1 { line-height: 1.1 }`, against body copy at 1.5 or so. Display type needs the lines pulled together or the headline falls apart into separate lines.
7. **Layer your shadows.** The card is shown with a soft close shadow plus a wide faint one, not a single blurred drop. No chip on screen.
8. **Use sentence case.** The settings card reads "Email notifications", "Comments on my docs", "Weekly summary", "Save changes": sentence case throughout, not Title Case. No chip on screen.
9. **Tint text on colour.** `color: #92400e` on an amber banner ("Your trial ends in 3 days"). Near-black text on a coloured surface looks pasted; a text colour pulled from the same hue sits in the surface.
10. **Align on the baseline.** `align-items: baseline` on `$24 / month`: the big number and the small unit share a baseline, so the pair reads as one lockup instead of a tall box next to a short one.
11. **Labels, not placeholders.** The payment form keeps "Card details" as a visible label and uses placeholder text only as an example. A placeholder that disappears on focus removes the only instruction the field had.
12. **One hue per colour.** `--blue-2: hsl(222 80% 56%)`, `--blue-3: hsl(222 86% 78%)`: the bar chart is one hue at three lightnesses instead of three different blues. His on-screen note, handwritten over the card: "not a hard rule, there are exceptions if you know what you're doing".
13. **More padding on the sides.** Form fields with generous horizontal padding, so the text does not start against the border. No chip on screen.
14. **Say what buttons do.** The Before button says `Submit`; the After names the outcome. A verb that names the result beats a verb that names the action.
15. **More space above headings.** `h2 { margin-top: 24px }`: a heading gets more air above it than below, because the space above binds it to the previous block and the space below binds it to its own paragraph.
16. **Mute colours in dark mode.** `--brand: #0000FF` struck through. The Before is a dark calendar with saturated blue, green and red rows; the After desaturates the same hues. Full-strength colour on a dark ground glows and vibrates; dark mode needs the same hues at lower chroma and higher lightness.
17. **Right-align numbers.** `td.amount { text-align: left }` is the Before. Amounts in a table line up on the decimal, so the eye can compare magnitude without reading digits.
18. **Gap equals the small text's height.** `label { margin-top: 47px }` on a stat card (`12,480 / Visitors this week`): the gap between a big number and its caption equals the caption's own line height. The rule generalises: the space between a pair that belongs together should be the size of the smaller member, not an arbitrary 8px.
19. **Add a CTA to empty states.** An empty state gets a button that starts the first action, not just a message saying there is nothing here.
20. **Bigger landing page CTAs.** `cta { font-size: 20px }` on the hero's "Get started". At landing-page scale the primary button is a piece of display type, not a control sized for a form.

## What this set is actually about
Fourteen of the twenty are type, spacing or colour mechanics; the rest are copy and states. Nothing here is a new idea. The reason the reel is worth keeping is that every tip arrives as a before-and-after pair with the CSS attached, which is the form a builder can act on: the difference between a concept site that photographs well and one that survives being used is almost entirely this list.

Grouped by layer, for a pre-ship pass:
- **Type:** 1, 3, 6, 8, 10, 14, 20.
- **Colour:** 4, 9, 12, 16.
- **Spacing:** 2, 13, 15, 18.
- **Structure and states:** 5, 7, 11, 17, 19.

## Where it does not apply
Most of this is product-UI craft, and a luxury showcase site is not a settings screen. Tips 5, 11, 19 and the `Submit` half of 14 apply to the interactive parts of a concept site (contact, booking, account); tips 2, 13, 15 and 18 apply everywhere. Tips 1, 3, 6 and 10 are the ones a builder breaks most often when chasing a poster look: a display headline with loose line height and a centred paragraph is the fastest way to look like a template.

## Limits of this evidence
The reel credits Dan Liu and Emil Kowalski but does not attribute the twenty individually, so the file does not either. Six tips (7, 8, 11, 13, 14, 19) showed the card without a code chip at the times captured, so those are described from what the card does rather than from a quoted value. The chips are transcribed from video frames, which are compressed; treat the values as the shape of the fix, not as a source to cite.
