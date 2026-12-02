---
name: sotrics-sqp-optimization
description: Reads Amazon Brand Analytics Search Query Performance per product and finds the funnel gap on each query (visibility, click, conversion) from impression, click, cart and purchase share versus the market, flags opportunity queries and gives the fix, in Connected mode (Sotrics MCP) or Files mode (downloaded SQP report). Use when the user says SQP, search query performance, SQP optimization, impression share, purchase share, funnel gaps or which queries to push.
---

# Sotrics SQP Optimization

Sotrics tool: SQP optimization (`/sqp`, data `/api/insights/sqp`). SOP: Sotrics SQP logic, diagnosis order
and share benchmark from the PPC benchmark register v1, SQP targets from `sotrics-ppc-reporting-and-tracking`.
Question it answers: on each search query, where does the product lose the shopper: not seen, seen but not clicked, or clicked but not bought?

## 0. Pick the mode
Sotrics tools available → Connected mode (`../../shared/connected-mode.md`). Otherwise Files mode
(`../../shared/download-and-wait-protocol.md`). SQP comes from Brand Analytics, not the Ads API, so it works in Connected mode
even while Ads data is pending; only the PPC columns (ad spend, ad CTR / CVR) then come from the downloaded Search Term Report.
Say which mode each part uses.

## 1. Intake (ask first, do not guess)
1. Account, marketplace, products (child ASINs, or parent = children added up).
2. Week (default latest complete week) or a run of weeks for trends (4 or 13).
3. Brand Analytics access (brand owner role)? Without it SQP is "unavailable", never zero.
4. Main keywords and their campaign objective (Ranking / Market Share keywords are judged first).

## 2. Data
| Need | Connected mode (tool) | Files mode (report, range) | Required? |
|---|---|---|---|
| Queries: volume, impression / click / cart / purchase share, market and own CTR / CVR, gap type, opportunity | `get_search_query_performance` (`week`, `product`) | SQP by ASIN (Brand Analytics), weekly | yes |
| Organic and sponsored rank per query | `get_rank_tracker` | rank export from the user's tool | for visibility |
| Ad spend, ad clicks, ad orders per query | `get_search_terms` | SP Search Term Report, same weeks | optional |
| Weekly searches history of one keyword | `get_keyword_history` (research project) | older SQP weeks | optional |

In Connected mode the gap type, opportunity flag and parent roll-up come finished: do not recompute them.

## 3. Rules (Files mode; Connected mode reads them finished)
**Shares and rates from SQP counts:** share = our count ÷ market count; market CTR = market clicks ÷ market impressions;
our CTR = our clicks ÷ our impressions; market CVR = market purchases ÷ market clicks; our CVR = our purchases ÷ our clicks.
Parent level: add the children's counts per query, divide by the query's market totals (do not average shares).

**Gap type: weakest stage first**
| Gap | When | Fix |
|---|---|---|
| Visibility | best organic or sponsored rank worse than 48 (not on page 1); with no rank source: no impression share | raise bids, budget and Top of Search access; check indexing (`sotrics-index-checker`) |
| Click | our CTR < market CTR | placements, main image, price, reviews, title |
| Conversion | our CVR < market CVR | placement bleed first (bid 5-10 cents under the bleeding placement's CPC, raise TOS 20-30%), then listing / price / reviews |
| Healthy | none of the above | hold, or scale if an opportunity |

**Opportunity query:** our CVR on the query beats the market's, so more visibility should pay. Push these first.
**Funnel gap** = purchase share − impression share (negative = we sell less than we are shown). CTR gap and CVR gap in points.

**Targets (Sotrics SOP, as in the reporting skill):** target CTR = market CTR × 1.10; target CVR = market CVR × 3;
impression / click / purchase share benchmark 3-5% (the diagnosis uses 3% as the floor).
Volume-weighted summaries skip rows with no volume or value.

## 4. Steps
1. Summary per product: queries, opportunities, volume-weighted shares, our vs market CTR and CVR, gap counts by type.
2. Rank queries by volume within each gap type; opportunities first.
3. For each top query: the stage that breaks, the fix, and which skill does it (`sotrics-ppc-optimization` for bids /
   placements, `sotrics-campaign-builder` for a missing exact campaign, `sotrics-listing-audit` for click / conversion gaps).
4. Week over week (if several weeks): shares that dropped by the most.

## 5. Output
Query table (query, volume, ranks, impression / click / cart / purchase share, our vs market CTR and CVR, gap type,
opportunity, funnel gap, fix), top 10 actions with owner skill, data gaps. Connected: after a yes, `add_tracked_keywords`
can add opportunity queries to the Rank tracker; after changes are made, offer `record_action`.

## Dashboard (final output)
Build the result as a dashboard artifact in the Sotrics app look (`../../shared/dashboard-style.md`). KPI cards: queries,
opportunities, impression share, purchase share, our vs market CTR, our vs market CVR. Sections: Funnel (impression → click →
cart → purchase share), Gap breakdown, Opportunity queries, Query table, Top actions, Week-over-week movers, Data gaps.
