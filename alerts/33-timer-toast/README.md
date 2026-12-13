# Timer Toast

Part of the Alert Library. Category: **Toasts & Notifications**.

- Entrance animation: Slide In Right
- Hover effect: none
- Classes: `alert alert--violet alert--elevated a-slide-right has-progress`

## Use it

1. Copy `style.css` (without the demo block) into your project.
2. Paste the `<div class="alert">` block from `index.html` where you need it.

```html
<div class="alert alert--violet alert--elevated a-slide-right has-progress" role="alert">
    <span class="alert__icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M6 8a6 6 0 0 1 12 0c0 7 3 9 3 9H3s3-2 3-9"/><path d="M10.3 21a1.9 1.9 0 0 0 3.4 0"/></svg></span>
    <div class="alert__body">
        <strong class="alert__title">Reminder set</strong>
        <p class="alert__text">We'll remind you in 5 minutes.</p>
    </div>
    <button class="alert__close" type="button" aria-label="Dismiss" onclick="this.parentElement.hidden = true">&times;</button>
    <span class="alert__progress"></span>
</div>
```

Icons are inline SVG: no icon font, no CDN, no JavaScript needed (the close button uses one inline handler).