# The 20 AI design trends, and the taste test for each

Source: reel DfaBWoQB1Hk, posted 2026-11-07 and read 2026-12-16 (2,921 likes). On-screen card: "20 AI Design Trends (in under 30 seconds)" with a live counter running beside him. His own caption: "Honestly i do like most of these trends". In his pinned comment he answers the obvious objection: "Design trend != immediate slop. You can still use the techniques tastefully!!" That is the whole point of this file.

This list and `craft/ai-slop-indicators-20.md` name many of the same things. The slop list is a removals audit; this is the vocabulary, plus the test that decides which side a use falls on. The test is the same for all twenty: does the treatment carry meaning that only this brand could have, or is it a default applied to any page?

## The list
Read off the card as it fills. Nineteen of twenty names are legible; item 19 stayed blank on every frame captured.

| # | Trend | What it is | Craft when | Slop when |
|---|---|---|---|---|
| 1 | Dithering | Dot or halftone pattern, usually on an image or a big shape | It serves a print, lo-fi or material concept, and the dot size is chosen | It is the default texture on every surface |
| 2 | ASCII over video | Video with a character-grid or glyph overlay | The subject is technical, archival or data, and the grid responds to the footage | It is decoration over an unrelated clip |
| 3 | Infinite canvases | A pannable, zoomable board as the page itself | The product really is a canvas, or the page is a map of the work | A marketing page with nothing to pan |
| 4 | Disco logos | Chrome or metallic shimmer moving across a wordmark | Nightlife, music, a brand whose promise is a night out | Every logo gets a shine sweep |
| 5 | Renaissance branding | Classical painting, collage or engraving in the brand world | Heritage, or deliberate irony with a specific reference | A texture grab: any old painting behind any headline |
| 6 | Monet backgrounds | Impressionist painting used as the field behind type | The brand's world is art, garden, water or light, and the type is chosen for it | A random painting behind a headline with no relation to it |
| 7 | Dark gradient heroes | Dark page with a gradient glow behind the hero | Light has a source and a direction (a lamp, a horizon, an ember) | A blurry purple glow that means nothing |
| 8 | Pixel loaders | 8-bit or pixel-grid loading animation | Playful, dev-tool or game-adjacent products, kept short | The default spinner, replaced for novelty |
| 9 | Instrument Serif | One free serif that became the AI default | Never as a default: if it is used, the rest of the type system has to earn it | It is the font because it was the first result |
| 10 | One italic word | A single italic word inside a headline | The italic marks a real contrast: a quoted word, a name, a change of voice | Automatic emphasis on the product name |
| 11 | Grain backgrounds | Film grain or noise over a flat field | Low opacity, in a photographic or print world, to stop flat colour looking synthetic | Noise added to everything for "texture" |
| 12 | All caps eyebrows | Small caps label above a section heading | Once per page, when it genuinely labels the section | Above every heading as a rhythm |
| 13 | Pulsing live dots | A small dot that pulses next to a status | Wired to state that can actually change, and it animates on the change | Looping forever next to invented copy |
| 14 | Sparkle icons | The four-point AI sparkle glyph | Almost never: only if the product's own iconography is built on it | The default "AI feature" marker |
| 15 | Liquid Glass | Frosted, translucent panels with a lit edge | Over real depth, so the blur shows something worth blurring | Glass panels stacked on flat colour |
| 16 | Three icon cards | Three equal feature cards with an icon each | The three items are genuinely parallel and equal in weight | The default feature row, with filler subtitles |
| 17 | Decorative flowcharts | Node and connector diagrams used as ornament | The diagram maps the actual product or process | Abstract lines and dots that explain nothing |
| 18 | Shuffle marquees | Scrolling bands of text or logos | Slow, as texture, or as a real ticker carrying real items | Filler between sections |
| 19 | (name not legible in any captured frame) | - | - | - |
| 20 | Pretext text wrapping | Multi-column text wrapping around shapes or orbs | Editorial layouts where the wrap is part of the composition and still readable | Dense text used as texture, unreadable by design |

## Demos captured
Six of the twenty had a demo card on screen when sampled:
- 1 Dithering: a black poster reading "OPEN STUDIO" over a dithered globe, small caps line underneath.
- 6 Monet backgrounds: a serif headline "Make room for possibility." set over a Monet water-lilies field, with a small pill button.
- 9 Instrument Serif: a type specimen card, "THE TYPE FACE YOU'VE SEEN EVERYWHERE" in small caps, "Instrument Serif" in the face itself with the second word in italic red, then a full alphabet line.
- 13 Pulsing live dots: three pills stacked, "Available for work", "All systems operational", "Live now", each with a green dot.
- 16 Three icon cards: "Automate / Integrate / Scale" with gradient icons and one-line subtitles.
- 20 Pretext text wrapping: a black editorial poster, "THE FUTURE OF TEXT LAYOUT IS NOT CSS", multi-column body text wrapping around soft coloured orbs.

## How we use it
1. Name the trend out loud before using it. If we cannot say which of the twenty we are using and why, it is slop by default.
2. Write the "craft when" column's condition into the build as a constraint (for example: light needs a source; the dot needs real state; the wrap needs readable copy).
3. Never let a trend be the concept. The concept comes from the object and the metaphor; the trend is how it is dressed.
4. Where a trend appears in `craft/ai-slop-indicators-20.md` as a removal, the two files agree: those are the ones where the default use is so common that craft is the exception, not the rule.
