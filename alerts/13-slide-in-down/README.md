# Slide In Down

Part of the Alert Library. Category: **Entrance Animations**.

- Entrance animation: Slide In Down
- Hover effect: Lift
- Classes: `alert alert--warning a-slide-down h-lift`

## Use it

1. Copy `style.css` (without the demo block) into your project.
2. Paste the `<div class="alert">` block from `index.html` where you need it.

```html
<div class="alert alert--warning a-slide-down h-lift" role="alert">
    <span class="alert__icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M10.3 3.9 1.8 18a2 2 0 0 0 1.7 3h17a2 2 0 0 0 1.7-3L13.7 3.9a2 2 0 0 0-3.4 0z"/><path d="M12 9v4M12 17h.01"/></svg></span>
    <div class="alert__body">
        <strong class="alert__title">Slide In Down</strong>
        <p class="alert__text">This alert drops in from above.</p>
    </div>
    <button class="alert__close" type="button" aria-label="Dismiss" onclick="this.parentElement.hidden = true">&times;</button>
</div>
```

Icons are inline SVG: no icon font, no CDN, no JavaScript needed (the close button uses one inline handler).