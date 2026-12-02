---
name: sotrics-ppc-audit
description: Runs a Sotrics PPC audit in Connected mode (Sotrics MCP live data) or Files mode (manually downloaded Amazon Ads files), with a costed cleanup and a 60-day plan. Use when the user says PPC audit, audit my ads, ad account audit, or wasted ad spend review.
---

# Sotrics PPC Audit

Before requesting any file, read `../../shared/download-and-wait-protocol.md` and follow it exactly (request all files, 5-minute check loop, validate before analysing). Ask the intake questions before doing anything else. Never invent data; log gaps.

## 0. Pick the mode
Sotrics tools available → Connected mode (`../../shared/connected-mode.md`). Otherwise Files mode (section 2 files,
`../../shared/download-and-wait-protocol.md`). Ads API data may be "pending" in Sotrics: then the Ads part (campaigns, search
terms, placements) falls back to Files mode while sales, TACoS, CM2 and SQP still come from Sotrics. Say which mode each part uses.

**Connected-mode data mapping (60 days)**
| Need | Sotrics tool | Files-mode fallback |
|---|---|---|
| Account snapshot: spend, sales, ACoS, TACoS, CPC, CTR, CVR | `get_ppc_overview`, `get_sales_overview` | Bulk file + Business Report |
| Campaigns, budgets, objectives | `get_ppc_campaigns` | Ads bulk file |
| Benchmark tables, WAS / Real WAS, diagnosis | `get_ppc_benchmarks` | rules in section 3 |
| Search terms, waste | `get_search_terms` | SP Search Term Report |
| Placements | `get_ppc_campaigns` when it carries placements, else Files | Placement report |
| Negatives, Never list | `get_negative_keywords` | Bulk file negative rows |
| CM2 % per product | `get_product_health_checkup`, `get_profit_and_loss` | cost sheet from the user |
| SQP, organic rank | `get_search_query_performance`, `get_rank_tracker` | SQP report |
Use the finished benchmark figures; do not recompute them. The audit changes nothing in Sotrics or Amazon.

Goal: a full diagnosis of an Amazon Ads account, a costed cleanup, and a 60-day plan.

## 1. Intake
1. Marketplace, products in scope, ad types (SP, SB, SBV, SD).
2. Monthly ad budget and the brand's goal (profit, growth, ranking, launch).
3. CM2 % per product if known (needed for ACoS ceilings). If not, list as a data gap.

## 2. Files (follow ../../shared/download-and-wait-protocol.md)
- Ads Bulk file, 60 days - required
- SP Search Term Report, 60 days - required
- Placement report, 60 days
- Business Report by child ASIN, 60 days (for TACoS)
- Optional: SQP, campaign history

## 3. Analysis (in this order)
1. **Account snapshot:** spend, sales, ACoS, TACoS, orders, CPC, CVR, impressions, CTR.
2. **Per-syntax analysis:** campaigns grouped by naming/targeting syntax (brand, generic, competitor, auto, ASIN). Table per syntax: spend share, ACoS, CVR, WAS %.
3. **Benchmark tables:** each campaign group vs the objective matrix (PPC benchmark register v1, approved 2026-10-16: target / ceiling ACoS Ranking 50/80%, Market Share 25/50%, Defensive 10/15%, Conquesting 15/25%, Conversion 15/25%, Discovery 15/30%; campaign WAS ceiling Defensive, Conquesting, Conversion 10%, Discovery 40%; ceiling capped at CM2 % except Launch Ranking / Market Share).
4. **Placement tables:** Top of Search share (target >= 75%), Product Pages (< 25%).
5. **Structural analysis:** duplicate keywords across campaigns, mixed match types, campaigns with no clear objective, budget caps hit, missing exact campaigns for winners, brand terms without protection.
6. **Waste:** wasted ad spend = spend on terms with clicks and no orders. Real waste = >= 10 clicks, 0 orders. WAS limits by product type: Non-subjective 10%, Semi-subjective 10-15%, Subjective 15-20%.
7. **Costed cleanup:** every fix with dollars saved or gained per month.
8. **New campaigns:** what to build, one product at a time; ask match-type targets first.

## 4. Plan
- **Stabilise (days 1-7):** negatives, pause bleeders, budget fixes.
- **Rebuild (days 8-30):** restructure, new exact campaigns, placement bids.
- **Scale (days 30-60):** raise bids/budgets on winners within the ACoS ceiling.
One lever per target per 7 days.

## 5. Output
- Word report: findings ranked by dollar impact, tables above, plan.
- Working sheet (Excel): change list ready for bulk upload (follow the bulk-file safety rules in the **sotrics-ppc-optimization** skill section 7).
- Data gaps section. Never guess missing numbers.

## 6. Next step
Offer the **sotrics-ppc-optimization** skill to execute and the **sotrics-ppc-reporting-and-tracking** skill to track results (it will ask the tracking duration).

## Dashboard (final output)
Build the result as a dashboard artifact in the Sotrics app look (../../shared/dashboard-style.md). Contents: KPI cards: spend, sales, ACoS, TACoS, wasted ad spend %, Top-of-Search share. Sections: Per-syntax table vs benchmark, Placement table, Structural issues, Costed cleanup (dollars per fix), New campaigns, Stabilise / Rebuild / Scale 60-day plan, Data gaps.
