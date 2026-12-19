# Test report — Phase 15 final dashboard (19/12/2026)

## A. Automated functional tests of the new dashboard (37/37 pass)

Run with jsdom (real page JavaScript, real data; no layout engine). Script: `build/functional_tests.js`, results: `build/functional_test_results.json`.

| Test | Result |
|---|---|
| Page script runs, 8 tabs, overview first, 8 KPI tiles | pass |
| "Tous" lists all 665 products, each exactly once (34 pages walked) | pass |
| Every card holds all its offers and human decisions (0 mismatch) | pass |
| Offers by class preserved: 363 / 570 / 106 | pass |
| Tab counts: Exactes 283, Possibles 379, Variantes 78 products | pass |
| Search by ERP code (80326 → 1 product) | pass |
| Search by name, accent/case-insensitive ("tire-lait momcozy") | pass |
| Filters: competitor, category, without official photo, competitor cheaper, HIGH risk | pass |
| Empty-result message | pass |
| Sort by biggest undercut (first = 73816, −56.1 %) | pass |
| Inside every card, offers ranked cheapest → most expensive per class (all 665 cards) | pass |
| Every displayed TND difference equals competitor − ERP price (all cards) | pass |
| No difference shown when the competitor price is missing | pass |
| Promo / regular price labels present | pass |
| 37 human decisions listed, verbatim | pass |
| AI section labelled AI-only; 46 promotion candidates, 9 high-risk, 45 spot-check | pass |
| Jump from a table row to the product card | pass |
| Photo section and test button present | pass |
| All links https or in-page; external links rel=noopener | pass |
| Images lazy-loaded with no-referrer | pass |
| Every official image path points to an existing file (351) | pass |
| A failing image is replaced by an explicit placeholder | pass |
| No JavaScript errors | pass |

## B. Image file checks

351/351 official files decode, 0 blank, 0 duplicates, 351/351 checked by eye on contact sheets (`build/sheets/`). See IMAGE_COVERAGE_REPORT.md.

## C. Browser tests

Live page (current production, `main`), cloud browser, 19/12 ~10:45 UTC:
- 1280 px: loads; official and competitor photos display on the first cards (01410 sweetbaby, others); one card per pair (grouping defect confirmed); browser reported console errors/warnings (text withheld by the test tool).
- 500 px: no horizontal overflow seen at the top of the page; filters wrap; images keep proportions.
- Competitor photo direct load: mymaterna 150760 loads (800×800).

New version: **not yet tested in a real browser.** No browser can run on my side (installing a local headless browser was refused), and the cloud browser can only open the new version once it is online. I asked whether I may open the branch copy through a public preview link (raw.githack.com); Render is not involved. Once allowed, the plan is: 1280, 1024, 768 and 500 px screenshots, tab/filter/search checks, console check, and one run of the in-page photo test to count which of the 843 competitor photo addresses load.

Mobile 375 / 390 px: the cloud browser's minimum width is 500 px, so these widths cannot be rendered here. The layout was designed for them: single-column cards under 820 px, official block as a compact row, competitor grid `minmax(min(100%,215px),1fr)` (one column on phones), tabs scroll sideways, every text block wraps long words, `overflow-x:hidden` on the page. Please check on your phone, or I can do it from 500 px upward once the preview is allowed.

## D. Safety of the run

Nothing deployed; Render settings only read (deploys `main` only, previews off); `main` unchanged at `ad17b39`; new work on branch `phase15-final-audit`.
