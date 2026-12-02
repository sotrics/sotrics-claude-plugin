---
name: sotrics-keyword-profitability
description: Works out profit per keyword after ad cost by combining PPC search-term spend with Brand Analytics SQP totals (paid + organic) against the product's break-even cost per order, and gives a Scale / Keep / Keep for organic / Cut verdict, in Connected mode (Sotrics MCP) or Files mode (downloaded Search Term Report + SQP). Use when the user says keyword profitability, which keywords make money, profit per keyword, keep or cut keywords, keyword TACoS or is this keyword worth the ad spend.
---

# Sotrics Keyword Profitability

Sotrics tool: Keyword profitability (`/keyword-profitability`, data `/api/insights/keyword-economics`).
SOP: Sotrics keyword economics; break-even and TACoS rules as in the PPC benchmark register v1.
Question it answers: per product and search query, does the ad spend pay for itself once organic orders are counted?

## 0. Pick the mode
Sotrics tools available → Connected mode (`../../shared/connected-mode.md`). Otherwise Files mode
(`../../shared/download-and-wait-protocol.md`). There is no MCP tool for the finished keyword-profitability table: the
finished verdicts are on `/keyword-profitability`. In Claude, read the two counted sources with the tools below and apply
the rules in section 3. If `get_search_terms` says the Ads API is pending, take ad spend from the downloaded Search Term
Report while SQP and costs still come from Sotrics. Say which mode each part uses.

## 1. Intake (ask first, do not guess)
1. Account, marketplace, one product (child ASIN). Grain: by day or by month; range (default last 3 complete months).
2. Product cost (landed) known? If not, verdicts stay "Enter costs"; never guess a cost.
3. Brand Analytics access (brand owner role)? Without it there is no SQP and no verdict beyond "No SQP data".

## 2. Data
| Need | Connected mode (tool) | Files mode (report, range) | Required? |
|---|---|---|---|
| Ad spend and ad clicks per search term | `get_search_terms` (`product` = ASIN) | SP Search Term Report, same range | yes |
| Product's total clicks, purchases, sales per query (paid + organic) | `get_search_query_performance` (per week) | SQP by ASIN, weekly, same range | yes |
| Price, landed cost, referral %, FBA fee | `get_products`, `get_pricing`, `get_product_health_checkup` | Business Report + fee/cost sheet | yes |
| Search volume | `get_search_query_performance` | SQP | optional |

No ad attribution is used. Both sources are counted facts. Missing values are unknown, never zero.

## 3. Rules
**Break-even cost per order** = price − landed cost − referral fee − FBA fee − other per-unit costs (profit per unit before ads).

**Split paid vs organic by click share:** paid share = ad clicks ÷ the product's total SQP clicks on the query (capped at 100%).
PPC orders and sales = totals × paid share; organic = the rest. This assumes paid and organic clicks convert alike: say so.
Weekly SQP counts spread over the week's days by the product's daily units (evenly if unknown) for day grain.

| Measure | Formula |
|---|---|
| Keyword TACoS | ad spend ÷ total keyword sales (paid + organic) |
| PPC CPA | ad spend ÷ PPC orders |
| Blended CPA | ad spend ÷ all orders on the keyword |

**Verdict (first that applies)**
| Verdict | When |
|---|---|
| Organic only | no ad spend |
| No SQP data | ad spend but no SQP row (SQP lists only the product's main queries) |
| Cut / reduce | 0 orders and 15+ ad clicks |
| Not enough data | 0 orders and under 15 ad clicks; or under 1 PPC order and under 15 ad clicks |
| Enter costs | no product cost, so no break-even |
| Scale | PPC CPA ≤ break-even **and** blended CPA ≤ 60% of break-even |
| Keep | PPC CPA ≤ break-even |
| Keep for organic | PPC CPA above break-even but blended CPA ≤ break-even (keep if the keyword matters for rank) |
| Cut / reduce | blended CPA above break-even (lower bids or negate; run `sotrics-search-term-harvest-negate`) |

Product summary: only keywords with both sources count toward the summary TACoS and CPA.

## 4. Output
1. Summary: keywords judged, spend, total keyword sales, TACoS, count per verdict, spend on Cut keywords.
2. Keyword table: query, volume, spend, ad clicks, total clicks, paid click share, PPC / organic sales, organic %, TACoS, PPC CPA, blended CPA, break-even, verdict, reason.
3. Trend per period for the top keywords (day or month).
4. Next steps: Scale → `sotrics-ppc-optimization` (bids / budget within the objective ceiling); Cut → negatives or bid cuts;
   Keep for organic → check rank in `get_rank_tracker` first. Data gaps.

## Dashboard (final output)
Build the result as a dashboard artifact in the Sotrics app look (`../../shared/dashboard-style.md`). KPI cards: ad spend,
keyword sales (paid + organic), keyword TACoS, break-even CPA, keywords to scale, spend on keywords to cut. Sections:
Verdict breakdown, Keyword table, Trend by period, Next steps, Data gaps (incl. queries with spend but no SQP row).
