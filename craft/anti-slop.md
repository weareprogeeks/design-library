# Anti-slop

Source: reels DfSbDWhR2bi, DgS9yN3SEMA, DfXKRDQRBS_ (captions only, video content not yet transcribed).
Generic AI-looking output comes from default fonts, default colours, a hero with the biggest element being a stat, and 2 CTAs plus 4 links. Fixes:
1. Reference first, then design.
2. Pick fonts and colours deliberately.
3. Apply the laws in `psychology/laws-to-layout.md`: one hero object, one accent, fewer choices.
4. Apply the robustness rules.
5. Remove any effect you cannot name and justify.

## Added in session 2
- Stacking is the problem: one modern-UI trend alone is fine, a bunch stacked together is obvious slop (DgF9OjDxYKD).
- Default fonts and fonts on his skip list read as AI (see type-color/fonts-not-ai-looking.md). We used Fraunces before; do not repeat.
- Unslop method (DfSbDWhR2bi, DgS9yN3SEMA): reference first, choose fonts and colours yourself, apply the laws, then run the robustness rules.
- Vocabulary check: tinted neutrals, skeletons, empty states, no orphans.

## Added in session 13: the 10 unslop additions
Source: frames of reel Dg5ThLByVmU ("10 underrated tips to unslop your website", 46.7s). Where `craft/ai-slop-indicators-20.md` is a list of removals, this reel is a list of additions: small moves he puts on a plain dark dashboard hero ("Know tomorrow's output before the sun does") to make it feel designed. The list card counts 1/10 to 10/10 in the bottom-left corner of the demo.

Read labels, in order:
1. (label not fully read; his spoken line over this card is "and delete it")
2. "A border"
3. "pulsing green dots"
4. "visual hierarchy"
5. "and the spacing" (the demo shows spacing guides between blocks)
6. "elegant gradient"
7. "so it adds" (read with 6: an elegant gradient so it adds depth)
8. (not captured)
9. "Stagger"
10. "some depth", then "the product" (the last beat ends on the product itself)

Correction, session 14: those lines are not item labels on a list card, they are his auto-captions of continuous speech. The reel has a 1/10 to 10/10 counter and his narration underneath, so the words above are the tips as he says them, not a written list, and pinning each fragment to a number is approximate. Re-read in session 14 added two more fragments: over 1/10 he says "just go ahead ... and delete it" while a selection box covers the whole hero (the first move is deleting what was generated and starting over), and over 9/10 he says "everything at once" (stagger instead of animating everything at the same time). So the ten moves are: delete and rebuild, a border, pulsing status dots, visual hierarchy, the spacing, an elegant gradient for depth, the stagger, depth, and ending on the product.

### The one real tension, and how we resolve it
Indicator 10 in the slop list says pulsing green dots are slop ("drop unless real"). Tip 3 here adds them as a craft move. Both are his. The difference is whether the state behind the dot is real: a dot that pulses next to a live, changing status is information, a dot that pulses next to invented copy is decoration. Builder extension: keep the dot only if it is wired to a state that can actually change, and let it animate on the change rather than looping forever.

### How we use the additions
- A border, the spacing audit and visual hierarchy are the cheap wins on a dark dashboard or product hero: one hairline container edge, one measured spacing rhythm, one clear primary element.
- Stagger and depth are the two that make a static hero feel authored, and both already have numbers in `motion/timing-and-easing.md` and `motion/ui-motion-recipes-20.md`. Use those, not the reel's unquantified version.

## Companion: the five-tool pipeline
`craft/unslop-pipeline-5-tools.md` covers the repair pass as tools: a design system before a look, one custom detail, a style comparison on one page, a component registry for the utility parts, and a measured audit last. The build order there is ours, not the reel's.

## The artefact swap (reels Dfh2rl0Byym and DfcssAvBG7L, "Removing AI Slop" day 6 and day 4)

Source: the same daily series, studied 2026-12-25. `Dfh2rl0Byym` ("Day 6 of Removing AI Slop", 28.9s, posted 9 Nov 2026, 649 likes / 392 comments / 4 reposts / 87 shares as rendered, caption "Let me know what you want me to do next!"). `DfcssAvBG7L` ("Day 4 of Removing AI Slop", 28.0s, posted 7 Nov 2026, 8,191 likes / 4,171 comments / 131 reposts / 2,077 shares, caption "Let me know what I should unslop next 🎨"). Each reel shows the generated screen first with the line "AI gives you", then the rebuild with a small labelled chip naming the move. The series numbering is itself the device already logged in `sections/serialized-series-unit.md`: a fixed title, a day count, one screen per episode.

**Day 6, a purchase confirmation.** The generated version: a lavender-purple gradient card, confetti emoji, "🎉 Thank You For Your Purchase! 🎉", a stacked order summary in grey, a purple pill button "Continue Shopping 🛒", and a row of social icons. The rebuild: a paper-white card with a small "Ink" wordmark, a dotted rule, a boxed coupon with a perforation mark reading "A mug for a friend, on me. Order no. 052", a script signature, and one footer line. The chip names the move as "Line drawing". A later beat shows the same treatment as a letter: "Ink / Order no. 052", "Dear [name]," a short body, a signature.

