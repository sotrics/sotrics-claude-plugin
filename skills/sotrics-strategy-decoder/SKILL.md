---
name: sotrics-strategy-decoder
description: Decodes how a competitor family gets its sales (traffic per variation, organic vs sponsored, loss-leader check, ad aggression, keyword map, 12-month promotion playbook) using the Sotrics Competitor strategy decoder page, or a partial decode from Keepa and Helium 10 Cerebro exports. Use when the user says decode this competitor, how does this competitor sell so much, competitor strategy, loss leader, competitor ad strategy or competitor promotion pattern.
---

# Sotrics Competitor Strategy Decoder

Sotrics tool: Competitor strategy decoder (`/strategy-decoder`, Brand management). SOP: Sotrics strategy rules (keyword roles). Question it answers: how does this competitor get its sales, and what can we copy or attack?

## 0. Pick the mode
Sotrics tools available → Connected mode (`../../shared/connected-mode.md`). Otherwise Files mode
(`../../shared/download-and-wait-protocol.md`). Say which one you use.
There is **no MCP tool** for the decoder. Connected mode = the person opens `/strategy-decoder` in Sotrics (Load needs research.edit,
6 loads per 10 min, not on demo accounts; US only for keyword ranks) and shares the result, plus the MCP reads below.

## 1. Intake (ask first, do not guess)
1. Marketplace and 1–3 seed ASINs (Sotrics expands to parents and variations, at most 40 ASINs).
2. Their assumptions for economics: landed cost % of price, CPC, sponsored click rate (the decoder labels these "assumed").
3. Our own competing ASIN (to compare).

## 2. Data
| Need | Connected mode | Files mode (report) | Required? |
|---|---|---|---|
| Traffic per variation, est. units, loss-leader, ad aggression, keyword map, promo playbook | App page `/strategy-decoder` (finished figures) | — traffic and units **need Sotrics** | Connected |
| Competitor price / BSR / reviews history | `get_competitor_history` (when the ASIN is in a pipeline project), `get_competitors` | Keepa product CSV per ASIN (price, BSR, Lightning deals, coupons, 12 months) | Yes |
| Keyword ranks, organic and sponsored | `get_keyword_analysis` (`projectId`), `get_rank_tracker` | Helium 10 Cerebro export for the seed ASINs | Yes |
| Our numbers | `get_products`, `get_search_query_performance` | Business Report by child ASIN | Optional |
| The decoded family as finished figures | `get_strategy_decoder` (asin / brand) | — | Yes when connected |
Units come from Sotrics' own BSR model, never the "bought in past month" badge. In Files mode do not estimate units or traffic:
show the Keepa and Cerebro facts and mark traffic split, units, unit economics, ad aggression and the loss-leader check as
"not available without Sotrics".

## 3. Rules
**Keyword map** (Files and Connected)
| Role | Rule |
|---|---|
| Organic stronghold | organic top 10, no sponsored position: they own it without paying |
| Defended with ads | organic top 10 and a sponsored position too |
| Paid push | sponsored in the top 20 while organic is beyond 30 or missing: buying their way in |
| Organic page 1 (climbing) | organic 11–30, no ads |
| Potential | organic page 2–3, no ads: not worked yet |

**Loss-leader check** (Sotrics only): one cheap variation takes ≥ 40% of the family's ads and runs under 5% net after ads, the
siblings' sales share beats their traffic share by 10+ points, and the family is still profitable → likely loss leader.
One variation with ≥ 50% of the family's impressions "carries the traffic".

**Promotion playbook** (12 months; Files mode from Keepa)
| Item | Rule |
|---|---|
| Price cut | 2+ days at ≥ 10% under the 30-day median price |
| Lightning deals, coupons | count, typical depth, length, gap between them (regular cadence = a schedule) |
| Amazon events | only published event dates; discounted in N of M events, how many days early |
| Rank lift | BSR change during the promotion; still ≥ 10% better 1–3 weeks later = lasting rank, else a sales spike |
| Reactive | ≥ 50% of promotions started after BSR worsened 15%+ in the two weeks before = "they discount when rank slips" |
| Price anchor | one price held most of 180 days with ≥ 70% charm endings (.99 / .97 / .95 / .49) |

**What to do with it** **[P] provisional** (no Sotrics SOP yet; confirm with the user): attack their "potential" and "climbing"
keywords first; avoid head-on bids on strongholds; time our deals before their regular cadence; if they discount reactively,
expect a price answer when we gain rank.

## 4. Output
Family summary, per-variation table, keyword map grouped by role, promotion calendar, findings in plain words, our attack list,
data gaps. The AI explanation in the app uses the organization's own AI key and saves nothing. Adding attack keywords to the
Rank tracker uses `add_tracked_keywords` only after a clear yes.

## Dashboard (final output)
Build the result as a dashboard artifact in the Sotrics app look (`../../shared/dashboard-style.md`). KPI cards: family revenue
(Sotrics only), sponsored share of impressions, ad aggression level, keywords by role, promotions in 12 months, loss-leader verdict.
Sections: variations, keyword map, promotion timeline with BSR, findings, attack list, data gaps.
