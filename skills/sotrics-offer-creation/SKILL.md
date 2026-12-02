---
name: sotrics-offer-creation
description: Builds pack-size and price offers for a product idea from the main comparator (pack ratio, box and size tier change, Amazon fees, landed cost, ad spend, return loss, daily and monthly P&L, budget and ROI per offer) with the Sotrics Offer Creation tab, or from the comparator's listing facts and Amazon's Revenue Calculator in Files mode. Use when the user says offer creation, which pack size should I sell, build offers, bundle options, compare pack sizes or final offers sheet.
---

# Sotrics Offer Creation

Sotrics tool: Product Pipeline → Product Research → Offer Creation (`/product-pipeline/<id>?tab=offers`). SOP: the Sotrics
"Copy of Final Offers (Update)" sheet.  Question it answers: which pack size and
price gives the best profit and return on the money needed to launch?

## 0. Pick the mode
Sotrics tools available → Connected mode (`../../shared/connected-mode.md`). Otherwise Files mode
(`../../shared/download-and-wait-protocol.md`). Say which one you use.
Connected mode: `get_research_project` returns the competitors (price, sales, sizes, fees) and the saved offer inputs. The offer
results (size tier, fees, P&L, ROI) have **no MCP tool**: the person opens the tab above and shares the table, or Claude explains
the saved inputs. Never recompute Sotrics' size tier or fee table.

## 1. Intake (ask first, do not guess)
1. The pipeline project, or in Files mode the comparator ASIN, its price, monthly sales, pack size, package size and weight.
2. Offers to compare (2–5): pack size and price each; daily sales per offer (default = comparator monthly sales ÷ 30).
3. Costs: product cost per kg and freight per kg (Sotrics defaults $2.20 / kg and $2.50 / chargeable kg), or the supplier quote.
4. Ad method: target TACoS (default) or the sheet's ACoS on the PPC share of orders. Sheet mode (exact sheet copy) yes / no.

## 2. Data
| Need | Connected mode (tool) | Files mode (source) | Required? |
|---|---|---|---|
| Main comparator (price, sales, title, sizes) | `get_research_project` (`projectId`) | Comparator listing facts the user gives, or an Xray / pipeline export | Yes |
| Missing comparator size | app button "Fill missing sizes" (Catalog API, research.edit + sp.read) | user reads it from the listing or Keepa | Yes |
| FBA fee and size tier per offer | Offer Creation tab results | Amazon FBA Revenue Calculator (Seller Central), one entry per offer box | Yes |
| Niche return rate | newest POE fetch (shown on the tab) | Product Opportunity Explorer niche page "Return Rate (Past 360 days)" | Optional (default 1%) |
| Referral rate | category from the project | Amazon referral fee page for the category | Yes |

## 3. Rules
**Comparator**: the offer set's base ASIN, else the project's main ASIN, else the first competitor with a size. Empty base fields come
from it; pack size is read from its title ("300 Count", "Pack of 300"). Typed values always win.

**Each offer**
| Item | Rule |
|---|---|
| Ratio | our pack ÷ comparator pack |
| Box | comparator sides, shortest side × ratio (a thicker stack) → size tier; flag "▲ up from" when the tier is higher than the comparator's |
| Weight | comparator weight × ratio; chargeable = max(actual, volumetric with a 15% buffer) |
| Landed | (kg × cost per kg + chargeable kg × freight per kg) + 1% extra |
| Gross | price − referral − FBA − landed − storage |
| Ads (TACoS) | spend = revenue × target TACoS; empty target = gross margin ÷ 3, never below 0 |
| Ads (ACoS) | ACoS (default 25%) on the PPC share of orders (default 60%) |
| Return loss | (FBA + 20% of referral + 50% of landed) × return rate × 1.5 × daily units |
| Daily P&L | gross × units − ads − return loss; monthly = × 30 |
Budget, payback and ROI use the sheet's planning settings: 4 months of inventory, 2 months of freight, 30% cash reserve,
6 stability months, 8% yearly ad reserve (ACoS method). Sheet mode reproduces the sheet exactly (its own FBA formula, flat 15%
referral, its storage rate, return loss counted twice in the monthly P&L): use it only to check against the sheet.

**Pick** **[P] provisional** (no Sotrics rule yet; confirm with the user): prefer the offer with the highest ROI that does not move up a
size tier and keeps a positive monthly P&L after ads and returns.

## 4. Output
Offer table: pack, price, ratio, size tier (and change), FBA, referral, landed, gross %, ads, return loss, daily and monthly P&L,
budget, payback, ROI. Assumptions used (with source: typed / comparator / POE / default). Data gaps (missing sizes, fees not checked
with Amazon). Saving offer inputs happens on the app tab; no MCP change tool exists for it.

## Dashboard (final output)
Build the result as a dashboard artifact in the Sotrics app look (`../../shared/dashboard-style.md`). KPI cards: comparator price and
pack, best offer, its monthly P&L, its ROI, its size tier, return rate used. Sections: offer comparison table, P&L per offer chart,
size-tier changes, assumptions, data gaps.
