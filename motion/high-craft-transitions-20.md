# 20 high-craft transitions, and the detail that sells each

Source: reel Dg0WMxQxsHx, 4,100 likes, sampled 2026-12-12. The caption credits the inspiration to Jakub Antalik ("IB: Jakub Antalik") and asks "Which one are you adding to your site first?". The list of 20 names is the reel's own, read off its list card. The mechanics, timings and implementation notes are Builder extension unless marked as an on-screen note.

## The list (his names)

1. 3D tilt
2. Number pop-in
3. Text state swaps
4. Confetti burst
5. Gooey plus reveal
6. Icon swap
7. Success check
8. Avatar group hover
9. Card stack hover
10. Error state shake
11. Input clear with dissolve
12. Skeleton loader and reveal
13. Text reveal
14. Shimmer text
15. Organic shimmer
16. Dropdown menu morph
17. Toast open/close
18. Like button (approximate: the same row reads "Back button" earlier in the reel, so the label is animating or re-cropped)
19. Learn more hover
20. Checkbox (the reel's own crop cuts the rest of the label)

## The on-screen notes, which are the actual craft

He put one annotation on each demo. These are the parts that make the transition read as expensive rather than generic.

- Number pop-in: "Notice the staggered digits". Each digit lands on its own, about 30-40ms apart, overshoots to about 1.06 then settles. All digits landing together looks like a counter, not a change.
- Confetti burst: "Notice it landing on the button". Particles leave from the button's own centre and fall back onto it. Burst is 600-800ms, local to the control, never a full-screen explosion.
- Success check: "Notice the heavy blur". The tick draws while a blur of about 6px fades to 0, which hides the path joints. Without the blur the draw looks like a stroke animating.
- Error state shake: "Notice the smaller last shake". Three shakes, each roughly 60% of the previous amplitude, then stop. Constant-amplitude shaking reads as a broken component.
- Input clear with dissolve: "Notice the blurred cross-fade". The old value blurs out while the placeholder fades in, in place. No slide, no wipe.
- Organic shimmer: "Notice the edge glow". The glow travels the element's edge instead of a diagonal gradient sweeping the whole surface, which is what makes it look like light rather than a loading sheen.
- Toast open/close: "Notice it leaves faster than it arrives". Enter around 240ms, exit around 160ms.
- Learn more hover: "Notice the arrow opening up". The chevron rotates slightly and the gap between label and arrow widens about 4px. The label does not move; only the arrow does.

## Mechanics per item (Builder extension)

| # | Item | Trigger | Timing / implementation |
|---|---|---|---|
| 1 | 3D tilt | pointer move on a card | rotateX/Y up to 6-8deg, perspective 900-1200px, spring back 400ms; cap so text stays legible |
| 2 | Number pop-in | value change | per-digit 30-40ms stagger, scale 0.9 to 1.06 to 1, 220ms each, tabular figures so width does not jump |
| 3 | Text state swaps | copy change (e.g. "Add to cart" to "Added") | cross-fade plus 4px y-shift, 180-220ms, container width animates only if it must |
| 4 | Confetti burst | success of a small action | 12-20 particles, 1-2 colours from the accent, gravity, 600-800ms, transform-only, respect reduced motion |
| 5 | Gooey plus reveal | expanding an inline action | a plus rotates 45deg into a close while two panels split with a blur-merge at the seam; 260-320ms |
| 6 | Icon swap | hover or state change | old icon fades and scales to 0.9, new icon scales from 1.05 with a 4px blur clear, 160ms, no cross-rotation |
| 7 | Success check | form or payment success | circle draws 260ms, tick draws 200ms starting at 120ms, heavy blur clears over the draw |
| 8 | Avatar group hover | pointer over a social-proof stack | avatars fan out 6-10px with 20ms stagger, z-order raises the hovered one, name chip fades in |
| 9 | Card stack hover | pointer over stacked cards | the hovered card lifts 8-12px and rotates 0deg while the ones behind tilt 2-3deg away, 220ms |
| 10 | Error state shake | validation failure | 3 oscillations, amplitude 6px, 4px, 2.5px, 320ms total, once only per error |
| 11 | Input clear with dissolve | clearing a field | old text blurs out 200ms, placeholder fades in 160ms with 40ms delay |
| 12 | Skeleton loader and reveal | content load | skeleton pulse 1.4-1.6s ease-in-out; on arrival, real content fades in 200ms while skeleton fades 120ms, same box size |
| 13 | Text reveal | scroll into view or on mount | line-by-line mask wipe, 500-600ms, 60-80ms stagger, translateY 100% inside an overflow-hidden line box |
| 14 | Shimmer text | headline accent | background-clip: text with a moving highlight, 2.4-3s loop, low contrast; use on one phrase, never a paragraph |
| 15 | Organic shimmer | border or edge of a card | conic-gradient masked to the border, rotating 3-4s, blur 6-10px; feels like light, not a loading state |
| 16 | Dropdown menu morph | open a menu | the trigger's border radius and size morph into the panel, 200-260ms, content fades 100ms after the morph starts |
| 17 | Toast open/close | any async result | enter 240ms (slide 8px plus fade), exit 160ms, stack max 3, auto-dismiss 4-5s, pause on hover |
| 18 | Like button | toggle | fill scales 0.85 to 1.15 to 1 with 6 particles, 300ms; unlike is a plain fade, no particles |
| 19 | Learn more hover | pointer over a text link with an arrow | arrow translates 4px and rotates -8deg, label static, 180ms |
| 20 | Checkbox | check | box border morphs to fill, tick draws 160ms with a 1.06 overshoot on the box |

## Which are already in the library

Items 2, 6, 7 and 17 overlap the press, exit and icon rules in `motion/ui-motion-recipes-20.md` and `motion/timing-and-easing.md`. The new value here is the per-item note above: the stagger, the local burst, the blur that hides the draw, the shrinking amplitude.

## When to use which

- Booking or checkout: 7, 10, 12, 17. These carry trust.
- Shop or product page: 1, 8, 9, 19.
- Editorial or portfolio: 3, 13, 14, 16.
- Delight only, once per page: 4, 5, 15, 18, 20.
- Cap the delight group at two per page and keep it off the submit path. Everything else is fair game at 160-260ms.

## Checks

- Every one of these must survive `prefers-reduced-motion`: keep the state change, drop the motion.
- If the transition takes longer than the action it confirms, it is too slow. A save is 200ms, not 600ms.
- Transform and opacity only. A transition that animates layout is a jank generator.
