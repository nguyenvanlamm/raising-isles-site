# Usability Review: Raising Isles landing, privacy and support pages

> Orchestrated by: design-optimizer
**Result:** COMPLETE — 6 issues (0 🔴 · 4 🟡 · 2 🟢); 10 of 10 applicable lenses scored

Evidence: `.reports/design-optimizer/evidence/screenshots/` (Playwright/Chromium, file:// render of commit 968a4d3 at 1280×800 and 390×844), `index.html`, `privacy.html`, `support.html`.
Not tested: real iPhone Safari, VoiceOver, keyboard-only walk-through (only focus styles read from CSS).

## Thinking Cost: MODERATE

> The biggest pause: a red, raised button reads "Coming soon to the App Store", so it looks like a download link, yet it only scrolls to the bottom of the page, where a second fake button sits.

## Scorecard

| Lens | Score | Why |
|---|---|---|
| Self-evidence | 7/10 | Headline says what you do; "tracing film" and "light table" need the picture to land |
| Scanning | 7/10 | Clear H2 per section; three-card grids repeat three times and blur together |
| Visual hierarchy | 6/10 | The fake button is the heaviest element on the page and leads nowhere |
| Word economy | 7/10 | Lede is 38 words; trust row is tight |
| Navigation | 8/10 | Simple header nav; footer links to privacy and support |
| Trunk test | 7/10 | Wordmark is plain text, no logo; privacy/support are a different, plainer design |
| Landing clarity | 6/10 | Hero art is an abstract hill diagram, not the game; you cannot see what you would play |
| Affordances | 5/10 | Two non-actions styled as buttons (`a.cta[href="#get"]`, `span.cta[role=note]`) |
| Mobile | 7/10 | Hero art drops below the fold at 390 px; first nav link hidden under 780 px |
| Goodwill | 9/10 | No ads, no account, no timers stated up front; FAQ answers the real questions |

## Issues

### 🟡 Fake download button
- **Problem:** `Coming soon to the App Store` is styled as a raised carmine button and is a link.
- **Impact:** People tap it expecting the store, land on the page footer, and tap the second fake button there.
- **Fix:** Make it a plain status line (text with a small marker), not a link or button; drop the boxed `span.cta` at the bottom too.
- **Where:** `.hero a.cta`, `#get span.cta`

### 🟡 Hero does not show the game
- **Problem:** The hero illustration is a generic three-layer hill, not the real light table, sketch and tool rail.
- **Impact:** Visitors cannot judge whether they want to play; the core twist (tone = layer count) is not visible.
- **Fix:** Put the real game screenshot in a phone frame in the hero; show the sea chart and Charted! screens lower down.
- **Where:** `.hero figure.table`

### 🟡 Sub-pages look like a different site
- **Problem:** privacy.html and support.html are a bare single column with system sans text and no logo.
- **Impact:** Trunk test weakens; users arriving from the App Store listing may doubt it is the same game.
- **Fix:** Share the landing page's header (logo + wordmark + nav), type and footer.
- **Where:** `privacy.html`, `support.html` `<header>` and `<style>`

### 🟡 Hero art falls below the fold on phones
- **Problem:** At 390×844 the illustration starts at y≈620, under a long lede.
- **Impact:** Mobile visitors see only text first.
- **Fix:** Shorter lede, and on small screens put the phone frame directly after the headline.
- **Where:** `.hero` at `max-width: 780px`

### 🟢 Repeated three-card grids
- **Problem:** Three sections use identical 3-card grids.
- **Impact:** Sections blur together when scanning.
- **Fix:** Pair one grid with a screenshot (how it works + Charted!, chart + sea chart).
- **Where:** `.grid3`

### 🟢 Wordmark without the mark
- **Problem:** Header shows "Raising Isles" in a generic bold serif; the logo kit's mark is unused.
- **Impact:** Weaker recognition against the app icon.
- **Fix:** Use the logo mark + wordmark in brand type.
- **Where:** `header.top .brand`

## Page Flow Analysis
Hero (what it is) → Thickness is the picture (the twist) → How it works (3 steps) → Chart (content + helpers) → FAQ → Coming soon. Order is sound; the problem is the two fake actions at the start and end.
