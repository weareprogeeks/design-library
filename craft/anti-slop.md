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
