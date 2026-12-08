---
id: motion-promo-edit
type: principle
source: frame-sampled study of instagram.com/sunieo.ss7 (31 posts, video-editor portfolio), Dec 2026
---
# Motion promo edit: video-editor techniques that translate to web motion

A study of a video editor whose entire portfolio is short product/UI promo edits.
His captions carry nothing; the teaching is inside the edits. These are the
recurring devices, rewritten for the web. Everything below is observed
technique, not copied design. Build originals from the mechanics.

## 1. The dark UI promo world

**What:** a pure black or near-black stage where small, glowing interface
elements are the only light sources. A prompt bar, a pill button, a stream of
code, each with a colored glow or gradient border, floats in the dark and
assembles into a product story.

**When to use:** hero sections for AI, dev-tool, or premium SaaS concepts;
any site that wants to feel like the product is alive in a dark room.

**Mechanics:**
- Background: `#050507` to `#0a0a10`, never pure flat. Add a faint radial
  gradient behind the active element so the dark has depth.
- One focal glow at a time. The element being "born" carries the brightest
  accent (electric blue, violet, teal); everything else dims to 40-60%.
- Elements enter from off-center, drift, then snap into their final grid
  position with a soft overshoot (ease-out-back, 300-450 ms).
- Gradient border on the key control: a 1-2 px conic gradient
  (blue -> violet -> pink) animating around a pill, with a matching outer
  `box-shadow` glow at 30-40% opacity.
- Streaming text: reveal code or output line by line, 30-60 ms per line,
  in a monospace face, tinted to match the glow. The text itself is a light
  source.

**Web translation:** a hero where a single glowing prompt bar types a query,
then answer cards fly in and dock around it. All doable in CSS + a small
JS timeline; no video needed.

## 2. Element constellation assembly

**What:** the interface starts as a scattered cloud of small parts (buttons,
icons, pills, toggles) floating at random positions and depths, then pulls
together into the finished screen.

**When to use:** product reveals, feature-list sections, "how it comes
together" moments.

**Mechanics:**
- 8-15 small elements, each with its own float loop (translate +-6-10 px,
  3-5 s, phase-offset) so the cloud breathes before assembling.
- On trigger (scroll or time), every element lerps to its target slot.
  Stagger 40-80 ms per element, longest axis first.
- Slight scale change sells depth: scattered elements at 0.8-1.1 scale
  converge to exactly 1.0 in place.
- Keep one accent color across all floating parts so they read as one
  system even when scattered.

## 3. Morphing pill stack

**What:** a vertical column of pill shapes that grow, shrink, swap text,
and reorder, each morph driven by width/height animation rather than cuts.

**When to use:** feature selectors, plan comparisons, chat-thread mockups,
any list that should feel alive instead of static.

**Mechanics:**
- Animate `width`, `height`, and `border-radius` together, 250-400 ms,
  spring or ease-out. Never crossfade: the pill itself stretches.
- Active pill gets the fill color; inactive pills stay outlined or ghosted.
- Reorder by animating `transform: translateY()` after a DOM reorder
  (FLIP technique) so pills visibly slide past each other.

## 4. Photo-real device over atmosphere

**What:** a phone or card UI floats over a full-bleed atmospheric image
(aurora sky, sunset gradient, soft bokeh), tilted in 3D, with its mode
buttons readable. The atmosphere supplies emotion; the UI supplies function.

**When to use:** travel, wellness, music, lifestyle concepts where the
product must sit inside a mood.

**Mechanics:**
- Device tilt: `rotateY(-12deg) rotateX(6deg)` with a long soft shadow;
  on scroll or pointer move, tilt +-4 deg for parallax life.
- The atmosphere image is blurred slightly (2-4 px) or darkened 20% so the
  device's screen stays the sharpest thing in frame.
- Mode pills on the device (Muse / Video / Transcript style) are small,
  high-contrast, and switch the atmosphere behind them: the world reacts
  to the mode.

## 5. Retro-digital interludes

**What:** between polished UI beats, he cuts to raw digital texture: a
sun disc sliced by scanlines, an image resolving out of an ASCII/plus-sign
grid, light rays bursting from a point, a single spark on a gradient field.
These frames reset attention.

**When to use:** section transitions on concept sites; loading or
chapter-break moments; anywhere a site needs a pulse of texture between
polished sections.

**Mechanics:**
- Scanline slice: repeating-linear-gradient mask (2-3 px lines) over a
  simple shape, animated vertically.
- ASCII/grid resolve: render the target into a low-res grid of glyphs or
  dots, then raise per-cell fidelity toward the image (canvas). Pairs with
  the ASCII reveal already in `immersion/hover-and-reveal-effects.md`.
- Starburst rays: 6-10 rotated gradient wedges from one point, expanding
  and fading over 600-900 ms. One burst per beat, never a loop.

## 6. Stat chips and proof tags floating off the product

**What:** small glass chips (a metric, an icon, a short label) orbit the
hero product shot, each entering on its own delay and bobbing gently.

**When to use:** any "results" or "numbers" section that would otherwise be
a boring row of figures.

**Mechanics:**
- Chip: `backdrop-filter: blur(12px)`, 10-14% white fill, 1 px white
  border at 20%, 12-16 px radius.
- Enter with scale 0.6 -> 1 and 20 px rise, staggered 100-150 ms.
- Idle bob: translateY +-4 px, 4-6 s, each chip phase-offset.
- One number per chip. The number is the accent color; the label is
  secondary gray.

## 7. The serif overlay intro

**What:** his reels open on a casual selfie or plain footage with an
elegant italic/serif sentence set over it ("this is what, if you hire me
as a video editor ?"). The contrast between rough footage and refined type
is the hook.

**When to use:** concept-site intros, about sections, or any moment where
a human, unpolished asset needs to feel intentional.

**Mechanics:**
- One sentence, centered, 2 lines max, serif italic at 24-40 px, white
  with a soft shadow for legibility over busy footage.
- Hold 1.5-2 s, then let the polished world take over.
- The tension is the point: never clean up the background to match the
  type. Refinement over roughness reads as confidence.

## Session notes

- 6 of 31 reels frame-sampled: the top-liked dark AI promo (26K likes),
  an abstract retro-digital piece, a second dark AI chat promo, a
  light-mode travel-card piece, a portfolio montage, and a warm
  gradient/typography piece.
- Remaining reels follow the same two families: dark glowing UI promos and
  soft-gradient light promos. Sample more only if a new device appears.
- Source: instagram.com/sunieo.ss7. Techniques rewritten in original
  wording; no assets, layouts, or client work copied.
