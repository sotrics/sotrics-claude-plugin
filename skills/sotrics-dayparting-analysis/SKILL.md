---
name: sotrics-dayparting-analysis
description: Analyses Amazon ads and sales by hour of day and day of week (when shoppers convert, when spend is wasted, CPC by hour) from hourly Ads exports or the All Orders report, with Sotrics daily data in Connected mode. Use when the user says dayparting, hour of day analysis, best time to run ads, hourly performance, day of week analysis, or when do my ads waste money.
---

# Sotrics Dayparting Analysis

Sotrics tool: Dayparting (the app page waits for the Ads API hourly data). SOP: Sotrics dayparting SOP not yet
in the repo, so every threshold below is **[P] provisional**. Say this to the user and ask them to confirm or replace them.
Question it answers: in which hours and days does this account convert well, and where does spend go with no return?
The schedule itself is built by `sotrics-dayparting-schedule`.

## 0. Pick the mode
Hour-of-day ads data is not in the Sotrics MCP tools yet. So:
- **Day of week:** Connected mode (`../../shared/connected-mode.md`) with daily data, or Files mode.
- **Hour of day:** always Files mode (`../../shared/download-and-wait-protocol.md`).
Say which source each chart uses.

## 1. Intake (ask first, do not guess)
1. Account, marketplace, campaigns or portfolios in scope (one product group at a time works best).
2. Which hourly source the user has (see §2). If none, offer the All Orders fallback and say what it cannot show.
3. Time zone of the file. Amazon reports usually use the marketplace time zone; confirm, and convert everything to marketplace time.
4. Campaign objectives and target ACoS (from `sotrics-ppc-objectives-targets`). Without a target, report CVR and RPC only, no verdicts.
5. Any known events in the range (Prime Day, deals, stockouts, listing down): those days are left out.

## 2. Data
| Need | Connected mode | Files mode | Required? |
|---|---|---|---|
| Spend, clicks, orders, sales **by hour** | — (not in Sotrics yet) | An Ads hourly export with an hour column: Ads console report with hour of day if your account offers it, an Amazon Marketing Stream export, or the hourly report of the bid tool you use | yes, for hour of day |
| Orders by hour (fallback) | — | Seller Central → Reports → Fulfillment → All Orders (purchase-date timestamps) | fallback |
| Spend / sales by day | `get_ppc_overview`, `get_ppc_campaigns`, `get_trends` (daily) | Ads bulk file or daily campaign report | yes, for day of week |
| Stock and events | `get_inventory`, `get_action_log` | user's notes | optional |

Range: at least 4 complete weeks (28 days); 8 weeks is better. Whole weeks only, so every weekday counts equally. [P]

## 3. Steps
1. **Validate:** hours 0-23 all present, time zone known, totals match the campaign report within 2%. Drop excluded event days.
2. **Build the 7 × 24 grid** (weekday × hour) per campaign group: impressions, clicks, spend, orders, sales; then CTR, CPC, CVR, ACoS, revenue per click (RPC = sales ÷ clicks).
3. **Enough data?** A cell is judged only with 15+ clicks in the range; otherwise merge into its 3-hour block, then into the hour across all weekdays. Cells still under 15 clicks are "too little data", never "bad". [P]
4. **Index each hour** against the group's own average: CVR index = hour CVR ÷ average CVR; same for RPC and CPC.
5. **Classify** (per hour, or block): [P]
   | Class | Rule |
   |---|---|
   | Prime | CVR index ≥ 1.2 and ACoS ≤ target |
   | Normal | between Prime and Weak |
   | Weak | CVR index ≤ 0.8, or ACoS above the objective's ceiling |
   | Dead | 15+ clicks and 0 orders in the range |
6. **Day of week:** same indexes per weekday from daily data.
7. **All Orders fallback:** shows when buyers order (demand curve, units and sales by hour) but not spend, CPC or ad attribution, and the order hour is not the click hour. Label it "demand only"; no Weak / Dead verdicts from it.
8. **Money at stake:** spend in Weak + Dead hours, and the sales share of Prime hours.

## 4. Watch-outs
- Ads attribution counts orders for days after the click; hourly rows can still be filling in for the last 2-3 days. Leave those days out.
- Low-volume accounts rarely have enough hourly data; then say so and recommend day-of-week only.
- Defensive (brand) and Ranking campaigns are judged on visibility, not hourly ACoS; mark them "protect, review only".

## 5. Output
1. Headline: best hours, worst hours, spend at stake per week.
2. Heat maps (weekday × hour) for CVR index, ACoS and spend.
3. Table per campaign group: hour block, clicks, CVR, CPC, RPC, ACoS, class, data note.
4. Hand-off: "Build the schedule?" → `sotrics-dayparting-schedule` with these classes.

## Dashboard (final output)
Build the result as a dashboard artifact in the Sotrics app look (`../../shared/dashboard-style.md`). KPI cards: spend in Weak + Dead
hours, Prime-hour sales share, best block, worst block, data coverage %. Sections: CVR heat map, ACoS heat map, Spend heat map,
Day of week table, Hour-block table with classes, [P] thresholds used, Data gaps.
