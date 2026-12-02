---
name: sotrics-dayparting-schedule
description: Turns a dayparting analysis into an hourly bid and budget schedule (weekday × hour multipliers per campaign group) with guardrails, a CSV and an apply checklist; nothing is applied on Amazon by Claude. Use when the user says dayparting schedule, hourly bid schedule, bid by hour, ad schedule, turn ads off at night, or apply dayparting.
---

# Sotrics Dayparting Schedule (hourly bids)

Sotrics tool: Dayparting (hourly conversion-based bid schedules; runs in the app once Ads API writes exist).
SOP: Sotrics dayparting SOP not yet published, so every limit below is **[P] provisional**. Say this and ask the user to confirm.
Question it answers: what bid level should each campaign group run at, hour by hour, so money moves to the hours that convert?

## 0. Pick the mode
Input is the hour classes from `sotrics-dayparting-analysis` (run it first if there is none from the last 14 days).
Connected mode (`../../shared/connected-mode.md`) adds current bids, budgets and objectives (`get_ppc_campaigns`,
`get_ppc_benchmarks`); otherwise read them from the Ads bulk file (`../../shared/download-and-wait-protocol.md`).

## 1. Intake (ask first, do not guess)
1. Campaign groups to schedule and their objective + target ACoS. Brand Defensive campaigns are excluded by default.
2. How the schedule will be applied (decides the output format):
   - a bid / rules tool the seller already uses that supports hourly schedules (its import format),
   - the Ads console's own time-based rules, where the marketplace offers them,
   - by hand (the checklist), or later Sotrics (T18, after Ads API writes are switched on).
3. Goal: cut waste (lower weak hours only) or shift spend (also raise prime hours). Default: cut waste first.

## 2. Building the schedule
Base bid = the campaign's current bid (or the bid set by `sotrics-ppc-optimization` this week). Multipliers apply to it.
| Hour class | Multiplier | Notes |
|---|---|---|
| Prime | 1.10-1.30 | Only if budget lasts the whole day; else move budget first |
| Normal | 1.00 | |
| Weak | 0.70-0.85 | |
| Dead | 0.50 | Not 0: keeps the keyword visible; turn off only with the user's explicit yes |
| Too little data | 1.00 | Never guess |
All [P]. Within a range, scale by how far the CVR index is from 1.0.

Target-based check per prime / weak block: hour bid ≈ revenue per click in that block × target ACoS (the same bid rule as
`sotrics-ppc-optimization`). Use the multiplier from the table, but never go above that bid in weak blocks.

## 3. Guardrails [P]
- Blocks of at least 3 hours; at most 4 bid changes per day per campaign (smooth schedules, fewer Amazon edits).
- Multipliers stay within 0.50-1.30 of the base bid; the result stays within the campaign's min / max bid.
- Ranking campaigns: no multiplier below 1.00 in the hours with the most search volume on their main keyword.
- Defensive / brand: excluded unless the user asks.
- Budget first: if a campaign runs out before the evening, fix the budget (or lower the morning weak hours) before raising prime hours.
- A schedule is a lever: one lever per target per 7 days. Do not change bids and the schedule in the same week.
- Pause the schedule during deals, Prime Day and stock problems.

## 4. Test and review
1. Run 14 days on the chosen groups; keep a similar group unscheduled as the comparison where possible.
2. Compare against the 14 days before: ACoS, CVR, spend, sales, TACoS. Verdict: keep / adjust / stop.
3. Re-run the analysis every 30 days; seasons move the prime hours.
4. Offer `record_action` (after a yes) when the seller applies it, so the review can read the start date.

## 5. Output
1. Schedule grid per campaign group (weekday × hour, multiplier and resulting bid).
2. CSV: campaign, weekday, start hour, end hour, multiplier, bid; plus the format of the tool the user named, if known.
3. Apply checklist with the guardrails, and the review date.
4. Clear note: "Claude did not change anything on Amazon."

## Dashboard (final output)
Build the result as a dashboard artifact in the Sotrics app look (`../../shared/dashboard-style.md`). KPI cards: campaigns
scheduled, weekly spend moved out of weak hours, expected spend change, review date. Sections: Multiplier heat map per group,
Bid table, Guardrails applied, CSV download, Apply checklist, [P] limits used, Data gaps.
