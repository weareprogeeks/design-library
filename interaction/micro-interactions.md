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

## Taste rules from his A/B quiz (Source: reel DgagkyvxnlO, format IB: Emil Kowalski)

- Hover scale: subtle and fast wins. scale 1.02 over 150ms reads premium; scale 1.05 over 300ms reads clumsy. Same for the reverse on mouse-leave.
- Animate every state change, not just the pretty ones: when a dashboard menu opens or a card switches state, the numbers and bars inside animate too, not only the container.
- Confirmations stay next to the action: the "Added to cart" confirmation sits inside or directly under the button that caused it, not in a far-corner toast.
- Test yourself the same way: build the two variants side by side and spot the difference; if you cannot, the detail is too small to matter.

## Colour accent on interaction
Reel DgNmTzKSNAB (matcha palette) is about one accent per component. Builder extension: pick the accent from the product itself (matcha green, ember orange, gold) and let it appear only on the active state.

## Overflow menus and icon meaning (Source: reel Dgxg02jRa5X, design lore)

He tells the origin of the hamburger/overflow icon: Xerox Star, 1981, Norm Cox had about 16x16 pixels left for the "rest of the commands", so he drew the list it opens rather than a symbol for it. Xerox's own spec called those items "less frequently used, miscellaneous commands", and when a window got narrower the buttons that no longer fit went in there too.

Builder extension, the two rules that follow:
- An icon for an overflow should be a picture of what it opens, not a metaphor. Three lines for a list, a chevron for a drawer.
- Overflow absorbs what does not fit; do not shrink the controls to keep everything visible. On narrow widths move secondary actions into the menu and keep one primary action on screen, and let the same menu hold the rarely used items at every width so its contents never surprise the user.
