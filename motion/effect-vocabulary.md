# Effect vocabulary (20 named effects)

Source: reel DgYO7KYRrdQ (definitions). Mechanics columns are Builder extension unless marked. Use the name in briefs so there is no ambiguity.

| Effect | What it is | Mechanics to build it | Use when |
|---|---|---|---|
| Zoom through | Camera dives into an object and exits the other side | Scale target 1 to 12 with ease-in-out, 600 to 900ms, swap scene when target fills the frame; in Three.js move camera z through a plane with a hole or an emissive portal | Section or scene changes in an immersive site |
| Pop-in | Element bounces into view | Scale 0.9 to 1.04 to 1, opacity 0 to 1, 350ms, overshoot ease; never from scale 0 | Badges, prices, small proof points |
| Liquid transition | Liquid floods in and becomes the next scene | SVG feTurbulence + feDisplacementMap on a mask, or a WebGL noise threshold shader; 900ms | Hero to content, brand-heavy moments |
| Count-up | Number runs fast and lands on final value | 0 to N over 1.2s, ease-out so it decelerates onto N, tabular figures, fire once when in view | Stats strip |
| Particles | Tiny pieces fly out and scatter | 100 to 300 points, random velocity, fade over 1.2s; embers rise and flicker, dust drifts | Atmosphere, reveal accents |
| Mask transition | Next scene opens inside a growing shape | clip-path: circle(0) to circle(150%) or inset() wipe, 700ms ease-in-out | Chapter changes, image reveals |
| Kinetic typography | Text itself moves | Split into letters, stagger 20 to 40ms, rotateX flip or y-translate with mask overflow hidden | Hero wordmark, section titles |
| Shape morph | One shape melts into another | SVG path interpolation with matching point counts (flubber, GSAP MorphSVG) | Logo, icon states |
| Parallax | Near layers move faster than far | Layer speeds 0.1x (far) to 1.2x (near); translate only, no layout props | Any hero, vista, panorama |
| Glitch | Picture breaks for a second | 2 to 3 offset RGB slices, 80 to 150ms, once. Overuse looks cheap | Tech brands only, one use per page |
| Burst | Lines and dots shoot out as something appears | 8 to 16 radial lines, scale and fade 400ms | Confirmation, success |
| Shape transition | Shapes sweep and uncover next scene | 3 to 5 bars, stagger 60ms, 600ms | Fast cuts in reels |
| Typewriter | Letters appear one at a time | 30 to 50ms per char, blinking caret | Prompts, terminal-style products only |
| Motion trail | Moving thing leaves fading copies | 4 to 6 ghost copies, opacity 0.5 to 0.1, delayed 30ms each | Fast pans, product flights |
| Flip | Turns over like a card | rotateY 0 to 180 with backface-visibility hidden, 500ms | Menu cards, before/after |
| Liquid motion | Shapes stretch and merge like drops | Metaball SVG goo filter (blur + contrast matrix) | Buttons, blobs, cursor |
| Line draw | Line draws itself | stroke-dasharray = length, animate offset to 0, 1.2s ease-in-out | Maps, signatures, floor plans, route lines |
| Overshoot | Goes a bit past, then settles | Spring (stiffness ~300, damping ~20) or cubic-bezier(0.34,1.56,0.64,1) | Anything that should feel alive |
| Light sweep | Band of light crosses a surface | Gradient pseudo-element, skewX(-20deg), translate across 900ms once | Premium cards, gold or glass surfaces |
| Impact shake | Frame shakes when something lands | 3 to 4 oscillations, 6px decaying, 250ms | Reels only; avoid on production sites |

Pairing rule (Builder extension): one signature effect per site, two supporting, the rest invisible. A page with 8 named effects reads as a template.

## Stacking effects in layers (Source: reel DgnSFKdxbBO)

Premium sites are built from named effect layers stacked on one canvas, not one effect alone. His demos label each site's stack:

- Fashion editorial hero: grainy gradient base + prism warp on top.
- Calligraphy site ("One stroke. No undo."): oversized background text used as a shape + a 3D bend on the surface.
- Iceberg site ("Nine tenths unseen"): clouds layer + 3D parallax + god rays underwater; the scroll reveals the whole iceberg below the waterline (his caption: the scroll one took him the longest).

Builder extension: order the stack from atmosphere (gradient, grain, clouds) to structure (parallax, 3D bend) to accent (prism, god rays). Every layer must survive alone: if removing one breaks the page, the layers were load-bearing, not decorative. Two to three layers is the ceiling; past that, motion fights itself.

## Stacking effects in layers (Source: reel DgnSFKdxbBO)

Premium sites are built from named effect layers stacked on one canvas, not one effect alone. His demos label each site's stack:

- Fashion editorial hero: grainy gradient base + prism warp on top.
- Calligraphy site ("One stroke. No undo."): oversized background text as a shape + a 3D bend on the surface.
- Iceberg site ("Nine tenths unseen"): clouds layer + 3D parallax + god rays underwater; the scroll reveals the whole iceberg below the waterline (his caption: the scroll one took him the longest).

Builder extension: order the stack from atmosphere (gradient, grain, clouds) to structure (parallax, 3D bend) to accent (prism, god rays). Every layer must survive alone: if removing one breaks the page, the layers were load-bearing, not decorative. Two to three layers is the ceiling; past that, motion fights itself.
