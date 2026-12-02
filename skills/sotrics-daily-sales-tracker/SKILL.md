---
name: sotrics-daily-sales-tracker
description: Builds the Sotrics daily sales tracker, one row per day, week or month per product or account (sales, units, orders, sessions, CVR, ad spend, ACoS, TACoS, CM3, SQP share, page-1 dominance), from live Sotrics data or downloaded reports. Use when the user says daily sales tracker, tracking sheet, daily numbers, weekly tracker, sales velocity or how did yesterday go.
---

# Sotrics Daily Sales Tracker

Sotrics tool: Reporting & tracking (`/tracking`). SOP: Sotrics tracking sheet, metric definitions in Sotrics.
Question it answers: day by day (or week / month), is this product on pace, and what changed?

## 0. Pick the mode
Sotrics tools available → Connected mode (`../../shared/connected-mode.md`). Otherwise Files mode
(`../../shared/download-and-wait-protocol.md`). Say which one you use. Ads API pending → the PPC columns come from files.

## 1. Intake (ask first, do not guess)
1. Account, marketplace, and product (child ASIN, parent, or all products).
2. Grain: daily, weekly (default) or monthly; how many rows (default 8 weeks / 30 days / 6 months). Complete periods only.
3. Which column groups: Listing, Business report, PPC, Wasted ad spend, P&L, SQP, Page dominance (default all).
4. Units in stock (for the target velocity) if Sotrics does not have them.

## 2. Data
| Need | Connected mode (tool) | Files mode (report, range) | Required? |
|---|---|---|---|
| Sales, units, orders, sessions, CVR per period | `get_trends` (grain day/week/month, product) or `get_sales_overview` (grain) | Business Report by child ASIN, by date | Yes |
| Ad spend, clicks, impressions, PPC sales/orders, ACoS | `get_ppc_overview` (from, to, product) per period | Ads → Advertised product report, daily | For PPC / P&L groups |
| Spend with / without sales, WAS | `get_search_terms` | SP Search Term Report | Optional |
| CM3, unit profit | `get_profit_and_loss` (grain, product) | Date Range Report + cost sheet | Optional |
| SQP impression / click share, brand vs market CTR / CVR | `get_search_query_performance` (week, product) | Brand Analytics → SQP (weekly) | Optional |
| Page-1 / top-5 / top-10 keyword counts | `get_rank_tracker` | not available without Sotrics | Optional |
| Stock for target velocity | `get_inventory` | Inventory report | Optional |
| What happened that day (own changes, competitor changes) | `get_action_log`, `get_competitor_changes` | ask the user | Optional |
| Price, reviews, rating, review rate | not in the MCP tools: see `/tracking` in the app | product page / user | Optional |
| Sales by state / country | `get_sales_by_region` | Orders report ship-state | Optional |

## 3. Column definitions (same as the app)
| Column | Rule |
|---|---|
| Daily sales velocity | Total orders ÷ days in the period |
| Target daily velocity | Units in stock ÷ 60 (sell what you hold within 60 days) |
| Listing CVR % | Total orders ÷ total sessions × 100 |
| Cost per session | Ad spend ÷ total sessions |
| Break-even listing CVR % | Cost per session ÷ unit profit × 100; listing CVR below it = paid traffic loses money |
| Organic orders | Total orders − PPC orders; organic order % = organic ÷ total |
| ACoS / TACoS | Ad spend ÷ ad sales / Ad spend ÷ total sales |
| Real ACoS / Real TACoS | Spend with sales ÷ PPC sales / ÷ total sales (the floor after cutting waste) |
| WAS % | Spend without sales ÷ spend; also 10+ clicks 0 orders WAS % |
| CPA / profit after CPA | Ad spend ÷ orders; unit profit − CPA |
| Review rate % | New reviews ÷ units ordered |
| Change vs previous row | % for amounts, percentage points for rates |
Keep unsynced days empty, never zero. Exclude today and partial weeks.

## 4. Reading the tracker
- Velocity below target → push (ads, price, promotion); above target → protect stock (`sotrics-restock-planning`).
- Listing CVR below break-even CVR → fix the listing or cut spend before scaling.
- ACoS far above Real ACoS → waste to clean (`sotrics-search-term-harvest-negate`).
- A row change of 10% or more with at least 20 units is worth a note; smaller is "no clear change" (briefing rule). Match it to the action log / competitor change on that date; say "followed", never "caused".

## 5. Output
1. The tracker table (rows = periods, newest first unless asked otherwise; columns grouped as above).
2. 3-5 notes on what changed and what to do next.
3. CSV/Excel copy of the table. Data gaps per column group.

## Dashboard (final output)
Build the result as a dashboard artifact in the Sotrics app look (`../../shared/dashboard-style.md`). KPI cards: sales,
units, sessions, listing CVR, ACoS, TACoS, CM3 per unit, page-1 keywords (latest period vs previous). Sections:
multi-metric trend chart (max 5 lines), the tracker table with change arrows, notes with dated events, data gaps.
