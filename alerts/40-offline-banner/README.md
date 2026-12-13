# Offline Banner

Part of the Alert Library. Category: **Toasts & Notifications**.

- Entrance animation: Slide In Down
- Hover effect: none
- Classes: `alert alert--warning alert--banner alert--solid a-slide-down`

## Use it

1. Copy `style.css` (without the demo block) into your project.
2. Paste the `<div class="alert">` block from `index.html` where you need it.

```html
<div class="alert alert--warning alert--banner alert--solid a-slide-down" role="alert">
    <span class="alert__icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M2 2l20 20"/><path d="M8.5 16.4a5 5 0 0 1 7 0M2 8.8a15 15 0 0 1 4.2-2.6M10.7 5.1A15 15 0 0 1 22 8.8M5 12.9a10 10 0 0 1 5.2-2.7M16.7 11.2A10 10 0 0 1 19 12.9"/><path d="M12 20h.01"/></svg></span>
    <div class="alert__body">
        <strong class="alert__title">You're offline</strong>
        <p class="alert__text">Changes will sync when you reconnect.</p>
    </div>
    <button class="alert__close" type="button" aria-label="Dismiss" onclick="this.parentElement.hidden = true">&times;</button>
</div>
```

Icons are inline SVG: no icon font, no CDN, no JavaScript needed (the close button uses one inline handler).