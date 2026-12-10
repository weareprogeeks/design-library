# Twenty UI motion recipes

Source: reel DfXKRDQRBS_ ("20 Ways to Make Beautiful AI Animations", about 55s). The on-screen list card was read at 53s; before/after panels were read at 9s, 39s, 42s and 44s. Same author as DgQVS1SR235 (see `timing-and-easing.md`), which covers items 1, 9 and 15 in prose; the other seventeen are new, and this file keeps the exact numbers he puts on screen.

Use it as a checklist, not a menu: a premium site needs maybe six of these, applied consistently. Numbers are milliseconds unless said otherwise.

## Timing numbers

1. **Entrances ease out, never in.** Before/after pair at 9s: `ease-in 250ms` against `ease-out 250ms` on the same dropdown. Ease-in makes the element look like it hesitates at the moment it should be arriving. `transition: transform 250ms cubic-bezier(0.16, 1, 0.3, 1)`.
2. **Dropdowns and menus land in 150-250ms.** Panel pair at 51s: `600ms` against `200ms`. A menu is a small object answering a small question; anything over 250ms reads as lag. 200ms is the safe default, 150ms for anything the user opens repeatedly.
3. **Stagger list rows 30ms apart.** Enough to read as a wave, short enough that the last row still lands inside 300ms for a six-row list. Do not stagger more than about eight items; beyond that the tail feels broken.
9. **Movement across the page is ease-in-out.** `cubic-bezier(0.65, 0, 0.35, 1)`. Ease-out on a long move front-loads the speed and makes the object look thrown.
10. **Popovers start at 0.95, not 0.9 or 0.** Scale from 0.95 plus opacity 0, with `transform-origin` on the trigger. Anything smaller reads as a zoom, not a pop.
15. **Exits run about 20% shorter than entrances.** Panel at 39s: `250ms in / 250ms out` against `250ms in / 200ms out`. Leaving should feel decided; the eye has already moved on.
16. **Overlap the old and new state.** Panel at 42s: `out, blank beat, in` against `enter and exit overlapping`. A toast swapping its message should crossfade rather than empty itself first. If the two states differ in height, animate the container height on the same curve so nothing jumps.

## Press and touch

4. **Press feedback is a 0.97 scale over 150ms.** Panel at 9s: "no press feedback" against `scale(0.97), 150ms` on a Save changes button. Small, fast, and it releases back. Scale 0.9 looks like a rubber toy.
5. **Stretch a moving knob about 12% along its axis.** The handle elongates in the direction it travels and relaxes when it stops. This is the squash-and-stretch principle applied at UI scale; keep it under 15% or it turns cartoonish.
8. **Pulse to confirm success.** One 1.0 to 1.04 to 1.0 cycle over about 300ms on the control that just succeeded, in addition to any colour change. On a dark luxury page use a light ring rather than a colour swap.
14. **Do not tween while the pointer is held down.** Freeze the animation the moment a drag starts and resume after release. Tweening under a held pointer is what makes draggable sliders and knobs feel like they are fighting the hand.

## Things that move

6. **Stagger as details settle.** When a card expands, the body copy, the meta row and the buttons arrive 30-40ms apart rather than all at once. Same stagger number as list rows, different object.
7. **Objects travel on arcs.** A flying product, a card returning to its stack, a plate moving to the guest: curve the path, and add scale and shadow at the peak so it reads as height. (Same rule as `timing-and-easing.md`; kept here because it is one of the twenty.)
11. **Enter from the trigger.** A menu, sheet or tooltip grows out of the control that opened it: same origin point, same corner radius family.
12. **End at the trigger.** On close it returns to that same point. Enter from one edge and exit to another and the object reads as a different object.
13. **No bounce on everyday UI.** Overshoot belongs to playful, occasional moments. A bounce on a menu that opens fifty times a day becomes an irritation by the third open.
19. **Rubber band past the bounds.** Overscroll or drag past the end gives diminishing resistance (about 0.3 of the pointer delta) and springs back on release. Use for horizontal galleries and image strips where the content clearly continues.

## Swaps and reveals

17. **Mask, do not fade.** Panel at 44s: `fade content / crossfade text` against `clip content / mask text` on a segmented control. A `clip-path` inset that slides, or a wrapper with `overflow: hidden` and a translating child, keeps the type crisp and gives the eye a direction. Crossfading two paragraphs of different length produces a moment where neither is legible.
18. **Crossfade icons with a small scale and blur.** Panel at 47s: `hard icon replacement` against `scale + opacity + blur`. About 150ms, scale 0.8 to 1, blur 4px to 0. This is the one place where a tiny blur is right: two crisp glyphs swapping in the same box otherwise flicker.
20. **Reuse the same layout between states.** Tabs, steps and product variants should move content inside a fixed frame rather than re-flowing the page. The frame stays, only the inside changes. Cheapest way to look expensive.

## How to use this on a concept site

- Pick the entrance curve once (item 1) and use it for every reveal on the page, including the hero and every section. Consistency is what reads as craft; the individual numbers are secondary.
- Reserve the theatrical items for one moment: 7 (arcs), 8 (pulse), 19 (rubber band). Everything else stays quiet.
- Audit the build against items 13, 14, 15 and 20 last; those are the four that separate a designer's site from a template.

Builder extension (ours, untested):
- For a scroll-driven luxury page, treat each section entrance as an item-1 entrance at 600-800ms with the same curve, then keep every in-section interaction at 150-250ms. Two time scales, one curve.
- Product colour switchers on a concept site should follow item 20: fixed frame, mask reveal of the new colourway (item 17), and a 0.97 press on the swatch (item 4).
