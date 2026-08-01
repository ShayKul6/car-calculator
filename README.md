# מחשבון רכב חברה מול פרטי — PWA

A fully **client-side, offline-capable, installable PWA** version of the Hebrew
car-comparison calculator (חברה מול פרטי). There is **no backend and no server** —
everything (the calculation model *and* the Excel export) runs entirely in the
browser. Once installed to a phone's home screen it works completely offline.

## What's inside

```
car-calculator-web/
├── index.html              # The whole calculator (RTL Hebrew UI + calc/render JS)
├── vendor/
│   └── exceljs.min.js      # ExcelJS UMD build, vendored locally (no CDN at runtime)
├── manifest.webmanifest    # PWA manifest (RTL, Hebrew, standalone, icons)
├── sw.js                   # Service worker — precaches all assets, cache-first
├── icon.svg                # Source glyph (car + calculator on brand blue)
├── icon-192.png            # PWA icon
├── icon-512.png            # PWA icon (also used as maskable)
├── apple-touch-icon.png    # 180×180 iOS home-screen icon
└── README.md
```

## Features

- Identical calculation model and UI to the original Flask app: usage/mileage,
  private-car running costs, list-price depreciation with residual value,
  breakeven year, year-by-year cumulative table, and the company-car
  "salary-sacrifice / הפרשי ברוטו" model (net-from-gross loss, pension loss,
  tax on שווי שימוש, km excess, and contract-break penalty).
- Instant recalculation as you type; inputs persist in `localStorage`.
- **Excel export runs in the browser** via ExcelJS — produces
  `השוואת_רכב_חברה_מול_פרטי.xlsx` with the same 5 styled sheets as the original
  server-side openpyxl export.
- Print / PDF via the browser's print dialog.
- Installable PWA that works offline.

## Preview locally

Any static file server works. For example:

```bash
cd car-calculator-web
python3 -m http.server 8080
```

Then open <http://127.0.0.1:8080/> in a browser.

> Note: service workers require `http(s)` or `localhost` — opening `index.html`
> via `file://` will run the calculator and Excel export fine, but the offline
> service worker will not register. Use a local server (or a real host) to test
> the offline/installable behavior.

## Hosting

This is a plain static folder — host it on any static host and it will work as
an installable, offline PWA:

- **GitHub Pages** (works under a `/repo/` subpath — all asset paths are relative)
- **Netlify**, **Vercel**, **Cloudflare Pages**

Just deploy the folder as-is. On a phone, open the hosted URL and use
"Add to Home Screen" (iOS Safari) or the install prompt (Android Chrome) to
install it for offline use.

## No backend required

There is nothing to run on a server. The original Flask app (and its
`/api/export` endpoint) is **not** used — the export was reimplemented with
ExcelJS in `index.html`.
