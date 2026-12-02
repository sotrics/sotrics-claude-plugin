---
name: sotrics-sku-optimization
description: Runs a Sotrics SKU optimization checkup (Combined Rank, priority bands, keep / fix / drop per SKU) from live Sotrics data (Connected mode) or from manually downloaded files (Files mode, no API), delivering Word and Excel. Use when the user says SKU optimization, catalog health checkup, or which SKUs to push or cut.
---

# Sotrics SKU Optimization

Sotrics tool: Product health checkup (`/sku-optimization`). SOP: SKU Optimization SOP.

## 0. Pick the mode
Sotrics tools available → Connected mode (`../../shared/connected-mode.md`). Otherwise Files mode
(`../../shared/download-and-wait-protocol.md`, sections 1-5 below). Say which one you use. Modes can be mixed
(e.g. LTSF report by hand).

### Connected-mode data mapping
| Need | Tool | Notes |
|---|---|---|
| Net revenue, CM1/CM2/CM3, fee %, ROC, turnover, quintile ranks, Combined Rank, band, keep / fix / drop | `get_product_health_checkup` | `level=parent` first, then `child`; `period` = last complete quarter (default) or `last90`; `quarters` 1-4 |
| Combined Rank inputs (max 3) | `get_product_health_checkup` `metrics` | presets: `both`, `cash`, `profit`, `profit-no-ads`, `both-no-ads` (default while the Ads API is pending); pick with the user's constraint |
| Ranking eligibility | same tool | `minUnits` 10 and `minDays` 90 by default (120 or 180 for slow launches) = the launch exclusion |
| Days of cover, inbound | `get_inventory` | |
| TACoS | `get_ppc_overview` | Ads API pending → CM3 metrics are null ("Ads API pending"); never fill them |
| Storage fees | `get_expenses` | per-SKU LTSF / aged stock: Files mode (Inventory and LTSF reports) |
| Missing landed costs | `update_product_costs` | only after the user's clear yes |
| Saved landed costs per SKU (find gaps first) | `get_product_costs` | read before proposing `update_product_costs` |
Use the finished ranks and bands; do not re-rank. A rank is a priority inside the catalog, not a quality grade. Final
keep / drop calls are saved on the `/sku-optimization` page (Action Log `health_checkup_decision`); no MCP tool saves them.

Files mode: before requesting any file, read `../../shared/download-and-wait-protocol.md` and follow it exactly (request all files, 5-minute check loop, validate before analysing). Ask the intake questions before doing anything else. Never invent data; log gaps.



Goal: a quarterly checkup of every SKU, ranked actions, and inventory decisions.

## 1. Intake
Marketplace, scope (all or a category), period (default last quarter), constraint (cash, storage, or growth). The constraint decides which up to 3 metrics weigh the ranking.

## 2. Files (follow ../../shared/download-and-wait-protocol.md)
- Business Report by child ASIN (90 days)
- Ads Bulk file + SP Search Term Report (90 days)
- Inventory and LTSF reports
- Fee/cost sheet (COGS, FBA fees, referral, refunds)

## 3. Method
1. **Exclude** launches under 90 days (list separately).
2. **Parent level first**, then child SKUs.
3. Compute per SKU: net revenue, CM1/CM2/CM3, TACoS, FBA Fee %, Amazon Total Fees %, days of cover, ROC.
4. **Combined Rank:** rank each metric in quintiles, combine max 3 metrics chosen by the constraint.
5. **Priority bands:** Protect and push, Near-winner, Low performer, Bleeder.
6. **Primary issue** per SKU (first that applies): stock, margin (CM1), fees, ads, conversion, traffic.
7. **LTSF/liquidation:** flag aged stock at storage-fee risk; decide discount, removal or liquidation by comparing holding cost with sale loss.

## 4. Thresholds
Landed cost > 30% of net revenue = CM1 problem. CM2 < 25% red. FBA Fee % > 25% flag (max 30%). Days of cover < 14 critical, < 30 caution. Target TACoS = CM2 / 3. CM3 goal >= 20%.

## 5. Output
- **Word document:** summary, band counts, top actions with dollar impact.
- **Excel:** SKU table with all metrics, band, primary issue, action, plus FBA Fee % and Amazon Total Fees % columns.
- Data gaps. Never guess missing costs.

## Dashboard (final output)
Build the result as a dashboard artifact in the Sotrics app look (../../shared/dashboard-style.md). Contents: KPI cards: SKUs by band (Protect and push, Near-winner, Low performer, Bleeder), CM2, TACoS, days of cover, LTSF exposure. Sections: SKU table (with FBA Fee % and Amazon Total Fees % columns) sortable by Combined Rank, Primary-issue breakdown, LTSF and liquidation list, Top actions by $ impact, Data gaps. Also deliver the Word doc and Excel.
