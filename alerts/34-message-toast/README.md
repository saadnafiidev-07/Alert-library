# Message Toast

Part of the Alert Library. Category: **Toasts & Notifications**.

- Entrance animation: Slide In Down
- Hover effect: Lift
- Classes: `alert alert--info alert--elevated a-slide-down h-lift`

## Use it

1. Copy `style.css` (without the demo block) into your project.
2. Paste the `<div class="alert">` block from `index.html` where you need it.

```html
<div class="alert alert--info alert--elevated a-slide-down h-lift" role="alert">
    <span class="alert__avatar"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><circle cx="12" cy="8" r="4"/><path d="M4 21a8 8 0 0 1 16 0"/></svg></span>
    <div class="alert__body">
        <strong class="alert__title">New message</strong>
        <p class="alert__text">Your team replied in the design thread.</p>
    </div>
    <button class="alert__close" type="button" aria-label="Dismiss" onclick="this.parentElement.hidden = true">&times;</button>
</div>
```

Icons are inline SVG: no icon font, no CDN, no JavaScript needed (the close button uses one inline handler).