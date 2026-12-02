---
name: sotrics-all-channels-review
description: Reviews the whole brand across every sales channel (Amazon, eBay, Etsy, Walmart, TikTok Shop, Shopify) for the last 30 days against the 30 before, each channel's share, progress toward the brand vision targets and the partners' profit split. Use when the user says all channels, whole business, brand vision progress, how are we doing overall, Walmart sales, TikTok Shop sales or Shopify sales.
---

# Sotrics All Channels Review

Sotrics tool: All channels (`/channels`) and Brand vision (`/brand-vision`). SOP: Brand vision progress.
Question it answers: how is the whole business doing, which channel carries it, and are we on track for the targets?

## 0. Pick the mode
Sotrics tools available → Connected mode (`../../shared/connected-mode.md`). Otherwise Files mode: one sales export per
channel (Amazon Business Report, eBay Transaction report, Etsy statement, Walmart / TikTok / Shopify order exports). Say which one you use.

## 1. Intake (ask first, do not guess)
1. Seller account (one brand = one account).
2. Is a brand vision saved with targets (monthly revenue and profit) and partners? If not, report without targets.
3. Any channel to look at in depth.

## 2. Data
| Need | Connected mode (tool) | Required? |
|---|---|---|
| Which channels are connected and their state | `get_connected_channels` | Yes |
| Last 30 days per channel vs the 30 before | `get_all_channels_summary` | Yes |
| Targets, channel shares, partners' split | `get_brand_vision_progress` | When a vision is saved |
| Walmart detail | `get_walmart_data` (section overview / orders / products / inventory / returns) | Optional |
| TikTok Shop detail | `get_tiktok_shop_data` (same sections) | Optional |
| Shopify detail | `get_shopify_data` (sections + customers) | Optional |
| Amazon / eBay / Etsy profit detail | `sotrics-pnl-review`, `sotrics-ebay-pnl-review`, `sotrics-etsy-pnl-review` | Optional |

## 3. Rules
| Check | Rule |
|---|---|
| Profit | Added only over channels that know their costs (Amazon CM3, eBay, Etsy); Walmart, TikTok Shop and Shopify have sales but no profit in Sotrics: say so |
| Currency | eBay is in USD from production connections; never add a figure in another currency silently |
| Limited access | A person limited to some marketplaces or brands gets targets and partners but no totals |
| Partner split | Net profit × payout share in whole cents; over 100% is refused, under 100% shows the unassigned rest; a loss is never shared |
| Not connected | A channel without a connection is "not connected", never 0; an eBay-only account is still a real business |
| A move worth naming | 10%+ vs the 30 days before |
Sotrics only calculates the split; it pays nobody.

## 4. Output
1. Verdict: total sales and known profit vs the period before and vs target (on track / behind / ahead, and by how much).
2. Channel table: sales, orders, units, ad spend, profit where known, share of sales, change.
3. Target progress: revenue and profit so far vs monthly target, the gap per day to close it.
4. Partners' split when set.
5. Actions: the channel to push or fix first, connections needing attention, missing costs that hide profit.

## Dashboard (final output)
Build the result as a dashboard artifact in the Sotrics app look (`../../shared/dashboard-style.md`). KPI cards: total sales,
known net profit, orders, ad spend, target progress %. Sections: channel share chart, channel table, target progress bars,
partners' split, data gaps (channels without profit, not connected, limited access).
