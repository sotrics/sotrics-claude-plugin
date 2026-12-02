---
name: sotrics-listing-audit
description: "Runs a Sotrics listing audit (indexing, keyword placement, CTR and CVR problems) from Sotrics live data (Connected mode) or from manually downloaded files (Files mode). Use when the user says listing audit, audit my listing, why is my listing not ranking."
---

# Sotrics Listing Audit

Sotrics tool: Listing optimization (`/listing-optimization`), Listing assistant (`/listing-assistant`).

## 0. Pick the mode
Sotrics tools available → Connected mode (`../../shared/connected-mode.md`). Otherwise Files mode
(`../../shared/download-and-wait-protocol.md`). Say which one you use. Modes can be mixed; label every figure with its source.

| Need | Connected mode (tool) | Files mode (section 2) |
|---|---|---|
| Listing text and images | none: app `/listing-assistant` or copy from the product page | product page / extension copy |
| Organic + sponsored rank of main keywords | `get_rank_tracker` | Rank Collector export or manual check |
| Keyword volume and relevancy | `get_keyword_analysis` (research project) | keyword file from the user |
| CTR / CVR funnel per keyword | `get_search_query_performance` | SQP report |
| Sessions, CVR per ASIN | `get_products` | Business Report |
| Ad search terms | `get_search_terms` (Ads API pending → Files) | SP Search Term Report + Bulk file |
| Shopper complaints for CVR causes | `get_review_intelligence` | reviews pasted by the user |
| Price, Buy Box, stock (CVR causes) | `get_pricing`, `get_inventory` | Business Report, inventory report |

Connected mode: read each response's `source`; `demo` or `unavailable` parts are never shown as the seller's numbers.
Indexing evidence beyond rank: hand off to `sotrics-index-checker`. After the seller applies fixes, offer `record_action` (clear yes first).

Files mode: before requesting any file, read `../../shared/download-and-wait-protocol.md` and follow it exactly (request all files, 5-minute check loop, validate before analysing). Ask the intake questions before doing anything else. Never invent data; log gaps.



Goal: find why a listing is not found (indexing), not clicked (CTR) or not bought (CVR), and say exactly what to change.

## 1. Intake
Marketplace, ASIN(s), main keywords (3-10) or permission to derive them, top 3-5 competitor ASINs.

## 2. Files (follow ../../shared/download-and-wait-protocol.md)
- Listing text and images (copy from the product page or extension)
- Ads Search Term Report (60 days) and Bulk file
- SQP report (Brand Analytics) for the ASIN
- Business Report for the ASIN (sessions, CVR)
- Organic rank for main keywords: from the Rank Collector extension or manual check. If missing, log as a data gap.

## 3. Checks (in order)
1. **Indexing:** average organic rank of main keywords. > 20 = indexing problem, rewrite the listing. 10-20 = run ranking campaigns. Under 10 = fine.
2. **Keyword placement map:** where each main keyword sits (title, bullets, description, backend). Highest-volume keywords go in the title; missing ones get placed.
3. **CTR problems** (SQP click share vs impression share, target CTR = market CTR x 1.10): list keywords with impressions but low clicks; causes are title, main image, price, reviews.
4. **CVR problems** (target CVR = market CVR x 3): list keywords with clicks but no purchases; causes are bullets, images, A+, price, reviews, stock.
5. **Image standards:** white background main image, product fills ~85%, 6-8 image stack, A+ content, video.
6. **Compliance:** no claims Amazon prohibits (medical, "best seller", pricing, competitor names).

## 4. Output
- Findings table: issue, evidence, fix, expected impact, priority.
- Rewrite proposals for title, bullets, backend terms (do not exceed byte/char limits).
- Image gap list with the **sotrics-image-creation** skill as the next step.
- Data gaps.

## Dashboard (final output)
Build the result as a dashboard artifact in the Sotrics app look (../../shared/dashboard-style.md). Contents: KPI cards: avg organic rank of main keywords, indexing verdict, CTR gap, CVR gap. Sections: Keyword placement map table, CTR problem list, CVR problem list, Image standards checklist, Rewrite proposals, Priority fixes, Data gaps.
