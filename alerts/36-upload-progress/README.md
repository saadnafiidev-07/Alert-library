# Upload Progress

Part of the Alert Library. Category: **Toasts & Notifications**.

- Entrance animation: Fade In
- Hover effect: none
- Classes: `alert alert--teal a-fade`

## Use it

1. Copy `style.css` (without the demo block) into your project.
2. Paste the `<div class="alert">` block from `index.html` where you need it.

```html
<div class="alert alert--teal a-fade" role="alert">
    <span class="alert__icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M12 15V3m0 0L8 7m4-4 4 4"/><path d="M4 17v2a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2v-2"/></svg></span>
    <div class="alert__body">
        <strong class="alert__title">Uploading photo.jpg</strong>
        <p class="alert__text">3 of 5 files done.</p>
        <div class="alert__bar"><span></span></div>
    </div>
    <button class="alert__close" type="button" aria-label="Dismiss" onclick="this.parentElement.hidden = true">&times;</button>
</div>
```

Icons are inline SVG: no icon font, no CDN, no JavaScript needed (the close button uses one inline handler).