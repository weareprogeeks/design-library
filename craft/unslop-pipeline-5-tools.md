# The unslop pipeline: five tools, and the order that matters

Source: reel `DhAOY2ytk6H` by shashwat___agarwal, studied 2026-12-17. 47.7s, 1080x1920. At read time the action column read 4,730 likes, 4,022 comments, 190 reposts, 7,122 shares. The save count is not displayed on the web view, so none is recorded. Caption: "Built a website with Claude and somehow ended up with the same purple gradient and three feature cards? 😭 Here are 5 tools I'd use to fix that 👇", then the five names one line each, then "If your site is already live, I'd start with Unslop. Pick one page and compare the before and after. Comment anything and I'll DM you all 5 links plus a quick setup guide."

Each tool was checked on its own live page the same day, so the descriptions below are the projects' own, not the reel's. The reel shows no URLs: the mapping from its five labels to these pages rests on the names and on the demo screens, and is flagged where it does not fully settle.

Companion to `craft/anti-slop.md` and `craft/ai-slop-indicators-20.md`, which say what is wrong with generated output. This file is the five moves that fix it, in the order the reel puts them, plus the look the reel's own demos are built in.

## What the reel does, beat by beat
- 0 to 6s: talking head, sticker card over the top reading "5 plugins use nahi kar rahe?" with a fan of five cards behind it. The problem is stated before any tool is named.
- 7 to 16s: item 01. Label card: a giant numeral behind the head, "Astryx" in white, "DESIGN SYSTEM" under it. Then the Astryx landing page: "Same rules." in heavy display, "META / ASTRYX THEMES" in small mono caps, the same product cards (Minimalist watch, Points 7/8, Canvas backpack, Butterfly, Add to cart), "Y2K" set at the bottom. The demo is a theme switch: one component set, a different skin.
- 17 to 21s: item 02. "HAIRLINE / FORM STUDY" over "Line animation" in heavy caps; an isometric line-drawn radio on a gridded cream ground, a halftone dot circle and a blue ellipse, an orange pointer arrow. Footer row: "FORMA / FM 01" left, "02 / SEPARATE" right in blue; script italic "Clean, aesthetic lines." underneath.
- 22 to 27s: item 03. "03 / Unslop / DESIGN AUDIT", then "FORM/A / CONCEPT SITE" over "Rebuilt." and the FORM/A radio page: "TUNE IN." in giant caps, one orange portable radio, "Radio One / Analog FM / Edition 01", a solid black "Explore" button, script italic "Real designer ki tarah". A numbered strip of steps (01 to 06 legible) runs under the page.
- 28 to 32s: "60,000+ / GitHub stars" over a star glyph. The card does not say which project the figure belongs to, so no attribution is recorded.
- 33 to 36s: item 04. "04 / HALLMARK", "50+ themes" in a high-contrast serif, "ATELIER" in spaced caps, then a perfume page ("Four scents, made in Ghent."), a strip of theme thumbnails with one selected, and "Premium design themes" in heavy sans.
- 37 to 45s: item 05. "05 / 21st.dev MCP", then the 21st.dev site: "21ST.DEV / COMMUNITY" over "In motion.", a ring of component cards in 3D, "Components & templates." in a serif and italic mix.
- 46 to 47.7s: closing card, "LINKS?" over "Comment karo." with a blue send arrow.

A five-segment progress bar sits under the label cards, one segment filling per item. That is the contents page for a list reel: the viewer always knows how many are left.

## 1. Astryx: pick a system before you pick a look
`astryx.atmeta.com`, on Meta's own domain. The page states: "An open source design system that's fully customizable and agent ready. Currently in Beta. Built on React 19+ and StyleX", with theming documented at `/docs/theme`.

What it is: a component library with a theme layer. The reel's demo (t=8 to t=16) makes the point: the same cards and the same copy under a different theme, labelled "Same rules." A theme here is a token set, not a redesign.

When to reach for it: when the page has to hold a lot of real UI (forms, tables, product cards, settings) and the risk is that the agent invents every component. A system settles spacing, states and accessibility once, and the design work moves to the theme and the composition, which is where a concept site actually differs.

