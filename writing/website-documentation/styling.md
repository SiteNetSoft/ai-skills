# Styling

The documentation pages carry no palette of their own. `asciidoc-site` ships `docs.css`,
which lays the pages out and reads every colour, size and font from the site stylesheet's
tokens. One stylesheet, one toggle, both for the hand-written pages and the docs.

## Tokens the docs layout reads

```css
:root {
  color-scheme: light dark;
  --color-bg: #fbf7f3;
  --color-surface: #ffffff;
  --color-text: #1f1714;
  --color-muted: #5c4f49;
  --color-accent: #b71e16;
  --color-accent-hover: #9b1c16;
  --color-on-accent: #ffffff;
  --color-line: #e6ddd6;
  --font-body: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
  --font-mono: ui-monospace, "Cascadia Code", "JetBrains Mono", Menlo, Consolas, monospace;
  --space-2: 0.5rem; --space-3: 1rem; --space-4: 1.5rem; --space-5: 2.5rem; --space-6: 4.5rem;
  --radius: 0.625rem;
  --measure: 42rem;
  --page-max: 64rem;
}
@media (prefers-color-scheme: dark) {
  :root:not([data-theme="light"]) { /* dark values */ }
}
:root[data-theme="dark"] { /* the same dark values */ }
```

Contrast: body text at 4.5:1 or better, large text and UI at 3:1, in both schemes. Check
the accent against the background before changing a value.

## Class names shared with the hand-written pages

The generated header, nav, toggle and footer use `site-header`, `brand`, `site-nav`,
`theme-toggle` (`#theme-toggle` with `.icon-system`, `.icon-light`, `.icon-dark`),
`skip-link`, `site-footer`, `site-footer-inner`. A site stylesheet that styles the landing
page styles the docs for free.

## The colour-scheme toggle

- An inline early script in `<head>` reads `localStorage["pha-color-scheme"]` and sets
  `document.documentElement.dataset.theme` before first paint.
- `assets/js/theme.js` (deferred) wires `#theme-toggle`, a `<button hidden>` with three
  inline SVGs. It cycles system → light → dark, stores the choice, and updates
  `aria-label`. Without JS the button stays hidden and the OS preference applies.
- `localStorage` is per origin, so the choice carries between the pages and the docs only
  when both are served from the same origin.

## Diagrams in dark mode

PlantUML SVGs have a white background. They sit on a white card (`.diagram-zoom`) in both
schemes rather than being inverted, so the colours in the diagram stay as drawn.
