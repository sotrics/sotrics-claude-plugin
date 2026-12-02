---
name: sotrics-rank-tracking
description: "Reviews organic and sponsored keyword rank movement for a product (page-1 and top-10 counts, dominance, drops, wins) and says what to do about each move, from Sotrics Rank tracker data or from manual rank files. Use when the user says rank tracking, keyword ranks, why did my rank drop, rank report or am I on page 1."
---

# Sotrics Rank Tracking

Sotrics tool: Rank tracker (`/rank-tracker`), Sotrics Rank Collector extension. SOP: Rank tracker rules,
built-in rank alerts (Smart alerts).
Question it answers: where does the product rank for its keywords, what moved, and why.

## 0. Pick the mode
Sotrics tools available → Connected mode (`../../shared/connected-mode.md`). Otherwise Files mode
(`../../shared/download-and-wait-protocol.md`). Say which one you use.

## 1. Intake (ask first, do not guess)
1. Marketplace and ASIN (child, or parent = best position of any child).
2. Period: last 7 days vs the 7 before by default; ask if a launch or a change date matters.
3. Keywords: the tracked list (Connected) or 10-30 main keywords with volume (Files).

## 2. Data
| Need | Connected mode (tool) | Files mode (report, range) | Required? |
|---|---|---|---|
| Daily organic + sponsored rank | `get_rank_tracker` | Rank Collector / rank tool export, or manual checks, 14+ days | Yes |
| Rank alerts | `get_alerts` (category RANK) | — | No |
| Search volume / share | `get_search_query_performance` | SQP (Brand Analytics), 4 weeks | No |
| Causes: stock, price, competitors, changes | `get_inventory`, `get_pricing`, `get_competitor_changes`, `get_action_log` | Inventory report, Business Report, user's change notes | No |
| Sponsored spend on the keyword | `get_search_terms` (Ads API pending → Files) | SP Search Term Report, same range | No |

## 3. Rules
**Bands** (organic position): 1-3 top 3 · 4-10 top 10 · 11-20 top 20 · 21-48 page 1 · 49+ page 2+ · not found.
Page 1 = positions 1-48 (approximate; Amazon shows ~48 results a page).

**KPIs** (latest checked day vs yesterday and vs a week ago): tracked, checked, page-1 count, top-10 count, average organic
rank, keywords with a sponsored position, improved vs declined.
**Dominance:** top 5 / top 10 / page 1 as a count and % of keywords, and their search volume as % of tracked volume.

**Drops and alerts.**
| Event | Rule | Built-in alert |
|---|---|---|
| Rank drop | worse by more than 5 positions day over day (yesterday known) | Organic rank drop, High, 24 h cooldown |
| Off page 1 | was page 1, now beyond 48 or not found | same drop rule |
| Left the top 10 | organic rank now above 10 | High, 72 h cooldown |

Was already past page 1 and now not found = not alert-worthy. Missing check days are gaps, never "not ranking".

**What to do** (average organic rank of main keywords, same rule as `sotrics-listing-audit`):
| Average rank | Meaning | Action |
|---|---|---|
| > 20 | indexing / relevance problem | run `sotrics-index-checker`, then `sotrics-listing-optimization` |
| 10-20 | needs a push | ranking campaigns (`sotrics-ppc-optimization`, objective Ranking) |
| < 10 | fine | defend; watch competitors |

**Drop diagnosis order:** stockout or low stock → price / Buy Box lost → listing change (title, main image) → competitor
change (price cut, deal, new listing) → ad change on that keyword → reviews / rating. Report what followed, never "caused".

## 4. Output
1. KPI strip and dominance.
2. Movers table: keyword, volume, rank 7 days ago → now, change, band, sponsored rank.
3. Drops with the likely cause from the diagnosis order and the evidence.
4. Wins (entered top 10 / page 1).
5. Action list per keyword. Connected: offer `add_tracked_keywords` / `set_tracked_keywords_active` and `record_action` only after a clear yes.
6. Data gaps (days not checked, keywords without volume).

## Dashboard (final output)
Build the result as a dashboard artifact in the Sotrics app look (`../../shared/dashboard-style.md`). KPI cards: page-1
keywords, top-10 keywords, average organic rank (with change), improved / declined. Sections: Rank heatmap by day (band
colours), Dominance, Movers, Drops and causes, Actions, Data gaps.
