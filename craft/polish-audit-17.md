# The 17 design polish tips (pre-publish audit)

Source: frames of reel Dg2mDu4Rx75 (read 2026-12-14). His on-screen list card: "17 Design Polish Tips to Give Claude (Before you publish)". The list is addressed to an AI builder, which is exactly how we should use it: hand it over as an audit before a concept site is called done. Five of the seventeen came with a before/after demo card; those are marked below. Everything in "Mechanics" and "Builder extension" is ours unless it says Source.

## The list

| # | Tip (his label) | What it actually means on a build | Demo card |
|---|---|---|---|
| 1 | Fewer alignment lines | Count the distinct left edges and centres on the page. A page reads as designed when most content snaps to 2 to 3 vertical guides; every extra edge is a line the eye has to resolve | none shown |
| 2 | Meta tags + preview image | Set title, description and an og:image that is a real composed card, not a screenshot of the hero. The link preview is the first impression in chat and social | none shown |
| 3 | 24 fps or more | Anything that moves on a canvas, in JS or in video has to run at 24 fps or above. Below that the motion reads as choppy no matter how good the easing is | "Below that, motion looks choppy": Before 10 fps, After 60 fps, same bakery menu |
| 4 | All shades the same hue | Success, warning and error tints should be pulled toward the page's own hue instead of sitting at raw pure green / red / amber | "Keep the meaning, change the shade": checkout with a green success row and a red declined row, retinted to the card's hue family |
| 5 | Buttons on one line | No button label wraps at any breakpoint. Wrapping is usually a sign the label is too long, not that the button is too narrow | none shown |
| 6 | Eased gradients | Multi-stop gradients instead of two stops. A two-stop scrim shows a hard line where it meets the image; an eased one dissolves | "Straight fades leave a hard line": image card with a linear scrim, then the same card with a soft multi-stop scrim |
| 7 | Slashed zeros in code | In any code, ID, serial or monospace block, the zero must be slashed or dotted so it cannot be read as the letter O | none shown |
| 8 | Fade overlays as a group | When chrome sits over an image (nav, scrim, caption, controls), fade the whole group as one unit. Fading each child on its own shows the seams | none shown |
| 9 | Highlights stick out | Selected, active and highlighted states must be clearly different from the resting state. A 2 percent tint is not a highlight | none shown |
| 10 | Use my design system | Give the builder the tokens, type scale and components up front so it stops inventing a new scale per section | none shown |
| 11 | Keep the focus ring | Never set outline: none. Style the ring so keyboard users can see where they are | "Keyboard users lose their place": name and email fields with tab, before no ring, after a visible ring |
| 12 | Nothing scrolls sideways | Zero horizontal overflow at every width. Test at 320 and 390 before claiming responsive | none shown |
| 13 | No thin small text | Small text must not also be light weight. Below about 14px, weight and contrast carry legibility, not letter-spacing | none shown |
| 14 | Urgency in words | A deadline or a warning carried by colour alone fails for colour-blind users and in greyscale. Say it in words as well | "Not everyone can see red": billing card with "Due Aug 9" in red, then the same card with the urgency written out |
| 15 | Full screens in svh | Use 100svh for full-height sections, not 100vh, so mobile browser chrome does not crop the composition | none shown |
| 16 | Tint shadows on colour | A shadow under a coloured surface should be a darkened version of that colour, not neutral black, or the surface looks pasted on | none shown |
| 17 | Hang the quote marks | Pull quotes and big display type: hang the opening punctuation outside the text block so the left edge stays optically true | none shown |

Demo-to-item mapping is by order of appearance in the reel, and two of the five cards sit close enough together that the pairing above is a reading, not a certainty. The labels and the card text are exact.

## How to run this as an audit
Run it after `craft/ai-slop-indicators-20.md`, not instead of it. The slop list is removals (what makes a page look generated), this list is repairs (what makes a finished page feel built). A page that passes the slop audit can still fail here: 3, 11, 12, 15 are accessibility and runtime facts, and they are the ones a builder will skip if nobody checks.

Order that works, cheapest first:
1. Facts you can measure: 12 (overflow at 320 and 390), 3 (frame rate of the moving element), 15 (svh), 11 (tab through the page and screenshot).
2. Type and colour: 1, 5, 13, 17, 4, 16.
3. Surfaces: 6, 8, 9, 14.
4. Delivery: 2, 10.

## Builder extension: the web mechanics for each
- 1: define a 12 column grid and one max-width; if an element does not land on a column edge or centre, move it.
- 2: 1200x630 og image built in the page's own type and palette; og:title under 60 characters.
- 3: for canvas or WebGL work, cap the render loop and measure; for CSS motion, keep to transform and opacity so it holds frame rate.
- 4: mix the semantic colour with the card's surface colour (about 85 percent semantic, 15 percent surface) and check the result still reads as success or error.
- 6: a scrim needs 3 to 4 stops with the mid stops weighted so the falloff is not linear; `linear-gradient(to top, rgba(0,0,0,.85) 0%, rgba(0,0,0,.55) 35%, rgba(0,0,0,.15) 70%, transparent 100%)` reads as eased where a two-stop version bands.
- 7: `font-feature-settings: "zero" 1;` on code and numeric IDs, or pick a mono with a slashed zero.
- 8: put the chrome in one wrapper and fade the wrapper's opacity, not each child.
- 9: give selected states a surface change plus a border or a weight change, not just a tint.
- 10: tokens in one file: colour roles, type scale, spacing scale, radius, shadow, motion durations. The builder reads that file before it writes a section.
- 11: `:focus-visible { outline: 2px solid var(--accent); outline-offset: 3px; }` and never a bare outline: none.
- 12: `html, body { overflow-x: clip; }` is a guard, not a fix. Find the element that overflows (usually a wide image, a rotated block, or a negative margin) and fix it.
- 13: minimum small text: 13px at 500 weight, or 14px at 400, with contrast at 4.5:1 or better.
- 14: write the deadline into the label ("Due 9 Aug, 3 days left"), and keep the colour as reinforcement.
- 15: `min-height: 100svh` for the hero, and check with the mobile browser bar both shown and hidden.
- 16: shadow colour from the surface: `box-shadow: 0 24px 48px hsl(var(--surface-h) var(--surface-s) 12% / .35)`.
- 17: `hanging-punctuation: first last;` where supported, otherwise a negative text-indent equal to the quote mark's width.

## Checks
- Does the page survive a greyscale screenshot (4, 14, 16)?
- Can you tab from the top to the footer and always see where you are (11)?
- At 320px wide, is the document scrollWidth equal to the viewport width (12)?
- Does the share card show the concept, or a cropped screenshot (2)?
