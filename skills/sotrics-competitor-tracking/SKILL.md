---
name: sotrics-competitor-tracking
description: Reviews what tracked competitors changed (price, deals, Buy Box, title, bullets, images, BSR, review jumps), says which changes matter for the seller's own product and what to do, from live Sotrics competitor data or from Keepa exports. Use when the user says competitor tracking, what did my competitors change, competitor price drop, competitor report, watch my competitors or why did my sales drop after a competitor move.
---

# Sotrics Competitor Tracking

Sotrics tool: Competitor tracker, alerts category Competitor. SOP: change rules in Sotrics and the built-in competitor alert rules.
Question it answers: what did the competitors of my product change, and does any change need an answer from me?

## 0. Pick the mode
Sotrics tools available → Connected mode (the shared Connected Mode guide). Otherwise Files mode
(the shared report files protocol). Say which one you use.

## 1. Intake (ask first, do not guess)
1. Marketplace and our ASIN (or all our products).
2. Period (default last 30 complete days).
3. Which competitors count (all tracked, or a short list). Sotrics tracks up to 300 per account, refreshed about twice a day.

## 2. Data
| Need | Connected mode (tool) | Files mode (report, range) | Required? |
|---|---|---|---|
| Tracked competitors: price, BSR, rating, reviews, changes over the range | `get_competitors` (`from`, `to`, `marketplace`) | Keepa CSV export per competitor ASIN (price, BSR, reviews, rating history) | Yes |
| Change log with dates and before / after | `get_competitor_changes` (`ourAsin`, `type`, `from`, `to`) | Compare the first and last Keepa reading and any dated snapshots the user keeps | Yes |
| Our own sales, sessions, CVR in the same days | `get_sales_overview`, `get_products` | Business Report by child ASIN (same range) | For impact |
| Open competitor alerts | `get_alerts` | — | Optional |
| Pipeline competitor history (research projects) | `get_competitor_history` (`projectId`, `asin`) | Keepa CSV | Optional |
Adding or removing tracked competitors is done on the Competitor tracker page in the Sotrics app (no MCP tool). Text and image changes cannot be seen in a Keepa
price file: in Files mode list them as a data gap unless the user supplies before / after copies.

## 3. Rules
**What counts as a change** (Sotrics noise rules; use the same in Files mode)
| Change type | Counted when |
|---|---|
| Price drop / increase | moved ≥ 1% and ≥ $0.05 (Buy Box price, or the lowest offer when nobody holds the Buy Box); a drop of 10%+ is a warning |
| Deal started / ended | price ≥ 5% under the strikethrough price, or ≥ 10% under the 7-day median price |
| BSR change | ≥ 30% and ≥ 25 positions, same category only |
| Reviews jump | +20 reviews or more and ≥ 5% of the previous count |
| Title / bullets / description / main image / images | any real text or image change (whitespace ignored) |
| Buy Box seller changed | a different seller holds the Featured Offer |

**Built-in alert rules** (Sotrics defaults)
| Rule | Severity | Cooldown |
|---|---|---|
| Competitor price change over 8% | Medium | 12 h |
| Competitor started a deal or coupon | High | 12 h |
| Competitor listing changed | Low | 24 h |
| Competitor Featured Offer changed | Low (off by default) | 24 h |

**Does it matter?** Put each change next to our own numbers for the 7 days before and after. A change "matters" when our sales,
sessions or CVR moved in the same window. Word it as "followed", never "caused".

**Suggested answers** **[P] provisional** (no Sotrics SOP yet; tell the user these are defaults to confirm):
| Competitor move | First check | Possible answer |
|---|---|---|
| Price drop 10%+ or deal | our CVR and Buy Box in the same days | wait for the deal to end if short; otherwise coupon or price test via `sotrics-pricing-strategy` |
| Title / bullets / images changed | which keywords they added | review our listing with `sotrics-listing-audit` |
| BSR jump with no price change | ad push or external traffic | `sotrics-strategy-decoder`, `sotrics-external-traffic` |
| Reviews jump | review velocity vs ours | note only; check for a review programme |

## 4. Output
Change timeline (date, competitor, type, before → after), changes that matter (with our numbers), suggested answers, data gaps.
Updating an alert's status uses `update_alert` and logging a response uses `record_action`, each only after a clear yes.

## Dashboard (final output)
Build the result as a dashboard artifact in the Sotrics app look (the shared dashboard style guide). KPI cards: competitors tracked,
changes in period, price drops, deals started, listing changes, open competitor alerts. Sections: change timeline, price vs our price
chart, changes that matter, suggested answers, data gaps.
