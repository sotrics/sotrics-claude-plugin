---
name: sotrics-ppc-optimization
description: "Runs Sotrics PPC optimization in Connected mode (Sotrics MCP live data) or Files mode (downloaded Ads bulk and search term files): sets the objective, derives the ACoS target from the approved benchmark register, and builds the bulk-upload file. Use when the user says optimize PPC, optimise campaigns, set ACoS target, or bid changes."
---

# Sotrics PPC Optimization

Before requesting any file, read `../../shared/download-and-wait-protocol.md` and follow it exactly (request all files, 5-minute check loop, validate before analysing). Ask the intake questions before doing anything else. Never invent data; log gaps.

## 0. Pick the mode
Sotrics tools available → Connected mode (`../../shared/connected-mode.md`). Otherwise Files mode (section 2 files,
`../../shared/download-and-wait-protocol.md`). Ads API data may be "pending" in Sotrics: then the Ads part (campaigns, search
terms, placements) falls back to Files mode while sales, TACoS, CM2 and SQP still come from Sotrics. Say which mode each part uses.

**Connected-mode data mapping**
| Need | Sotrics tool | Files-mode fallback |
|---|---|---|
| Campaigns, budgets, objectives, targets | `get_ppc_campaigns` | Ads bulk file (30 days) |
| Spend, ad sales, ACoS, TACoS, CPC, CTR, CVR | `get_ppc_overview`, `get_sales_overview` | Bulk file + Business Report |
| Search terms, wasted spend | `get_search_terms` | SP Search Term Report (30 days) |
| Target / ceiling per objective, statuses, diagnosis | `get_ppc_benchmarks` | section 3 table |
| Negatives already in place, Never list | `get_negative_keywords` | Bulk file negative rows |
| CM2 %, unit economics | `get_product_health_checkup`, `get_profit_and_loss` | price, landed cost, FBA fees from the user |
| SQP shares | `get_search_query_performance` | SQP report |
| Last changes (one lever per 7 days) | `get_action_log` | user's change log |
Use the finished benchmark figures from `get_ppc_benchmarks`; do not recompute them. Negatives can be saved in Sotrics with
`add_negative_keywords` only after a clear yes (nothing is sent to Amazon); after upload offer `record_action`.

Goal: set the campaign **objective**, derive an **ACoS target**, and optimize campaigns against it, delivering a bulk-upload file of changes.

## 1. Intake (ask first, do not guess)
1. Marketplace and product/ASIN group (one product at a time).
2. **Objective** per campaign group: Ranking, Market Share, Defensive, Conquesting, Conversion, Discovery. If unsure, propose one from the data and ask for confirmation.
3. Product type: Non-subjective, Semi-subjective, Subjective (sets the wasted-spend limit).
4. Margin: CM2 % (or price, landed cost, FBA fees so it can be computed). Launch stage (organic share < 40%) or Scale.
5. Match-type targets before building any new campaign.

## 2. Files (follow ../../shared/download-and-wait-protocol.md)
- Ads **Bulk file** (30 days) - required
- **SP Search Term Report** (30 days) - required
- Business Report by child ASIN (same range) - for TACoS
- Optional: SQP report for the ASIN

## 3. Objective to ACoS target
Source: PPC benchmark register v1, approved 2026-10-16. In Connected mode `get_ppc_benchmarks` returns the account's register (it may carry overrides).

| Objective | Target ACoS | Ceiling | Wasted-spend limit | Min clicks 7d | TOS click share min | Max spend share | Budget step | Notes |
|---|---|---|---|---|---|---|---|---|
| Ranking | 50% | 80% | - (tracked) | 15 | 30% | 55% | +20-30% | sponsored rank top 5; bidding Fixed |
| Market Share | 25% | 50% | - (tracked) | 15 | 30% | 20% | +20-30% | sponsored rank top 10 |
| Defensive | 10% | 15% | 10% | 10 | 30% | 5% | +10-20% | budget use 100% |
| Conquesting | 15% | 25% | 10% | 15 | - | 5% | +20-30% | register v1 (was 10% / 15% in this skill before) |
| Conversion | 15% | 25% | 10% | 15 | - | 5% | +20-30% | |
| Discovery | 15% | 30% | 40% (warn 30%) | 15 | - | 20% | +20-30% | |

**Margin guard:** ceiling = the lower of the matrix ceiling and CM2 %. Launch Ranking and Market Share are exempt. State the final target and ceiling to the user and get a yes.

## 4. Diagnosis order
Traffic, then waste, visibility, clicks, conversion, cost. Fix the earliest broken step first.

## 5. Levers (one lever per target per 7 days)
Status, Placement, Bid, Budget, Negatives.

**Bids** (min 15 clicks per 7 days; Defensive 10)
- New bid = MIN(Revenue per click x target ACoS, max bid).
- Too few clicks: raise bids 15-25%.
- ACoS more than 10 points over target: cut bids 10-15%.

**Search terms and negatives**
- Negative candidate if clicks >= 3 / CVR, or spend >= 2 x target CPA. Real waste = >= 10 clicks and 0 orders.
- Never negate brand terms or main ranking keywords.
- Winning terms: harvest as exact in the matching campaign.

**Placements**
- Target Top of Search >= 75% of spend, Product Pages < 25%.
- Register benchmark (what `get_ppc_benchmarks` checks): Top of Search share of clicks >= 30% for Ranking, Market Share and Defensive.
- Product page bleed: base bid 5-10 cents below the PDP CPC, raise Top of Search 20-50%.

**Budgets**
- Minimum $15/day.
- Utilisation < 90% and performing: +20-30%.
- Out of budget before day end: +50%.

## 6. Output
1. Summary: objective, target, ceiling, current ACoS/TACoS, wasted-spend %.
2. Change list: campaign, ad group, target, lever, old value, new value, reason, rule ID.
3. Bulk-upload file (below).
4. Items skipped for lack of data (data gaps).

## 7. Bulk-file safety (mandatory)
- Import only the "Sponsored Products Campaigns" and "SP Search Term Report" tabs.
- Write only into **New** columns; never overwrite originals.
- Upload only changed rows with Operation = `update`.
- Match search-term columns on Campaign + Keyword Text + Match Type (no ad group); match all other columns with the ad group.
- Spot-check 10 rows by hand, upload, then read Amazon's results file and report failures.

## 8. After upload
Re-check in 7 days (one lever rule). Hand the user the reporting SOP for weekly tracking.

## Dashboard (final output)
Build the result as a dashboard artifact in the Sotrics app look (../../shared/dashboard-style.md). Contents: KPI cards: objective, target ACoS, ceiling, current ACoS, TACoS, wasted ad spend %. Sections: Change list table (campaign, target, lever, old, new, reason, rule ID), Bid changes, Negatives, Placements, Budgets, Skipped items. Include the bulk-upload file as a download link/button and the 10-row spot-check list.
