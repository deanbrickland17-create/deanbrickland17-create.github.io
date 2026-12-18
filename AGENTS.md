# AGENTS.md

Instructions for any AI coding agent (Codex, Claude Code, etc.)
working in this repo. Read this before making changes — several of
the rules below exist because of mistakes already made and fixed once
in this project's history. Don't repeat them.

## Branch discipline — read this first

> **Currently showing the holding page (since 18 Dec 2026).** `main` was
> switched back to the "New site coming soon" page; the full site and
> writing stay on `draft`. Because `draft` is already merged into `main`,
> merging it again won't republish anything: to go live, revert the
> "Restore holding page" commit on `main` (with Dean's go-ahead).

**Production deploys from `main` to `deanbrickland.com` (via Cloudflare
Workers Static Assets once cut over from GitHub Pages). Every push to
`main` redeploys the live site automatically.** There is no manual
confirmation gate once a commit lands on `main`. Check the Cloudflare
Workers Builds trigger (and Settings → Pages while transitioning) before
changing deployment behavior.

Rules:

- **Never push to `main`** unless the human has explicitly said the site
  should go live now. "Make this change" is not the same instruction as
  "publish this change" — they are two separate asks and the second one
  requires explicit confirmation.
- Treat `draft` as the canonical website development branch. Temporary
  feature branches should start from it, open their pull requests into
  it, and be removed after integration. Publishing means merging `draft`
  into `main`, and only Dean decides when that happens.
- The original visual directions are preserved as
  `concept/pine-original` and `concept/softclub-original` tags. Use
  those tags for reference; do not recreate long-lived style branches.
- This repo holds the website and nothing else. Dean's other projects
  have their own repos (the finance tracker lives in `Financial-Tracker`).
  If a session has been opened in the wrong repo, stop: don't push
  unrelated work here. A `claude/*` or other stray branch whose changes
  have nothing to do with the website was pushed to the wrong repo. Tell
  Dean it can be deleted; don't document it as something to "retain".
- If you're unsure whether the site is currently meant to be live or
  not, ask. Don't infer it from the state of the branch.
- If you discover the site republished unexpectedly, the cause is
  almost certainly a push landed on `main`. Check `git log` on `main`
  before assuming it's a platform-side issue.

## Content rules

- **Never invent facts about Dean.** No fabricated stats, job history,
  article titles/links, credentials, or employer details. If a piece
  of content needs a real fact you don't have, leave it as a visible
  placeholder or ask, rather than writing something plausible-sounding.
- **Writing lives in `writing/`, one standalone HTML page per essay**,
  listed newest-first in the Writing section of `index.html`, in
  `writing/index.html`, in `feed.xml`, in `sitemap.xml`, and in
  `llms.txt`. Only publish pieces Dean has approved.
  Don't invent article titles, dates or content, and never add an entry
  that points at `#`. Pages in `writing/` share `/writing/writing.css`
  (so their CSP uses `style-src 'self'` with no `'unsafe-inline'`) and
  use root-absolute asset paths (`/fonts/...`). Under Workers Static
  Assets (`html_handling: "auto-trailing-slash"`), individual essay
  files are served at extensionless URLs (`/writing/<slug>`, with
  `.html` redirecting via 307), so links, `<link rel="canonical">`,
  `og:url`, JSON-LD, `sitemap.xml`, `feed.xml`, and `llms.txt` must use
  extensionless `/writing/<slug>` URLs.
  Factual claims in an essay link to a source in its Sources list;
  those links open in the same tab, like any reference list.
- Settled word choices — don't silently revert these:
  - "town planner", not "spatial planner"
  - "economy" / "local economic development", not "technology" (the
    site was deliberately repositioned away from a technology framing)
  - No "drawing"/"drawings" in visitor-facing copy (image alt text and
    headings were specifically reworded to avoid this)
  - "Dean Brickland" (no middle initial) in visible text; the nav
    wordmark has no separator character between the names

## Email / anti-scraping — do not regress this

The contact address was harvested by spam bots once already. The fix
in place:

- The contact email is **assembled only after the visitor presses the
  "Show address" button** (`index.html`, near the closing `</body>`).
  It is not written as a plaintext `mailto:` link, inserted into the
  DOM on page load, or stored as a plaintext text node. Keep the
  control a `<button>`: it performs an action, it doesn't navigate.
- The literal address does **not** appear anywhere in the repo:
  not in HTML, JSON-LD, `llms.txt`, or these docs. Write "the contact
  address" instead. `llms.txt` points at `/#contact`.
- **Cloudflare Workers Static Assets uploads every file in the repo root
  that `.assetsignore` does not exclude** — including `.` and `_`-prefixed
  files (other than `.assetsignore`, `_headers`, and `_redirects`). Any
  new internal doc, config, or script must be added to `.assetsignore`
  (and `_config.yml` while it remains in the repo).
- `scripts/check.py` enforces this automatically: it fails if a
  plaintext `name@domain` pattern appears in any text file in the repo
  or if an internal/hidden file would be published. If you need to
  change the contact flow, keep this check passing, don't weaken or
  remove it to make a change land.
- Cloudflare Email Routing catch-all is intentionally **Drop**, not
  forwarding — this is infrastructure config, not something in this
  repo, but don't reference or imply a catch-all setup in any content.

## Design conventions

The current style is a white/charcoal editorial system, defined
entirely as CSS custom properties at the top of the `<style>` block in
`index.html`. `writing/writing.css` and `404.html` repeat the same
tokens:

```
--paper                white ground
--ink                  charcoal text (16:1 on paper)
--ink-soft             body copy (6.0:1)
--ink-faint            small mono labels (5.1:1, AA) -- do not lighten
--line, --line-strong  hairline dividers / row rules
--surface              ground behind images
```

Structure is hairline rules and rows rather than cards or filled
pills: uppercase mono labels, underlined text links with a `↗`
arrow, small radii (`--radius: 3px`), greyscale photography (applied
in CSS, not baked into the files). Sections are lettered A–D in scroll
order (Focus, About, Writing, Contact) -- keep the letters in the
order they appear on the page.

The former dark pine/cream/lime identity is archived at the
`concept/pine-original` tag.

Another direction ("Gen X Soft Club" — cool greys, washed denim/sage,
lowercase Helvetica, blue-cast imagery) is archived at the
`concept/softclub-original` tag. If asked to restyle:

- Change tokens, not one-off hex values scattered through rules. Every
  color in the page should trace back to a `:root` custom property.
- Check contrast for every new text/background pair (small text needs
  4.5:1). The original `--ink-faint` (`#7B7E84`) failed at 4.07:1 and
  was darkened.
- The site has no build step and no bundler. Don't introduce one for
  a styling change — plain CSS (the `<style>` block in `index.html`,
  `writing/writing.css` for essays) is the convention here, on purpose,
  for a site this size.
- Preserve the responsive breakpoints (`840px`, `480px`) and the
  `prefers-reduced-motion` handling already in place. Below 840px the
  header wraps to two rows; the section links stay visible. Don't hide
  navigation on small screens.
- **New-tab links** (only LinkedIn, at present) keep `rel="noopener"`
  and a visually hidden `<span class="sr-only"> (opens in a new tab)</span>`,
  because the `↗` arrow is hidden from screen readers.
- **Card photos ship in three widths** (`card-photo-N-480.webp`,
  `-800.webp` and the 1200px original) via `srcset`/`sizes`. If a photo
  changes, regenerate all three.
- **No third-party requests.** Fonts are self-hosted in `fonts/` (two
  Latin-subset WOFF2 files plus their OFL licence texts). Don't add a
  Google Fonts, CDN or analytics link: it would send every visitor's IP
  address to another company. If a new font is needed, download it into
  `fonts/` with its licence file and add a `@font-face` rule.
- Any new branch should fork from `draft` (which carries the current
  content/SEO/anti-scraping baseline), not from `main`.
- **`404.html` has its own inline `<style>` block and does not share
  `index.html`'s `:root` tokens** (it's a standalone minimal page, kept
  deliberately small). Every URL in it must be root-absolute (`/logo.png`,
  `/fonts/...`): Cloudflare Workers (`not_found_handling: "404-page"`)
  serves it for missing paths at any depth, where relative URLs break.
  It is `noindex`. If you change the active palette/type on a branch,
  update `404.html` to match by hand — otherwise a broken link drops
  visitors onto what looks like a different site.

