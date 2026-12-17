# Typography CSS rules

Source: reel Dfzq7tSSEER (typography rules, caption partly read) and Dfh24cUh4KF (terms). Copy the mechanic, not anyone's page.

- Tabs: reserve the bold width so selection does not shift layout. .tab inline-grid; stack a hidden bold copy: .tab::after { content: attr(data-text); font-weight: 700; visibility: hidden } with both in grid-area 1 / 1.
- Labels and buttons: text-box-trim: trim-both; text-box-edge: cap alphabetic, so text is truly centred.
- Links: text-underline-offset: 0.2em so underlines clear g and y.
- Superscripts: sup { line-height: 0; position: relative; vertical-align: baseline; top: -0.5em }.
- Headlines: font-size: clamp(2rem, 1rem + 5vw, 4rem), not breakpoint jumps.
- Acronyms: font-variant-caps: all-small-caps.
- Curly quotes and apostrophes always.
- File names: truncate in the middle so the extension stays: .name { overflow:hidden; text-overflow:ellipsis; white-space:nowrap } .ext { flex-shrink:0 }.
- Narrow columns: hyphens: auto with lang set on html.
- Card titles: clamp to 2 lines with -webkit-line-clamp: 2.
- Numbers: tabular figures (DfPruJSxggG).
- Orphans: avoid a paragraph's lone last line stranded on the next column or page (Dfh24cUh4KF). Builder extension: text-wrap: balance on headings, pretty on paragraphs.

## Orphan and widow control, with the CSS
Source: reel `Dg-fQmuSorK` by charles.unemployed, 22.7s, 15 Dec 2026. At read time 2,422 likes, 18 comments, 26 reposts, 647 shares. Caption: "once you notice one word sitting alone at the end of a headline, you'll see it everywhere ... on a slide or a post, just move a word down yourself. on a site the lines change w/ every screen size, so let text wrap do it for you (it's in figma's type settings now too) ... Comment TEXTWRAP and I'll send you both settings + the CSS 📝 IB: @joshpuckett".

What the frames show:
- t=3: three poster cards in hand, the lone word boxed in red on each ("What I eat / on a busy / **day**", "Goals for / **June**", "Plants that are hard to / **kill**").
- t=9: a cream site block, the headline's last word boxed ("Our rye loaves / return after the oven / **repair**") and the body's last word boxed ("...behind the **counter.**").
- t=16: a Figma-style panel headed "Text wrap" with two rows, "Headline: Auto" and "Paragraph: Pretty".

The rule: a headline that ends on one short word looks unbalanced, and on the web you cannot fix it by hand because the line breaks change with every width. Let the browser do it.

The CSS, checked on MDN the same day:
- `text-wrap: balance` on headings. Balances characters per line. Computationally bounded, so it applies only to short blocks: about six lines in Chromium, ten in Firefox. Headings only, never body copy.
- `text-wrap: pretty` on paragraphs. Same wrapping as normal but a slower algorithm that avoids a bad last line.
- Both are baseline and widely available across browsers since March 2024.

Figma now exposes a text-wrap control in its type settings; the reel's frame shows a two-row panel. Whether its labels map exactly to the CSS values is not established from the frame.

Check: at 320, 768 and 1440 wide, does any headline end on a single short word, and has balancing pushed a two-line heading to three?
