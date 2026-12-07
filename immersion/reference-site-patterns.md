# Patterns from his reference-site lists

Source: reels DgS-GIaSB0z ("Which one would you put on your site?", ten links) and Dgdf7OCBXHL ("10 portfolio components that hit different"). Read from frames 2026-12-07. Principles only: never rebuild any of these sites; each pattern is a mechanism to design an original from. Site attribution only where the frame clearly showed the brand.

## From the sites reel

- Scratch-off reveal (seen on the Lando Norris store): the hero portrait is covered by sticker-like patches that scratch away under the pointer to show a second image beneath. Mechanics: top layer is a canvas filled with the patch artwork; pointer drag erases with globalCompositeOperation destination-out, radius 30 to 60px; the real image sits under it. Reset on section leave. Use for product reveals and before/after moments. Strong Zeigarnik pull.
- Page as a 3D road: the whole document is tipped into perspective so sections recede like a road and scrolling travels down it. Mechanics: perspective on a wrapper, rotateX(50-70deg) on the page, scroll progress maps to translateZ or translateY inside the transformed space. Keep text readable by counter-rotating key blocks. Heavy: cap it at one section, not the whole site.
- Cursor-reactive 3D cluster (seen on Lusion): a pile of soft 3D shapes that the pointer pushes through. Mechanics: instanced meshes with a simple physics pass (verlet or spring), pointer acts as a repulsor sphere. Two brand colours on matte materials carry it.
- Particle sculpture (seen on Igloo): a bust formed from roughly 150k particles, monochrome, inside a glass dome. Mechanics: sample a model or depth map into a THREE.Points buffer, GPU-animated with curl noise, pointer orbit only. One sculpture per site; it is the hero, not a decoration.
- Pinching cards: black and white editorial cards that squeeze narrower as they pass the viewport centre while scrolling. Mechanics: scaleX driven by distance from viewport centre, min 0.7, with the inner image counter-scaled so it crops instead of squashing. Cheap and distinctive.
- Illustrated product world (seen on Mana Yerba Mate): the whole site is one flat illustration language (field, flowers, leaves); the product can tumbles across the scene and swaps variant as sections change. Mechanics: one illustration system, product render animated along an arc with rotation, variant swap crossfades the label. The world comes first; the UI sits inside it.
- Tunnel gallery: the camera flies through a cylinder whose walls are tiled with project thumbnails. Mechanics: thumbnails mapped on the inside of a cylinder or repeated ring segments, scroll drives camera z, click a wall tile to open the project. A strong work-index for a studio page.
- Liquid chrome hero: a dark, slow-flowing metallic 3D form behind a serif italic headline. Mechanics: displaced sphere with a matcap or env-metal material, vertex noise amplitude under 0.15 so it stays slow. Keep type outside the mesh so it stays crisp.
- Tilted drum carousel (seen on Outpace): work cards wrapped on a tilted 3D cylinder; scroll or drag rotates the drum. Mechanics: cards positioned by angle around a cylinder (transform: rotateY(a) translateZ(r)), drum rotateY tied to scroll with inertia, tilt 8 to 12 degrees for style. Centre card gets full opacity, edges fade.
- Console portfolio (seen on Sahir Veerancheri's site): a dense dark dashboard of small labelled panels (bio, projects, tools, ticker) instead of sections. Panels update as you scroll. Use for developer-flavoured brands; keep one accent colour and monospace labels.

## The 10 named portfolio components (Dgdf7OCBXHL)

Names from his list card: 1 dot matrix reveal, 2 liquid distortion, 3 particle morph, 4 record wall, 5 rift transition, 6 floral scramble, 7 grid collage, 8 book flip, 9 warped grid, 10 walkthrough zoom.

- Dot matrix reveal: the image resolves from a grid of dots (seen with giant grotesk type over a black and white portrait). Same family as the halftone hover in hover-and-reveal-effects.md; here it is the entrance, not the hover.
- Liquid distortion: the pointer drags and smears the hero image like wet paint ("your cursor drags"). Mechanics: WebGL displacement pass; a velocity texture follows the pointer, decaying each frame; the image samples with an offset from that texture. Cap displacement so faces stay recognisable.
- Particle morph: one particle field morphs between shapes (logo, portrait, product) as sections change. Same buffer, new target positions, eased over 1 to 1.5s.
- Record wall (seen on Slide Rule): a shelf of covers in a photographed room; hovering lifts one record out of the shelf. Mechanics: translateZ or translateY 20 to 40px, tilt 4 to 8 degrees, shadow deepens, 200ms ease-out. Turns a grid of work into a physical collection.
- Rift transition: the page splits and tears open between sections to reveal the next scene underneath (sibling of the sky tear, used as a section change, not a hover).
- Floral scramble (seen on a meadow site): decorative elements (flowers, petals) scatter away from the pointer and drift back. Mechanics: per-element repulsion within 120px of the pointer, spring return, staggered delays so the return feels alive.
- Grid collage: a strict grid of mixed media tiles (stills, video, type) with uneven spans. The discipline is the grid, not the effects.
- Book flip: a 3D page-turn moves between case studies. Mechanics: two-face card, rotateY from 0 to -180 with a slight bend (two segments), next project on the back face.
- Warped grid (seen on a dark "I design software, then I build it" site): a perspective grid floor that warps and ripples under the content. Mechanics: plane geometry with vertex displacement from scroll velocity or pointer, grid shader with faded lines.
- Walkthrough zoom: a thumbnail zooms to full screen into the case study (same mechanism as zoom into the screen in hover-and-reveal-effects.md: FLIP scale of the media element, then route change).

## Shared rules across both lists

- One signature mechanic per site. Every reference runs exactly one big idea; the rest is quiet typography and spacing.
- The mechanic matches the brand: a racing store scratches, a music portfolio uses records, a 3D studio uses particles. Pick the mechanism from the concept, never from a list of tricks.
- All of them keep body text and navigation plain and readable while the hero carries the effect.
