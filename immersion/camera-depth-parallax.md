# Camera, depth, parallax, panorama

Source for names: reel DgYO7KYRrdQ. Source for parallax rule: near layers move faster than far. Everything else Builder extension, proven on our own concept builds unless marked untested.

## Camera moves (WebGL / Three.js)
- Dolly: camera translates along a line while content planes sit at alternating x offsets and varied z. Scroll progress p maps to position. Ease with lerp 0.08 per frame so scroll feels weighted.
- Skim then cruise: start low and slow, settle to cruising height (proven on a flight concept).
- Bank: roll the camera slightly from lateral velocity (about 2 to 4 degrees). Sells flight.
- Rise to panorama: lift camera y and widen FOV for one beat to reveal a wide plane (a plane 22 units wide read as panorama in one build). Return to the path.
- Zoom through: finish a section by flying into a bright or dark portal, start the next from the other side (untested).
- Debug hook: expose a function that sets progress p so captures and QA are deterministic.

## Parallax
- Layers at 0.1x, 0.4x, 0.8x, 1.2x speed. Translate only. Foreground blur 2 to 4px sells depth (untested).
- Vista hero image tracking at 0.12x scroll speed (proven).
- On mobile reduce to 2 layers.

## Panorama
- Use a plane at least 3x the viewport aspect, move horizontally while the camera rises. Horizon line locked at the golden third. Caption small, never over the focal point.

## Particles for atmosphere
- 150 to 300 points, size 1 to 3px, additive blending, flicker via sine on opacity. Embers rise, dust drifts. Never over text.

## Rule
Text must not block the view (user rule). Captions sit in the bottom third on a scrim.
