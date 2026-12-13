# truston

Static site for Truston Solutions, a tax and compliance practice in Thrikkakara, Ernakulam, Kerala.

Served by GitHub Pages at https://trustonsolutions.in. The custom domain is set in `CNAME`; do not change it.

## Layout

- `index.html` — home page
- `gst-services/`, `gst-notice-reply/`, `gstr-9-9c-fy-2025-26/`, `itc-mismatch-2b-3b/`, `gst-refund-stuck/`, `e-invoicing-rcm-2027/` — service and problem pages
- `about/` — about the practice
- `events/` — events and celebrations
- `site.css` — the single shared stylesheet for every page
- `site.js` — the mobile navigation toggle

Each page is a static HTML file that links `/site.css` and `/site.js`. There is no build step: push to `main` and Pages deploys the folder as it is.

## Editing

Edit the HTML for one page and commit to `main`. GitHub Pages rebuilds in about a minute.

Keep the header and footer identical across pages. When adding a page, create a directory with an `index.html` inside it and add the page to the footer and to the "Other pages" list where it belongs.