## Testing expectations

Before committing:

1. **Run the checker**: `python3 scripts/check.py` (add `--no-network`
   in a sandboxed environment with no outbound access). It works out
   which files Cloudflare Workers Static Assets (honouring `.assetsignore`)
   and Jekyll (`_config.yml`, while present) would publish, and checks
   for broken local links, images (`src` and `srcset`), CSS `url()`
   assets inside `<style>`/`style=""` and `.css` files, `og:image`
   targets, dead `#fragment` anchors (including cross-page ones),
   relative URLs in `404.html`, `.html` on-site URLs that would 307-redirect
   under `auto-trailing-slash`, duplicate IDs, image dimensions and `alt`
   attributes, document landmarks/headings, safe new-tab links, metadata,
   JSON-LD syntax and membership ranges, CSP inline `<script>` SHA-256
   hashes (prints the exact hash to update if you edit an inline script),
   `sitemap.xml`/`feed.xml`/`llms.txt` targets, pages missing from the
   sitemap, published internal/hidden files, and a plaintext email
   address in any text file in the repo. This also runs automatically
   in CI via `.github/workflows/check.yml` on every push and PR.
2. **Visually check both a mobile (~390px) and desktop (~1280px)
   viewport** after any layout or copy change, on every page you
   touched — the pages use hand-written responsive CSS, not a framework
   with guardrails. Confirm no horizontal overflow.
3. **Validate the JSON-LD** stays valid JSON (the checker does this,
   but worth knowing: it's the `<script type="application/ld+json">`
   block in `<head>`).
4. If the change touches images, keep an eye on file size — everything
   in this repo is hand-optimized (WebP, compressed) specifically to
   keep the page light; don't drop in an unoptimized multi-MB source
   image.

## Commands

```bash
# Local preview matching production Workers Static Assets routing and _headers
npx wrangler dev

# Fallback static preview (does not emulate extensionless essay URLs or _headers)
python3 -m http.server 8000

# Run all checks (local files only, no network)
python3 scripts/check.py --no-network

# Run all checks (also probes external links, best-effort/non-fatal)
python3 scripts/check.py
```

There is no install step, no lockfile, and no `package.json` — nothing
to run before `scripts/check.py` works.
