---
name: sotrics-cash-flow
description: Builds the Sotrics cash-flow view - Amazon payouts in, purchase-order deposits and balances, ad budget and other costs out, running bank balance and the lowest point - from Sotrics live data or downloaded settlement reports and the seller's PO list. Use when the user says cash flow, will I run out of cash, cash forecast, payout timing, can I afford this order or PO payments.
---

# Sotrics Cash Flow

Sotrics tool: Cash flow (`/supply-chain/cash-flow`). SOP: Sotrics SOP pending; rules from Sotrics
and the purchase-order rules.
Question it answers: how much cash will be in the bank each week or month, and when is it lowest.

## 0. Pick the mode
Sotrics tools available → Connected mode (`../../shared/connected-mode.md`). Otherwise Files mode
(`../../shared/download-and-wait-protocol.md`). Say which one you use.

## 1. Intake (ask first, do not guess)
1. Cash in the bank today (the opening balance). Without it there is no running balance, only net flows; say so.
2. Grain: weekly (12 weeks ahead, 8 back) or monthly (6 months ahead, 2 back). For 12 months per product, use the
   Sales forecast plan (`sotrics-sales-forecast`, app page `/supply-chain/sales-forecast`).
3. Ad budget per month (needed while the Ads API is pending) and whether Amazon bills ads to a card or the seller balance.
4. Other planned items: loans, owner capital, tax, payroll, software, other; one-off or weekly / monthly.
5. Purchase orders not yet in Sotrics: supplier, total, deposit %, order date, ready / ship date.

## 2. Data
| Need | Connected mode (tool) | Files mode (report, range) | Required? |
|---|---|---|---|
| Finished projection (both grains), manual items, POs, fee share, settlement lag | `get_cash_flow` | — | Connected |
| Past Amazon net proceeds | `get_cash_flow` (actuals) | Settlement / Payments report, last 60 days | Yes |
| Sales velocity and price per SKU | inside `get_cash_flow` (`skus`) | Business Report by child ASIN, last 30 days | Yes |
| PO payments (deposit, balance, paid dates) | `get_purchase_orders` | Seller's PO list | If any |
| Ad spend | Manual item (response says `adsApi: pending`) | Ads campaign report, last 30 days | No |

Connected mode: use the finished periods, balances and the lowest point from `get_cash_flow`; never rebuild the
forecast. Past periods with `amazon: null` were not synced: show "not synced", never 0.

## 3. Rules
| Item | Rule |
|---|---|
| Money in, past | net proceeds Amazon posted (sales − fees − refunds …) |
| Money in, future | forecast net sales, paid out 14 days after the sale (Amazon settles about every 14 days) |
| PO deposit | deposit % of the PO total on the order date (or the date it was paid) |
| PO balance | the rest when goods are ready / shipped (or the date it was paid); missing ready date = order date + supplier production days |
| Drafts and cancelled POs | pay nothing |
| Ads | the seller's ad budget as money out (card) until the Ads API is connected |
| Balance | opening balance + net of each future period, running |
| Never | sum amounts across currencies without a rate; mix "estimate" and "paid" in one figure |

Files mode: future payouts need a sales forecast. Use the last 30 days' net proceeds per day as a flat run-rate, label it
**[P] provisional flat run-rate** (Sotrics' own forecast is not available without Sotrics) and tell the user.

## 4. Steps
1. Confirm opening balance, grain and ad budget.
2. List each period: Amazon in, PO out, ads out, other in, other out, net, balance.
3. Find the lowest balance and its period. If it is below zero, list what causes it (which PO payments, which costs).
4. Options to fix a gap, as choices for the seller (not advice to borrow): move a PO balance date, split a PO, lower
   the ad budget, smaller first order. Show the balance after each option.
5. "Can I afford this order?": add the PO as deposit + balance on its dates and show the new lowest point.

## 5. Output
Period table (CSV/Excel), lowest point, gap causes, options with their new lowest point, assumptions (lag, run-rate,
ad budget source).

## Dashboard (final output)
Build the result as a dashboard artifact in the Sotrics app look (`../../shared/dashboard-style.md`). KPI cards: cash today,
lowest balance and when, Amazon payouts next 30 days, PO payments due next 30 days, ad budget per month. Sections:
Balance line chart (actual vs projected), Period table, PO payment schedule (deposit / balance, paid / due), Manual items,
Options to close a gap, Assumptions, Data gaps.
