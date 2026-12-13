# Alert Library
50 ready-to-use alerts and notifications in plain HTML and CSS. No framework, no icon font, no CDN. Every alert combines a color, a style, an entrance animation and a hover effect, and each one lives in its own folder.

## Preview
![Alert Library gallery](screenshots/gallery.png)

![Alert examples](screenshots/alerts-preview.png)

## Quick start
1. Copy `style.css` into your project and link it.
2. Combine classes: `<div class="alert alert--success alert--elevated a-slide-left h-lift" role="alert">...</div>`

## Class system
| Layer | Classes |
| --- | --- |
| Base (required) | `alert`, with `alert__icon`, `alert__body`, `alert__title`, `alert__text`, `alert__close` inside |
| Color (required) | `alert--success`, `alert--info`, `alert--warning`, `alert--error`, `alert--neutral`, `alert--violet`, `alert--teal`, `alert--rose`, `alert--orange`, `alert--midnight` |
| Style | `alert--solid`, `alert--outline`, `alert--accent`, `alert--glass`, `alert--gradient`, `alert--minimal`, `alert--elevated`, `alert--icon-circle`, `alert--pill`, `alert--banner` |
| Entrance | `a-slide-left`, `a-slide-right`, `a-slide-down`, `a-slide-up`, `a-fade`, `a-zoom`, `a-bounce`, `a-flip`, `a-shake`, `a-pulse` |
| Hover | `h-lift`, `h-glow`, `h-scale`, `h-fill`, `h-tilt`, `h-border`, `h-icon-spin`, `h-shine`, `h-close-rotate`, `h-tint` |
| Notification parts | `has-progress` (timer bar), `alert__avatar`, `alert__actions` with `alert__btn`, `alert__bar`, `alert__badge`, `is-spinning` |

Every color class only sets four CSS variables (`--c`, `--bg`, `--bd`, `--tx`), so adding your own brand color takes one rule.

## Downloading alerts
- **One alert:** click **Download ZIP** next to it in the gallery. You get a ZIP of that alert's folder (`index.html`, `style.css`, `README.md`).
- **All alerts:** click **Download all 50 (ZIP)** in the side menu.
- The ZIP files are ready-made in `downloads/`, so downloads work offline and on GitHub Pages without any script.

> If you edit an alert, rebuild its ZIP (zip the folder into `downloads/<name>.zip`) so the download stays in sync.

## Fonts
The gallery page uses Bricolage Grotesque and Instrument Sans, stored in `fonts/` (SIL Open Font License, licenses included). The alerts themselves use the system font stack, so they never depend on these files.

## Accessibility
- Alerts use `role="alert"` and a labelled close button with a visible focus ring.
- Animations are disabled for users who prefer reduced motion, including the loop in the gallery hero.

## Structure
```
index.html        gallery with search, live previews, copy code and ZIP downloads
style.css         the full library (every alert, animation and hover effect)
gallery.css       styles of the gallery page only
fonts/            self-hosted fonts with their licenses
screenshots/      preview images used in this README
downloads/        one ZIP per alert, plus all-alerts.zip
alerts/<nn-name>/ standalone page for each alert (index.html, style.css, README.md)
```

## Categories
| Category | Alerts | Numbers |
| --- | --- | --- |
| Status Colors | 10 | `01` to `10` |
| Entrance Animations | 10 | `11` to `20` |
| Hover Effects | 10 | `21` to `30` |
| Toasts & Notifications | 10 | `31` to `40` |
| Style Variants | 10 | `41` to `50` |