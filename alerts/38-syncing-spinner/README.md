# Syncing Spinner

Part of the Alert Library. Category: **Toasts & Notifications**.

- Entrance animation: Fade In
- Hover effect: none
- Classes: `alert alert--info a-fade is-spinning`

## Use it

1. Copy `style.css` (without the demo block) into your project.
2. Paste the `<div class="alert">` block from `index.html` where you need it.

```html
<div class="alert alert--info a-fade is-spinning" role="alert">
    <span class="alert__icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M21 12a9 9 0 1 1-6.2-8.55"/></svg></span>
    <div class="alert__body">
        <strong class="alert__title">Syncing</strong>
        <p class="alert__text">Backing up your files...</p>
    </div>
    <button class="alert__close" type="button" aria-label="Dismiss" onclick="this.parentElement.hidden = true">&times;</button>
</div>
```

Icons are inline SVG: no icon font, no CDN, no JavaScript needed (the close button uses one inline handler).