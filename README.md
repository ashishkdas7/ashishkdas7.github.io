# Ashish Kesavadas — personal site

Static site, no build step. Hosted on GitHub Pages from the `main` branch.

| Page | File |
|---|---|
| Overview and profile picker | `index.html` |
| Enterprise Sales | `sales.html` |
| Growth Architecture (Strategy & GTM) | `growth.html` |
| Product | `product.html` |
| Programme Management | `programme.html` |

Shared styles and script live in `assets/`. Each page sets its accent colour with a body class (`p-sales`, `p-gtm`, `p-product`, `p-programme`).
After changing `assets/site.css` or `assets/site.js`, bump the `?v=` number in each page so browsers fetch the new file.
