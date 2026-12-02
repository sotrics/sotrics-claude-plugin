---
name: sotrics-brand-analytics
description: Works with Amazon's full Brand Analytics reports stored in Sotrics - Top Search Terms (any brand), one term over time, brand gaps (brands shoppers search but nobody serves), Market Basket, Repeat Purchase and Search Catalog Performance - and turns them into product, keyword and bundle ideas. Use when the user says Brand Analytics, top search terms, what are shoppers searching, brand gaps, market basket, repeat purchase or search catalog performance.
---

# Sotrics Brand Analytics

Sotrics tool: Brand Analytics (`/brand-analytics`, Brand management). SOP: Brand Analytics full reports, brand gaps.
Question it answers: what does the whole marketplace search and click, and where are the openings?
Amazon's Data Protection Policy limits Brand Analytics data to the seller's own business use: never publish or resell it.

## 0. Pick the mode
Sotrics tools available → Connected mode (`../../shared/connected-mode.md`). Otherwise Files mode: Seller Central → Brand
Analytics → Top Search Terms / Market Basket / Repeat Purchase / Search Catalog Performance, download CSV (`../../shared/download-and-wait-protocol.md`). Say which one you use.
Brand Analytics needs Brand Registry; without it say so and stop.

## 1. Intake (ask first, do not guess)
1. Seller account and marketplace.
2. Question: market search terms / one term over time / brand gaps / own products (basket, repeat, catalog funnel).
3. Period: week (Sunday start), calendar month or quarter. Default: newest ready month.
4. Filters for terms: rank ceiling, words in the term (text or `re:` pattern), number of words.

## 2. Data
| Need | Connected mode (tool) |
|---|---|
| Which periods are stored and their status | `get_brand_analytics_periods` (marketplace, reportType) |
| Load a missing period (asks Amazon to build it) | `request_brand_analytics_report` - a change: show it and wait for a yes |
| Top Search Terms page | `get_top_search_terms` (period, start, maxRank, pattern, wordsMin/Max, cursor, pageSize ≤ 100) |
| One term in every stored period | `get_search_term_detail` (searchTerm, period) |
| Brand gaps | `find_brand_gaps` (categories supplements / skincare / haircare, words, period, compare, maxRank, segment) |
| Bought together with own ASINs | `get_market_basket` (period, start, asin) |
| Repeat purchase per own ASIN | `get_repeat_purchase` |
| Impression → click → cart → purchase per own ASIN | `get_search_catalog_performance` |
Page with `cursor`; never guess the rest of a cut list.

## 3. Rules
| Check | Rule |
|---|---|
| Click winner | Top-3 click share total high (e.g. 60%+) = a market that already has its winners |
| Open term | Top-3 click share low and conversion share spread = room for a new product |
| Brand gap: not_served | No clicked title carries the brand name. NOT proof the brand is missing from Amazon: verify on Google and Amazon before outreach |
| Brand gap: lost / weak | The brand's own products lost the clicks, or are listed but not top 3 / convert poorly |
| Searches | Volumes from the rank are estimates on a curve: label them "est." |
| Repeat customer | Amazon's repeat = ordered the same product more than once in the period; not a returning customer |
| Funnel gap | Own ASIN with impressions but click or cart rate well under the account's other ASINs = title / image / price |

## 4. Output
1. Answer to the question asked, with the period used.
2. Tables: terms (rank, clicked ASINs, click / conversion shares) or brand gap segments or own-ASIN reports.
3. Ideas: product ideas from open terms (→ `sotrics-product-research` / `sotrics-research-agent`), keywords to add
   (→ `sotrics-keyword-research`), bundles from Market Basket (→ `sotrics-offer-creation`), listing fixes from the funnel.
4. Data gaps: periods not loaded, failed loads with Amazon's reason.

## Dashboard (final output)
Build the result as a dashboard artifact in the Sotrics app look (`../../shared/dashboard-style.md`). KPI cards: terms
scanned, open terms, brand gaps per segment, repeat purchase %. Sections: term table, term-over-time chart, brand gap
lists, basket pairs, own-ASIN funnel, data gaps.
