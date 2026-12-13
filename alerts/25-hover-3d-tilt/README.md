# Hover 3D Tilt

Part of the Alert Library. Category: **Hover Effects**.

- Entrance animation: Fade In
- Hover effect: 3D Tilt
- Classes: `alert alert--orange a-fade h-tilt`

## Use it

1. Copy `style.css` (without the demo block) into your project.
2. Paste the `<div class="alert">` block from `index.html` where you need it.

```html
<div class="alert alert--orange a-fade h-tilt" role="alert">
    <span class="alert__icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M13 2 3 14h9l-1 8 10-12h-9z"/></svg></span>
    <div class="alert__body">
        <strong class="alert__title">Hover: 3D Tilt</strong>
        <p class="alert__text">Move your cursor over this alert.</p>
    </div>
    <button class="alert__close" type="button" aria-label="Dismiss" onclick="this.parentElement.hidden = true">&times;</button>
</div>
```

Icons are inline SVG: no icon font, no CDN, no JavaScript needed (the close button uses one inline handler).