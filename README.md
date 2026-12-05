# Ashish Kesavadas — personal site

Static site, no build step. Hosted on GitHub Pages from the `main` branch.

## SEO is intentionally off

Every page carries `<meta name="robots" content="noindex, nofollow">`.
There is deliberately no sitemap or `robots.txt` — do not add indexing
until Ashish asks for it.

## Pages

| Page | File | Targets |
|---|---|---|
| Overview and profile picker | `index.html` | All four roles (short summary) |
| Enterprise Sales | `sales.html` | Enterprise / strategic account sales |
| Growth Architecture (Strategy & GTM) | `growth.html` | Strategy, GTM and revenue strategy |
| Product | `product.html` | Product / product operations / pricing PM |
| Programme Management | `programme.html` | Programme, launch and implementation |

Each role page is filtered to that role's evidence only — for example,
`product.html` contains no sales points (no quota, cold calling, closing
or negotiation). Numbers come from Ashish's master CV: deals of £250K+,
£225K+ Team Plan year one, £1.5M+ ACV forecast, £1.5–2.1M Konica Minolta
plan.

## Files

- No CV download is linked anywhere on the site for now — deliberately
  left out. Every page instead has "Request full CV" (a mailto link,
  with a role-specific subject line) in the contact section. Keep
  `Ashish_Kesavadas_Enterprise_AE.pdf` (older sales-only CV) in place;
  do not delete it.
- `assets/portrait.jpg` — used on the home page only. Subpages use a
  role-first hero (role title, promise, stat strip) with no portrait.
- Shared styles and script live in `assets/`. Each page sets its accent
  colour with a body class (`p-sales`, `p-gtm`, `p-product`, `p-programme`).

After changing `assets/site.css` or `assets/site.js`, bump the `?v=`
number in each page so browsers fetch the new file (currently `?v=4`).

Sections are visible by default in CSS (`site.css`); `site.js` only adds
a subtle entrance class and must never hide content if it fails.
