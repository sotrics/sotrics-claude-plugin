---
name: sotrics-restock-planning
description: Plans restocks per product with Sotrics live data or downloaded inventory and sales reports - days of cover, stockout and reorder dates, low-inventory-fee risk and order quantities rounded to MOQ and carton. Use when the user says restock plan, when should I reorder, days of cover, am I going to run out, reorder quantity or inventory planning.
---

# Sotrics Restock Planning

Sotrics tool: Inventory (`/inventory`), Purchase orders (`/supply-chain/purchase-orders`), Velocity forecast (daily) tab.
SOP: Sotrics inventory planning sheet + Forecasting Phase 3.
Question it answers: which products need an order now, how many units, and by when.

## 0. Pick the mode
Sotrics tools available → Connected mode (`../../shared/connected-mode.md`). Otherwise Files mode
(`../../shared/download-and-wait-protocol.md`). Say which one you use. Read-only towards Amazon: you deliver a reorder list,
the seller places the orders.

## 1. Intake (ask first, do not guess)
1. Marketplace and products in scope (all, a brand, or a list of ASINs/SKUs).
2. Lead time per product or supplier: production + shipping (+ Amazon receiving). Unknown → use the defaults below and say so.
3. MOQ and units per carton per SKU (order quantities are rounded up to them).
4. Planned promotions or seasonal peaks in the next 90 days (they change velocity; ask for a % adjustment).
5. Stock outside FBA: AWD, own warehouse / 3PL, open purchase orders with ETA.

## 2. Data
| Need | Connected mode (tool) | Files mode (report, range) | Required? |
|---|---|---|---|
| Stock, velocity, days of supply, status, suggested qty | `get_inventory` | FBA Inventory report (today) + Business Report by child ASIN (last 30 days, plus last 7) | Yes |
| Per-ASIN forecast, confidence, 80% range, stockout / reorder date | `get_restock_forecast` (one ASIN per call; top sellers and flagged items) | Not available without Sotrics: use plain averages and say so | No |
| Open purchase orders, ETA, units outstanding | `get_purchase_orders` | Seller's PO list (sheet) | Yes if any |
| Inbound shipments | `get_inventory` (inbound) | Seller Central > Shipments (inbound units, ETA) | Yes |
| AWD stock | `get_inventory` | AWD inventory report | If used |

Use Sotrics' finished statuses and quantities in Connected mode; never recompute them. Unsynced days are unknown, not zero.

## 3. Rules (Sotrics inventory sheet)
Defaults when the seller gives nothing (state them and ask to confirm):

| Setting | Default |
|---|---|
| Total lead time (when no supplier times are known) | 120 days |
| Target stock days (stock held now should last) | 60 days |
| Future target days (stock + open POs should last) | 120 days |
| Velocity window (Files mode) | last 7 days of units ÷ 7; show the 30-day average beside it |
| Daily forecast settings (Velocity forecast tab) | supplier 7 + production 30 + shipping 30 + receiving 10 days, safety stock 14, cover 60, overstock above 180 days |

Status per SKU, most urgent first (days of cover = (FBA total + AWD) ÷ daily units):

| Status | When |
|---|---|
| Low inventory fee risk + soon OOS | cover ≤ 28 days (Amazon may charge the low-inventory-level fee) |
| Reorder now / will go OOS before restock | cover ≤ total lead time |
| Soon OOS | cover ≤ total lead time + 7 days |
| In stock | above that |
| No sales data | no velocity |

Order quantity: enough units to cover the lead time at current velocity, minus stock on hand and open POs, never below 0,
raised to the MOQ and rounded up to full cartons. Inbound units count only after Amazon's receiving time; if available stock
runs out before then, flag the gap. Parent products = sum of their child ASINs (Amazon reports sales per child ASIN).
Overstock (cover above the overstock days) → suggest slowing the next order, not a new one.

## 4. Steps
1. Pull stock and velocity; drop SKUs with no sales into a separate "no sales" list.
2. Assign the status; sort by status, then by stockout date.
3. For every "LIF / reorder now / soon" row: order quantity, order-by date, the PO or shipment that already covers it.
4. Connected mode: call `get_restock_forecast` for the top 10 by revenue and every flagged ASIN; show its confidence and
   80% range. Low or no confidence → say the date is uncertain.
5. Until stock lands on a reorder-now item: suggest lowering ad budgets on that product so it does not stock out early.
6. After the seller places orders, offer `record_action` (category INVENTORY, type `inbound_shipment` or
   `replenishment_change`) only after a clear yes.

## 5. Output
Reorder list (SKU, ASIN, status, days of cover, stockout date, order-by date, order qty, MOQ/carton applied, covering PO),
a CSV of the same, and the assumptions used (lead time source, velocity window).

## Dashboard (final output)
Build the result as a dashboard artifact in the Sotrics app look (`../../shared/dashboard-style.md`). KPI cards: SKUs to
reorder now, SKUs at low-inventory-fee risk, units to order, earliest stockout date, overstocked SKUs. Sections: Reorder
list (status colour), Stock timeline per flagged product, Open POs and inbound, Overstock, No-sales SKUs, Assumptions,
Data gaps.
