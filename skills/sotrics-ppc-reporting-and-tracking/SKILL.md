---
name: sotrics-ppc-reporting-and-tracking
description: Runs Sotrics PPC reporting and tracking in Connected mode (Sotrics MCP live data) or Files mode (manually downloaded files). Asks how long to track first. Use when the user says weekly PPC report, track my ads, PPC tracking sheet, or TACoS report.
---

# Sotrics PPC Reporting and Tracking

Before requesting any file, read `../../shared/download-and-wait-protocol.md` and follow it exactly (request all files, 5-minute check loop, validate before analysing). Ask the intake questions before doing anything else. Never invent data; log gaps.

## 0. Pick the mode (ask the FIRST QUESTION below before anything else)
Sotrics tools available → Connected mode (`../../shared/connected-mode.md`). Otherwise Files mode (section 1 files,
`../../shared/download-and-wait-protocol.md`). Ads API data may be "pending" in Sotrics: then the Ads part (spend, ACoS,
search terms) falls back to Files mode each cycle while sales, TACoS denominator, P&L, SQP, stock and rank come from Sotrics.
Say which mode each part uses, and label every figure with its source.

**Connected-mode data mapping (per cycle)**
| Tracking column | Sotrics tool | Files-mode fallback |
|---|---|---|
| Business report: sessions, units, CVR, sales | `get_sales_overview`, `get_trends`, `get_products` | Business Report by child ASIN |
| PPC dashboard: spend, ad sales, ACoS, TACoS, clicks, CTR, CPC | `get_ppc_overview` | Bulk file + SP Search Term Report |
| Wasted ad spend | `get_ppc_benchmarks`, `get_search_terms` | SP Search Term Report |
| P&L CM1 / CM2 / CM3 | `get_profit_and_loss` | fees / COGS inputs |
| SQP shares | `get_search_query_performance` | SQP report |
| Page dominance: organic rank | `get_rank_tracker` | rank export |
| Days of cover | `get_inventory`, `get_restock_forecast` | Inventory report |
| Listing snapshot changes, actions taken | `get_action_log`, `get_competitor_changes` | user's notes |
Each cycle: add the row from the tools, keep earlier weeks. After the user confirms an action, offer `record_action`.

Goal: a weekly report plus a running tracking sheet, for a tracking period the user chooses.

## 0. FIRST QUESTION (mandatory, do not proceed without it)
Ask exactly:
1. **"How long should I track and report on this account/product?"** Offer: 4 weeks, 8 weeks, 13 weeks (a quarter), 26 weeks, 52 weeks, or a custom number of weeks.
2. **"How often do you want a report?"** Default weekly.
3. Start date and end date of the tracking window.

State the answer back in one line: *"Tracking <scope> for <N> weeks, <start> to <end>, reporting <weekly>."* Put it at the top of every report and in the tracking sheet header. If the user is unsure, recommend 13 weeks for a live optimization and 4 weeks for a quick check, and ask for a yes.

Also ask: product or whole catalog, target TACoS (default = CM2 / 3), and CM2 %.

## 1. Files (follow ../../shared/download-and-wait-protocol.md), refreshed each reporting cycle
- Ads Bulk file and SP Search Term Report for the week
- Business Report by child ASIN (sessions, units, sales)
- SQP report (Brand Analytics) for main keywords
- Inventory report (days of cover)
- Fees/P&L inputs: COGS, FBA fees, referral, refunds

Window: **last 4 complete weeks, excluding the partial week**, rolled forward each cycle. Keep all prior weeks in the tracking sheet.

## 2. Tracking sheet columns
Week/Date; Listing snapshot (price, rating, reviews, main image/title changes); Business report (sessions, units, CVR, sales); PPC dashboard (spend, sales, ACoS, TACoS, clicks, CTR, CPC); Wasted ad spend analysis; P&L (CM1/CM2/CM3); SQP analysis (impression, click, purchase share vs target); Page dominance (Top-of-Search share, organic rank of main keywords); Actions taken; Comment.

## 3. Rules and thresholds
**TACoS vs target**
| Gap | Priority | Action |
|---|---|---|
| > target + 5 pts | IMMEDIATE | cut spend 20-25% |
| > target + 2 pts | HIGH | cut spend 10-15% |
| within +/-1 pt | - | hold |
| < target - 3 pts | - | consider scaling |

**Wasted ad spend (WAS) share:** > 30% red, 15-30% amber, < 15% green.
**Days of cover:** < 14 critical, < 30 caution. Pause scaling if critical.
**Profit:** Target TACoS = CM2 / 3. CM3 goal >= 20%. CM2 < 25% red. FBA fee % > 25% flag (max 30%). Landed cost > 30% of net revenue is a CM1 problem (red).
**SQP:** target CTR = market CTR x 1.10; target CVR = market CVR x 3; shares benchmark 3-5%.

## 4. Weekly report layout
1. Header: scope, tracking window, week number "k of N".
2. Scorecard: ACoS, TACoS vs target, WAS %, CM2/CM3, days of cover, with red/amber/green.
3. What changed vs last week (and vs week 1).
4. Top 5 wins, top 5 problems with dollar impact.
5. Actions taken last week and their effect (one lever per target per 7 days).
6. Actions for next week, owner, and rule ID.
7. Data gaps.

## 5. End-of-period report
At week N: trend charts for every scorecard metric, before/after vs week 1, actions that worked vs did not, recommendation (continue, extend tracking, change objective), and a proposed next tracking period (ask the user).

## 6. Cycle checklist
- [ ] Tracking window and weeks remaining confirmed
- [ ] Files downloaded and validated
- [ ] Row added to the tracking sheet
- [ ] Report delivered
- [ ] Next cycle date set (5-minute timers apply only while files are processing)

## Dashboard (final output)
Build the result as a dashboard artifact in the Sotrics app look (../../shared/dashboard-style.md). Contents: Header shows tracking window and week k of N. KPI cards: ACoS, TACoS vs target, wasted ad spend %, CM2/CM3, days of cover. Sections: Weekly tracking table (all weeks), Trend charts, Scorecard with red/amber/green, Wins and problems, Actions taken and their effect, Actions next week, Data gaps.
