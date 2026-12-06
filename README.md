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
| Sales | `sales.html` | Enterprise new business **and** account growth |
| Growth Architecture (Strategy & GTM) | `growth.html` | Strategy, GTM and revenue strategy |
| Product | `product.html` | Product / product operations / pricing PM |
| Programme Management | `programme.html` | Programme, launch and implementation |

Each role page is filtered to that role's evidence only — for example,
`product.html` contains no sales points (no quota, cold calling, closing
or negotiation).

## Layout (Dec 2026)

- **Growth** (`growth.html`, `g/`) uses a case-card layout: operating
  principles, then cases told as The Brief → What I Did → Result.
  The featured case is the 15 stalled enterprise deals traced to four
  blockers, with the data opt-out fix winning a major technology
  account; the other cases are Team Plan pricing, MateIQ, Konica
  Minolta and partner routes. Result boxes use the growth green accent.
- **Sales** (`sales.html`, `s/`) is dual-targeted, not enterprise-only:
  enterprise / strategic new business **and** account management /
  account growth and expansion. The hero badge, H1, lede and contact
  heading all name both; expansion evidence (~3x from pilot, upsell
  at almost every renewal, renewed all but 2–3 accounts won from the
  incumbent, many becoming advocates) is foregrounded, and the toolkit
  is split into New-Business Acquisition and Account Growth & Expansion.
- **Job titles:** "Business Development" was dropped from the QuillBot
  and BYJU'S job titles on every non-sales page (home, growth,
  product, programme, `g/`, `p/`) — e.g. "Senior Specialist, Strategy
  & RevOps". The sales pages (`sales.html`, `s/`) keep both Business
  Development titles unchanged. Numbers come from Ashish's master CV: deals of £250K+,
£225K+ Team Plan year one, £1.5M+ ACV forecast, £1.5–2.1M Konica Minolta
plan.

## Files

- No CV download is linked anywhere on the site for now — deliberately
  left out. Every page instead has "Request full CV" (a mailto link,
  with a role-specific subject line) in the contact section. Keep
  `Ashish_Kesavadas_Enterprise_AE.pdf` (older sales-only CV) in place;
  do not delete it.
- `assets/portrait.jpg` — used on the home page; the standalone `s/`
  `g/` `p/` profiles link to it by absolute URL. Main-site subpages use a
  role-first hero (role title, promise, stat strip) with no portrait.
- Shared styles and script live in `assets/`. Each page sets its accent
  colour with a body class (`p-sales`, `p-gtm`, `p-product`, `p-programme`).

After changing `assets/site.css` or `assets/site.js`, bump the `?v=`
number in each page so browsers fetch the new file (currently `?v=5` on
the main site, `?v=2` on the standalone `s/` `g/` `p/` profiles).

Sections are visible by default in CSS (`site.css`); `site.js` only adds
a subtle entrance class and must never hide content if it fails.
