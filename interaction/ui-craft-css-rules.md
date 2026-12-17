# UI craft rules (CSS level)

Source: reels DfxOhZmyLXz (design rules, caption partly read), Df2jIVJxcTM (animation rules v2).

Design
- Nested rounded corners: inner radius = outer radius minus padding.
- Borders as alpha colours, e.g. rgb(0 0 0 / 0.12), not solid hex.
- Palettes in OKLCH. Gradients with "in oklch", e.g. linear-gradient(90deg in oklch, blue, orange), so the middle does not go grey.
- Icons: stroke width matches the adjacent text weight.
- Carousels: fade edges with mask: linear-gradient(90deg, transparent, black 15% 85%, transparent).
- Icon swaps: blur the outgoing icon as it fades (filter: blur(4px)).
- Dark mode: show depth with lighter surfaces, shadows barely show. The full ladder with Apple's values, contrast pairs and a warm variant is in `interaction/dark-mode-elevation.md`.
- Full-height sections: 100dvh, not 100vh (Safari).
- Product shots on white: mix-blend-mode: multiply so the white disappears.

Animation v2
- Entrances from scale 0.97 and opacity 0 (earlier list said 0.95; either, never 0).
- Press: button:active { scale: 0.97 } with transition: scale 150ms ease-out.
- Wrong password: shake the field, translateX 0, -10, 10, -6, 6, -3, 0px over 360ms, plus turn it red.
- Steppers: slide the next step in from the direction of travel, not a crossfade.
- Accordions: :root { interpolate-size: allow-keywords } so height auto animates.
- Animate transform, never top or left.
- Theme switch: .theme-switching * { transition: none !important } while the theme changes.
- Flicks and drags: on release hand off to a spring that keeps release velocity (Motion: animate(y, 0, { type: "spring", duration: 0.5, bounce: 0, velocity })), not a fixed-duration transition.
- Carousels past either end: resistance that grows with pull, then spring back.
