# frontend-design apply report

Direction (from the caller's brief, "just build it"): the game's Atlas Plate on a lit light table. Water glass with the logo's 8-unit grid; text on paper plates with a heavy outer line and a fine inner neat line; letter-spaced Cormorant SC plate titles; EB Garamond text; one carmine accent, used as the dashed red pencil crease; the tone legend reproduced as the in-game TONE / LAYERS table. The thing to remember: the page looks like the game's own screens.

Files: index.html, privacy.html, support.html (restyled, privacy text unchanged), new site.css, fonts/*.woff2 + OFL licences, img/*.webp.

Result: COMPLETE. Shared design system written for all three pages; real screenshots in the hero; the fake button replaced by a status line.
Evidence:
- Contrast (WCAG 2.x), lowest text pair 5.49:1 (carmine link on a grid line #E1EDE8). Ink on Water 14.47, ink on paper 14.70, Peak (muted) on Water 6.70 / paper 6.81 / grid line 6.14, carmine on Water 5.99 / paper 6.09, skip link Water on ink 14.47.
- Responsive: Playwright Chromium at 1280, 768, 390 and 320 px, scrollWidth equals viewport on all 3 pages (no horizontal overflow).
- Links: every local href/src/srcset and #fragment resolves; JSON-LD parses; no third-party requests (fonts and images are local).
- build: not run (no command). sync: fetch ok; pull skipped (branch `worktree-s9-site` has no remote; caller merges).
Uncertainty: lab renders only, not a real iPhone or VoiceOver. `audit_seo.py` flags the support page's Settings image as lazy "first image"; it is far below the fold, so lazy is intended.
Decision: No approval needed.
