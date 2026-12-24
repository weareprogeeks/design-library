# 22 surface treatments that stop a page reading flat

Source: reel `DffEWqKhKWo`, 26.4s, posted 8 Nov 2026, studied 2026-12-25. Action column as rendered: 39.2K likes, 53 comments, 192 reposts, 4,622 shares (the og meta said 6,053 likes and 24 comments, stale against the rendered column). Caption: "Let me know what I should do next! 🙂", tags `#uidesign #webdesign #entrepreneurship`. Format: the same device as the other teaching reels, a numbered list filling in two columns, an LED timer, and a card mockup held up per entry.

## The idea

Flatness is the default failure of a generated page. A page built from a flat fill, a gradient and a shadow has no surface, so nothing on it looks like it sits on anything. The fix that costs the least and changes the most is one background layer that carries a real material property: a paper tooth, a fibre, a screen, a lens, a process. This reel is a menu of twenty-two of those.

One rule keeps a menu like this from becoming noise: **pick one material and let it be the only one.** A page with felt and halftone and lens distortion reads as a collage of effects. A page with paper and nothing else reads as printed.

## The twenty-two, as named

Names are transcribed from the list at 24.86s. The reel shows one card mockup per entry; the "what it is" column is our reading of the name and of the mockups that were legible, and the build note is a Builder extension, not something the reel shows. The reel demonstrates looks, not code.

| # | Name | What it looked like / what the name means | How to build it (Builder extension) |
|---|---|---|---|
| 1 | Felt texture | A soft fibre tooth under the content, like a noticeboard | A scanned felt swatch or a fine noise image tiled at low opacity, multiply blend |
| 2 | Fluted glass | Ribbed glass over the whole card, the rib as lens | See `immersion/fluted-glass.md`, which has the measured build |
| 3 | Thermal gradients | Heat-map blobs, magenta-violet-orange, soft-edged, over a dark field | Two or three large blurred radial gradients plus a slight turbulence mask |
| 4 | Water ripples | Caustic light bands moving under a surface | An animated SVG turbulence displacement, or a looped caustic clip |
| 5 | Speckled graphite | Grey pencil grain, directional | A noise image with a slight directional blur, greyscale, low contrast |
| 6 | Single-hue landscapes | A photograph reduced to one colour family, so it reads as a field not a photo | Duotone the image into one hue plus paper, then blur or scale it up |
| 7 | Blueprint grids | Fine cyan-white grid lines on a deep blue, drawing-sheet feel | `repeating-linear-gradient` at 1px on a 8 to 24px pitch, plus a heavier line every 5th |
| 8 | Halftone | The photo screened into dots | See `type-color/print-simulation.md` for the screen and the sizing test |
| 9 | Grainy gradients | A gradient with visible film grain, the AI-look antidote | Gradient plus a tiled noise layer at 4 to 8 percent opacity, overlay blend |
| 10 | Grass texture | Dense green blades as a field, macro | A macro photograph, scaled and darkened so it reads as texture not subject |
| 11 | Dithered images | A photo reduced to two tones in a dot pattern, 1-bit look | Canvas or a pre-baked image; CSS cannot dither |
| 12 | Paper texture | Paper tooth and slight warm tint | A paper scan at multiply, or an SVG fractal-noise filter at very low opacity |
| 13 | Contour lines | Topographic lines, even spacing, one colour | SVG paths or a repeating radial gradient with alternating stops |
| 14 | Cloudy sky | A sky photograph as the field, horizon low | One photograph, desaturated, plus a scrim so type still passes contrast |
| 15 | Pixel mosaics | Content rendered as a grid of large pixels | CSS `image-rendering: pixelated` on a downscaled image, or a canvas pass |
| 16 | Lens distortion | The edges of the layout bending, like a wide lens | SVG `feDisplacementMap` at the frame edges, or a curved mask |
| 17 | Striped gradients | A gradient whose stops are stripes, so it bands on purpose | `repeating-linear-gradient` with hard stops over a base gradient |
| 18 | Square dot grids | Even dot field, square dots, like graph paper pressed | `radial-gradient` or `repeating-linear-gradient` on a 12 to 20px pitch |
| 19 | Blurred photos | A photograph blurred past recognition, used as colour | The photo at 40 to 80px blur, scaled up so no edge shows |
| 20 | Iridescent shapes | Soft chrome-holographic blobs | Layered conic gradients with blur, or a pre-rendered holographic image |
| 21 | Impressionist paintings | A painting as the field, brush marks visible | A public-domain painting, darkened and cropped; check the licence |
| 22 | ASCII and pixels | Text characters or pixel glyphs forming the field | A canvas pass that maps luminance to characters, pre-rendered to an image |

## Which of these belong in a luxury concept (Builder extension)

The reel treats all twenty-two as equally usable, which they are not for our work.

- **Use freely:** paper texture (12), contour lines (13), single-hue landscapes (6), grainy gradients (9), cloudy sky (14), fluted glass (2). These read as material and restraint.
- **Use with a reason:** thermal gradients (3), lens distortion (16), iridescent shapes (20), blurred photos (19). Each is a strong claim; one per page, and only when the brand is already modern.
- **Avoid for luxury, fine for a music or streetwear concept:** pixel mosaics (15), ASCII (22), dithered images (11), grass texture (10), felt (1). They are charming and they read as casual.

## The build rule

Every one of these is a background layer, not a decoration on the content. Set it on a fixed or sticky layer behind the content, give the content a scrim or a solid card so contrast still passes, and check the text contrast after the texture is applied rather than before. A texture that drops body text below 4.5:1 is a regression, not a treatment.

Performance: CSS-only treatments (7, 13, 17, 18) cost nothing. Image layers (1, 5, 10, 12, 14, 21) need one optimised asset each, ideally under 200KB and tiled. Canvas passes (8, 11, 15, 22) should be baked at build time into an image, not run per frame.

## Limits of this entry

- The list is twenty-two names, read off the screen at 24.86s; no name is inferred.
- Legible example mockups were captured for about nine of them (thermal gradients, blueprint grids, halftone, square dot grids, impressionist, single-hue, striped, dithered, paper). For the rest only the name was visible, so "what it looked like" is a reading of the name, and this file says so rather than inventing detail.
- The reel names no tools and shows no code. Every "how to build it" line above is ours and untested.
