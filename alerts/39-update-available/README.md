# Update Available

Part of the Alert Library. Category: **Toasts & Notifications**.

- Entrance animation: Zoom In
- Hover effect: none
- Classes: `alert alert--violet alert--elevated a-zoom`

## Use it

1. Copy `style.css` (without the demo block) into your project.
2. Paste the `<div class="alert">` block from `index.html` where you need it.

```html
<div class="alert alert--violet alert--elevated a-zoom" role="alert">
    <span class="alert__icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M3 12a9 9 0 0 1 15-6.7L21 8"/><path d="M21 3v5h-5M21 12a9 9 0 0 1-15 6.7L3 16"/><path d="M8 16H3v5"/></svg></span>
    <div class="alert__body">
        <strong class="alert__title">Update available</strong>
        <p class="alert__text">Version 2.4 adds dark mode.</p>
        <div class="alert__actions">
            <button class="alert__btn alert__btn--fill" type="button">Update now</button>
            <button class="alert__btn" type="button">Later</button>
        </div>
    </div>
    <button class="alert__close" type="button" aria-label="Dismiss" onclick="this.parentElement.hidden = true">&times;</button>
</div>
```

Icons are inline SVG: no icon font, no CDN, no JavaScript needed (the close button uses one inline handler).