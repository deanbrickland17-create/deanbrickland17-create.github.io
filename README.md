# deanbrickland.com

Personal website for Dean Brickland — town planner and member of the
Irish Planning Institute. A small static site with no build step: a
one-page homepage, a writing section of standalone essays, and an
Atom feed.

## Status

The site is live at `deanbrickland.com`, served by GitHub Pages from
`main`. Changes are made on `draft` and reach the live site only when
`draft` is merged into `main`, which needs Dean's explicit approval.

## Branches

| Ref | Purpose |
|---|---|
| `main` | Production-only GitHub Pages source; every push to it goes live |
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

```
python3 -m http.server 8000
```

then open `http://localhost:8000/`. Any static file server works —
there's nothing to build.

## Deployment

Hosted on **GitHub Pages**, deployed from a branch (Settings → Pages →
Build and deployment → Source). **Every push to whichever branch is
set as the Pages source redeploys the live site immediately** — there
is no staging step and no build to wait on. See
[AGENTS.md](./AGENTS.md) for the branch discipline this requires.

## Domain

- Custom domain: `deanbrickland.com`, set via the `CNAME` file at the
  repo root (required by GitHub Pages — don't remove it).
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
| `404.html` | Custom not-found page, auto-served by GitHub Pages |
| `writing/` | Writing index (`index.html`), shared stylesheet (`writing.css`), standalone essay HTML pages, and essay-specific 1200×630 `-og.png` share cards |
| `feed.xml` | Atom 1.0 feed for essays in `writing/` |
| `CNAME` | Custom domain config for GitHub Pages |
| `_config.yml` | Tells GitHub Pages' Jekyll build not to publish internal files (`README.md`, `AGENTS.md`, `scripts/`) |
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

```
python3 scripts/check.py
```

Runs on every push/PR via `.github/workflows/check.yml`. It also
checks what GitHub Pages would publish, so an internal file or a
plaintext email address can't reach the live site unnoticed. A
separate weekly read-only workflow (`.github/workflows/monitor.yml`,
which runs from `main`) checks live availability, security
headers, and both the Cloudflare edge and GitHub Pages origin TLS
certificates. GitHub Pages can't set response headers, so the headers
it expects (including `Strict-Transport-Security` and a CSP with
`frame-ancestors 'none'`) must be added by Cloudflare; if they aren't,
the monitor fails. See [AGENTS.md](./AGENTS.md) for what `check.py` checks
and why.

## More

Development conventions, content rules, and the branch/publish
workflow live in [AGENTS.md](./AGENTS.md) — read that before making
changes.
