---
name: sotrics-alerts-triage
description: Turns open Sotrics smart alerts into a short ranked job list (one job per product and issue, playbook steps, effort, what happens if ignored) and checks whether approved jobs worked, from Sotrics live alerts or, without Sotrics, from downloaded Business, inventory and returns reports. Use when the user says triage my alerts, what should I fix today, autopilot, job list, open alerts or did it work.
---

# Sotrics Alerts Triage

Sotrics tool: Alerts & Monitoring (`/alerts/overview`) and Autopilot (`/autopilot`). SOP: Sotrics smart-alert and Autopilot rules;
built-in rules in Sotrics. Question it answers: which few problems to work on now, and did last week's fixes clear.

## 0. Pick the mode
Sotrics tools available → Connected mode (`../../shared/connected-mode.md`). Otherwise Files mode
(`../../shared/download-and-wait-protocol.md`). Say which one you use.
The Autopilot plan and its "Did it work?" scorecard have **no MCP tool**: Connected mode builds the job list from
`get_alerts` with the rules below; the app page `/autopilot` shows Sotrics' own ranking and learning.

## 1. Intake (ask first, do not guess)
1. Account and marketplace (Connected: `list_accounts`).
2. Scope: everything, or one area (stock, product, rank, competitor, financial, PPC).
3. How many jobs the seller can take on now (default up to 8).
4. Connected: may Claude update alerts in Sotrics after each approval (always asked again per change)?

## 2. Data
| Need | Connected mode (tool) | Files mode (report, range) | Required? |
|---|---|---|---|
| Active alerts with severity, metric, product, evidence, status, history | `get_alerts` | Rebuild the built-in rules from files (below) | Yes |
| What was done and when | `get_action_log` | Seller's notes | For "did it work?" |
| Stock cover | `get_inventory` (detail) | FBA Inventory report + Business Report (30 days) | For stock jobs |
| Sessions, CVR, return rate | `get_trends`, `get_returns` | Business Report by child ASIN (last 14 and 60 days), Returns report (60 days) | For product jobs |
| Keyword rank | `get_rank_tracker` | Not available without Sotrics | No |
| Competitor price / deal / listing | `get_competitor_changes` | Not available without Sotrics | No |
| PPC alerts | in `get_alerts` once the Ads API is connected | Ads campaign report (Files) | No |

Demo account → say so first. Never present sample alerts as real.

## 3. Built-in rules (thresholds Sotrics seeds; the seller may have edited them)
| Rule | Fires when | Severity |
|---|---|---|
| Stock cover | below 30 / 15 / 7 days (one alert per product, most severe tier) | Medium / High / Critical |
| Conversion drop | CVR down > 20%, last 7 days vs the 7 before, ≥ 500 sessions per period | Medium |
| Traffic drop | sessions down > 30%, 7 vs 7, ≥ 500 sessions per period | Medium |
| Return rate | above 8%, last 30 days, ≥ 30 units | Medium |
| FBA fee | up more than $0.50 per unit | Medium |
| Referral fee | changed by more than $0.25 per unit | Low |
| Organic rank | drops more than 5 positions, or a keyword leaves the top 10 | High |
| Review complaint | a negative topic rises more than 5 points | Medium |
| Competitor | price change > 8% (Medium), deal / coupon started (High), listing changed (Low) | as listed |

Noise floors: no stock alert under 10 units sold in 30 days; no conversion alert unless a compared period had 10+ units.
Missing data never fires. Files mode applies only the rules the files can answer and lists the rest as data gaps.

## 4. Build the job list (Autopilot rules)
1. Use only OPEN and INVESTIGATING alerts. One job per product + kind; keep the most severe alert.
2. Order: severity (Critical > High > Medium > Low), then stock, rank and conversion before other kinds, then freshest first.
3. Show at most 8 jobs; count the rest as "more".
4. Each job: why it matters (from the evidence), steps in order, effort, what happens if ignored. Playbooks:
   - Stock: compare cover with lead time; confirm the PO / shipment date or order today; slow ad spend until stock lands.
   - Conversion: check price and Featured Offer, newest reviews, competitors' new coupons or listing changes.
   - Traffic: listing active and buyable, tracked keyword ranks, campaigns running with budget.
   - Returns / complaints: group reasons, fix expectation gaps in the listing, tell the supplier about defects.
   - Fees: recheck margin in P&L; decide price, cost or accept; check package size and weight on file.
   - Rank: which keywords moved since when; recent listing, stock or price changes; support with a targeted campaign.
   - Competitor: react only if your conversion is moving too.
5. Decisions (Connected, each only after a clear yes): Approve = `update_alert` investigate; Skip = snooze 168 hours;
   Done = resolve. After the seller acts, offer `record_action`. Nothing is changed on Amazon.

## 5. Did it work? (jobs approved in the last 90 days)
| Verdict | When |
|---|---|
| Cleared | a later run logged "Condition cleared" |
| Checking | approved less than 7 days ago |
| Not improved | still open 7+ days after approval |
| Marked done | closed by hand |
| Came back | the same rule fired again for the same product |
Say "the data stopped meeting the rule", never "the action caused it".

## Dashboard (final output)
Build the result as a dashboard artifact in the Sotrics app look (`../../shared/dashboard-style.md`). KPI cards: active
alerts, critical, jobs in progress, cleared % (last 90 days). Sections: Job list (severity colour, steps, effort, if
ignored), More alerts not in the plan, Did it work? table, Decisions to confirm, Data gaps.
