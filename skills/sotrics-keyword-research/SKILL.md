---
name: sotrics-keyword-research
description: "Builds a relevancy-based Master Keyword List for a product (master list, outliers, residue, excluded), keyword roots, competitor keyword capture and the niche keyword criteria, from Sotrics live data or from downloaded keyword files. Use when the user says keyword research, master keyword list, MKL, keyword roots, reverse ASIN or is this niche big enough."
---

# Sotrics Keyword Research

Sotrics tool: Product Pipeline → Keyword Analysis (`/product-pipeline/<id>?tab=keywords-mkl`, Roots `?tab=keywords-roots`).
SOP: DataDive-parity MKL (verified 19 Oct 2026), keyword criteria (Sotrics rule of 21 Oct 2026), search volume resolver.
Question it answers: which keywords really belong to this product, how big the niche is, and how strong the competitors are on them.

## 0. Pick the mode
Sotrics tools available → Connected mode (`../../shared/connected-mode.md`). Otherwise Files mode
(`../../shared/download-and-wait-protocol.md`). Say which one you use.

## 1. Intake (ask first, do not guess)
1. Marketplace and product. Connected: which research project (`get_product_pipeline`). Files: 5-10 competitor ASINs.
2. The main keyword (★). Needed for the Low ticket checklist; never guess it.
3. Criteria preset: **Standard** or **Low ticket products** (stickers and other cheap items).
4. Brand names and wrong-product words to exclude.

## 2. Data
| Need | Connected mode (tool) | Files mode (report, range) | Required? |
|---|---|---|---|
| Keywords + volume + competitor ranks | `get_keyword_analysis` (projectId) | Reverse-ASIN export per competitor (Helium 10 Cerebro, DataDive, or similar), last 30 days | Yes |
| Project and competitors | `get_research_project` | Competitor list from the user | Yes |
| One keyword over time | `get_keyword_history` | — (needs Sotrics) | No |
| Amazon's own volume | in the analysis (resolver) | SQP (Brand Analytics), latest 4 weeks | No |
| Keyword agent report (intent levels, Never lists, batches) | `get_keyword_agent_plan` (projectId) | — (needs Sotrics) | No |
| Run the keyword agent (AI relevancy by intent → Never lists → batches) | `run_keyword_agent` (projectId) - spends the org's AI credit; show what it changes and wait for a yes | — | No |
| Market search terms and top-3 clicked products | `get_top_search_terms`, `get_search_term_detail` (see `sotrics-brand-analytics`) | Brand Analytics → Top Search Terms | No |

Connected: if the project has no keyword data, a paid DataForSEO run is started in the app (Get keywords, US only); Claude cannot start it.

## 3. Rules
**Search volume.** Sotrics picks one volume per keyword: Amazon SQP exact > Amazon Search Frequency Rank curve > imported
Helium 10 / Cerebro file > DataForSEO. Rows from DataForSEO only are marked **Est.** and decide no bucket, criterion or tag.
Thresholds use the Helium 10 scale (Amazon exact × 0.5). In Files mode, halve SQP volumes before comparing.

**Buckets (MKL).**
| Setting | Default |
|---|---|
| A competitor "ranks" | organic rank ≤ 45 (`topRank`) |
| Relevant (master list) | ≥ 30% of the competitors WITH data rank (`minRelevancyPct`); an explicit min-competitor count wins |
| Outlier | not relevant, volume ≥ 2,000 and some competitor in the top 30 |
| Residue | not relevant, not an outlier |
| Excluded | on the seller's exclude list (exact or `word*`) |

Competitors with no data count as "not ranking"; relevancy is out of those with data. Say how many had none.

**Roots.** Normalize relevant keywords (stop words out, singular, word order kept); a root is a word or 2-4 word run that
repeats in 2+ keywords. Drop a phrase whose keyword set equals a single word's. Rank roots by summed volume.

**Competitor capture.** Share of relevant search volume each competitor ranks for. Strength: 80%+ very strong, 60%+ strong,
40%+ weak, below 40% very weak. A competitor in the top 10 for ≥ 40% of relevant volume = "dominant" (expect a fight).

**Keyword criteria** (tolerance 10% loosens limits only: a minimum goes down, a maximum goes up).
| Preset | Check | Rule |
|---|---|---|
| Standard | Big keywords | ≥ 8 relevant keywords with ≥ 1,000 searches/month |
| Standard | Small keywords | ≥ 100 relevant keywords under 1,000 |
| Standard | Market depth | competitors' average share of relevant keywords they rank for < 50% |
| Standard | Top-keyword depth | same over the 1,000+ keywords < 50% |
| Low ticket | Main keyword volume | 1,000-10,000 searches/month |
| Low ticket | Competing products | < 10,000 for the main keyword |
| Low ticket | Total volume | master list adds up to ≥ 5,000 |
| Low ticket | 2-word main keyword | optional, never fails the list |

No ★ main keyword = the main-keyword rows fail with a note. Each row: pass / within tolerance / fail.

## 4. Output
1. Criteria verdict table with values and the source of each volume.
2. Master Keyword List (keyword, volume, source, relevancy count, competing products, each competitor's organic rank).
3. Outliers (worth a test, not the listing core), residue count, excluded list.
4. Roots table (root, keywords, summed volume) — hand it to `sotrics-launch-plan` and `sotrics-listing-optimization`.
5. Competitor capture table with strength.
6. Data gaps (competitors without data, Est. volumes, missing ★).
Connected: offer `add_tracked_keywords` for the top relevant keywords only after a clear yes.

## Dashboard (final output)
Build the result as a dashboard artifact in the Sotrics app look (`../../shared/dashboard-style.md`). KPI cards: relevant
keywords, total relevant volume, big / small keyword counts, market depth %, criteria passed. Sections: Criteria checklist,
Master Keyword List, Outliers, Roots, Competitor capture, Data gaps.
