# Timing and easing

All items Source: reel DgQVS1SR235 (20 animation rules) unless marked.

- Speed: UI animation under 300ms. A 180ms select feels faster than a 400ms one. Cinematic scroll scenes are the exception, they are driven by scroll not by time.
- Entrances: start at scale 0.95 and opacity 0, never scale 0.
- Easing by role: things entering or leaving use ease-out (never ease-in). Things moving across the screen use ease-in-out.
- Custom curves beat built-ins. Starting curve: cubic-bezier(0.645, 0.045, 0.355, 1). Builder extension: expo-out cubic-bezier(0.16, 1, 0.3, 1) for big reveals.
- Crossfades that feel off: add 2px of filter blur during the fade.
- Groups: stagger children (about 0.07s each) instead of animating the block as one.
- Swapping one element for another: let the new one take its place immediately (AnimatePresence mode "popLayout" in Motion).
- Travel on arcs, not straight lines. At the arc peak scale to 1.3 and grow the shadow (sells height). Use for flying a product or card to a cart or a plate to the guest.
- Shaky animation: will-change: transform on the animated element to keep it on the GPU.
- Popovers and menus: transform-origin set to the trigger button.
- Keyboard-driven movement (arrow keys): no animation. Things used all day: no hover animation.
- Builder extension: pace a flythrough in beats (settle, cruise, vista, close) with a slow ease at each beat boundary so the camera breathes.
