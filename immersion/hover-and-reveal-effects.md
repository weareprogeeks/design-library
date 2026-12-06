# Hover and reveal effects, and liquid glass

Source: frames and captions of reels Dgk94vUR6QG ("10 website effects AI won't add unless you ASK", read 2026-12-06, only entries 1 to 7 seen) and Dgfx4aiRZ6m (liquid glass, 4 variants). Principle only. His point: AI tools will not add these unless the prompt names them, so name them in briefs.

## The named effects seen
1 Galaxy hover reveal: cursor uncovers an image beneath a layer (spotlight mask follows pointer). 2 Sky tear: the page surface rips open to show another scene. 3 Heat map: a grid of dots forming type, pointer heats nearby dots (blue to red) and they ease back. 4 ASCII reveal: image resolves from ASCII characters near the cursor. 5 Eyes that follow you: elements track the pointer. 6 Video ribbon: a ribbon of video frames flows through the page. 7 Halftone hover: halftone dot pattern forms the image under the pointer, with a control panel. Entries 8 to 10 were not captured.
Also seen as site ideas: a seasonal scene toggle (spring, summer, autumn, winter pills switching the illustration, snow or blossoms), pixel animals.

## Mechanics (Builder extension)
- Pointer spotlight: canvas or CSS mask-image radial-gradient at pointer, radius 120 to 200px, lerp 0.12 for lag. Reveal layer holds the second image. Fits Zeigarnik: part is hidden, so people keep moving.
- Dot grid heat map: canvas grid 12 to 16px, per-dot intensity rises with pointer distance falloff, decays 0.92 per frame, colour ramp from base to accent. Type drawn as a mask over the grid.
- Halftone: sample image luminance into dot radius; recompute near the pointer only for performance.
- Follow-the-pointer: rotate or translate small elements toward pointer with max 6 to 10px offset or 8 degree turn, eased.
- Seasonal toggle: crossfade plus particle system swap (snow, petals) tied to the active season. Business use: a hotel or restaurant with seasonal menus.
- Mobile: no hover. Map pointer effects to touch-drag or device tilt, or to scroll position.

## Liquid glass (reel Dgfx4aiRZ6m)
Four variants shown over full-bleed photography with giant display titles ("deep dome" on a jellyfish, "frost veil" on frost): a draggable glass lens that sits above the headline and refracts or blurs the type beneath. Commenters note the simplest one is a gaussian blur plus white borders, and the stronger ones add edge refraction (prism warp).
- Rule: the glass must have a reason (it is a lens the user moves to read or reveal). Edges bend light; interior blur alone looks cheap.
- Mechanics: backdrop-filter: blur(8-14px) saturate(1.2) with a 1px inner highlight border rgba(255,255,255,0.35), plus for real refraction an SVG feDisplacementMap on the backdrop or a WebGL shader sampling the page texture with edge distortion.
- Anti-slop caution: glass is on the trend list; use once, with a lens interaction, not as card styling everywhere.

Combine with the concept formula: giant type over a real photographed object, one interactive lens.
