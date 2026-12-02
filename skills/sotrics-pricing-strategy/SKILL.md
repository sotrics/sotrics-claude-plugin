---
name: sotrics-pricing-strategy
description: Reviews pricing per SKU (what each price, fee and deal leaves per unit, break-even price, target TACoS, Buy Box, price position vs tracked competitors) and plans a safe price test, from live Sotrics data or downloaded reports. Use when the user says pricing strategy, should I change my price, break-even price, price test, Buy Box price or price vs competitors.
---

# Sotrics Pricing Strategy

Sotrics tool: Pricing strategy (`/pricing`, Table / Sheet view + Price what-if). SOP: Sotrics "Pricing Strategy" sheet tab.
Question it answers: what does each SKU earn per unit at this price, and is there room to move the price?

## 0. Pick the mode
Sotrics tools available → Connected mode (`../../shared/connected-mode.md`). Otherwise Files mode
(`../../shared/download-and-wait-protocol.md`). Say which one you use.

## 1. Intake (ask first, do not guess)
1. Account, marketplace, SKUs (all, a parent, or one SKU).
2. Price type per SKU: Auto (Amazon's current price), Custom (a price the seller is considering) or Deal (a deal price).
3. Goal: more margin, more units / rank, match a competitor, or plan a deal.
4. Deal cost if a deal is planned (sheet default $150), TACoS to assume if ads data is missing.

## 2. Data
| Need | Connected mode (tool) | Files mode (report, range) | Required? |
|---|---|---|---|
| Price, Buy Box (ours or listing price), landed cost, referral rate, FBA fee, storage per unit, 90-day returns, actual TACoS, saved settings | `get_pricing` | Manage All Inventory (price), Fee Preview report, cost sheet, FBA customer returns (90 days) | Yes |
| Competitor prices and changes | `get_competitors`, `get_competitor_changes` | user's competitor list / product pages | For price position |
| Units and conversion at the old price | `get_trends` (week), `get_products` | Business Report by child ASIN (60-90 days) | For tests |
| Past price changes | `get_action_log` | user | Optional |
| Finished margin table, ±20% what-if ladder | page `/pricing` (no MCP tool returns the finished table) | computed below | — |

## 3. Per-unit rules (the sheet's definitions)
| Line | Rule |
|---|---|
| Final price | Auto, Custom or Deal price, by price type |
| Referral fee | Amazon's quoted rate when available, else 15% of price (flag as default) |
| Gross profit (= CM2) | Price − landed − referral − FBA − storage; gross ROI = gross profit ÷ landed |
| Return cost / unit | 90-day return rate × landed cost |
| CM1 % | (Price − landed − return cost) ÷ price |
| PPC cost / unit | TACoS × price (assumed TACoS is marked estimated) |
| CM3 net profit / unit | Price − landed − referral − FBA − storage − PPC − return cost; net ROI = ÷ landed |
| Break-even price | Price − net profit per unit |
| Deal break-even quantity | Deal cost ÷ net profit per unit at the deal price; "never" when a deal unit loses money |
| Target TACoS | Gross profit % ÷ 3.333 (ads take at most ~30% of the gross margin) |
| Margin colour | below 0% bad, below 10% warning, else good |
A value whose input is missing is "unavailable", never 0. Storage with no source counts as 0 and is flagged.

## 4. Decisions
- Price position: our price vs the tracked competitors' current price (lowest, median, highest). Report the gap in $ and %.
- Buy Box: if the price source is the listing price rather than our Buy Box price, flag "Buy Box not ours" first.
- What-if: the same fees, return rate and TACoS at the final price −20 … +20% in 5% steps; show CM3 per unit at each.
- Never recommend a price below the break-even price unless the user names it as a launch / rank investment.
- Price test **[P] provisional** (Sotrics SOP pending, confirm with the user): one price change per SKU at a time, no other
  lever on that SKU, judge after at least 7 days. Call the result "no clear change" under 20 units or a 10% move
  (briefing rule); say "followed", never "caused".
- A deal → hand over to `sotrics-promotions` for the full promotion P&L.

## 5. Output
1. Per-SKU table: final price, landed, fees, gross profit %, CM1/CM2/CM3 %, net profit / unit, break-even price,
   target TACoS vs actual, Buy Box, price gap to competitors.
2. What-if ladder for the chosen SKU. 3. Recommended price moves with reason, and the test plan.
4. Price changes are made by the seller in Seller Central; after a yes, offer `record_action` to log each one. Data gaps.

## Dashboard (final output)
Build the result as a dashboard artifact in the Sotrics app look (`../../shared/dashboard-style.md`). KPI cards: SKUs below
10% net margin, SKUs losing money, average CM3 %, Buy Box not ours, SKUs above target TACoS. Sections: per-SKU pricing
table grouped by parent, price position vs competitors, what-if ladder chart, test plan, data gaps.
