# deanbrickland.com

Personal website for Dean Brickland — town planner and member of the
Irish Planning Institute. A small static site with no build step: a
one-page homepage, a writing section of standalone essays, and an
Atom feed.

## Status

The site serves `deanbrickland.com` from `main` (configured for
**Cloudflare Workers Static Assets** via `wrangler.jsonc`). Changes are
made on `draft` and reach the live site only when `draft` is merged into
`main`, which needs Dean's explicit approval.

> **Currently showing the holding page (since 18 Dec 2026).** `main` was
> switched back to the "New site coming soon" page; the full site and
> writing stay on `draft`. Because `draft` is already merged into `main`,
> merging it again won't republish anything: to go live, revert the
> "Restore holding page" commit on `main` (with Dean's go-ahead).

## Branches

| Ref | Purpose |
|---|---|
| `main` | Production-only deployment source; every push/merge goes live |
| `draft` | Canonical development branch; merged into `main` to publish |
| `concept/pine-original` | Tag preserving the original pine/cream/lime design |
| `concept/softclub-original` | Tag preserving the original Soft Club design |

The design tags are reference snapshots, not active development
branches. New website work should start from `draft`. Any other
branch is temporary and should be deleted once its work is merged.

## Stack

Plain HTML/CSS/vanilla JS. No framework, no bundler, no `npm install`.
Each page is a hand-written HTML file: `index.html` (with its own
inline `<style>`), the pages in `writing/` (sharing
`writing/writing.css`), and `404.html`, plus the static assets
alongside them.

## Local preview

```bash
# Matches production Workers Static Assets routing (extensionless essay URLs, _headers, 404.html)
npx wrangler dev
```

Or `python3 -m http.server 8000` for quick static checks (note that
plain `http.server` does not emulate Workers extensionless HTML routing
or `_headers`).

## Deployment

Configured for **Cloudflare Workers with Static Assets** (`wrangler.jsonc`,
deployed from `main` via Cloudflare Workers Builds or `npx wrangler deploy`).
**Every push/merge to `main` redeploys the live site automatically.** See
[AGENTS.md](./AGENTS.md) for the branch discipline this requires.

## Domain

- Apex custom domain: `deanbrickland.com`, configured as a Workers Custom
  Domain in `wrangler.jsonc`.
- `www.deanbrickland.com`: redirected (`301`, preserving path and query
  string) to `https://deanbrickland.com` at the edge via a Cloudflare
  Redirect Rule (backed by a proxied DNS record, not attached to the
  Worker).
- DNS and email are managed in **Cloudflare**:
  - Email Routing forwards the site's contact address (the one the
    "Show address" button assembles) to a personal Gmail address. The **catch-all rule is intentionally disabled**
    (set to Drop) to avoid amplifying dictionary-attack spam — don't
    re-enable it.
  - Don't touch DNS records (especially MX) without understanding
    what they serve; breaking them breaks mail delivery, not just the
    site.

## Assets

| File | Purpose |
|---|---|
| `index.html` | Homepage: Focus, About, Writing and Contact sections |
| `404.html` | Custom not-found page, served via `not_found_handling: "404-page"` |
| `writing/` | Writing index (`index.html`), shared stylesheet (`writing.css`), standalone essay HTML pages (served at extensionless `/writing/<slug>` URLs), and essay-specific 1200×630 `-og.png` share cards |
| `feed.xml` | Atom 1.0 feed for essays in `writing/` |
| `wrangler.jsonc` | Cloudflare Workers Static Assets configuration (excluded from asset uploads via `.assetsignore`) |
| `.assetsignore` | Excludes internal repo, config, and script files from Workers Static Assets uploads |
| `_headers` | HTTP security headers (`HSTS`, `CSP`, `X-Frame-Options`, etc.) and static asset `Cache-Control` rules |
| `CNAME`, `_config.yml` | Legacy GitHub Pages config kept excluded from Workers uploads until Pages is retired |
| `robots.txt` | Crawler rules — explicitly allows major AI crawlers (GPTBot, ClaudeBot, PerplexityBot, etc.) |
| `sitemap.xml` | Sitemap: homepage, `/writing/`, and each essay |
| `llms.txt` | Plain-text site summary for LLMs that check this convention |
| `fonts/` | Self-hosted Archivo and IBM Plex Mono (Latin-subset WOFF2) with their SIL OFL licence texts. The site makes no third-party requests |
| `favicon.png`, `apple-touch-icon.png` | Browser tab icon (64×64) and iOS/Safari touch icon (180×180) |
| `logo.png` | "DB" monogram mark, used in the nav and 404 page |
| `portrait.webp` | Headshot, used in the About section |
| `og-image.png` | 1200×630 social share card (Open Graph / Twitter Card image), in the white/charcoal style |
| `card-photo-1.webp`, `card-photo-2.webp`, `card-photo-3.webp` | Dean's own station photographs, cropped for the three focus cards (the greyscale treatment is applied in CSS, not baked in). Each also ships as `-480.webp` and `-800.webp` for `srcset`. The earlier site-plan crops are preserved in the `concept/pine-original` tag |

The page also carries `Person`/`ProfilePage` JSON-LD structured data
and Open Graph/Twitter Card meta tags for search and social previews
— see the `<head>` of `index.html`.

## Checks

```bash
python3 scripts/check.py
```

Runs on every push/PR via `.github/workflows/check.yml`. It checks what
Cloudflare Workers Static Assets (and `_config.yml` while present) would
publish, so an internal/hidden file or a plaintext email address can't
reach the live site unnoticed. A separate weekly read-only workflow
(`.github/workflows/monitor.yml`, which runs from `main`) checks live
availability, `www` → apex `301` redirect, custom `404`, security
headers, and the Cloudflare edge TLS certificate. See
[AGENTS.md](./AGENTS.md) for what `check.py` checks and why.

## More

Development conventions, content rules, and the branch/publish
workflow live in [AGENTS.md](./AGENTS.md) — read that before making
changes.