**Day 4, a login.** The generated version: a pink-to-purple gradient panel, an emoji padlock, "Welcome Back! 😊", two fields, a purple "Log In" button, "Don't have an account? Sign up". The rebuild: a full-bleed photograph of a sunlit cloudscape, a frosted glass card laid over it, one glass pebble object sitting at the top of the card as the identity, "Log in to Window Seat", two quiet fields, a frosted button. The chip names the move as "Microinteraction".

### The moves, generalised (Builder extension)
1. **Name the real object the screen stands in for.** A purchase confirmation is a receipt or a letter. A login is a boarding pass, a membership card, a key. Then build that object instead of a panel.
2. **Borrow the object's own typographic hierarchy.** A receipt has mono, rules, a total and an order number. A letter has a salutation, a body and a signature. The hierarchy is the design; no decoration is needed on top of it.
3. **One physical detail proves it is that object.** A perforation, a signature, a stamp, an order number. One, not four.
4. **Delete every emoji.** Both rebuilds remove them entirely, and the before-versions are carried almost entirely by them.
5. **Delete the gradient, or replace it with light.** Day 4 keeps colour as a photograph of a sky rather than a gradient behind the card. A gradient that stands in for light is the tell.
6. **Identity comes from an object, not an icon.** The glass pebble replaces the padlock emoji; the wordmark replaces the confetti. An icon says what the screen is; an object says who made it.
7. **Change the register of the copy with the object.** "Thank you for your purchase" becomes "A mug for a friend, on me." The words move with the material.

### Where this is risky
The swap trades a familiar screen for an unfamiliar one, so the interaction has to stay where the user expects it: the button is still at the bottom of the card, the fields still stack in the same order. In both rebuilds the layout order is unchanged; only the material and the type changed. Keep that discipline and the screen stays usable.

For our luxury concepts the artefact swap is one of the strongest moves available: a booking confirmation as an engraved card, an order as a letterpress receipt, a reservation as a printed place card. It fails when the object is only a skin over a generic layout, which is why the hierarchy in move 2 has to be rebuilt and not restyled.

## His twenty repair moves, in his order (reel DfcnAJFhAa1)

Source: reel `DfcnAJFhAa1`, 39s, posted 7 Nov 2026, studied 2026-12-27. Action column as rendered: 9,219 likes, 2,042 comments, 142 reposts, 4,796 shares. Caption: "Comment 'unslop' for my unslop skill 🧹". Format: "20 Ways to Unslop AI Designs (in under 40 seconds)", numbered list filling in two columns, an LED timer, and a Before/After card per move.

This is a third list alongside `craft/ai-slop-indicators-20.md` (what is wrong) and `craft/polish-audit-17.md` (what to check). This one is the repair order, and the useful thing about it is that it is sequenced the way a person actually fixes a page: delete first, then structure, then type, then numbers, then motion.

| # | Move | What the after-card showed |
|---|---|---|
| 1 | Delete filler badges | Removed badge chips that carried no information |
| 2 | Drop redundant labels | A label repeating the heading beneath it, gone |
| 3 | Unitalicize random words | Italic emphasis removed where it carried no meaning |
| 4 | Mute only where needed | Colour pulled back on secondary elements, kept on the one that matters |
| 5 | Use a design system | One set of surfaces, radii and text styles across the card |
| 6 | Show the actual product | A real screenshot or interface instead of an illustration of one |
| 7 | Enlarge the main feature | The one thing being sold, scaled up until it leads |
| 8 | Group with spacing | Related controls pulled together, unrelated ones pushed apart |
| 9 | Make headlines specific | "Simple pricing that scales with you" in place of a vague claim |
| 10 | Emphasize the CTA | One primary button, unmistakable, the rest quiet |
| 11 | Add an accent colour | One hue used for the primary action and nothing else |
| 12 | Keep icons consistent | One icon family, one stroke weight, one size |
| 13 | Remove embellishments | Decorative flourishes deleted rather than toned down |
| 14 | Increase outer padding | More air between content and the card edge |
| 15 | Improve text contrast | Secondary grey darkened until it passes |
| 16 | Wrap headlines properly | Manual line breaks so the headline breaks where it should |
| 17 | Align by eye, not pixels | Optical alignment over mathematical alignment |
| 18 | Use tabular nums | Figures in a column lined up digit to digit (`font-variant-numeric: tabular-nums`) |
| 19 | Add loading states | A placeholder or spinner where content arrives late |
| 20 | Animate useful feedback | Motion on the change that tells the user something happened |

Four of these are the ones people skip and the ones that show: **17 (align by eye)**, **18 (tabular numbers)**, **19 (loading states)** and **16 (headline wrap)**. They are also the four that cost almost nothing on the web: `font-variant-numeric: tabular-nums`, an explicit `<br>` or a `text-wrap: balance` on the headline, a skeleton for anything fetched, and a small transform on the element that changed.

**How to use it.** Run the list top to bottom on a generated page and stop at the first move that changes something. Deleting (1 to 4) is nearly always the largest gain and is free. The last five are polish that a reviewer notices only when it is missing.

**Where it stops.** Every move here is a fix to an existing screen, so the result is a clean generic page, not an authored one. For that step the artefact swap above, or a poster-grade section from `sections/`, does the work. A page that has been through all twenty and nothing else will pass inspection and still look like everyone else's.
