# Design System — Quick Reference
## Sankara Jyoti Eye Institute · Clean / Clinical / Trustworthy

This is the at-a-glance reference. Full rationale lives in `PRD.md` §7.
All tokens are implemented as CSS custom properties at the top of `assets/css/styles.css`.

---

## Design principles
1. **White space first** — let content breathe; generous section padding.
2. **Two accent colors max per view** — medical blue + teal.
3. **Calm, not flashy** — subtle shadows, gentle hovers, no loud gradients.
4. **Trust is visual** — surface credentials, reviews, pedigree everywhere.
5. **One clear action per screen** — Book / Call always reachable.

---

## Color tokens
```css
:root{
  --color-primary:      #1565C0;  /* medical blue — primary actions, links */
  --color-primary-dark: #0D47A1;  /* hover, header accents */
  --color-accent:       #00897B;  /* teal — secondary accents */
  --color-accent-dark:  #00695C;
  --color-ink:          #1A2330;  /* headings */
  --color-body:         #3E4A59;  /* body text */
  --color-muted:        #6B7785;  /* secondary text */
  --color-line:         #E3E8EF;  /* borders / dividers */
  --color-bg:           #FFFFFF;  /* page bg */
  --color-bg-soft:      #F5F8FC;  /* alternating section bg */
  --color-bg-tint:      #E8F1FB;  /* cards / callouts */
  --color-success:      #2E7D32;
  --color-cta:          #1565C0;  /* Book button */
  --color-cta-call:     #00897B;  /* Call button */
}
```

## Typography
```css
:root{
  --font-body: 'Inter', system-ui, -apple-system, sans-serif;
  --font-head: 'Lora', Georgia, serif;   /* optional; swap to --font-body for flat modern look */
  --fs-base: 1rem;       /* 16px */
}
/* Scale */
h1 { font-size: clamp(2rem, 4vw, 3rem); line-height:1.2; }
h2 { font-size: clamp(1.6rem, 3vw, 2rem); line-height:1.25; }
h3 { font-size: 1.5rem; }
h4 { font-size: 1.25rem; }
small { font-size: 0.875rem; }
body { line-height: 1.6; }
```
Google Fonts:
```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Lora:wght@600;700&display=swap" rel="stylesheet">
```

## Spacing scale (rem)
`0.25 · 0.5 · 0.75 · 1 · 1.5 · 2 · 3 · 4 · 6`
- Section padding: `4rem`–`6rem` desktop, `2.5rem`–`3rem` mobile
- Container: `max-width:1140px; margin-inline:auto; padding-inline:1.25rem;`

## Radius & shadow
```css
:root{
  --radius-sm: 8px;   /* buttons, inputs */
  --radius:    12px;  /* cards */
  --radius-lg: 20px;  /* hero panels */
  --shadow:       0 1px 3px rgba(16,42,67,.08);
  --shadow-hover: 0 6px 20px rgba(16,42,67,.10);
}
```

## Buttons
- **Primary (Book):** solid `--color-cta`, white text, radius `--radius-sm`, padding `.75rem 1.5rem`, weight 600. Hover → `--color-primary-dark`.
- **Secondary (Call):** solid/outline `--color-cta-call`. Hover → `--color-accent-dark`.
- **Ghost:** transparent, 1px `--color-line` border, ink text.
- Always: visible `:focus-visible` outline (2px `--color-primary`).

## Cards
White bg · 1px `--color-line` border · `--radius` · `--shadow` · hover lift to `--shadow-hover` + slight `translateY(-2px)`.

## Breakpoints
```
mobile:  base (≤640px)
tablet:  ≥641px
desktop: ≥1024px
```
Mobile-first CSS; sticky bottom Call/WhatsApp bar visible only ≤768px.

## Accessibility
- Text contrast AA (palette passes on white).
- Focus visible on all interactive elements.
- `alt` on images; `aria-label` on icon-only buttons.
- Honor `@media (prefers-reduced-motion: reduce)`.
