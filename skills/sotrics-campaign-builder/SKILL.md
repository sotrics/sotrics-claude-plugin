---
name: sotrics-campaign-builder
description: Builds new Sponsored Products campaigns from keyword batches with the Sotrics templates A-F, the Sotrics naming convention, cross-negatives, duplicate checks and a bulksheet of Create rows, in Connected mode (Sotrics MCP) or Files mode (keyword list + downloaded bulk file). Use when the user says build campaigns, campaign builder, launch campaigns, create a bulk sheet, new PPC campaigns or deploy keyword batches.
---

# Sotrics Campaign Builder

Sotrics tool: Campaign builder (`/campaign-builder`, opened from Product Pipeline → Launch Preparation → Batches).
SOP: Launch Preparation and bulk Campaign builder, PPC benchmark register v1.
Question it answers: which campaigns to create for this product, named and set up the Sotrics way, ready to upload.

## 0. Pick the mode
Sotrics tools available → Connected mode (`../../shared/connected-mode.md`). Otherwise Files mode
(`../../shared/download-and-wait-protocol.md`). There is no MCP tool for a builder plan: in Connected mode read the inputs
with the tools below and build the plan here, or open `/campaign-builder?project=<id>&batch=<id>` in the app.
If the Ads API is pending, existing campaigns come from the downloaded bulk file. Say which mode each part uses.

## 1. Intake (ask first, do not guess)
1. Product: ASIN, SKU, marketplace, price, CVR (unknown = leave max CPC open). Product approved in the pipeline?
2. **Match-type targets per product** (Sotrics rule: ask before building anything).
3. Objectives to build (A-F) and the keyword batch / list per objective. Brand code (default = initials of the main keyword, never the brand).
4. Start date, daily budgets, default bids (Sotrics has no bid recommendations until the Ads API: the seller types or confirms them).
5. Add cross-negatives? Add the product's Never list as negatives?

## 2. Data
| Need | Connected mode (tool) | Files mode (report, range) | Required? |
|---|---|---|---|
| Launch keywords, groups, SV, batches | `get_research_project`, `get_keyword_analysis` | user's keyword list with search volume | yes |
| Existing campaigns and keywords (duplicates) | `get_ppc_campaigns` | Ads bulk file, 30 days | yes |
| Negatives, Never list | `get_negative_keywords` | Bulk file negative rows | yes |
| Price, CVR | `get_products`, `get_search_query_performance` | Business Report | for max CPC |
| ACoS ceiling per objective | `get_ppc_benchmarks` | `sotrics-ppc-objectives-targets` | yes |

## 3. Templates A-F (defaults, every value editable)
| Template | Match types (allowed) | Per campaign | Budget/day | Default bid | Bidding | TOS % |
|---|---|---|---|---|---|---|
| A Ranking | exact | 1 keyword | $20 | $1.50 | Down only | 50 |
| B Discovery | auto + broad (phrase allowed) | 50 | $15 | $0.75 | Down only | 0 |
| C Conversion | exact | 10 proven keywords | $25 | $1.00 | Down only | 0 |
| D Market Share | exact + phrase (broad allowed) | 5 | $30 | $1.25 | Down only | 25 |
| E Defensive | brand exact + own ASINs (product) | 20 | $10 | $0.60 | Down only | 0 |
| F Conquesting | competitor brand exact (phrase allowed) + competitor ASINs | 20 | $15 | $0.90 | Down only | 0 |
Only SP keyword, auto and product targeting are built. Sponsored Brands / Display need creatives: not built here.

**Launch batches (Launch Preparation):** one batch per root in attack order. Per SV tag: VHSV / HSV one keyword per campaign
(isolated), MSV 3, LSV 5, VLSV 10 (halo). Batch budgets by tag: VHSV $50, HSV $30, MSV $25, LSV / VLSV $20, floor $15.
Start = today + the batch's start weeks. Flag keywords whose stems overlap a keyword of another batch.

## 4. Rules and checks
- **Name:** `{code}-SP-{kw}-{sv}-{match}-{obj}-{bs}-{sku}` (match EX / PH / BR / Auto / PT; obj Rank / MS / Conv / Disc / Def / Conq;
  bs DO / UD / FX). Names unique (suffix -2, -3), max 128 characters, never equal to a live campaign.
- **Cross-negatives:** this build's exact keywords as negative exact in its phrase, broad and auto campaigns.
- **Max CPC** = price × CVR × objective ceiling ACoS: warn when a bid is above it.
- **Duplicates are warnings** (Ranking and Market Share may share a keyword on purpose); a keyword blocked by a negative or
  the Never list is an **error** (it would never serve). Skip keywords already targeted with that match type for the product.
- Errors: budget $1-1,000; bid $0.02-50; placement 0-900%; exact keyword ≤10 words; a term both keyword and negative; product targets must be ASINs.
- Warnings: budget under 3 clicks at the highest bid; mostly broad match; several products in one campaign.

## 5. Output
1. Plan summary: campaigns, keywords, groups, ASINs, total daily budget, by objective; errors and warnings.
2. Campaign table: name, objective, match, keywords / ASINs, bid, budget, strategy, placements, negatives, start date.
3. **Bulksheet 2.0 (Sponsored Products, Operation = Create):** Campaign, Bidding Adjustment (placements > 0), Ad Group,
   Product Ad (SKU), Keyword / Product Targeting, Negative rows. Temporary IDs = campaign name, ad group = name + " - AG".
   The seller uploads it in Campaign Manager → Bulk operations, then shares Amazon's results file; report every failed row.
4. A campaign counts as created only when Amazon returns its ID. After upload, offer `record_action` (after a yes).

## Dashboard (final output)
Build the result as a dashboard artifact in the Sotrics app look (`../../shared/dashboard-style.md`). KPI cards: campaigns,
keywords, ASIN targets, total daily budget, errors, warnings. Sections: By objective, Campaign table, Duplicates and blocked
keywords, Cross-negatives, Bulksheet download, Data gaps.
