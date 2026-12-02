---
name: sotrics-brand-audit
description: Runs a Sotrics brand audit (product, keyword, PPC and operations audit, 2-year forecast, action plan by team) with live Sotrics data (Connected mode) or from manually downloaded Amazon files (Files mode). Use when the user says brand audit, audit my brand, brand health, 2-year forecast, or action plan by team.
---

# Sotrics Brand Audit

## 0. Pick the mode
Sotrics tools available → **Connected mode** (`../../shared/connected-mode.md`): live data, start with `list_accounts`.
Otherwise **Files mode**: follow the file instructions below. Say which one you use. Modes can be mixed (e.g. Sotrics data
plus a hand-downloaded Ads bulk file while the Ads API is pending); label every figure with its source.

Connected-mode data mapping:
| Need | Connected mode (tool) | Files mode fallback |
|---|---|---|
| Brand sales, profit, margin vs previous period | `get_sales_overview` (grain months), `get_profit_and_loss` | Business Report + fee/cost sheet |
| Per-ASIN trend, growing / declining | `get_trends` | Business Report by child ASIN (90 days) |
| Per-ASIN CM1/CM2/CM3, fees, stock, lifecycle | `get_products`, `get_product_health_checkup` | Fee/cost sheet |
| Share of search on top keywords | `get_search_query_performance` | SQP report |
| Organic rank on main keywords | `get_rank_tracker` | Not available without Sotrics; log as gap |
| Buyer likes / complaints, return reasons | `get_review_intelligence`, `get_returns` | Listing data for top ASINs |
| PPC summary (ACoS, TACoS, structure) | `get_ppc_overview`, `get_ppc_campaigns`, `get_search_terms` (may be "Ads API pending") | Ads Bulk file + SP Search Term Report |
| Stock, days of cover, restock | `get_inventory`, `get_restock_forecast` | Inventory and LTSF reports |
| Price position, Buy Box | `get_pricing` | Listing data |
| Competitors | `get_competitors`, `get_competitor_changes` | Listing data |
Use the finished figures from the tools (no second formula). A `demo` or "unavailable" answer is said first and that part
moves to Files mode. The 2-year forecast in this skill is a trend scenario, not Sotrics' restock forecast.

Files mode: before requesting any file, read `../../shared/download-and-wait-protocol.md` and follow it exactly (request all files, 5-minute check loop, validate before analysing). Ask the intake questions before doing anything else. Never invent data; log gaps.



Goal: a whole-brand audit that ends in a forecast and an action plan per team.

## 1. First question (mandatory)
Ask: **"What are your monthly expenses (personal and business) - your dream number?"** The audit is built around the profit the brand must make to cover it. Also ask marketplace, brand name, and ASINs in scope.

## 2. Files (follow ../../shared/download-and-wait-protocol.md)
- Business Report by child ASIN (90 days)
- Ads Bulk file + SP Search Term Report (60 days)
- Inventory and LTSF reports
- Fee/cost sheet: COGS, FBA fees, referral, refunds, promos
- SQP report (Brand Analytics) for top keywords
- Listing data for top ASINs (title, bullets, images, price, reviews, rating)

## 3. Audit stages (in order)
1. **Product audit:** per ASIN, CM1/CM2/CM3. Net revenue = revenue - promos - refund cost. Flags: landed cost > 30% of net revenue (CM1 problem), CM2 < 25% (red), FBA fee % > 25%. CM3 goal >= 20%.
2. **Keyword audit:** main keywords, organic rank, share of search (SQP), gaps.
3. **PPC audit:** run the **sotrics-ppc-audit** skill logic (summary level).
4. **Operations audit:** stock, days of cover (< 14 critical, < 30 caution), LTSF exposure, returns.
5. **Brand summary:** health by area, red/amber/green.
6. **2-year forecast:** from current trend, scenario with fixes; compare to the dream number.
7. **Action plan by team:** Brand management, PPC, Product R&D, Operations. Each action: owner, deadline, expected CM3 impact.

## 4. Rules
- Rank all findings by **CM3 dollar impact**.
- Missing data goes under **Data gaps**; never guess.
- Parent level first, then child ASINs.
- Exclude launches under 90 days from judgements; list them separately.
- Targets: Target TACoS = CM2 / 3.

## 5. Output
Word report + Excel workbook (product table with FBA Fee % and Amazon Total Fees % columns).

## Dashboard (final output)
Build the result as a dashboard artifact in the Sotrics app look (../../shared/dashboard-style.md). Contents: KPI cards: monthly CM3 vs dream number, TACoS, CM2, organic share, days of cover. Sections: Product audit table, Keyword audit, PPC summary, Operations, Brand summary (red/amber/green), 2-year forecast line chart, Action plan by team (Brand management, PPC, Product R&D, Operations) ranked by CM3 $ impact, Data gaps.
