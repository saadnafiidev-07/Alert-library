# Undo Toast

Part of the Alert Library. Category: **Toasts & Notifications**.

- Entrance animation: Fade In
- Hover effect: none
- Classes: `alert alert--neutral alert--elevated a-fade`

## Use it

1. Copy `style.css` (without the demo block) into your project.
2. Paste the `<div class="alert">` block from `index.html` where you need it.

```html
<div class="alert alert--neutral alert--elevated a-fade" role="alert">
    <span class="alert__icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M3 6h18M8 6V4a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v2m3 0-1 14a2 2 0 0 1-2 2H8a2 2 0 0 1-2-2L5 6"/></svg></span>
    <div class="alert__body">
        <strong class="alert__title">Message deleted</strong>
        <p class="alert__text">The conversation was moved to trash.</p>
        <div class="alert__actions">
            <button class="alert__btn alert__btn--fill" type="button">Undo</button>
            <button class="alert__btn" type="button">Dismiss</button>
        </div>
    </div>
    <button class="alert__close" type="button" aria-label="Dismiss" onclick="this.parentElement.hidden = true">&times;</button>
</div>
```

Icons are inline SVG: no icon font, no CDN, no JavaScript needed (the close button uses one inline handler).