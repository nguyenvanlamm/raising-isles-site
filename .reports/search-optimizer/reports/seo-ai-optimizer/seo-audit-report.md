# SEO & AI-bot audit: Raising Isles site

> Orchestrated by: search-optimizer · evidence-dir: `.reports/search-optimizer/evidence` · skip-checks: none (case A)
> Repo: `raising-isles-site` (branch `worktree-s9-site`) · Framework: generic HTML (3 static pages on GitHub Pages)
> Date: 2026-12-08 · Audit script: `seo-ai-optimizer/scripts/audit_seo.py`

## Before (audit script on the committed files, plus the deployed copies in evidence/)

| Severity | File | Finding |
|---|---|---|
| Warning | index.html | Missing `og:image` (no social card image) |
| Info | index.html | No Twitter Card tags |
| Warning | privacy.html, support.html | No Open Graph tags |
| Warning | privacy.html, support.html | No JSON-LD |
| Info | privacy.html, support.html | No Twitter Card tags |
| Warning | project | No `robots.txt` in the site path (live `/raising-isles-site/robots.txt` = 404) |
| Warning | project | No `sitemap.xml` (live 404 at the site path and at the host root) |
| Info | project | No `llms.txt` (live `/raising-isles-site/llms.txt` = 404) |
| Info | project | No `.well-known/ai-plugin.json` (optional; not applicable: the site has no API) |
| Manual | index.html | JSON-LD was a bare `VideoGame` with no `MobileApplication` type, no image, no offers, no FAQ, no "coming soon" wording |
| Manual | index.html | Favicon was an ad-hoc inline SVG in old colours, not the brand mark; no apple-touch-icon |
| Manual | host root | `https://nguyenvanlamm.github.io/robots.txt` and `/llms.txt` (served by the separate `nguyenvanlamm.github.io` repo) list ~50 sibling sites but not Raising Isles |

Canonical links were already present and correct on all three pages. Titles and descriptions existed.

## Plan (approved by the caller's S9 brief: sitemap, robots, llms.txt, OG/Twitter + og image, canonical, JSON-LD VideoGame/MobileApplication, "coming soon", no price beyond "free with optional purchases", no App Store URL)

1. `robots.txt` at the site path: allow all, explicit AI-bot group, Content-Signal, Sitemap line, with a note that crawlers read only the host-root copy.
2. `sitemap.xml` with the three pages.
3. `llms.txt` with key facts (coming soon, no store link yet, 24 × 6 = 144 isles, tones, privacy) and page links.
4. `og-image.jpg` 1200×630 from the real game screenshots in brand colours and fonts; OG + Twitter tags on all pages.
5. index.html JSON-LD `@graph`: `WebSite` + `["VideoGame","MobileApplication"]` (offers price 0, `isAccessibleForFree`, privacy policy, no store URL) + `FAQPage` matching the visible FAQ (a visible "When can I play?" item was added).
6. privacy.html (`WebPage`) and support.html (`ContactPage`) JSON-LD with breadcrumbs.
7. Brand favicon (`favicon.svg` from the game's logo kit) and `apple-touch-icon.png`; `theme-color` set to brand Water `#EAF7F2`.
8. Meta description trimmed to 145 characters.

## After (validation re-run)

`audit_seo.py` on the repo: **0 critical**, 0 warnings in the site files. The only remaining hits are on
`.reports/search-optimizer/evidence/page.html` (the pre-fix live capture, kept as evidence) and the
optional `.well-known/ai-plugin.json` info line. JSON-LD on all three pages parses as JSON.

## Step 8: agent readiness

REUSED: the orchestrator's isitagentready.com scan (`evidence/agent-readiness/scan.json`,
scannedAt 2026-12-08T07:08:36Z) scored **2/5 Bot-Aware** (4 pass, 14 fail, 6 neutral). It predates
these fixes; they go live only after the branch is merged and Pages redeploys. No second scan ran.

## Not fixable in this repo

- Host-root `robots.txt` / `llms.txt`: add `Sitemap: https://nguyenvanlamm.github.io/raising-isles-site/sitemap.xml`
  and a Raising Isles line to the `nguyenvanlamm.github.io` repo. Crawlers ignore `robots.txt` below the host root.
- Research step (latest best-practice web search) was not run in this orchestrated pass; embedded references were used.

Result: COMPLETE — all planned items applied and validated; host-root listing is a follow-up in another repo.
