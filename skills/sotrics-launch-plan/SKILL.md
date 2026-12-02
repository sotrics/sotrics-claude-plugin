---
name: sotrics-launch-plan
description: "Plans a product launch: normalizes the keyword list into groups, sets relevance and SV tags, suggests an objective per keyword, orders roots into batches, turns each batch into launch campaigns with names and budgets, and sizes the launch PPC budget, from Sotrics data or keyword files. Use when the user says launch plan, launch campaigns, keyword batches, keyword normalization, launch budget or how do I launch this product."
---

# Sotrics Launch Plan

Sotrics tool: Product Pipeline → Keyword Normalization + Batches (`/product-pipeline/<id>?tab=keywords-normalize`,
`?tab=keywords-batches`), Launch Preparation tab, Cash Flow Management, Campaign builder (`/campaign-builder`).
SOP: launch normalization (LST-02-R14, any-order rule), SV tags (PPC benchmarks register v1), batches.
Question it answers: which keywords to attack first, with which campaigns, and what the launch costs in ads.

## 0. Pick the mode
Sotrics tools available → Connected mode (`../../shared/connected-mode.md`). Otherwise Files mode
(`../../shared/download-and-wait-protocol.md`). Say which one you use.
No MCP tool returns the batch plan: read finished batches on the Batches tab; the plan below is rebuilt from the rules.

## 1. Intake (ask first, do not guess)
1. Research project (`get_product_pipeline`) or product + marketplace. Building campaigns needs status **Approved**.
2. Product profile: product words, attributes, category, own brand, competitor brands.
3. Main keyword, product code (default = initials of the main keyword, never the brand), advertised SKU.
4. Match-type targets per product (ask before building any campaign).
5. Launch days and daily PPC budget, or let the batch budgets size it.

## 2. Data
| Need | Connected mode (tool) | Files mode (report, range) | Required? |
|---|---|---|---|
| Keywords, volume (+ reliability), roots, launch keywords | `get_keyword_analysis` | Keyword file from `sotrics-keyword-research` | Yes |
| Project, price, costs, cash-flow plan, launch / PPC budget | `get_research_project` | User's price, landed cost, fees | Yes |
| SV tags and objective targets | `get_ppc_benchmarks` | the tables below | Yes |
| Approve the product | `set_research_status` (clear yes first) | — | For campaigns |
| Launch keywords, normalized groups, batches and the campaign plan Sotrics built | `get_launch_plan` (projectId) | — (built by the rules below) | Yes |

## 3. Rules
**Normalization.** Group keywords that ask for the same thing: same meaningful words in any order, ignoring case,
plurals, filler words (for, with, the), spelling variants (gray/grey) and joined/apart words. Any extra meaningful word
keeps a keyword apart. Group volume = SUM of members; deduplicated volume = unavailable. Original keywords never change.

**Relevance** (rule-based, against the product profile; volume never decides): hyper · very · relevant · semi · irrelevant.
Irrelevant keywords are not launched. The seller confirms every suggestion.

**SV tags:** VHSV > 10,000 · HSV 500-10,000 · MSV 300-500 · LSV 100-300 · VLSV < 100. Est. (provider-only) volumes get no tag.

**Suggested objective:**
| Relevance | High (VHSV/HSV) | Medium (MSV) | Low (LSV/VLSV) |
|---|---|---|---|
| Hyper | Ranking (VHSV: ask Ranking or Market Share) | Ranking | Conversion (or Ranking) |
| Very | Ranking or Market Share (VHSV: ask) | Conversion (or Ranking) | Conversion |
| Relevant / Semi | Discovery (or Market Share) | Discovery | Discovery |

Own brand → Defensive; competitor brand → Conquesting; no volume → Discovery (relevant/semi) else Conversion.

**Batches:** one batch per root, in the seller's attack order; each has a name, root, objective and start (now, or in
1, 2, 3, 4, 6, 8 weeks). Flag keywords whose words contain or are contained in a keyword of another batch.
| SV tag | Keywords per campaign | Default daily budget |
|---|---|---|
| VHSV | 1 (isolated) | $50 |
| HSV | 1 (isolated) | $30 |
| MSV | 3 (halo) | $25 |
| LSV | 5 (halo) | $20 |
| VLSV | up to 10 (halo) | $20 |

No campaign under $15/day. Name: `{code}-SP-{kw}-{sv}-{match}-{obj}-{bs}-{sku}`. Bids stay empty until Amazon bid
recommendations exist (the seller uses the console's suggested bid).

**Launch stage** (provisional working model, from PPC benchmarks): 60-day launch, organic share 40% / 50% — **[P]**, tell the user.

**Launch budget.** Launch PPC spend = daily PPC budget × launch days. Connected: read the finished launch plan, scenarios,
break-even and cash need from `get_research_project` (Cash Flow Management). Files mode: give the PPC total and the sum of
batch budgets only; the cash-flow simulation and break-even need Sotrics.

## 4. Output
1. Normalized groups (primary, members, summed volume, relevance, SV tag, suggested objective).
2. Batch plan: order, root, objective, start date, campaigns (name, keywords, match, daily budget), overlap flags.
3. Launch budget: daily total per batch window and launch PPC total.
4. Campaign rows for an Amazon bulksheet (Create rows) or the Campaign builder link `/campaign-builder?project=<id>&batch=<id>`. Nothing is sent to Amazon.
5. Open questions (VHSV Ranking vs Market Share, unconfirmed relevance) and data gaps.

## Dashboard (final output)
Build the result as a dashboard artifact in the Sotrics app look (`../../shared/dashboard-style.md`). KPI cards: keyword
groups, launch keywords, batches, campaigns, daily budget at peak, launch PPC total. Sections: Batch timeline, Campaign
table, Normalized groups, Overlap flags, Budget, Open questions, Data gaps.
