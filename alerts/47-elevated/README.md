# Elevated

Part of the Alert Library. Category: **Style Variants**.

- Entrance animation: Fade In
- Hover effect: Lift
- Classes: `alert alert--error alert--elevated a-fade h-lift`

## Use it

1. Copy `style.css` (without the demo block) into your project.
2. Paste the `<div class="alert">` block from `index.html` where you need it.

```html
<div class="alert alert--error alert--elevated a-fade h-lift" role="alert">
    <span class="alert__icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><circle cx="12" cy="12" r="10"/><path d="m15 9-6 6M9 9l6 6"/></svg></span>
    <div class="alert__body">
        <strong class="alert__title">Elevated</strong>
        <p class="alert__text">A white card floating above the page.</p>
    </div>
    <button class="alert__close" type="button" aria-label="Dismiss" onclick="this.parentElement.hidden = true">&times;</button>
</div>
```

Icons are inline SVG: no icon font, no CDN, no JavaScript needed (the close button uses one inline handler).