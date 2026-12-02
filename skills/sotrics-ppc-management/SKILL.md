---
name: sotrics-ppc-management
description: Runs the Sotrics PPC management routine (daily check, weekly optimization round, monthly review) for one account, in Connected mode (Sotrics MCP) or Files mode (downloaded Ads reports), and keeps a change log with 7-day follow-ups. Use when the user says manage my PPC, PPC maintenance, daily PPC check, weekly PPC routine, what should I do in my ads today, or PPC checklist.
---

# Sotrics PPC Management (maintenance routine)

Sotrics tool: PPC management / PPC Maintenance (`/ppc-management`: Portfolios, Campaigns, AI optimization, Objectives & targets,
Never list, Search Term Report, History). SOP: SotricsOS PPC playbook + PPC benchmarks register v1 (approved 2026-10-16).
Question it answers: what needs doing in this account's ads right now, in what order, and what was changed last time.

This skill is the routine. The deep work is done by the specialist skills it calls:
`sotrics-ppc-optimization` (bids, placements, budgets, bulk file), `sotrics-search-term-harvest-negate`,
`sotrics-ppc-objectives-targets`, `sotrics-ppc-audit`, `sotrics-ppc-reporting-and-tracking`, `sotrics-dayparting-analysis`.

## 0. Pick the mode
Sotrics tools available → Connected mode (`../../shared/connected-mode.md`). Otherwise Files mode
(`../../shared/download-and-wait-protocol.md`). If the Ads API is pending in Sotrics, the ads part uses Files mode while
sales, TACoS, stock and rank still come from Sotrics. Say which mode each part uses.

## 1. Intake (ask first, do not guess)
1. Account, marketplace, which products / portfolios are in scope.
2. Which round: **Daily check**, **Weekly round** or **Monthly review**. Default: the one that is due (see the change log).
3. Objectives per campaign are set? If not, run `sotrics-ppc-objectives-targets` first; nothing is optimized without an objective and an ACoS target.
4. The last change log (Connected: `get_action_log`; Files: the user's previous log). Changes younger than 7 days are not touched again (one lever per target per 7 days).

## 2. Data
| Need | Connected mode | Files mode | Round |
|---|---|---|---|
| Spend, sales, ACoS, TACoS | `get_ppc_overview`, `get_sales_overview` | Bulk file + Business Report | all |
| Campaigns, budgets, placements | `get_ppc_campaigns` | Bulk file (7 days daily, 30 days weekly) | all |
| Search terms | `get_search_terms`, `get_negative_keywords` | SP Search Term Report (30 days) | weekly |
| Targets vs objective | `get_ppc_benchmarks` | computed by `sotrics-ppc-objectives-targets` | weekly |
| Stock cover | `get_inventory`, `get_restock_forecast` | FBA Inventory report | daily |
| Alerts | `get_alerts` (category PPC, inventory) | — | daily |
| Organic rank | `get_rank_tracker` | rank export from the user's tool | monthly |

## 3. Daily check (10 minutes, no bid changes)
1. **Out of budget:** campaigns that used their full budget before the day ended. Performing (ACoS ≤ target) → flag for the weekly round, or raise now only if the objective's budget rule allows (Ranking / Market Share: +20-30%; Defensive: +10-20%).
2. **Spend spikes:** a campaign whose yesterday spend is more than 2× its 7-day average with no orders → flag. [P]
3. **Stock:** products with low days of cover. Flag "slow ads down" when cover is under the reorder lead time; never push ads into a stockout. [P]
4. **Open PPC alerts:** list them; offer `update_alert` only after a yes.
5. **Listing down / Buy Box lost:** ads on an unbuyable listing waste money; flag pause.
Output: a short list "Do today / Watch / Fine". Nothing else changes daily.

## 4. Weekly round (main work)
Order matters: fix the earliest broken step first (traffic → waste → visibility → clicks → conversion → cost).
1. Re-check last week's changes (7-day follow-up): better / no change / worse per change, from the change log.
2. **Search terms:** run `sotrics-search-term-harvest-negate` (harvest winners to exact, negative candidates, Never list).
3. **Bids, placements, budgets:** run `sotrics-ppc-optimization` against each campaign's objective target. Minimum data before a bid change: 15 clicks in 7 days (Defensive 10).
4. **Gap check:** `get_ppc_benchmarks` statuses; campaigns over ceiling two weeks in a row go to the top of the list.
5. Build one bulk-upload file for all approved changes (bulk-file safety rules in `sotrics-ppc-optimization`).
6. After the seller uploads: record each change (`record_action`, after a yes) so next week's follow-up can read it.

## 5. Monthly review
1. Run `sotrics-ppc-reporting-and-tracking` for the month (TACoS trend, organic vs paid share).
2. Stage check per product: launch → scale when organic share passes 50% (register, [P] provisional).
3. Structure: duplicates across campaigns, missing exact campaigns for winners, brand terms without a Defensive campaign → `sotrics-ppc-audit` light.
4. Objectives still right? Ranking campaigns whose keyword reached organic page 1 top positions → move to Market Share / Defensive.
5. Never list review and dayparting check (`sotrics-dayparting-analysis`) once 30+ days of hourly data exist.

## 6. Guardrails
- One lever per target per 7 days. Bid change steps within the optimization skill's limits; never move a bid without data.
- Never negate brand terms or main ranking keywords. Never pause the only campaign on a main keyword without a replacement.
- Read-only on Amazon: the seller uploads the bulk file. Missing data is a data gap, never a zero.

## Dashboard (final output)
Build the result as a dashboard artifact in the Sotrics app look (`../../shared/dashboard-style.md`). KPI cards: spend, ad sales,
ACoS vs target, TACoS, wasted spend %, campaigns out of budget. Sections: Do today / Watch / Fine (daily), Last week's changes
and their result, This round's change list (campaign, target, lever, old, new, reason, rule), Bulk-upload file, Next round date,
Data gaps.
