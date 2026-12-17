# Dark mode is not a flipped light mode: the elevation ladder

Source: reel `Dg5UGwhymZ4` by charles.unemployed, studied 2026-12-17. 14.2s. At read time the action column read 1,390 likes, 20 comments, 15 reposts, 253 shares. The page's own `og:description` still carried 791 likes and 19 comments, an older cached figure; the rendered column is what is logged here. Caption: "is your dark mode just your light mode flipped? apple's dark mode gives anything in front, like a pop-up or a sheet, a brighter background so it looks closer. Comment DARKMODE for the prompt w/ apple's colors for each layer 🌙 IB: Dan Liu".

The reel prints no hex values on screen. The numbers below are Apple's system colour values from a published table of the HIG palette, checked the same day, not read off the video.

Expands the one line already in `interaction/ui-craft-css-rules.md` ("Dark mode: show depth with lighter surfaces, shadows barely show").

## What the reel does, beat by beat
- t=1: talking head, "Design rule in 10 seconds" across the top, and a small ring badge over his head counting 10 → 8 → 6 → 4 → 1 through the reel.
- t=4: three pill tabs, "Background", "Cards", "Pop-ups", with Background selected. Under them an iPhone showing iOS Settings in near-black. Caption: "are darkest".
- t=7: Pop-ups selected. A "Software Update / A new version of iOS is ready to install / Later | Install Now" sheet sits over Settings and is visibly lighter than the page behind it. Caption: "are the lightest".
- t=10 to t=13: a diagram of three stacked plates, the stack all dark and captioned "to the metaphorical", then the top plate in light grey with "More design" under it. The stack is the point: the same rule read as physical depth.

## The rule
In light mode the hierarchy ladder runs down in lightness: the page is white, the panel is a grey, the third level returns to white. Flipping that ladder reverses the direction, so overlays end up darker than the page they cover. That reads as a hole cut into the surface, not a layer on top of it. Shadows cannot rescue it either: on a near-black ground there is almost no light to fall off, so a shadow at the usual 0.15 to 0.25 opacity is invisible.

Apple's answer, and the rule worth taking: the base is the darkest thing on screen, and every layer in front of it gets lighter.

## The ladder, with Apple's values
| Layer | Light | Dark | Used for |
|---|---|---|---|
| Base | `#FFFFFF` | `#000000` | the page itself |
| Secondary | `#F2F2F7` | `#1C1C1E` | cards, grouped content, list cells |
| Tertiary | `#FFFFFF` | `#2C2C2E` | elements inside a secondary surface, sheets, pop-ups |

Supporting values in dark: greys `#3A3A3C`, `#48484A`, `#636366`; separators `#38383A` (opaque) and `#545458`; label `#FFFFFF`, secondary label `#EBEBF5`; the system accent is `#0A84FF` in dark against `#007AFF` in light, deliberately brighter so it holds on black.

The steps are not even, and that is the part worth copying: 0 → 28 → 44 in the red channel, so the first step is 28 and the next is 16. A step that small reads as a different plane only when the ground is near-black; as the ladder climbs, the same perceived jump needs a smaller delta.

Contrast for the pairs we would actually ship, computed with the WCAG 2.1 formula: `#FFFFFF` on `#000000` 21.0; on `#1C1C1E` 17.0; on `#2C2C2E` 13.9; `#EBEBF5` on `#1C1C1E` 14.4 and on `#2C2C2E` 11.8; `#8E8E93` on `#000000` 6.4; `#0A84FF` on `#000000` 5.8 but 4.7 on `#1C1C1E`. That last pair is the lesson: an accent chosen against the base has to be re-checked against the layer it lands on.

## Build order for a dark site
1. Set the ground first and take it low. `#000000` is the app default; a site can sit at `#0A0A0B` to `#121212` and still leave room for two lighter steps.
2. Panel or card = ground plus about 10 to 14 lightness points.
3. Overlay, sheet, modal = panel plus about half the first step.
4. Re-check every text and accent pair on the surface it actually sits on, not on the page ground.
5. Give raised surfaces a hairline (`#38383A` on black). On dark, the border does more work than the shadow.

Builder extension (ours, untested): for a warm luxury world, run the same ladder on a tinted neutral instead of a pure grey. Ground `#0C0A09`, panel `#17130F`, overlay `#221C16`, border `#3A3129`. Keep the deltas at about 10 to 14 points for the first step and half that for the second, and keep the hue constant so the layers read as one material under one light.

## Where it does not apply
- Full-bleed photography or video worlds: the image carries the depth, and a ladder of surfaces behind it does nothing.
- Pages that are one flat surface: a single ground with no panels needs no ladder, and inventing cards to show one off is the slop move.
- Do not use elevation where a divider would do. Two adjacent rows of the same kind want a hairline, not a lighter plate.

## The reel's own devices
1. **"Design rule in N seconds" with a ring countdown.** A sticker line across the top of the frame and a ring badge over the head counting 10 down to 1. It promises a bounded watch and then delivers inside it. On a page this is a section label with a count: it sets the reader's expectation of length, and short is the promise.
2. **One caption fragment per tab.** Three pills, three beats of one sentence ("are darkest", "are the lightest"). A rule with three levels should be written once and completed three times, not explained three ways.

## Checks
- Does the ground sit at least two steps below the lightest surface, and is the lightest surface the one nearest the user?
- Is any overlay darker than the page it covers?
- Was every text and accent pair re-checked on the surface it sits on?
- Do raised surfaces carry a hairline, or are they relying on a shadow that cannot be seen?
- Does the hue stay constant across the ladder, or has it drifted into a different material?
