---
name: sotrics-listing-optimization
description: "Rewrites an Amazon listing (title, bullets, description, backend search terms) around the product's real keywords and shopper questions, checks Amazon limits and attribute fill, and delivers a change file the seller applies, from Sotrics data or downloaded files. Use when the user says optimize my listing, rewrite my title, listing optimization, backend keywords, keyword juice or fill attributes."
---

# Sotrics Listing Optimization

Sotrics tools: Listing optimisation (`/listing-optimization`, keyword juice) and Listing assistant (`/listing-assistant`,
AI readiness + attribute builder). SOP: listing limits and readiness checks.
Question it answers: what should the listing say so it is indexed for the right keywords and answers buyers' questions?

## 0. Pick the mode
Sotrics tools available → Connected mode (`../../shared/connected-mode.md`). Otherwise Files mode
(`../../shared/download-and-wait-protocol.md`). Say which one you use.
No MCP tool returns the listing text, keyword juice or Amazon's attribute list: read them in the app pages above, or copy
the live listing from the product page / ask the user to paste it.

## 1. Intake (ask first, do not guess)
1. Marketplace, ASIN / SKU, brand name.
2. Product facts only the seller knows (material, size, what is included, certifications). Never invent facts.
3. Keyword source: a Sotrics research project, or keyword files. Run `sotrics-keyword-research` first if there is none.
4. Words that must not appear (competitor brands, claims the seller cannot prove).

## 2. Data
| Need | Connected mode (tool) | Files mode (report, range) | Required? |
|---|---|---|---|
| Current listing text, images, attributes | app `/listing-assistant` | product page copy, or user paste | Yes |
| Relevant keywords + volume | `get_keyword_analysis` | Reverse-ASIN / keyword file | Yes |
| Organic rank per keyword | `get_rank_tracker` | Rank tool export or manual check | No |
| Shopper questions / complaints | `get_review_intelligence` | Review export, Q&A copy | No |
| Converting search terms | `get_search_terms` (Ads API pending → Files), `get_search_query_performance` | SP Search Term Report 60 days, SQP 4 weeks | No |
| Own listings and live readiness score (title, bullets, attributes, images, Amazon errors) | `get_listing_skus`, then `get_listing_readiness` (sku) | — | No |

## 3. Rules
**Amazon limits and Sotrics checks.**
| Field | Limit | Check |
|---|---|---|
| Title | 200 characters | aim 120-200; under 60 fails; brand in title; no word repeated more than twice; ≤ 2 ALL-CAPS words |
| Bullets | 500 characters each | 5 bullets of about 100-250; under 80 or over 350 is flagged; no duplicates; one buyer question each |
| Description | 2,000 characters | at least 200: use, size, what is included |
| Backend search terms | 249 bytes | only words not already in title or bullets (flag if over half repeat) |
| Images | — | 7+ pass, 4-6 warn (main, size, use, features, lifestyle) |
| Attributes | — | all required filled (fail when more than a third missing); optional 60%+ pass, 30%+ warn |
| Shopper questions | — | review topics answered: 75%+ pass, 40%+ warn |

**Keyword opportunities** (per relevant keyword):
| Flag | Rule |
|---|---|
| Not indexed (high) | relevancy ≥ 6/10 and the keyword is in no field |
| High volume not in title (high) | volume ≥ 20,000 and not in the title |
| Backend only | only in backend terms, volume ≥ 10,000 |
| Beyond page 1 | volume ≥ 20,000 and organic rank > 48 |

Highest-volume relevant keywords go in the title, then bullets, then description, then backend.

**Keyword juice** (title weighs most, then bullets, then description; backend adds nothing): Connected mode reads the
finished score on `/listing-optimization`. Files mode: not available without Sotrics; show the placement map instead.

**Writing rules:** facts from the seller, listing, reviews only; flag risky claims (medical, "best seller", pricing,
guarantees, competitor names); never exceed a limit; keep the brand first in the title.

## 4. Output
1. Before / after table per field with character or byte counts and the checks.
2. Keyword placement map (keyword, volume, title / bullets / description / backend, flag).
3. Attribute fill list (field, current, proposed, source fact) when the attribute list is known.
4. Change file: flat-file style CSV (SKU, field, new value) or a Seller Central checklist. Nothing is sent to Amazon.
5. Next: `sotrics-index-checker` after the edit is live; images → `sotrics-image-creation`.
Connected: after the seller applies it, offer `record_action` (clear yes first) so impact checks can read it.

## Dashboard (final output)
Build the result as a dashboard artifact in the Sotrics app look (`../../shared/dashboard-style.md`). KPI cards: title
length, bullets filled, backend bytes used, high-volume keywords in title %, opportunities flagged, keyword juice (Connected
only). Sections: Before / after, Placement map, Opportunities, Attribute fill, Checks, Change file download, Data gaps.
