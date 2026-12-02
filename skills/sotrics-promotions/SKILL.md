---
name: sotrics-promotions
description: Plans Amazon deals, coupons and promotions per product (which type, when, discount, expected lift, Amazon fees) and compares the period with and without the promotion down to CM3, from live Sotrics data or downloaded reports. Use when the user says plan a deal, should I run a coupon, Lightning Deal, Prime Day deal, promotion P&L or is this promotion worth it.
---

# Sotrics Promotions

Sotrics tool: Promotions (`/promotions`: Promotion types, plan, Planned promotions, discounts Amazon posted).
SOP: Sotrics promotion P&L (same CM definitions as Pricing strategy and Expenses).
Question it answers: does this promotion make more money than not running it, and if not, what lift does it need?

## 0. Pick the mode
Sotrics tools available → Connected mode (`../../shared/connected-mode.md`). Otherwise Files mode
(`../../shared/download-and-wait-protocol.md`). Say which one you use. Nothing is created on Amazon.

## 1. Intake (ask first, do not guess)
1. Account, marketplace, product (one SKU per plan).
2. Goal: profit, clearing stock, rank / reviews (an "investment"), or an event (Prime Day, BFCM).
3. Promotion type, days, discount (% or amount); or ask Claude to compare types.
4. Expected lift and redemption: use the type defaults below unless the user has their own past results.
5. Ad spend per day during the promotion (default: today's TACoS × daily sales), extra marketing cost.

## 2. Data
| Need | Connected mode (tool) | Files mode (report, range) | Required? |
|---|---|---|---|
| Price, landed, referral rate, FBA, storage, return rate, TACoS | `get_pricing` | Fee Preview, cost sheet, returns report | Yes |
| Baseline daily units (recent average) | `get_trends` (day, product) or `get_products` | Business Report by child ASIN (30 days) | Yes |
| Past promotion discounts | `get_profit_and_loss` (Promo line, per product) | Date Range Report (promotion rebates) | Optional |
| Stock to cover the lift | `get_inventory`, `get_restock_forecast` | Inventory report | Yes |
| Saved plans | not in the MCP tools: `/promotions` page | — | Optional |

## 3. Type defaults (Amazon fees as of 2 June 2025; confirm in Seller Central)
| Type | Fee | Days | Discount | Redemption | Lift | Main rule |
|---|---|---|---|---|---|---|
| Lightning Deal | $70/day + 1% of deal sales (cap $2,000) | 1 | 20% | 100% | +200% | at or below 30-day low; usually 15-20% off |
| Best Deal | $70/day + 1% (cap $2,000) | 7 | 15% | 100% | +80% | at or below 30-day low |
| Prime Day / event deal | $100 + 1.5% (cap $5,000) | 2 | 20% | 100% | +300% | 30-day low, submit before deadline |
| Prime Exclusive Discount | $100 in event periods | 7 | 15% | 70% | +40% | ≥10% off 30-day low (20% events) |
| Coupon | $5 + 2.5% of coupon sales | 14 | 10% | 60% | +25% | 5-80% off, below 30-day low |
| Brand Tailored Promotion | $5 + 2.5% | 14 | 10% | 30% | +10% | Brand Registry, 10-50% off |
| %-off / social code / BOGO | none | 7-14 | 10-25% | 25-40% | +15-20% | codes leak to coupon sites |
| Sale price (strikethrough) | none | 14 | 10% | 100% | +20% | needs an accepted reference price |
| Banner | your spend (marketing, CM3) | 7 | 0% | 100% | +15% | ad policy |
Lift and redemption are Sotrics defaults, not measured results: **[P]** tell the user to replace them with their own.

## 4. P&L rules (baseline = same days without the promotion)
| Line | Rule |
|---|---|
| Net revenue | Gross sales − promotion discount (discount only on redeemed units) |
| CM1 | Net revenue − landed cost − return cost (return rate × landed per unit) |
| CM2 | CM1 − Amazon fees: referral (on the discounted price), FBA, storage, promotion fee |
| CM3 | CM2 − PPC − marketing (banner / influencer) |
| Verdict | **Profitable** = more CM3 than baseline; **Investment** = still profitable but less than baseline; **Loss** = CM3 below 0 |
| Break-even lift | Smallest daily-unit lift where promotion CM3 ≥ baseline CM3; "never" if no lift gets there |
No TACoS and no ad spend → compare on CM2 and say CM3 needs ad spend. Missing landed cost → no verdict.

## 5. When
Use dated Amazon events only (Prime Day, Prime Big Deal Days, BFCM as published). Stock check **[P]**: stock should cover
baseline × (1 + lift) for the promotion days plus the restock lead time; if not, warn before running it. Re-check results 7+ days after with `get_trends`;
"no clear change" under 20 units or a 10% move (briefing rule).

## 6. Output
Recommended promotion(s) with verdict, P&L table baseline vs promotion (total and per unit), break-even lift, stock check,
calendar of planned dates, eligibility reminders. Offer `record_action` after the seller sets it up. Data gaps.

## Dashboard (final output)
Build the result as a dashboard artifact in the Sotrics app look (`../../shared/dashboard-style.md`). KPI cards: verdict,
CM3 change vs baseline, break-even lift vs expected lift, promotion fee, units needed, stock cover. Sections: P&L baseline
vs promotion, type comparison table, promotion calendar, past promotion discounts, data gaps.