What to watch: it is in Beta, React 19+ only, and it is StyleX, so it commits the build to that stack. The reel's own frame is the caution too: a Y2K theme over a neutral card grid is still a neutral card grid. A theme swap gives you a world, not a composition.

## 2. Hairline: one detail that answers the pointer
`github.com/lucasmarkes/hairline`, MIT, 5,064 stars, created 2026-10-01, homepage `hairline.lucasmarkes.com`. "Thirty-three isometric line figures that answer the pointer. For React and for anything with a DOM." No dependencies, ESM only, React 18+ an optional peer, `npm i @lucasmarkes/hairline`, a shadcn wrapper that reads the theme's tokens, figures fill the parent at 5:4, and the live page exposes an `intensity` slider. Six figures are named in the README: a tray of cards, a field of pillars, a window in layers, a dot matrix, a conveyor belt, a turntable.

What it is: SVG line drawings on an isometric grid that respond to cursor position. In the reel (t=17 to t=21) the drawing is a radio, and the reaction is small: the pointer nudges parts of the figure and a halo follows it.

When to reach for it: as the single custom detail on an otherwise quiet page. Line work on a cream ground with a hairline grid is the opposite of the gradient-and-glow default, and a small response to the pointer reads as authorship.

What to watch: one figure, one page. A whole site of line illustrations is a style, and styles date. And the pointer response must not be the only way to read the drawing: it should work as a drawing at rest.

