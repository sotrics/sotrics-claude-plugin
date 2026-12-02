---
name: sotrics-ebay-store-health
description: Checks the health of an eBay store - traffic and conversion per listing, seller standards level, open returns and cases, feedback, promotions and Promoted Listings campaigns - and lists what to fix first, from live Sotrics data or Seller Hub downloads. Use when the user says eBay store health, eBay traffic, seller level, top rated, eBay feedback, open cases or eBay listings with no sales.
---

# Sotrics eBay Store Health

Sotrics tool: eBay → Traffic, Returns & cases, Feedback, Advertising (`/channels/ebay/traffic`, `/returns`, `/feedback`, `/ads`).
SOP: eBay's own seller standards and the Traffic report; nothing re-rated by Sotrics.
Question it answers: is the store at risk with eBay, which listings get seen but do not sell, and what needs an answer today?

## 0. Pick the mode
Sotrics tools available → Connected mode (`../../shared/connected-mode.md`). Otherwise Files mode
(`../../shared/download-and-wait-protocol.md`: Seller Hub → Performance → Traffic, Seller level, Service metrics). Say which one you use.

## 1. Intake (ask first, do not guess)
1. Seller account and eBay connection.
2. Traffic window: 7, 30 or 90 days (default 30). Marketplace when the store sells on several (default the store's own).
3. Focus: everything, or only standards / traffic / cases.

## 2. Data
| Need | Connected mode (tool) | Files mode | Required? |
|---|---|---|---|
| Daily impressions, page views, CTR, conversion | `get_ebay_traffic` (days, marketplace) | Seller Hub → Performance → Traffic (download) | Yes |
| Per-listing traffic and flags | `get_ebay_listing_traffic` (days, top, minViews) | Listing traffic report | Yes |
| Seller level and metrics, service metrics | `get_ebay_seller_standards` (evaluation, marketplace) | Seller Hub → Performance → Seller level | Yes |
| Open returns, cancellations, INR, cases (counts) | `get_ebay_open_cases` | Seller Hub → Orders → Returns / Requests & disputes | Yes |
| Feedback summary and ratings | `get_ebay_feedback_summary` | Seller Hub → Performance → Feedback | Optional |
| Promotions with results | `get_ebay_promotions` | Marketing → Promotions | Optional |
| Promoted Listings campaigns | `get_ebay_ad_campaigns`; spend `get_ebay_ad_spend` | Advertising → Campaigns | Optional |
| eBay call allowance left (before heavy work) | `get_ebay_api_limits` | — | Optional |

## 3. Rules
| Check | Rule |
|---|---|
| Seller level | Show eBay's level per program as eBay gives it (TOP_RATED / ABOVE_STANDARD / BELOW_STANDARD); a metric near its range edge = amber |
| Service metrics | "Item not as described" and "item not received" rates vs eBay's peer band; High / Very high = red |
| Open cases | Overdue or due within 24 h = act today; they are answered in Seller Hub, never by Sotrics or Claude |
| Seen, not sold | Listing flagged noSales with enough views (minViews 10 / 20 / 50 / 100) = check price, photos, title, shipping |
| Low CTR | Impressions high, CTR in the bottom quarter of the store = title / main photo / price in search |
| Unknown | A cell eBay marks not applicable, or a missing metric, is "not given" - never 0 |
Rates are eBay's own numbers; Sotrics works out no percent of its own. Feedback and buyer words are never stored.

## 4. Output
1. Verdict: standards safe / at risk, today's must-answer count.
2. Traffic trend (impressions, views, conversion) with period totals.
3. Listings to fix: seen-not-sold, low CTR, with the likely lever.
4. Promotions and campaigns: which earn, which only cost (results as eBay reports them).
5. Actions in order: cases due today (link to Seller Hub), standards risks, listing fixes, ad changes.
   Price / stock changes go through eBay → Products (pencil, approved by a person). Profit → `sotrics-ebay-pnl-review`.

## Dashboard (final output)
Build the result as a dashboard artifact in the Sotrics app look (`../../shared/dashboard-style.md`). KPI cards: seller level,
impressions, page views, CTR, conversion, open cases (overdue), feedback %. Sections: daily traffic chart, listings to fix,
standards table with ranges, promotions and campaigns, data gaps (scope missing, not given cells).
