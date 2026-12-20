# Ten UI libraries that exist to kill AI slop

Source: reel `DhI2acER___`, 48.4s, by charles.unemployed, read 2026-12-21. Action column at read time: 2,506 likes, 25 comments, 122 reposts, 1,972 shares. Saves are not displayed on the web view, so none is recorded. Caption: "Hope this was helpful!" with the credit list below. The on-screen card reads "10 UI libraries to kill AI slop" and fills in one name at a time as he shows each one running.

Related: `craft/unslop-pipeline-5-tools.md` (the five-tool pipeline from a different reel), `immersion/animation-library-stack.md` (Lenis, GSAP, Vanta, ReactBits), `interaction/ui-craft-css-rules.md`.

## What the reel shows
- t=6: a browser design tool with a template sidebar, a poster of overlapping colour blocks and CJK type, a right panel of style controls. On-screen line: "has templates".
- t=14: a dark site with React / SwiftUI / React Native tabs and a "Tune in Studio" button, generating a picture of a raccoon on a branch. On-screen line: "is generating".
- t=24: a component called Bookshelf, a row of book spines, in a light app shell with a component tree on the left. On-screen line: "has a bunch".
- t=34: UIArc, a light editor with a node-and-arc diagram. The list at this point reads 1 MotionSites, 2 HorizonX, 3 Libraries.dev, 4 Bencho, 5 BoardUI, 6 beUI, 7 Transitions.dev, 8 UIArc, with 9 and 10 still blank.
- The list at no frame I read showed items 9 and 10. The caption credits, in order, `kobra.systems` and `evilcharts.com` straight after `uiarc.dev`, which is consistent with them being 9 and 10, but that pairing is not confirmed on screen.

## The ten, each checked on its own site the same night
Every line below comes from the library's own page, not from the reel. What each one is, what it costs where the page says, and when to reach for it.

| # | Library | What it is, in its own words | Reach for it when |
|---|---|---|---|
| 1 | MotionSites, `motionsites.ai` | "Premium AI website prompts and 3D templates": ready-made prompts you copy into a generator to produce a landing page | You want a fast starting composition and will rewrite it. Prompts, not code, so the output still needs craft work |
| 2 | HorizonX, `horizonx.so` | "UI kits, textures, shaders and mockups for vibe coders": a library of UI kits, components and Figma files to download and adapt | You need a texture or shader that reads as material rather than as a gradient |
| 3 | Libraries.dev, `libraries.dev` | "Libraries and models for next-gen UI", ready to use with agents. The page names thinking orbs, border beam, liquid metal, gooey effects and image generation, and shows "20,800,000+ installs" | You want the signature effect of the current AI-product look (orb, beam, metal) without building it from scratch. Use one, not five |
| 4 | Bencho, `bencho.dev` | "Interactive UI library for AI agents": interactive React components and micro-interactions an agent can build with, with setup for Claude, Cursor, Codex and Grok Bot | You are wiring a builder agent and want a component vocabulary it already knows |
| 5 | BoardUI, `boardui.com` | A React design system for dashboards and agentic interfaces: 105 components including 19 data charts, plus 20 Pro templates | The page is a product surface with data, not a marketing page. Charts are the reason to be here |
| 6 | beUI, `beui.dev` | Animated components for React, Next.js and React Native, built with Framer Motion and Tailwind, installed with the shadcn CLI so the source is yours. Named tiles: Split-Flap, Liquid Action Menu, Before After Slider | You need one motion-heavy component done properly and you want the source in your repo, not a dependency |
| 7 | Transitions.dev, `transitions.dev` | "UI motion for coding agents": a component builder, a library of 66 crafted transitions, and a skill for your agent | Transitions are the thing you keep getting wrong. This is the narrowest, most useful of the ten |
| 8 | UIArc, `uiarc.dev` | "The React UI library your AI agents can build with": 270 animated components and 139 blocks, via the shadcn CLI or an MCP server. Advanced charts and motion pieces sit behind Arc Pro, a paid tier | You want breadth plus a paid tier with the harder pieces. Check the licence and the paid boundary before shipping |
| 9 | Kobra Systems, `kobra.systems` | "120+ drop-in shadcn/ui components with thoughtfully engineered motion, microinteractions and accessibility out of the box". The page shows a Free tier with Input OTP, Navigation Menu, a video player with a frosted control bar, and a Carousel | You are on shadcn already and want motion and accessibility handled. Free tier is a real starting set |
| 10 | EvilCharts, `evilcharts.com` | "Animated, interactive chart components for React", built on Recharts and Apache ECharts, styled for shadcn/ui, copy-paste | Any page with data on it. Charts are where most generated sites look cheapest |

## What the reel is actually teaching
The list is the content, but the argument underneath it is worth writing down, because it applies to every build:

1. **Slop is a missing vocabulary, not a missing tool.** Every one of these is a set of named, finished components. A generated page looks generated because it has to invent its own buttons, charts and transitions at the moment of writing. A named set gives the page a hand.
2. **The good ones are copy-paste, not dependencies.** beUI, Kobra, EvilCharts and UIArc all install through the shadcn CLI or hand you the source. That matters for a concept site: the code becomes yours to restyle, and there is no library chrome to strip out.
3. **Breadth is the trap.** Ten libraries is ten design languages. A page built from four of them looks like four pages stapled together. Pick one for components, one for motion at most, and build the rest by hand.

## Using these on our concept sites
Builder extension, ours and untested:
- Most of the ten are React-first. Our showcase builds are usually plain HTML, CSS and a little JS, so the transferable part is the **spec**, not the code: open the component, note its timing, easing, stagger and state colours, and rebuild those values by hand. `motion/ui-motion-recipes-20.md` and `motion/timing-and-easing.md` already hold the numbers.
- Where a build is React, prefer the copy-paste route (shadcn CLI) over a runtime dependency, so the component can be restyled to the site's own type and palette without fighting defaults.
- Check the licence on the page before shipping anything. Paid tiers (UIArc Pro, BoardUI Pro templates) are named on their pages; the free components are the ones to study.
- One component, used once, at full quality, beats six borrowed ones. That is the anti-slop rule these libraries only work under.

## Checks
- Does the page have one component vocabulary, or a sample of several?
- Is every borrowed component restyled to the site's type and colour, or still wearing its library defaults?
- Can you name the timing and easing of the motion you kept, or did you only keep the look?
- Is the chart the cheapest-looking thing on the page? If so, it is the one to rebuild first.
