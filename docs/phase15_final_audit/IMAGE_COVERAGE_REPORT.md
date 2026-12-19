# Image coverage report — Phase 15 final audit (19/12/2026)

Counts below come from the actual files and the data shipped in the dashboard, not from manifest entries alone.

## Official photos (La Mère et l'Enfant)

| Check | Result |
|---|---|
| Products in the dashboard | 665 (631 in the original scope + 29 variant-only + 5 human-decision-only) |
| Products with an official photo file | **351** (52.8 %); 351 of the 631 original-scope products (55.6 %) |
| Files that exist and open without error (PIL decode) | 351 / 351 |
| Blank or near-blank images | 0 |
| Byte-identical duplicates across products | 0 |
| Photo linked to its product by the ERP code in the official page URL | 351 / 351 (347 from earlier passes, 4 today with the "Ref :" line also checked) |
| Visual check against the ERP designation (contact sheets, every photo looked at) | 351 / 351 consistent (type, brand, and colour/size where visible, e.g. 80530/80531/80532 orange/blue/pink scissors, 80773/80774 pink/blue bowls) |
| Image size | 176–327 px wide, median 320 px: these come from the site's search thumbnails or page screenshots, fine for comparison but not print quality |
| Source URL + retrieval time recorded | 351 / 351 in `official_images_manifest_final.json` |
| Path check in the page (every `images/<code>.jpg` referenced exists) | pass (automated test) |
| Loads in a browser | the 347 older files load on the live site (seen in the cloud browser at 1280 px and 500 px); full loading test of all 351 in the new version: see TEST_REPORT.md |

Photos recovered today (19/12): 24766 Coffret naissance Éveil des sens (VTech), 23062 Robot cuiseur Miniland Chefy 6, 34968 Crème hydratante bio Mustela 150 ml, 75565 Housse alèse imperméable 45×85 Roudoudou. Each from the product page on lamereetlenfant.tn whose "Ref" starts with the ERP code; each looked at.

Still without official photo: **314 products** (list: `unresolved_products_missing_official_photo.csv`):
- 60 with an exact match: 22 searched by code today and not listed on lamereetlenfant.tn (a known code, 34968, was found before, during and after, so the search worked); 34 searched on 13/12 with no result (not repeated today, per your rule not to redo finished work); 70131 found but its page images are broken; 3 skipped (71090, 77791, 79371) because an earlier search was stopped by a platform safety check.
- 254 possible-only, variant-only or human-only products: 113 have a known official page URL and were not processed today (about 1 browser call each), 141 have no URL and were never or not recently searched. 77253 stays without photo (site says "simple", ERP says "double").
- The 137 photos that exist only in the Mac repo (`products/own_site_images`) are still not in this repo; copying them in would close most of the gap at no browser cost.

## Competitor photos

| Check | ptitange | sweetbaby | mymaterna | Total |
|---|---|---|---|---|
| Offers | 420 | 416 | 203 | 1,039 |
| Offers with a photo address read from the competitor page | 408 | 380 | 184 | **972** (93.6 %) |
| Offers without photo (placeholder shown) | 12 | 36 | 19 | 67 |

- 843 distinct photo addresses; every address is on the same site as the competitor page it came from (0 cross-site).
- No generic/placeholder file names, except one suspicious name on ptitange for 10370 (`66320-large_default.jpg`, looks like a copied PrestaShop file): kept, flagged.
- 104 photo addresses are used for more than one ERP product. In every case it is the same competitor page proposed for several of our references (sizes or colours). In 9 cases the same page is EXACT for 2–3 ERP codes (e.g. 80530/80531/80532 Chicco scissors orange/blue/pink on one sweetbaby page with colour options): the photo is the page's default picture and may show another colour. The dashboard now says so on those tiles; the classification is unchanged and listed in `other_open_points.csv` for review.
- Competitor photos are not stored in the repo; they load from the competitor site (lazy, no referrer). Sample check today: mymaterna 150760 loaded in the cloud browser (800×800), and on the live site the sweetbaby, ptitange and mymaterna photos on the first cards displayed.
- Browser loading test of all 843 addresses: pending (see TEST_REPORT.md). The dashboard's "Lancer le test" button runs it in any browser and lists failures.

## Placeholders

Every missing photo shows an explicit message instead of an image: "Photo officielle non disponible — non récupérée sur lamereetlenfant.tn", "Photo concurrent non relevée", and if a competitor photo fails to load at view time, "Photo concurrent indisponible — le site concurrent ne l'a pas servie". No generic or substitute images are used.
