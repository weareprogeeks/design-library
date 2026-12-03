# Robustness rules (the unseen quality)

Source: reel DgQVFa-RMeZ (10 rules). These separate a premium build from a pretty mock.

1. Submit buttons: disable while the request runs and change the label, so a double click cannot send twice.
2. Hit areas: 44px via pseudo-element (see micro-interactions).
3. Dark mode: set theme in a blocking script in the head, so refresh never flashes the wrong theme.
4. Images: always aspect-ratio or width and height, so the page does not jump on load.
5. Forms: wrap inputs in a form with onSubmit, so Enter submits.
6. Anchor links: scroll-margin-top equal to the sticky header height on anything with an id.
7. Validation: on blur or submit, not every keystroke; after an error shows, re-check as they type.
8. Errors: show what happened and a retry button. Never an endless spinner or a blank screen.
9. Toasts: pause the timer on hover and while the tab is hidden.
10. Sharing: Open Graph image 1200x630 so the link previews well. (Matters for every demo link we send.)
