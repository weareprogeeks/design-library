# The animation stack: four repos, and what each is actually for

Source: reel `Dej3oaeqrry` by kategari_chinmai, studied 2026-12-17. 56.2s, 1440x2560. At read time: 10.6K likes, 6,004 comments, 302 reposts, 15K shares. Caption: "Comment 'GITHUB' and I'll send you all the repos😉", followed by a keyword block naming GitHub repositories, website animations, GSAP, Lenis, Vanta.js, React Bits, 3D website effects and scroll animations. Four repos are shown, each with its own filmed-laptop segment. Facts about each repo were checked on its own GitHub page the same day, so the licence and star figures below are grounded, not taken from the reel.

Companion to `immersion/library-shortlist.md`, which lists the libraries from his earlier reels. This file is the four that make up a scroll-and-motion stack, plus the reel's own on-screen devices.

## What the reel does, beat by beat
- 0 to 14s: talking head, two-line sticker title over the top ("GitHub is your new" in heavy white with a black outline, "Website design playground" in pink underneath), and a 2x2 collage of four site screenshots floating over her torso as a contents page. Caption strip: "and tools", "a crazy developer to use".
- 15 to 25s: Lenis. GitHub file list, then the library's own site (`lenis.dev`): a black field, "WHY SMOOTH SCROLL?" in giant condensed caps, then "ENTER LENIS".
- 30 to 38s: GSAP. The repo README with `import gsap from "gsap"` and the registerPlugin block, then `gsap.com`'s showcase: the word "Choreograph" on a lavender highlight block and "animation" on a green one.
- 40 to 48s: Vanta.js. The repo README, then `vantajs.com` with the blue faceted low-poly background and the line "Animated website backgrounds in a few lines of code".
- 50 to 56s: ReactBits. `github.com/DavidHDev/react-bits` README, then `reactbits.dev` with its grid of live component previews ("Look closer", "Hello, you!").

Each segment carries the same label at mid-frame: the repo name in a serif, a descriptor in bold condensed caps underneath, centred, white with a soft shadow. That device is section 3 below.

## 1. Lenis: the scroll itself
`github.com/darkroomengineering/lenis`, MIT, 17.7k stars, homepage `lenis.dev`, created 2022.

What it is: a smooth scroll library that replaces the browser's scroll interpolation. The README calls it lightweight and performant, built for WebGL scroll syncing and parallax. Packages for vanilla, React and Vue.

When to reach for it: when scroll drives animation and the native wheel delta makes it jitter. It gives scroll-linked motion one consistent, interpolated value instead of a per-event jump, which is what makes a long scroll sequence feel composed rather than twitchy.

What to watch: it takes over wheel scrolling on desktop, so keyboard paging, `prefers-reduced-motion`, in-page anchors and find-on-page all need testing. If the site is mostly long-form reading, the native scroll is already correct and Lenis buys nothing.

