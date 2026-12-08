# Search Optimization: https://nguyenvanlamm.github.io/raising-isles-site/

Run: search-optimizer · 2026-12-08T07:20Z · branch: web (repo + live URL)
Evidence: .reports/search-optimizer/evidence/manifest.json · scan case: A
Members: seo-ai-optimizer √ COMPLETE · website-agent-readiness √ PASS (2/5 Bot-Aware, scanned once; no issues filed) · viral-product-evaluator — skipped here (run once for the whole S9 stage under design-optimizer: `.reports/design-optimizer/reports/viral-product-evaluator/`)

## Summary
- Agent-readiness score: **2/5 Bot-Aware** (4 pass · 14 fail · 6 neutral). The scan predates every fix below; a re-scan after merge + Pages deploy is a new decision.
- SEO before: 0 critical · 6 warning · 4 info. After: 0 critical · 0 warning in site files.
- Findings: 0 P0 · 4 P1 · 3 P2 · 2 P3 (scan rows for robots/sitemap/crawler merged into the seo rows)

## Web findings

| ID | Pri | Check | Finding | Evidence | Owner | Also reported by | Fix route / status |
|---|---|---|---|---|---|---|---|
| S-01 | P1 | robots-sitemap | No sitemap.xml for the site (404 at path and host root); no robots.txt at the site path | evidence/manifest.json files | seo-ai-optimizer | scan: `discoverability.sitemap` pass only via host-root robots of sibling sites | **Fixed**: `sitemap.xml`, `robots.txt` added |
| S-02 | P1 | meta-tags | No og:image / Twitter card on index; no OG on privacy/support | audit_seo.py; evidence/head.json | seo-ai-optimizer | — | **Fixed**: 1200×630 `og-image.jpg` from real screenshots; OG + Twitter on all 3 pages |
| S-03 | P1 | structured-data | JSON-LD was a bare VideoGame; none on privacy/support | evidence/head.json jsonld | seo-ai-optimizer | — | **Fixed**: WebSite + VideoGame/MobileApplication + FAQPage on index; WebPage/ContactPage + breadcrumbs on the others; "coming soon", price 0 only, no store URL |
| S-04 | P1 | robots-sitemap | Host-root robots.txt and llms.txt (repo `nguyenvanlamm.github.io`) list ~50 sibling sites but not Raising Isles; crawlers only read the host-root robots.txt | evidence/robots.txt, evidence/llms.txt | seo-ai-optimizer | scan: robotsTxt pass (host root) | **Not done (other repo)**: add `Sitemap: https://nguyenvanlamm.github.io/raising-isles-site/sitemap.xml` and an llms.txt line there |
| S-05 | P2 | llms-txt | No llms.txt at the site path | manifest: 404 | seo-ai-optimizer | — | **Fixed**: `llms.txt` with key facts and page links |
| S-06 | P2 | crawler-access | No explicit AI-bot group | robots.txt absent at path | seo-ai-optimizer | scan: robotsTxtAiRules pass, contentSignals pass (host root) | **Fixed**: explicit allow for GPTBot, ClaudeBot, PerplexityBot, Google-Extended, Applebot-Extended, CCBot etc. + Content-Signal |
| S-07 | P2 | meta-tags | Favicon was an inline SVG in off-brand colours; no apple-touch-icon; theme-color off-brand | index.html head | seo-ai-optimizer | — | **Fixed**: brand `favicon.svg`, `apple-touch-icon.png`, theme-color #EAF7F2 |
| S-08 | P3 | markdown-pages | No `Accept: text/markdown` negotiation | scan `contentAccessibility.markdownNegotiation` fail | website-agent-readiness | — | Not fixable on GitHub Pages (no content negotiation); llms.txt gives the markdown summary |
| S-09 | P3 | agent-readiness-scan | Link headers, DNS-AID, search-for-agents, API catalog, OAuth/OIDC, auth.md, MCP card, A2A card, agent-skills index, WebMCP, ARD, PAP all fail | scan.json; reports/website-agent-readiness/agent-ready-plan.md (14 tasks) | website-agent-readiness | — | Not fixable/applicable: GitHub Pages cannot set headers or DNS, `/.well-known/` lives at the host root (other repo), and the site has no API, auth or agent tools to describe. No issues filed. |

## Skipped (owned elsewhere)
| Check | Skipped by | Owner |
|---|---|---|
| virality | search-optimizer (this pass) | viral-product-evaluator, run once under design-optimizer in the same stage |

## Not covered
| Check | Reason |
|---|---|
| ai-actions | No web-branch member evaluates it; covered by design-optimizer's ux-ax-review in the same stage |

## Member reports
- reports/seo-ai-optimizer/seo-audit-report.md
- reports/website-agent-readiness/agent-ready-plan.md and `.agent-ready/` (scan.json, fixes.md, triage.json)

## Next step
Merge and deploy, then (optional) re-scan with isitagentready.com and update the host-root robots.txt/llms.txt in the `nguyenvanlamm.github.io` repo.
