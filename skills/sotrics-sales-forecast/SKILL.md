---
name: sotrics-sales-forecast
description: Builds the Sotrics monthly sales forecast plan for one product (seasonal coefficients, expected units, stock from today, suggested orders, profit and cash) from Sotrics live data or downloaded sales and inventory reports. Use when the user says sales forecast, forecast next year, seasonal forecast, monthly forecast, how much will I sell or forecast plan.
---

# Sotrics Sales Forecast

Sotrics tool: Sales forecast (`/supply-chain/sales-forecast`). SOP: Sotrics forecasting template.
Question it answers: how many units will this product sell each month, will stock last, and what must be ordered when.

## 0. Pick the mode
Sotrics tools available → Connected mode (`../../shared/connected-mode.md`). Otherwise Files mode
(`../../shared/download-and-wait-protocol.md`). Say which one you use.
There is **no MCP tool for the finished plan**. The full plan (POE seasonality, Keepa competitors, stress test, 12-month cash)
lives on the app page `/supply-chain/sales-forecast`. Connected mode reads the inputs from Sotrics and applies the template;
tell the user the app page is the source of truth when both exist.

## 1. Intake (ask first, do not guess)
1. Product: one child ASIN, or a parent (= sum of its children). Marketplace.
2. Horizon: rolling 24 months from this month, or 3 calendar years.
3. Anchor month (default: the last complete month) and anything unusual in it (stockout, deal) that makes it a bad anchor.
4. Planned pushes per month (deal, launch, Prime Day) as extra % of expected sales.
5. Production days, shipping days, buffer days; days of cover suggested orders should keep (default 60).
6. Price, TACoS, supplier deposit % if the seller wants their own instead of measured/default values.

## 2. Data
| Need | Connected mode (tool) | Files mode (report, range) | Required? |
|---|---|---|---|
| Monthly units and sales, last 12+ months | `get_trends` (grain month, product; max 366 days per call, so two calls for 24 months) | Business Report by child ASIN, monthly, 12-24 months | Yes |
| Price, fees, profit, refunds (last 3 months) | `get_products`, `get_profit_and_loss` | Business Report + fee/cost sheet | Yes for profit |
| Stock today (FBA total + AWD) | `get_inventory` | FBA Inventory report (today), AWD report | Yes |
| Open POs and ETA | `get_purchase_orders` | Seller's PO list | If any |
| Ad spend (TACoS) | `get_ppc_overview` (may be "Ads API pending") | Ads campaign report, last 3 months | No (falls back, see rules) |
| Niche seasonality (POE weekly search volume) | App page only | Not available without Sotrics | No |
| Competitor velocity (Keepa) | App page only | Not available without Sotrics | No |
| The saved Sales Forecast plan (coefficients, stock, suggested orders, profit) | `get_sales_forecast_plan` (product) | — | When saved |

## 3. Rules (Sotrics template)
| Item | Rule |
|---|---|
| Coefficient per calendar month | POE seasonal multiplier (app only) → else own last-12-month sales shape → else 1.00; any month can be overridden |
| Average daily (month) | anchor daily × coef(month) ÷ coef(anchor month) |
| Expected units | average daily × days in month; total = expected × (1 + extra %) |
| Use actual | past months use real Amazon sales; current month = sales to date + forecast for the rest |
| Stock | opening (FBA total + AWD) + POs on their ETA + pending + suggested orders − sales = closing |
| Suggested orders | keep the cover target (default 60 days) after arrival; order date = arrival − shipping − production − buffer |
| Low-inventory-fee check | closing stock below 28 days of that month's average daily sales → flag |
| Profit | CM1-CM3, TACoS, ACoS from the last 3 months' unit economics |
| Ads missing | target TACoS = CM2 ÷ 3 (SotricsOS); share of sales from ads default 40% |
| Cash defaults | payout 14 days after the sale; supplier deposit 30% on order, balance + freight at shipping |

Defaults are labelled "default" in the output; measured values "Amazon"; typed values "input".
A month with a stockout in the history is a bad shape month: say so and suggest an override instead of copying the dip.

## 4. Steps
1. Confirm anchor month and its daily units; show the 12 coefficients and where each came from.
2. Build the month table: coefficient, average daily, expected, extra %, total, opening, arrivals, closing, days left.
3. Mark months that stock out or fall under 28 days of cover; add the suggested order (qty, order date, ship date).
4. Profit per month (when costs exist) and the cash timing of payouts and PO payments.
5. Stress test on request: +X% sales in chosen months → which months stock out and the units lost.

## 5. Output
Month table (CSV/Excel), suggested orders list, assumptions table with sources, warnings (bad anchor, ads missing, no costs).

## Dashboard (final output)
Build the result as a dashboard artifact in the Sotrics app look (`../../shared/dashboard-style.md`). KPI cards: units next
12 months, peak month, first stockout month, units to order, CM3 next 12 months. Sections: Forecast vs last year line chart,
Month table, Stock line with the 28-day floor, Suggested orders, Profit by month, Cash timing, Assumptions, Data gaps.
