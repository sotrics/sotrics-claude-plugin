---
name: sotrics-ebay-pnl-review
description: Reviews eBay profit and loss by period and by product (sales, refunds, eBay fees, labels, ad spend, product cost, CM1/CM2/CM3, net profit) with the basis of every figure (Confirmed, Estimated, Pending, Missing), from live Sotrics data or downloaded eBay reports. Use when the user says eBay P&L, eBay profit, how is my eBay store doing, eBay margins, eBay fees review or eBay monthly report.
---

# Sotrics eBay P&L Review

Sotrics tool: eBay → Overview, Profit & loss, Reporting & tracking (`/channels/ebay/overview`, `/pnl`, `/reporting`).
SOP: Sotrics eBay profit rules.
Question it answers: what did the eBay store really earn, per period and per product, and how sure are those numbers?

## 0. Pick the mode
Sotrics tools available → Connected mode (`../../shared/connected-mode.md`). Otherwise Files mode
(`../../shared/download-and-wait-protocol.md`, eBay section below). Say which one you use.
eBay is a channel of its own: an account can be eBay-only. Check `get_connected_channels` first, never answer
"not connected" because Amazon is missing.

## 1. Intake (ask first, do not guess)
1. Seller account and, when there are several, which eBay connection (production, not sandbox).
2. Range and row size: day / week / month / quarter / half-year / year (max two years). Default: last 3 complete months by month.
3. Whole store or one product (SKU).
4. Are product costs entered on eBay → Products? Without a cost an order's profit is Missing, never zero.

## 2. Data
| Need | Connected mode (tool) | Files mode (report) | Required? |
|---|---|---|---|
| Headline KPIs vs previous period, completeness | `get_ebay_overview` (from, to) | Seller Hub → Performance → Sales | Yes |
| Tiles (Today … This month, or weeks / months / quarters) | `get_ebay_period_tiles` (grain) | — | Optional |
| P&L totals, days, products, fee breakdown | `get_ebay_profit_and_loss` (from, to) | Seller Hub → Payments → Reports → Transaction report (CSV) | Yes |
| One row per period, by product | `get_ebay_reporting` (range or from/to, grain, product) | Transaction report, one per month | Yes |
| Orders with their profit | `get_ebay_orders` | Seller Hub → Orders → Download report | Optional |
| Product costs, supplier, tags | `get_ebay_products` | The seller's cost sheet | Yes for profit |
| Ad spend by day | `get_ebay_ad_spend` | Transaction report, "Promoted Listings" fee rows | For CM3 |

## 3. Definitions (the app's ladder, one formula each)
| Line | Rule |
|---|---|
| Net revenue | Sales − refunds |
| CM1 | Net revenue − product cost |
| CM2 | CM1 − eBay fees − shipping labels |
| CM3 | CM2 − ad spend |
| Net profit | CM3 − other charges (charity, account charges) |
Basis per figure: **Confirmed** (eBay's finance ledger), **Estimated** (the seller's fee rule), **Pending** (sold, fee not billed yet),
**Missing** (no product cost). A profit with Pending or Missing parts is Partial: say so in every headline.
Currencies are never added together; show one table per currency. Dates are the order's UTC day.

## 4. Flags
| Check | Rule |
|---|---|
| Profit not final | Any order with Pending fees or Missing cost in the range: name the count |
| No cost on any order | CM1 … ROI are "Cost not entered": stop at net revenue and fees |
| Loss | Any negative profit is red; name the products causing it |
| Ad share | Ad spend ÷ revenue rising period on period = amber |
| A move worth naming | 10%+ and 20+ units; smaller = "no clear change" |
Explain a profit change as a bridge: units, price, refunds, eBay fees, labels, product cost, ads. Say "followed", never "caused".

## 5. Files mode notes
Read the Transaction report: sales rows give revenue, fee rows give final value / per-order / promoted fees, refund rows
give refunds. Product cost only from the seller's sheet. Anything you cannot tie to an order stays an account-level row.

## 6. Output
1. One-line verdict per period, with how final it is (e.g. "Partial: 14 orders still pending fees").
2. P&L table (lines above × periods + total), per currency.
3. Profit bridge, top 5 products up and down, products losing money.
4. Actions: enter missing costs (eBay → Products, cost sheet upload), check fee jumps, ad share, refunds.
   For traffic, standards and open cases → `sotrics-ebay-store-health`.
5. Data gaps.

## Dashboard (final output)
Build the result as a dashboard artifact in the Sotrics app look (`../../shared/dashboard-style.md`). KPI cards: sales, net
revenue, eBay fees, ad spend, CM2, net profit and margin, each with its basis tag and change vs the previous period.
Sections: P&L by period, profit bridge, products table (losses red), completeness (pending / missing), data gaps.
