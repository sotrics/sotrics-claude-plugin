---
name: sotrics-pnl-review
description: Reviews profit and loss by period and by product (sales, refunds, Amazon fees, landed cost, CM1/CM2/CM3, margin, ROI) and explains what moved and why, from live Sotrics data or downloaded Seller Central reports. Use when the user says P&L review, profit and loss, why did profit drop, margin review, CM2 by product or monthly profit report.
---

# Sotrics P&L Review

Sotrics tool: Dashboard → P&L view (`/dashboard?view=pnl`) and Trends (`/dashboard?view=trends`). SOP: Sotrics P&L
definitions + SKU Optimization margin flags.
Question it answers: how much did we really make, per period and per product, and what changed it?

## 0. Pick the mode
Sotrics tools available → Connected mode (`../../shared/connected-mode.md`). Otherwise Files mode
(`../../shared/download-and-wait-protocol.md`). Say which one you use. Ads data pending → ad rows come from Files mode.

## 1. Intake (ask first, do not guess)
1. Seller account and marketplace, or "all marketplaces" (then everything is in USD).
2. Range and column size: day / week / month / quarter (quarters = calendar quarters in marketplace time). Default:
   last 3 complete months by month, compared with the 3 months before.
3. Scope: whole account, one product (ASIN), or FBA / FBM only.
4. Are all landed costs entered? Missing costs make CM2/CM3 unavailable, never zero.

## 2. Data
| Need | Connected mode (tool) | Files mode (report, range) | Required? |
|---|---|---|---|
| P&L columns + total, per-product P&L | `get_profit_and_loss` (from, to, grain, product, fulfillment, marketplace) | Payments → Date Range Report (transaction view, CSV) | Yes |
| Headline vs previous period | `get_sales_overview` (grain) | Business Report by child ASIN, both periods | Yes |
| Products growing / declining | `get_trends` (grain) | Business Report by child ASIN per month | Yes |
| Product table with stock and stage | `get_products` | Inventory report | Optional |
| Account-level fees (storage, subscription, reimbursements) | `get_expenses` | Date Range Report (same file) | Yes |
| Landed cost per SKU | in the P&L (`cogs`); fix gaps with `update_product_costs` after a yes | Seller's cost sheet | Yes for CM2/CM3 |
| Ad spend | in the P&L when the Ads API is connected | Ads console → Sponsored ads reports → Advertised product | For CM3 |

## 3. Definitions (one formula each, same as the app)
| Line | Rule |
|---|---|
| Net revenue | Sales − refunds − promo (coupons, promotions, discounts) |
| Amazon fees | Referral + FBA + other fees, less fees returned on refunds |
| CM1 | Net revenue − landed cost (product + freight + shipping/prep + other, × units) |
| CM2 (gross profit) | CM1 − Amazon fees; gross margin % = CM2 ÷ net revenue |
| CM3 (net profit) | CM2 − advertising cost; margin % = CM3 ÷ sales; ROI % = CM3 ÷ cost of goods |
| Estimated payout | Sales − refunds − Amazon fees (ads are billed separately) |
| Refund % | Refunded units ÷ units sold |
| Reimbursements | Shown for reference, not included in profit |
Account-level fee lines not tied to one product stay on an "account" row; never spread them across products by guess.
A missing source shows its reason: "Ads API pending", "Cost missing", "Unavailable", "Not synced".

## 4. Flags and "what moved"
| Check | Threshold | Source |
|---|---|---|
| CM1 % | below 70% (landed cost > 30% of net revenue) = red | SKU Optimization SOP |
| CM2 % | below 25% red; 25-35% caution | SKU Optimization SOP |
| TACoS | above target TACoS (CM2 % ÷ 3) = amber | SKU Optimization SOP |
| A move worth naming | 10% or more and at least 20 units; smaller = "no clear change" | Weekly briefing rule |
Explain a profit change as a bridge, in this order: units, price / promo, refunds, fees, landed cost, ad spend.
Name the 5 products that moved profit most (up and down). Say "followed", never "caused".
Multi-marketplace: never add raw amounts across currencies; if a rate is missing Sotrics falls back to one marketplace
with a currency note — repeat that note.

## 5. Files mode notes
Build columns from the Date Range Report by posted date; take sales/units/sessions from the Business Report. Ad spend
only from the Ads report. Without costs, stop at net revenue and Amazon fees and list SKUs needing a cost.

## 6. Output
1. One-line verdict per period (profit up / down / flat, and the main reason).
2. P&L table (rows = lines above, columns = periods + total) and the per-product P&L.
3. Profit bridge between the two periods; top movers; flagged products with the rule hit.
4. Actions (enter missing costs, check fee jumps, refund spikes → `sotrics-returns-analysis`, low CM2 →
   `sotrics-sku-optimization` / `sotrics-pricing-strategy`). Offer `record_action` for decisions taken.
5. Data gaps.

## Dashboard (final output)
Build the result as a dashboard artifact in the Sotrics app look (`../../shared/dashboard-style.md`). KPI cards: sales,
net revenue, Amazon fees, CM2 and gross margin %, CM3 and margin %, ROI, refund %, each with change vs the previous
period. Sections: P&L table by period, profit bridge chart, per-product P&L sortable by CM2/CM3, flagged products,
account-level fees, data gaps (missing costs, Ads pending, currency notes).
