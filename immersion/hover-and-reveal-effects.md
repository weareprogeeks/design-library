# Hover and reveal effects, and liquid glass

Source: frames and captions of reel Dgk94vUR6QG ("10 website effects AI won't add unless you ASK", all 10 entries captured by 2026-12-07) and Dgfx4aiRZ6m (liquid glass, 4 variants). Principle only. His point: AI tools will not add these unless the prompt names them, so name them in briefs.

## The named effects seen
1 Galaxy hover reveal: cursor uncovers an image beneath a layer (spotlight mask follows pointer). 2 Sky tear: the page surface rips open to show another scene. 3 Heat map: a grid of dots forming type, pointer heats nearby dots (blue to red) and they ease back. 4 ASCII reveal: image resolves from ASCII characters near the cursor. 5 Eyes that follow you: elements track the pointer. 6 Video ribbon: a ribbon of video frames flows through the page. 7 Halftone hover: halftone dot pattern forms the image under the pointer, with a control panel. 8 Swimming pixel animals: small pixel-halftone creatures drift across an otherwise serious page (seen on a dark AI dashboard: dotted rabbits and turtles swimming around the chat UI on a faint grid). 9 Season swap: season pills (spring, summer, autumn, winter) swap the whole scene, headline, palette and particles at once (seen on a storybook lodging site: "Wake up to autumn" becomes "Wake up to spring", snow falls or flowers bloom). 10 Zoom into the screen: the product's own screen holds the site itself; click it and the camera flies into the screen, and picking a colour variant re-themes the entire page (seen on a retro TV product page, salmon world turning purple with the variant).

## Mechanics (Builder extension)
- Pointer spotlight: canvas or CSS mask-image radial-gradient at pointer, radius 120 to 200px, lerp 0.12 for lag. Reveal layer holds the second image. Fits Zeigarnik: part is hidden, so people keep moving.
- Dot grid heat map: canvas grid 12 to 16px, per-dot intensity rises with pointer distance falloff, decays 0.92 per frame, colour ramp from base to accent. Type drawn as a mask over the grid.
- Halftone: sample image luminance into dot radius; recompute near the pointer only for performance.
- Follow-the-pointer: rotate or translate small elements toward pointer with max 6 to 10px offset or 8 degree turn, eased.
- Seasonal toggle: crossfade plus particle system swap (snow, petals) tied to the active season. Business use: a hotel or restaurant with seasonal menus.
- Swimming pixel animals: sprite shapes drawn as dot clusters (halftone sampling of a small silhouette), 6 to 14 of them, slow drift paths with slight sine wobble, wrap at edges. Keep opacity 0.5 to 0.8 and size under 48px so they read as ambient life, not content. Fits dashboards and tools where the rest of the page is plain.
- Zoom into the screen: the hero product render carries a live or video copy of the site on its screen (an iframe scaled down, or a looping capture). Click scales the screen element to full viewport (FLIP animation or a WebGL zoom), then hands off to the real page. Variant pickers re-theme the whole page: swap CSS custom properties for background, ink and accent in one 300ms transition, so the whole world follows the chosen variant.
- Mobile: no hover. Map pointer effects to touch-drag or device tilt, or to scroll position.

## Liquid glass (reel Dgfx4aiRZ6m)
Four variants shown over full-bleed photography with giant display titles ("deep dome" on a jellyfish, "frost veil" on frost): a draggable glass lens that sits above the headline and refracts or blurs the type beneath. Commenters note the simplest one is a gaussian blur plus white borders, and the stronger ones add edge refraction (prism warp).
- Rule: the glass must have a reason (it is a lens the user moves to read or reveal). Edges bend light; interior blur alone looks cheap.
- Mechanics: backdrop-filter: blur(8-14px) saturate(1.2) with a 1px inner highlight border rgba(255,255,255,0.35), plus for real refraction an SVG feDisplacementMap on the backdrop or a WebGL shader sampling the page texture with edge distortion.
- Anti-slop caution: glass is on the trend list; use once, with a lens interaction, not as card styling everywhere.

Combine with the concept formula: giant type over a real photographed object, one interactive lens.
