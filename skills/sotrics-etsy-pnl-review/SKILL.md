---
name: sotrics-etsy-pnl-review
description: Reviews Etsy profit and loss by day, week or month (item sales, discounts, refunds, shipping, Etsy fees by type, cost of goods, creation costs, other expenses, net profit) and the listings without a cost, from live Sotrics data or downloaded Etsy CSVs. Use when the user says Etsy P&L, Etsy profit, Etsy fees, how is my Etsy shop doing or Etsy monthly report.
---

# Sotrics Etsy P&L Review

Sotrics tool: Etsy → Overview (`/etsy`). SOP: Sotrics Etsy profit rules.
Question it answers: what did the Etsy shop really earn, and which costs are missing?

## 0. Pick the mode
Sotrics tools available → Connected mode (`../../shared/connected-mode.md`). Otherwise Files mode: Etsy Shop Manager →
Settings → Options → Download data (Orders and Sold order items CSV) and Finances → Monthly statements (CSV). Say which one you use.

## 1. Intake (ask first, do not guess)
1. Seller account and shop (from `get_etsy_shops`).
2. Range and grain: day / week / month (default last 3 complete months by month). One currency per view.
3. Are unit costs entered for the listings that sold? Are other expenses (software, outside ads) typed in?

## 2. Data
| Need | Connected mode (tool) | Files mode | Required? |
|---|---|---|---|
| Shops | `get_etsy_shops` | — | Yes |
| P&L by period + total | `get_etsy_profit_and_loss` (shopId, from, to, grain, currency) | Sold order items + monthly statement | Yes |
| Unit cost per listing | `get_etsy_listing_costs` | Seller's cost sheet | Yes for gross profit |
| Other expenses | `get_etsy_expenses` | Seller's list | Optional |
Amounts arrive in currency units (Sotrics converts Etsy's cents before the model sees them).

## 3. Definitions (the app's, one formula each)
| Line | Rule |
|---|---|
| Net revenue | Item sales − discounts − refunds + shipping (sales tax is shown, never income) |
| Gross profit | Net revenue − Etsy fees − cost of goods |
| Net profit | Gross profit − creation costs − other expenses |
Fees come from Etsy's payment ledger. With no ledger lines for the period they are a labelled estimate (listing,
transaction, processing only) and refunds are "not known", never 0. A listing without a cost counts 0 and is listed.
Expenses with an end date are spread evenly per day. Costs typed in another currency are left out and counted.

## 4. Flags
| Check | Rule |
|---|---|
| Fees estimated | No ledger lines → every profit line says "estimate" |
| Missing costs | Listings that sold without a unit cost: name them and their units |
| Fee share | Etsy fees ÷ net revenue rising period on period = amber |
| Refunds | Refunds ÷ item sales above the previous period = check the listings |
| Loss | Negative net profit = red, with the main cost line behind it |

## 5. Output
1. One-line verdict per period and how final it is.
2. P&L table (lines × periods + total), fees by type.
3. Per-listing profit (discounts and fees shared by sales; refunds, creation costs and expenses are not split by listing).
4. Actions: enter missing costs (Etsy → Overview cost table), add recurring expenses, check fee or refund jumps.
5. Data gaps.

## Dashboard (final output)
Build the result as a dashboard artifact in the Sotrics app look (`../../shared/dashboard-style.md`). KPI cards: item sales,
net revenue, Etsy fees, gross profit, net profit and margin, each vs the previous period. Sections: P&L table, fee
breakdown, per-listing profit, listings missing a cost, data gaps (estimated fees, excluded currencies).
