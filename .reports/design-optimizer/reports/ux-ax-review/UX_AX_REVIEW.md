# UX / AX Review: Raising Isles site

## Executive Summary
Outcome: PASS (all 12 aspects have a status; four skipped as owned elsewhere). Strengths: tiny fast pages, honest copy, valid JSON-LD and llms.txt, contrast already >= 5.59:1. Top priorities: F3 fake download button + no real screenshot (P1), F1 off-brand look (P1), F2 sub-pages diverge (P1).

## Scope and Evidence
Orchestrated by design-optimizer; evidence-only mode over `.reports/design-optimizer/evidence/` (captured 2026-12-08, commit 968a4d3). Sample: index, privacy, support. Tools: Playwright Chromium screenshots, source reading, WCAG contrast math. Not available: real device, screen reader, field data.
- E1: evidence/screenshots/index-desktop-fold.webp, index-mobile-fold.webp — Hero shows an abstract three-layer hill SVG and a raised carmine 'Coming soon to the App Store' button; at 390 px the art starts below the fold
- E2: index.html <style> :root — Palette #A3213A/#E2D3B6/#C2A57D/#7A5D3F and fonts Iowan/Palatino/Georgia + system-ui differ from the brand kit (Water #EAF7F2, Shore #BFCAB6, Hill #969371, Peak #64533D, carmine #B0263B, ink #2A2019; EB Garamond, Cormorant SC); the logo mark is unused
- E3: index.html .hero a.cta[href='#get'], #get span.cta[role=note] — Two non-actions are styled as buttons; the hero one is a link that only scrolls to #get
- E4: evidence/screenshots/privacy-desktop-fold.webp, support-desktop-fold.webp; privacy.html, support.html <style> — Sub-pages use a different, plainer layout: no nav, system sans body, no logo
- E5: scratchpad contrast.py on index.html colours — Lowest text pair measured 5.59:1 (#FBF5EC on #7A5D3F); body muted 6.54:1; all >= 4.5:1
- E6: index.html body — No <main> landmark and no skip link; headings h1 > h2 > h3 in order; focus-visible outline defined
- E7: git ls-files sizes at 968a4d3 — index.html 17 KB, no images or web fonts loaded; og-image.jpg only used by social cards
- E8: index.html JSON-LD; llms.txt; reports/website-agent-readiness scan.json (reused, 2026-12-08T07:08Z) — WebSite + VideoGame/MobileApplication + FAQPage JSON-LD parse and match visible FAQ; llms.txt present with page links

## Human UX
- clarity: not-tested — skipped — owned by dont-make-me-think
- brand: issues — Off-brand palette, fonts and missing logo; sub-pages diverge
- responsive: issues — Hero art below the fold at 390 px
- accessibility: issues — Contrast passes; missing main landmark/skip link
- performance: pass — Tiny static pages, no render-blocking third parties
- conversion: issues — Fake download button; no product screenshot

## AI/Search AX
- robots-sitemap: not-tested — skipped — owned by website-agent-readiness
- structured-data: pass — JSON-LD parses and matches visible content
- markdown-pages: not-tested — skipped — owned by website-agent-readiness
- llms-txt: pass — llms.txt present with facts and page links
- crawler-access: not-tested — skipped — owned by website-agent-readiness
- ai-actions: not-applicable — Three-page static marketing site; llms.txt covers machine reading, no copy/share-to-AI action needed

## Prioritized Findings
- F1 (brand, observed, high/high): Site palette, type and logo do not follow the brand kit. Evidence E2. Recommendation: Use the brand tokens (Water/Shore/Hill/Peak/carmine/ink), self-hosted EB Garamond + Cormorant SC (OFL) and the logo mark
- F2 (brand, observed, medium/high): Privacy and support pages look like a different site. Evidence E4. Recommendation: Share one stylesheet, header with logo and nav, and footer across all three pages
- F3 (conversion, observed, high/high): Fake download button and no real product image. Evidence E1, E3. Recommendation: Replace both fake buttons with a plain 'Coming soon to the App Store' status line; show the real game screenshots (local webp) in the hero and sections
- F4 (responsive, observed, medium/high): Hero image falls below the fold on phones. Evidence E1. Recommendation: Shorter lede and a compact phone frame placed right after the headline under 780 px
- F5 (accessibility, observed, low/high): No main landmark or skip link. Evidence E6. Recommendation: Wrap content in <main id=main> and add a visible-on-focus skip link (WCAG 2.4.1, 1.3.1)

## Improvement Plan
- T1 phase 1 P1 (F1, F2; design/frontend; M; deps none): Apply brand tokens, self-hosted fonts and shared layout to all pages. Impact: Site reads as the same product as the app icon and screenshots. Accept: All text colour pairs >= 4.5:1 measured; Fonts load from ./fonts/*.woff2 only (no third-party requests); privacy.html and support.html share header, type and footer with index.html
- T2 phase 1 P1 (F3; design/frontend; S; deps ['T1']): Real screenshots in hero; status line instead of fake button. Impact: Visitors see the actual game and are not misled by a non-working button. Accept: Hero shows img/game*.webp served locally; No element styled as a button says Coming soon; the status is plain text and not a link
- T3 phase 1 P2 (F4; frontend; S; deps ['T2']): Mobile hero order and size. Impact: Phone visitors see the game in the first screen. Accept: At 390x844 the phone frame starts above y=844 and there is no horizontal scroll
- T4 phase 1 P3 (F5; frontend; XS; deps ['T1']): Main landmark and skip link. Impact: Keyboard and screen-reader users can jump to content. Accept: Each page has exactly one <main> and a skip link that becomes visible on focus

## Limitations and Next Step
No device or assistive-technology test; no field performance data (the site has no analytics by design). `meta-tags` is not an ux-ax-review aspect (owned by viral-product-evaluator). Artifacts: `reports/ux-ax-review/UX_AX_REVIEW.md`, `reports/ux-ax-review/ux-ax-findings.json`.
Would you like me to implement any of these fixes? Choose the finding/task IDs and scope. (Answered by the caller's S9 brief: T1–T4 approved.)
