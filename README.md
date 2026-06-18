# Project 2 — Responsive Web Layout

**DecodeLabs Industrial Training Kit · Batch 2026**

---

## Overview

A fully responsive single-page website built mobile-first using CSS media queries, CSS Grid, Flexbox, and the HTML Popover API. The layout adapts gracefully across three screen tiers — mobile, tablet, and desktop — without a single line of JavaScript for layout or navigation.

---

## Live Preview

Open `index.html` in any modern browser. No build step required.

---

## Project Structure

```
responsive-web-layout/
├── index.html      ← Semantic HTML structure
├── style.css       ← All styles (mobile-first + media queries)
└── README.md       ← This file
```

---

## Implementation Checklist

All items from the DecodeLabs Project 2 specification are completed:

| Requirement | Implementation |
|---|---|
| ✅ Viewport meta tag | `<meta name="viewport" content="width=device-width, initial-scale=1">` |
| ✅ CSS Media Queries | Three tiers: `min-width: 480px`, `768px`, `1024px` |
| ✅ Responsive Navigation | Hamburger → Popover API on mobile; inline nav on ≥ 768 px |
| ✅ Proper spacing & alignment | Fluid `clamp()`-based spacing scale via CSS custom properties |
| ✅ Mobile-First Base CSS | All styles written small → large; complexity added upward |
| ✅ CSS Grid (macro layout) | Page structure, card grid, services grid, footer |
| ✅ Flexbox (micro layout) | Nav bar, hero content, buttons, card bodies, stats strip |
| ✅ Fluid Units | `%`, `rem`, `vw`, `clamp()` throughout — no `px` fixed widths |
| ✅ Accessible Touch Targets | All interactive elements ≥ 44 × 44 px |
| ✅ Zoom Support | No `user-scalable=no`; layout holds at 500% zoom |
| ✅ Reduced Motion | `@media (prefers-reduced-motion: reduce)` respected |

---

## Breakpoints

| Breakpoint | Width | Changes |
|---|---|---|
| **Mobile (base)** | 0 – 479 px | Single column, hamburger nav, stacked stats |
| **Small (sm)** | ≥ 480 px | 4-column stats strip, 2-column services grid |
| **Medium (md)** | ≥ 768 px | Desktop nav appears, hero becomes 2-column, footer row layout |
| **Large (lg)** | ≥ 1024 px | 4-column services, wide card gets side-by-side layout |

Breakpoints are chosen based on **content breakage**, not device models — following the "Breakpoints are Bridges, Not Fences" principle from the training kit.

---

## Key Techniques

### Mobile-First CSS
Base styles target the smallest screen. `min-width` media queries add complexity as space allows:

```css
/* Base (mobile) */
.services-grid {
  grid-template-columns: 1fr;
}

/* ≥ 480px */
@media (min-width: 480px) {
  .services-grid { grid-template-columns: 1fr 1fr; }
}

/* ≥ 1024px */
@media (min-width: 1024px) {
  .services-grid { grid-template-columns: repeat(4, 1fr); }
}
```

### Fluid Typography with `clamp()`
Font sizes scale smoothly between a minimum and maximum — no abrupt jumps at breakpoints:

```css
--text-3xl: clamp(2.25rem, 6vw, 3.5rem);
```

### CSS Grid Auto-Fit (no media query needed)
The card grid reflows automatically based on available space:

```css
.card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(280px, 100%), 1fr));
}
```

### Hamburger Navigation — HTML Popover API
Zero JavaScript. The menu is a native `popover` element triggered by a `<button>` with `popovertarget`:

```html
<button popovertarget="mobile-nav">☰</button>
<div id="mobile-nav" popover class="mobile-nav">...</div>
```

The `::backdrop` pseudo-element provides the dimmed overlay automatically. CSS `@starting-style` handles the slide-in animation.

### Architectural Harmony: Grid + Flexbox
Following the "Grid for the layout, Flexbox for the components" pattern:

- **CSS Grid** → page skeleton, card grid, services grid, footer
- **Flexbox** → navbar row, hero content column, button row, card body, stat items

### Accessible Touch Targets
Every interactive element — buttons, nav links, inputs — meets the 44 × 44 px minimum:

```css
.btn { min-height: 44px; }
.desktop-nav a { min-height: 44px; display: inline-flex; align-items: center; }
```

---

## CSS Custom Properties (Design Tokens)

All colors, spacing, and typography are defined as tokens in `:root`, making the design easy to theme or extend:

```css
:root {
  --color-accent:  #0055d4;
  --text-3xl:      clamp(2.25rem, 6vw, 3.5rem);
  --space-lg:      2.5rem;
  --radius-md:     1rem;
}
```

---

## Browser Support

Tested in:
- Chrome / Edge 114+
- Firefox 125+
- Safari 17+

The Popover API and `@starting-style` are supported in all modern browsers as of 2025. For older environments, the desktop nav degrades gracefully and the hamburger button is still visible.

---

## Resources Referenced

- [MDN Web Docs — CSS Media Queries](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_media_queries)
- [MDN Web Docs — Popover API](https://developer.mozilla.org/en-US/docs/Web/API/Popover_API)
- [CSS-Tricks — A Complete Guide to Grid](https://css-tricks.com/snippets/css/complete-guide-grid/)
- [Fluid Type Scale Calculator](https://www.fluid-type-scale.com/)
- [CanIUse.com](https://caniuse.com/) — browser support verification

---

*Built with pure HTML & CSS. No frameworks, no build tools, no JavaScript.*
