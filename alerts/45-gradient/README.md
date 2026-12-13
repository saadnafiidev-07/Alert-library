# Gradient

Part of the Alert Library. Category: **Style Variants**.

- Entrance animation: Fade In
- Hover effect: Glow
- Classes: `alert alert--violet alert--gradient a-fade h-glow`

## Use it

1. Copy `style.css` (without the demo block) into your project.
2. Paste the `<div class="alert">` block from `index.html` where you need it.

```html
<div class="alert alert--violet alert--gradient a-fade h-glow" role="alert">
    <span class="alert__icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="m12 2 2.9 6.9 7.1.6-5.4 4.7 1.7 7-6.3-3.8-6.3 3.8 1.7-7L2 9.5l7.1-.6z"/></svg></span>
    <div class="alert__body">
        <strong class="alert__title">Gradient</strong>
        <p class="alert__text">Accent color fading to a darker tone.</p>
    </div>
    <button class="alert__close" type="button" aria-label="Dismiss" onclick="this.parentElement.hidden = true">&times;</button>
</div>
```

Icons are inline SVG: no icon font, no CDN, no JavaScript needed (the close button uses one inline handler).