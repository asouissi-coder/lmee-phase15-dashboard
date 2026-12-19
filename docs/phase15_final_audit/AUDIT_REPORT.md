# Phase 15 dashboard — final visual and functional audit (19/12/2026)

Scope: the live Phase 15 page (lmee-phase15-dashboard.onrender.com, repo main `ad17b39`) and its source data. Nothing was deployed, Render was not modified, `main` was not touched. The improved dashboard is on the new branch `phase15-final-audit` (commit history below) and in `audit/phase15_final/dashboard/` (+ zip).

## 1. What the live page did wrong

| # | Area | Finding on the live page | Severity |
|---|------|--------------------------|----------|
| 1 | Competitor grouping | One card per (ERP product, competitor) pair: 978 cards for 631 products. 230 products were split over 2 to 6 separate cards; e.g. 15603 shows mymaterna and ptitange as two unrelated cards. No side-by-side comparison. | Critical |
| 2 | Sections | Only Exact / Possible / Spot-check tabs. No SAME_MODEL_DIFFERENT_VARIANT section (106 pairs missing), no human-decision section, no AI recommendation section, no image coverage section, no KPI overview. | High |
| 3 | Price wording | 113 cards print "identique moins cher" when prices are equal; price shown without promo / crossed-out distinction although 305 offers have a struck price recorded. | Medium |
| 4 | Stock | Raw values "Stock : True / False" (924 cards). | Low |
| 5 | Ranking | No ranking of competitors by price (impossible with one card per pair). | High |
| 6 | Performance | 3 MB HTML, all 978 cards in the DOM at once. | Medium |
| 7 | Console | The browser reported console errors/warnings on load (details withheld by the test browser). | Low |
| 8 | Duplicates | The 45 spot-check pairs appear twice (in their class tab and in the Spot-check tab), with a "PENDING" pseudo-class. | Low |
| 9 | Malformed data | Product 16223 (sweetbaby) carried a note instead of an image URL (`…/uploads/ (images-1.jpg, file name only)`). | Low |

## 2. What the new version does

- **One card per ERP product.** Official block (photo, ERP price TTC, official site price with date when recorded, brand, category, official link) and a responsive grid of **all** competitor offers for that product: exact, possible and variant offers and the historical human decisions, never split. 665 products, 1,039 AI offers + 37 human decisions.
- **Each competitor tile:** competitor name (colour-coded), class badge, Phase 15 risk level, competitor photo (or explicit placeholder), product title, reference/SKU as recorded, current price, PROMO badge + crossed-out price when a struck price was recorded (otherwise "prix régulier"), difference vs ERP price in TND and %, stock (in stock / out of stock / not verified), date the price was read, direct link, AI evidence on demand.
- **Ranking:** inside each card, offers are sorted by class then cheapest → most expensive, with a rank badge (1er/3, 2e/3 …) per class. The card summary gives the best and highest exact price.
- **Price rules:** a difference is computed only when both the competitor price and the ERP price exist (22 offers have no price: shown as "Prix non disponible", no calculation). Differences for possible/variant offers are labelled "indicatif"; only exact-match differences feed the KPIs. Prices read 14–16/12/2026; a price older than 14 days would be flagged "ancien" (none today).
- **Navigation:** tabs Vue d'ensemble / Exactes (283 products) / Possibles (379) / Variantes (78) / Tous (665) / Recommandations IA / Décisions humaines (37) / Photos et couverture. Search across ERP code, ERP name, brand, category, competitor name and competitor title (accent- and case-insensitive). Filters: competitor, category, risk, price position, photo status. Sorting: code, name, biggest undercut, most expensive competitor, number of offers, ERP price. Pagination 20 products per page (fast). Links from every table jump to the product card.
- **AI recommendations (separate, not applied):** 46 possible → exact promotion candidates (Phase 15 "LIKELY_RESOLVABLE"), 9 high-risk exact pairs to re-check, 45 spot-check pairs waiting for a human verdict, 121 medium-risk exacts (collapsed).
- **Human decisions:** the 37 historical decisions (03/12/2026) reproduced verbatim in their own table and as blue tiles in the product cards; 5 products exist only through a human decision.
- **Photo section:** coverage KPIs, a "Lancer le test" button that loads every photo in the viewer's browser and lists failures, lists of products without official photo and offers without competitor photo, method note.
- **Overview KPIs:** products, offers by class, products where an exact competitor is cheaper, median exact gap, photo coverage, by-competitor and by-category tables.

## 3. Data integrity

- Source: Phase 14 `merged_final_v1` (1,338 pairs; 363 EXACT / 570 POSSIBLE / 106 VARIANT / 299 NOT_MATCH). The dashboard shows 363 / 570 / 106 unchanged (checked by test). The 299 rejected pairs are counted per product but not shown as offers.
- Risk levels are those of the Phase 15 audit (exact 233 LOW / 121 MEDIUM / 9 HIGH; possible 524 NEEDS_EVIDENCE / 46 LIKELY_RESOLVABLE) — identical to the live page.
- 37 human decisions: copied verbatim from `phase14_human_decisions_carried_verbatim.json`, never merged with AI classes. None of the 37 pairs is in the AI pair set (they were protected in Phase 14), so there is no AI/human conflict to show.
- No classification, price or decision was changed. Phase 14 files, the 18/12 Phase 15 files and the ERP export were only read.
- Products with an exact match: 283 from AI pairs, plus 4 that are exact only through a human decision = 287, matching the Phase 14 summary.
- Data correction (display only): one malformed image path (16223 sweetbaby) is treated as "no photo"; a crossed-out price lower than or equal to the current price is not shown as a promotion.

## 4. Key business figures (exact matches, prices read 14–16/12)

- 363 exact offers on 283 products: 187 cheaper than our ERP price, 127 more expensive, 49 equal; median gap −0.8 %.
- 149 of the 283 products have at least one exact competitor that is cheaper.
- 74 products have exact matches on 2 or 3 competitors (68 on two, 6 on three); 213 products have offers from 2 or 3 competitors in any class — now visible side by side.

## 5. Photos (summary, details in IMAGE_COVERAGE_REPORT.md)

- Official: 351 of 665 products (351 of the 631 in the original scope); 4 recovered today; every file opens, none duplicated, every one checked by eye against its ERP name.
- Competitor: 972 of 1,039 offers have a photo address read from the competitor page; 67 have none.

## 6. Limits

- The cloud browser cannot go below 500 px wide, and no local browser could be started, so 375/390 px were checked by CSS design and by the 500 px run only (see TEST_REPORT.md).
- The competitor-photo loading test in a browser depends on opening the new version online (question pending with Mohamed); the in-page test button lets anyone run it on any machine.

## 7. Files

- `dashboard/` (index.html + images/), `phase15_final_dashboard_audit.zip`
- `IMAGE_COVERAGE_REPORT.md`, `UNRESOLVED.md`, `TEST_REPORT.md`
- `official_images_manifest_final.json` (per photo: source URL, retrieval time, method, verification, size, md5)
- `unresolved_products_missing_official_photo.csv`, `missing_competitor_images.csv`, `other_open_points.csv`
- `build/` scripts (build_data.py, render.py, template.html, make_lists.py, audit_official_images.py, functional_tests.js) and contact sheets `build/sheets/`
- `recovery_dec19/` today's photo recovery log and raw screenshots
- Branch `phase15-final-audit` on asouissi-coder/lmee-phase15-dashboard (Render deploys only `main`; previews are off).
