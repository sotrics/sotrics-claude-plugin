---
name: sotrics-returns-analysis
description: Analyses returns and refunds per product (return rate, refund amount, refunds as % of sales, reasons, comment themes, cost per unit, trend) and turns the top reasons into fixes, from live Sotrics data or downloaded Seller Central reports. Use when the user says returns analysis, why are my returns high, return rate, refund report, return reasons or reduce returns.
---

# Sotrics Returns Analysis

Sotrics tool: Returns and refunds (`/returns`). SOP: Sotrics returns page + built-in alert `default:return_rate`; retention rules in Sotrics.
Question it answers: what is coming back, why, what does it cost, and what do we fix first?

## 0. Pick the mode
Sotrics tools available → Connected mode (`../../shared/connected-mode.md`). Otherwise Files mode
(`../../shared/download-and-wait-protocol.md`). Say which one you use.

## 1. Intake (ask first, do not guess)
1. Account, marketplace, products (all or a list).
2. Range: last 90 days by default, compared with the 90 days before (complete weeks only).
3. Landed cost per SKU if Sotrics does not have it (needed for the cost of a return).
4. Any known cause (new supplier batch, listing change, size chart change) and its date.

## 2. Data
| Need | Connected mode (tool) | Files mode (report, range) | Required? |
|---|---|---|---|
| Per product: units, refund units, refund amount, sales, previous period, reasons; weekly trend; reason themes; reimbursements | `get_returns` (from, to) | Fulfillment → Customer returns (FBA) + Business Report by child ASIN + Date Range Report (refunds) | Yes |
| Refund % and refunded fees in the P&L | `get_profit_and_loss` (product) | Date Range Report | Optional |
| What buyers complain about in reviews | `get_review_intelligence` (product) | review export / user | Optional |
| Open return-rate alerts | `get_alerts` | — | Optional |
| Landed cost, price, fees | `get_pricing` | cost sheet | For cost |
If the FBA customer returns report has not covered the period yet, Sotrics falls back to refunded units from Finances and
reasons stay empty: say so, do not guess reasons.

## 3. Rules
| Metric | Rule |
|---|---|
| Return rate | Refunded units ÷ units sold (same period) |
| Refunds % of sales | Refund amount ÷ sales |
| Return cost per unit (Sotrics pricing rule) | Return rate × landed cost; shown in `sotrics-pricing-strategy` |
| High return rate | Above 8% over 30 days vs the previous 30, only with at least 30 units sold (built-in alert, Medium) |
| Red on the returns page | 8% or more |
| Default alert limit offered on the page | 6% **[P]** (a suggestion, not an Sotrics rule) |
| A change worth naming | 10% or more and at least 20 units, else "no clear change" (briefing rule) |
Category-normal return rates differ by product type: **[P]** no Sotrics benchmark yet; compare with the product's own history
and, when available, the category return reasons in `get_review_intelligence`.

## 4. Reason → fix map **[P]** (Sotrics default order; Sotrics SOP pending, confirm with the user)
| Reason group | First fix to check |
|---|---|
| Not as described, wrong item, missing parts | Title, bullets, images vs the real product; supplier QC |
| Size / fit, too small / large | Size chart, dimensions in title and images |
| Defective, damaged, quality | Supplier batch, packaging, inbound damage; consider a reimbursement check |
| No longer needed, bought by mistake, better price | Normal noise; watch only if rising |
| Undeliverable / refused | Carrier and address issues, not the listing |
Quote comment themes as themes, never buyer names or order IDs. Comments are kept 90 days and order IDs 180 days,
so older detail is gone by design.

## 5. Output
1. Totals: units, refund units, refund amount, return rate, refunds % of sales, vs previous period.
2. Product table sorted by refund amount, with return rate, change, top reason, flags.
3. Reason table (units, share, themes) and the fix per top reason. 4. Weekly trend.
5. Refunds with no item back → `sotrics-reimbursements`. Open return-rate alerts: after a yes, `update_alert` (investigate /
   resolve with a note); the rule limit itself is changed in the app (Alerts → rules). Log fixes with `record_action`. Data gaps.

## Dashboard (final output)
Build the result as a dashboard artifact in the Sotrics app look (`../../shared/dashboard-style.md`). KPI cards: refund
units, refund amount, return rate, refunds % of sales (each vs previous period), products above 8%. Sections: weekly
return-rate chart, product table, reasons with themes, fix list, reimbursements received, data gaps.