## 3. Unslop: measure the page, then fix one page
Four projects currently carry this name, and the reel shows no URL:
- `getunslop.app`, "App Humanizer", 3 free audits, no card. Sixty documented signs across ten areas, checked "against real measured values rather than vibes", each finding naming the property, its current value and the target, written as an instruction for a coding agent. Its own page opens on this reel's exact failure: "The exact indigo-to-violet every AI builder reaches for first", and scores one app twice, 34/100 and 77/100.
- `github.com/heydamir/unslop`, a Claude Code skill from Damir Sokolovsky's Unslopping series.
- `github.com/marcosnovo/unslop-design`, numbered fixes (#1 to #72), each with its reason, a before/after first, nothing changed until approved.
- `github.com/avivgerz-hue/unslop`, a CLI, MCP server and agent skill auditing 72 rules across seven pillars.

Which one the reel means is not established. All four are the same move: an audit that returns measured defects instead of impressions.

What it is, as a technique: a scored list of specific properties, each with its current value and its target. That is what turns "make it look better" into work an agent can do and a designer can check.

When to reach for it: on a page that already exists and already looks generated. The reel's own advice: "If your site is already live, I'd start with Unslop. Pick one page and compare the before and after."

What to watch: a scorer optimises for its own list. Sixty rules that all pass is a page that has been audited, not a page with an idea. Use it after the concept exists, never as the source of the concept. A score is a proxy, not a judgement: a page can score well and still be the purple gradient.

## 4. Hallmark: deal a theme, then lint the result
`usehallmark.com`, `github.com/Nutlope/hallmark`. Installs as a skill, `npx skills add nutlope/hallmark -g`, for Claude Code, Codex and OpenCode. Its README: it "deals three themes from a catalog of fifty materials, builds the page around what the visitor came to do, and lints the result in a real browser against the test". The site shows named themes (Atelier, Furrow, Cobalt, Studio, Ribbon, Dose, Coral, Bloom) as desktop and phone pages, and a side-by-side of one prompt built bare ("26 issues") and with Hallmark ("0 issues"), the counts coming from its own linter.

The reel's demo (t=33 to t=36) is the Atelier theme: the perfume page "Four scents, made in Ghent.", a thumbnail strip of the other themes, "Premium design themes". That strip is the useful part: the same brief in several visual worlds, side by side, so the choice is a comparison rather than a guess.

When to reach for it: at the start, when the page has structure but no world. Three themes from one brief, chosen between, is a better use of an afternoon than iterating on one.

What to watch: a theme is a starting material, not the design. Fifty themes means fifty other sites can look like yours, and a catalog theme on a luxury concept site reads as a catalog theme. Take the palette, the type pairing and the spacing scale, then change the composition until the theme is not recognisable. The reel's own frame shows the tell: the Atelier page is handsome and completely generic to its category.

## 5. 21st.dev MCP: components as a menu, not a build
`21st.dev/mcp`, docs at `docs.21st.dev/mcp`. "Search 12,000+ components, install them, generate UI and publish your own work, from the terminal or any MCP client." Install is `npm i -g @21st-dev/cli`, `21st login`, then `21st search "pricing table"` and `21st add shaban/pricing`; a skill (`npx @21st-dev/cli install-skill`) teaches the agent the commands, and CI can pass `--api-key $API_KEY_21ST`.

What it is: a registry of community React components that an agent can search and install in one command.

When to reach for it: for the parts of a site that should not be hand-built (a pricing table, a command menu, a data table), so the hours go into the hero and the idea.

What to watch: the same warning as ReactBits in `immersion/animation-library-stack.md`, and stronger here because these components are popular by design. Installed as they come, they carry someone else's decisions and the page starts to look like the registry. Read the component, keep the behaviour, rewrite the surface. Check each component's own licence before it ships in client work; the registry is community-contributed, so that varies component by component.

## The order, as one build pass
1. **System** (Astryx or your own tokens) so states and spacing are settled and the agent is not inventing components.
2. **One detail** (Hairline or an equivalent) that only this site would have.
3. **Composition** before any auditing: the hero object, the one accent, the type ratio. `sections/concept-formula.md` is the input here.
4. **Style comparison** (Hallmark, or three themes made by hand) on one page, chosen between rather than iterated on.
5. **Components** (21st.dev) for the utility parts, surface rewritten.
6. **Audit last** (Unslop, or `craft/polish-audit-17.md`) on a page that already has an idea, fixing measured defects.
7. Re-run the audit after the fixes, and stop when the findings left are ones you disagree with on purpose.

The reel numbers them 1 to 5 with the audit as item 3. Putting the audit last is a Builder extension, not the reel's advice: an audit scores properties, and properties only mean something once the composition exists.

## The look the reel's demos share
The five demos come from five different projects, but they were chosen and framed so they read as one world, and that world is worth naming because it is the opposite of the failure the reel opens with.

- **Ground:** warm off-white or pale grey, never pure white. A faint hairline grid is visible on the Hairline demo (t=20), a rule grid rather than a pattern.
- **One object, centred, in one saturated colour.** The orange radio on cream, the perfume bottle on pale pink, the Y2K phone on lilac. The accent is a physical object, not a UI element.
- **Type in three voices with fixed jobs.** A heavy grotesque for the display line ("TUNE IN.", "Line animation", "Same rules."), a high-contrast serif for a wordmark or a number ("50+ themes", "Y2K"), and a monospace small-caps line for metadata.
- **Metadata set as a catalogue plate.** Small mono labels flank the artwork in a slash format with an edition number: `FORM/A`, `FORM / FM 01`, `Analog FM / Edition 01`, `02 / SEPARATE`, `META / ASTRYX THEMES`. One left, one right, one of them in the accent blue. This is the most copyable device in the reel: one row of type, and the page reads catalogued rather than generated.
- **A script italic signature line** under the artwork ("Clean, aesthetic lines.", "Real designer ki tarah"), set large, in contrast to everything above it. It reads as a caption written by a person.
- **No gradient in the hero, no glow, no glass, no three feature cards.** The depth comes from the object's shadow and the paper ground.

Build order for the plate: ground colour, grid, object, display line, mono metadata row, script line, one button in solid black.

## The engagement mechanic
4,022 comments against 4,730 likes is 85 percent, the highest comment-to-like ratio of the reels studied so far, and the caption explains it: "Comment anything and I'll DM you all 5 links plus a quick setup guide." The payload is withheld, so the comment is the entry fee, the same mechanic as `immersion/animation-library-stack.md`. Recorded to explain why tool lists travel; not a pattern for a website.

The honest limit on these numbers: likes, comments, reposts and shares are read from the action column of the web view, and saves are not displayed there, so no save figure is recorded. None of the four measures whether the tools work.

## Checks
- Does the page have a system behind it, so no component was invented on the fly?
- Is there exactly one detail a visitor could not have seen on another site?
- Was the composition chosen before any audit ran, and does the audit's score still describe a page with an idea?
- Is every installed component's surface rewritten, with its licence recorded next to it?
- Does the metadata row keep one format, one accent and one edition number, or has it grown into decoration?
- With the accent object removed, is the page still designed?
