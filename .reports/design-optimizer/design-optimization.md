# Design Optimization: https://nguyenvanlamm.github.io/raising-isles-site/

Run: design-optimizer · 2026-12-08T07:45Z · mode: apply (caller's S9 brief named the fixes)
Evidence: .reports/design-optimizer/evidence/manifest.json · AX ownership case: A (reused search-optimizer's isitagentready.com scan, scannedAt 2026-12-08T07:08:36Z; no second send)
Members: dont-make-me-think √ COMPLETE · ux-ax-review √ PASS (validator PASS) · website-agent-readiness √ PASS (2/5 Bot-Aware, reused) · viral-product-evaluator √ PASS (55/100 Needs work) · frontend-design √ COMPLETE (apply)

## Summary
- Thinking cost (dont-make-me-think): MODERATE before apply
- Agent-readiness score: 2/5 (scanned once, before any S9 change was deployed)
- Virality score: 55/100 before apply (pricing/testimonial/founder principles fail by design for an unreleased free game)
- Findings: 0 P0 · 4 P1 · 3 P2 · 2 P3 (5 cross-member duplicates merged)

## Findings

| ID | Pri | Check | Finding | Evidence | Owner | Also reported by | Fix route / status |
|---|---|---|---|---|---|---|---|
| D-01 | P1 | conversion | Fake download button: a raised carmine link "Coming soon to the App Store" scrolls to #get, where a second boxed fake button sits | evidence/page.html `.hero a.cta`, `#get span.cta` | ux-ax-review (F3) | dont-make-me-think (Affordances 5/10), viral-product-evaluator (#28 FAIL) | **Applied** (frontend-design): plain status line, not a link or button |
| D-02 | P1 | conversion | The page never shows the game; the hero is an abstract hill SVG | screenshots/index-*-fold.webp | ux-ax-review (F3) | dont-make-me-think (Landing 6/10), viral-product-evaluator (#10 FAIL, #20 PART) | **Applied**: real screenshots as local webp: game + home in the hero, Charted! in How it works, Sea Chart in the chart section, Settings on support |
| D-03 | P1 | brand | Palette, type and logo off-brand (#A3213A, sepia tones, Georgia + system sans, no mark) | index.html :root | ux-ax-review (F1) | dont-make-me-think (wordmark without mark) | **Applied**: brand tokens, self-hosted EB Garamond + Cormorant SC (OFL), logo mark in header, Atlas Plate panels |
| D-04 | P1 | brand | privacy.html and support.html look like a different site | screenshots/privacy-*, support-* | ux-ax-review (F2) | dont-make-me-think | **Applied**: one shared `site.css`, same header/nav/footer, text on a plate |
| D-05 | P2 | responsive | Hero art below the fold at 390 px | screenshots/index-mobile-fold.webp | ux-ax-review (F4) | dont-make-me-think (Mobile 7/10) | **Applied**: phone frame placed right after the headline under 880 px |
| D-06 | P2 | clarity | Three identical 3-card grids blur together; 01/02/03 labels | index.html `.grid3`, `.num` | dont-make-me-think | — | **Applied**: plate + tone table, steps beside a screenshot, chart beside a screenshot; numbered labels removed |
| D-07 | P2 | virality | Numbers (144 isles, 24 Surveys) absent from the hero | index.html hero | viral-product-evaluator | — | **Applied**: "144 isles · 24 Surveys · 6 Leaves each" in the hero |
| D-08 | P3 | accessibility | No `<main>` landmark or skip link | index.html body | ux-ax-review (F5) | — | **Applied** on all three pages |
| D-09 | P3 | agent-readiness-scan | 14 scan checks fail (Link headers, markdown negotiation, DNS-AID, /.well-known agent/API/auth manifests) | evidence/agent-readiness/scan.json | website-agent-readiness | — | Not fixable/applicable on a GitHub Pages project site with no API; see search-optimizer report. No issues filed |

## Skipped (owned elsewhere)
| Check | Skipped by | Owner |
|---|---|---|
| clarity | ux-ax-review | dont-make-me-think |
| robots-sitemap, markdown-pages, crawler-access | ux-ax-review | website-agent-readiness (case A) |

## Covered without findings
| Check | Owner | Status |
|---|---|---|
| performance | ux-ax-review | pass (static pages; after apply: 15 KB HTML, 12 KB CSS, 4 woff2 = 108 KB, hero images 14–31 KB webp, below-fold images lazy) |
| structured-data, llms-txt | ux-ax-review | pass (added by search-optimizer in the same stage) |
| ai-actions | ux-ax-review | not applicable (3-page static marketing site) |
| meta-tags | viral-product-evaluator | pass (#5 OG image) |

## Not covered
| Check | Reason |
|---|---|
| — | every canonical check has an owner |

## Member reports
- reports/dont-make-me-think/usability-review.md
- reports/ux-ax-review/UX_AX_REVIEW.md, ux-ax-findings.json
- reports/viral-product-evaluator/viral-evaluation.md
- search-optimizer's reports/website-agent-readiness/ (scan reused; agent-ready-plan.md)
- reports/frontend-design/apply-report.md
- after-screenshots/ (1280, 768, 390, 320 px after apply)
