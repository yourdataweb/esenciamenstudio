# Esencia Men Studio — website

Static site for **Esencia Men Studio**, a barbershop at Carrer del Col·legi, 35, in
Vilanova i la Geltrú.

Three languages, server-rendered HTML per locale, plain CSS and one small
progressive-enhancement script. No framework, no runtime dependencies.

## Live site

- **Catalan (default):** <https://esenciamenstudio.vilanovailageltru.info/>
- **Spanish:** <https://esenciamenstudio.vilanovailageltru.info/es/>
- **English:** <https://esenciamenstudio.vilanovailageltru.info/en/>

## Page structure

- **Entry** — headline, the two actions a new client actually takes (WhatsApp, phone) and the
  shop photo; below it a four-cell sign with address, phone, payment and step-free access.
- **L'ofici / The craft** — who the three barbers are and the three stages of a visit
  (listen, cut, finish). An appointment business is sold on how the hour is spent, not on a
  menu of prices.
- **Serveis / Services** — the six things that happen in the chair, from a haircut to a
  child's first cut, with no price list: prices are quoted in the shop.
- **Opinions / Reviews** — quotes rewritten per locale from the shop's 5.0 rating, with the
  score and review count beside them.
- **Visita'ns / Find us** — address, phone, Google listing, the directions button and a map
  that only loads after consent.

## Repo layout

```
index.html                 Catalan (default locale)
es/index.html              Spanish
en/index.html              English
ca/index.html              redirect to / (the default locale used to live here)
src/template.html          the single template the build renders
src/data.json              business data (address, phone, coordinates, rating)
src/locales.json           locale list, which one is default, hreflang codes
src/i18n/{ca,es,en}.json   all copy, per locale
src/components.lock        pinned version and hashes of the shared components
scripts/build.mjs          renders the locale pages + sitemap, robots, manifest
scripts/assets.mjs         app icons and the Open Graph image
scripts/card.mjs           handover card, 10.5 x 14.5 cm @ 300 dpi
scripts/sync-shared.mjs    vendors components.css / components.js and pins their hashes
scripts/verify.mjs         headless checks against the built output
assets/css/components.css  shared UI: language switch, skip link, reveal (vendored)
assets/css/styles.css      all site styles, responsive from 320 px up
assets/js/components.js    shared behaviour: drawer, consent gate (vendored)
assets/js/main.js          site-local behaviour only
assets/fonts/              self-hosted Fraunces and Inter (woff2 subsets)
assets/img/                mark, icons, hero photo, OG image
assets/photos/handover.png handover card with a QR to the live site
.github/workflows/         deploy to S3 on push to main
```

## Build

Requires Node 20+ and `puppeteer` for the asset scripts.

```bash
node scripts/build.mjs     # render the locale pages
node scripts/assets.mjs    # regenerate icons and og-image.jpg
node scripts/card.mjs      # regenerate the handover card
node scripts/verify.mjs    # headless verification of the built output
```

`build.mjs` fails on an unresolved template placeholder, an empty `href`/`src`, invalid
JSON-LD, or a feature icon that has no entry in `scripts/icons.json`.

## Editing content

Text lives in `src/i18n/*.json`; shared business facts live in `src/data.json`. Change those,
run `node scripts/build.mjs`, commit the regenerated HTML. Do not hand-edit the generated
`index.html` files — they are overwritten.

## Deploy

Pushing to `main` runs `.github/workflows/deploy-aws.yml`: it builds the site, authenticates
to AWS with OIDC (no stored keys) and uploads to
`s3://dr-static-websites/vilanovailageltru.info/esenciamenstudio/`. The subdomain is served
from the bucket's CDN, so a deploy is live within a few minutes.

## Technical notes

- **SEO** — per-locale `<title>`, description, canonical, reciprocal `hreflang` including
  `x-default`, Open Graph and Twitter cards, `sitemap.xml` with alternates, `robots.txt`, and
  `HairSalon` structured data. Every absolute URL derives from the site's own domain.
- **Accessibility** — one `h1` per page, skip link, landmark elements, visible focus rings,
  body text at or above 4.5:1 contrast, `aria-expanded` on the navigation toggle, Escape
  closes the drawer, and content stays readable with JavaScript disabled.
- **Performance** — self-hosted woff2 subsets preloaded, one CSS file, one deferred JS file,
  no third-party requests until the visitor opts in.
- **Privacy** — the cookie notice offers accept and reject. Nothing is fetched from Google —
  analytics script or map iframe — until the visitor accepts; rejecting loads neither and is
  remembered.
