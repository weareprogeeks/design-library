# Micro-interactions

Source: reel DgQVS1SR235 unless marked.

- Buttons: scale to 0.97 on :active.
- Hover flicker fix: move a child on hover, not the hovered element itself.
- Tap targets 44px minimum. Keep the icon small and add a ::before hit area (position absolute, inset -10px).
- Touch: wrap hover effects in @media (hover: hover) and (pointer: fine).
- Tooltips: after one opens, the next shows with no delay and no animation.
- Numbers: roll digits like an odometer instead of swapping. Use tabular-nums so width never shifts.

## Dial / picker recipe (reel DfPruJSxggG, age picker)
A whole-width drag area (Fitts), the picked number biggest on screen (hierarchy), one accent colour only on the needle (Von Restorff), numbers slide instead of swapping (object constancy), snap to whole values, slight motion blur between numbers, older rolls up and younger rolls down (natural mapping), tabular figures, animate only the digit that changed, inertia on flick, tick sound plus visual per step (multimodal), glow on hover as an affordance, skeuomorphic dial so no instructions are needed.
When to use: any single-value input on a concept site (price slider, guest count, date, party size).

## Colour accent on interaction
Reel DgNmTzKSNAB (matcha palette) is about one accent per component. Builder extension: pick the accent from the product itself (matcha green, ember orange, gold) and let it appear only on the active state.
