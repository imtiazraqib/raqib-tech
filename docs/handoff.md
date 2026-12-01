# Raqib Tech site

## Purpose

Marketing site for Raqib Tech, Imtiaz Raqib's one-person web development studio,
at https://raqib.tech. One job: a prospective client lands, understands what is
built, sees proof, and emails. One page with anchored sections plus a 404.

## Doc index

- `docs/og-card.html`: source for `public/og.png` (social share card,
  1200x630). Regenerate with headless Chrome:
  `Chrome --headless --window-size=1200,630 --virtual-time-budget=8000 --screenshot=public/og.png docs/og-card.html`

## Status

| Phase | Status |
| --- | --- |
| Scaffold + build | Done |
| Visual QA (360px / 1440px) | Done |
| Netlify deploy | Not started |
| DNS for raqib.tech | Not started |

## Pinned decisions and versions

- Astro `^7.4.13` (requires Node >=22.23.4). Astro 5.x was the alternative if
  Node 20 were ever needed.
- Tailwind CSS `^4.3.5` via `@tailwindcss/vite` plugin (no `@astrojs/tailwind`).
- `@astrojs/sitemap` `^3.7.6`. TypeScript strict via `astro/tsconfigs/strict`.
- `netlify.toml`: `npm run build` -> `dist`, `NODE_VERSION = "22"`.
- Fully static. No client JS, no React, no animation libraries. Motion is
  CSS-only and gated by `prefers-reduced-motion: no-preference`: sparse
  beam pulses traveling hero grid lines (`.beam` divs, `--line`/`--col`
  snap to the 56px pitch), `.inv-row` hover fill + accent bar, `.nav-link`
  underline sweep, `.ext-link` arrow nudge, pulsing StatusDot.

## Design system (in `src/styles/global.css` `@theme`)

- Colors: concrete `#F4F4F2` bg, white `#FFFFFF` panels, ink `#111417`,
  muted `#5A6068`, hairline `#D8DAD6`, accent `#FF4D00` (links hover, logo,
  markers, contact email only), live `#1E9E6A` (live-status dot only).
- Fonts (Google Fonts link): Space Grotesk 500 headings, Archivo body,
  IBM Plex Mono eyebrows/labels/numbers/tables.
- Square corners, 1px hairline structure, no shadows, no gradients.
  Faint engineering grid behind hero only (`.hero-grid`).
- Motifs: `NN · Section` eyebrows, `Item 0x` indices, pulsing status dots
  (`src/components/StatusDot.astro`: live green `#34D399`, WIP amber
  `#F59E0B`, animation off under reduced motion), spec-table fact panels,
  inventory-column item rows. Status column shows lifecycle only
  (`● LIVE` / `● WIP`); proof/pricing lines sit under item names.

## Conventions and gotchas

- Voice: "I", never "we" (except the verbatim step title "We talk.").
- No em dashes anywhere, including code comments. Verify with
  `grep -rn '—' src/ dist/`.
- All copy is client-approved verbatim; do not invent clients, stats, or
  testimonials. External URLs were pulled from imtiazraqib.com.
- All outbound links carry `?ref=raqib-tech` for tracking. Exceptions:
  mailto links, internal anchors, and the canonical URL.
- Product/tool icons are bundled in `public/icons/`, fetched from each
  live site (favicon) or Chrome Web Store listing (extension og:image).
- Store listings: AutoSkippy is on Chrome Web Store and Firefox Add-ons;
  GitFlowy is on Chrome Web Store plus the GitHub repo.
- Headless Chrome on macOS clamps screenshot width to ~500px; narrow-viewport
  screenshots appear clipped. Verify small viewports via iframe DOM
  measurement instead.
- Commands: `npm run dev`, `npm run build`, `npx astro check`.

## Next step

Deploy to Netlify (link repo, netlify.toml is already correct), then point
raqib.tech DNS at it and confirm canonical + sitemap resolve.
