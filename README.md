---
name: fluent-pure-css
description: Build interfaces using Microsoft Fluent 2 and Windows 11 design principles in pure, dependency-free CSS.
---

# Pure CSS Microsoft Fluent 2 Rules

## 1. Strict Stack Constraints
- Write **vanilla CSS only** using CSS Custom Properties (`:root` variables).
- **Do not** use Tailwind, Bootstrap, CSS-in-JS, or external UI icon/component libraries unless explicitly requested.
- Use semantic HTML (`<nav>`, `<main>`, `<aside>`, `<dialog>`, `<button>`, `<input>`) styled cleanly via classes.

## 2. Design Tokens (`:root`)
Always initialize these Fluent 2 CSS variables at the top of the stylesheet:
```css
:root {
  /* Typography */
  --font-family-base: "Segoe UI Variable", "Segoe UI", system-ui, -apple-system, sans-serif;
  --font-family-mono: "Cascadia Code", Consolas, monospace;

  /* Light Mode Surfaces & Borders (Mica / Layering) */
  --bg-canvas: #f3f3f3;        /* Base window background */
  --bg-layer: #ffffff;         /* Elevated cards & panels */
  --bg-subtle: #f9f9f9;        /* Hover / secondary surfaces */
  --bg-acrylic: rgba(255, 255, 255, 0.75);
  --border-stroke: #e0e0e0;
  --border-card: rgba(0, 0, 0, 0.06);

  /* Brand & Text */
  --brand-primary: #0078d4;
  --brand-hover: #106ebe;
  --brand-pressed: #005a9e;
  --text-primary: #242424;
  --text-secondary: #616161;
  --text-on-brand: #ffffff;

  /* Geometry & Elevation */
  --radius-control: 4px;       /* Buttons, inputs, badges */
  --radius-card: 8px;          /* Cards, dialogs, containers */
  --shadow-card: 0 2px 4px rgba(0, 0, 0, 0.04), 0 0 2px rgba(0, 0, 0, 0.06);
  --shadow-flyout: 0 8px 16px rgba(0, 0, 0, 0.14), 0 0 2px rgba(0, 0, 0, 0.12);
}

@media (prefers-color-scheme: dark) {
  :root {
    --bg-canvas: #1f1f1f;
    --bg-layer: #292929;
    --bg-subtle: #333333;
    --bg-acrylic: rgba(41, 41, 41, 0.75);
    --border-stroke: #444444;
    --border-card: rgba(255, 255, 255, 0.08);
    --brand-primary: #479ef5;
    --brand-hover: #62abf5;
    --brand-pressed: #2886de;
    --text-primary: #ffffff;
    --text-secondary: #d6d6d6;
  }
}
```

## 3. Component Styling Rules
- **Buttons:** `height: 32px`, `padding: 0 12px`, `border-radius: var(--radius-control)`, `font-size: 14px`, `font-weight: 600`. Secondary buttons use `--bg-layer` with a `1px solid var(--border-stroke)` border and a subtle bottom bevel (`border-bottom-color: rgba(0,0,0,0.16)`).
- **Inputs:** `height: 32px`, `padding: 0 10px`, `border-radius: var(--radius-control)`, `border: 1px solid var(--border-stroke)`, and a distinct `2px solid var(--brand-primary)` bottom accent border on `:focus`.
- **Cards & Panes:** Background `--bg-layer`, `border: 1px solid var(--border-card)`, `border-radius: var(--radius-card)`, `box-shadow: var(--shadow-card)`, `padding: 16px`.
- **Navigation Sidebars:** Use `--bg-canvas` or translucent `--bg-acrylic` with `backdrop-filter: blur(20px)`. Active nav items get a `--bg-subtle` fill and a `3px` vertical `--brand-primary` pill indicator on the left edge.
- **Accessibility:** Always include crisp `:focus-visible` outlines (`2px solid var(--text-primary)` with `2px` offset) for keyboard navigation.