## 2. GSAP: the choreography
`github.com/greensock/GSAP`, 32.3k stars, homepage `gsap.com`. The README states "100% free, including every plugin". The plugins that used to be Club-only (ScrollTrigger's siblings such as SplitText, MorphSVG, ScrollSmoother) are now in the free package.

What it is: a timeline-based animation engine. Sequences, stagger, easing, SVG path morphing, text splitting, and `ScrollTrigger` for scroll-driven timelines, plus `matchMedia` for responsive and reduced-motion variants.

When to reach for it: any sequence with more than three elements that must stay in step, and anything where scroll position has to scrub a timeline. It is the one dependency on this list that earns its weight on almost every build with motion in it.

What to watch: GSAP's licence is its own standard "no charge" licence, not MIT. Read it before shipping client work that resells the animation itself. Weight: measure at install, and import only the plugins used.

## 3. Vanta.js: one background, in a few lines
`github.com/tengbao/vanta`, MIT, 7.6k stars, homepage `vantajs.com`, created 2017. About 120kb minified and gzipped total, mostly three.js, per the README.

What it is: drop-in animated 3D backgrounds (fog, waves, net, halo, birds and others), rendered with three.js or p5.js, colour parameters exposed so the effect can take the brand palette, and mouse interaction.

When to reach for it: a hero or a full-bleed band that needs movement and has no photography to carry it, on a budget of one afternoon.

What to watch: this is the most dated-looking option of the four. At default colours the faceted blue "net" effect is the 2021 agency template, and a luxury brand reads it as stock. If it is used at all, take the geometry and throw the palette away: one hue pulled from the product, no default blue, and the effect at partial opacity behind a real subject rather than as the subject. The reel's own demo (t=45) is exactly the default look, which is the useful cautionary frame.

## 4. ReactBits: a vocabulary, not a dependency
`github.com/DavidHDev/react-bits`, licence listed as "Other", 54.4k stars, homepage `reactbits.dev`, created 2024. The README claims 220+ animated components and backgrounds, each in four flavours (JavaScript or TypeScript, styled with CSS or Tailwind), with a Pro tier and an MCP server.

What it is: copy-paste animated React components: text effects, backgrounds, cards, scroll reveals.

When to reach for it: as a reference catalogue of named effects to rebuild in our own CSS, and to find the vocabulary for a motion idea fast. It is the single best index of "what is this effect called" on the list.

What to watch: two things. The licence is not MIT and there is a paid tier, so check what is free to ship before anything goes into a client build. And shipping these components as they come is the fastest route to the sameness this library exists to avoid: a site assembled from popular components reads as assembled from popular components. Use them as a menu, build the dish.

## The stack, as one build order
1. GSAP core plus ScrollTrigger first: build the timeline and the scroll choreography against native scroll, so the page works if anything below is removed.
2. Add Lenis only if the scroll-linked motion visibly jitters, and re-test keyboard, anchors and reduced motion after adding it.
3. One background idea, maximum: Vanta at brand colours, or a custom shader, never both. It sits behind the content and never carries the page.
4. ReactBits as reference only. Name the effect you want from it, then build it with GSAP and CSS.
5. Measure the bundle after each addition. Vanta alone is about 120kb gzipped for a background.

## The reel's own devices, worth stealing
1. **The label lockup as a chapter card.** Repo name in a serif over a descriptor in bold condensed caps, centred, white with a shadow, at mid-frame (`t=15` Lenis/SMOOTHSCROLL, `t=30` GSAP/Every premium plugin free, `t=40` Vanta.js/3D animation, `t=50` Reactbits). Two type families doing two jobs: the serif says the name, the condensed caps say the claim. On a site this is a section card: the thing named in a serif, the promise under it in caps, centred in the band before the content.
2. **The filmed laptop.** The content is a screen recording, but it is shot on a real laptop at an angle with the keyboard in the foreground, screen slightly perspective-skewed. Same logic as the setupsai study: the real object is the proof. A flat screen capture proves a page exists; a filmed laptop proves someone uses it.
3. **The contents page.** Four site screenshots in a 2x2 grid in the first three seconds, before anything is explained (`t=5`). It tells the viewer what they will get, in the same shape the whole reel will deliver it.
4. **The sticker title.** Line one heavy white with a black outline, line two in a rounded italic in pink, both floating over live footage (`t=0` to `t=13`). Two type voices, one bright accent, no drop shadows on the accent line.

## The engagement mechanic
6,004 comments against 10.6K likes, and 15K shares against 10.6K likes: the list is withheld ("comment GITHUB and I'll send you the repos"), so the comment is the entry fee and the share is the gift. It works because the payload is a resource, not an opinion. Recorded here because it explains why library lists travel; it is not a pattern to put on a website.

## Checks
- Does the page still work with GSAP removed and native scroll restored?
- After adding Lenis: keyboard paging, in-page anchors, `prefers-reduced-motion`, and find-on-page all still behave?
- Is there exactly one background effect, and does it take its colour from the brand rather than its defaults?
- Could a visitor name the effect from ReactBits on our page, or does it look built for this site?
- Is the licence of every library on the page recorded next to it, with the version?
