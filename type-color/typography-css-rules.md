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
