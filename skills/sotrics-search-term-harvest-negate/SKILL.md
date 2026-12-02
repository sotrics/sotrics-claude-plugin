---
name: sotrics-search-term-harvest-negate
description: Reviews PPC search terms in Connected mode (Sotrics MCP) or Files mode (downloaded Search Term Report) and delivers harvest-to-exact winners, negative candidates with the wasted-spend verdict, a Never keyword list and a root analysis, as a checklist and bulk file. Use when the user says harvest search terms, find negative keywords, wasted spend cleanup, Never keyword list, search term roots or negate search terms.
---

# Sotrics Search Term Harvest & Negate

Sotrics tool: Search terms (`/search-terms`, incl. Roots view) and PPC management → Never list (`/ppc-management`).
SOP: PPC benchmarks register v1 (approved 2026-10-16) wasted-spend rules, Negatives / Never list /
root analysis, SotricsOS strategy presets for harvesting.
Question it answers: which search terms should become exact keywords, which should be negated, and which words never belong.

## 0. Pick the mode
Sotrics tools available → Connected mode (`../../shared/connected-mode.md`). Otherwise Files mode
(`../../shared/download-and-wait-protocol.md`). If `get_search_terms` says the Ads API is pending, the search-term part uses
Files mode while negatives already saved, the Never list and SQP still come from Sotrics. Say which mode each part uses.

## 1. Intake (ask first, do not guess)
1. Account, marketplace, product (parent ASIN) in scope. One product at a time.
2. Brand terms and the main keywords of Ranking / Market Share campaigns (these are **protected**: never negated).
3. Campaign objectives (run `sotrics-ppc-objectives-targets` first if unknown) and the target ACoS per objective.
4. Average order value or price (for target CPA = target ACoS × AOV) and expected CVR (ad group CVR, else product PPC CVR).
5. Real WAS click threshold: default 10 (editable). Date range: 30 days (exclude the last 7 days of SP clicks as immature).

## 2. Data
| Need | Connected mode (tool) | Files mode (report, range) | Required? |
|---|---|---|---|
| Search terms: clicks, spend, orders, sales | `get_search_terms` | SP Search Term Report, 30 days | yes |
| Verdicts, WAS, Real WAS, negative candidates | `get_ppc_benchmarks` (`clicks` = threshold) | computed by the rules below | yes |
| Negatives already in place, Never list | `get_negative_keywords` | Bulk file (negative keyword rows) | yes |
| Campaign objective per campaign | `get_ppc_campaigns`, `get_ppc_benchmarks` | Bulk file + campaign names | yes |
| Brand and competitor brands | user + `get_competitors` | user | yes |
| Harvest suggestions (500+ searches with orders, or 3+ discovery orders; budget and bid) | `get_keyword_harvest` | rules below on the Search Term Report | yes |

## 3. Rules
**Wasted spend (register v1)**
| Measure | Definition |
|---|---|
| WAS | spend on terms with 1+ click and 0 orders |
| Real WAS | WAS from terms with clicks ≥ threshold (default 10) |
| Product WAS limit | Non-subjective 10% · Semi-subjective 10-15% · Subjective 15-20% (target-ceiling) |
| Campaign WAS ceiling | Defensive, Conquesting, Conversion 10% · Discovery 40% (warn at 30%) · Ranking, Market Share tracked, no limit |

**Verdict ladder per term (first that applies)**
1. Already negated in this campaign → *Already negated* (never suggested again).
2. 1+ order → *Converting*. 0 clicks → *No clicks*.
3. Most clicks inside the attribution window (7 days SP, 14 days SB/SD) or clicks under the threshold → *Too early*.
4. Clicks ≥ about 3 ÷ expected CVR (95% confidence) **or** spend ≥ 2 × target CPA → *Negative candidate*; if it is a brand
   term or a Ranking / Market Share main keyword → *Protected* (fix placements or listing instead).
5. Spend ≥ 1 × target CPA, no order → *Review*. Otherwise → *Threshold qualified* (state how many clicks would decide it).

**Harvest to exact**
- SotricsOS rule: **2+ orders at ACoS ≤ 30%** in 30 days → new exact keyword + negative exact in the source campaign (weekly).
- Proven converter: 2+ orders and ACoS below the product's target. The PPC management page also flags 3+ orders "Harvest as exact".
- Skip a term already targeted as exact for this product, or one being negated this round.

**Negative match (Amazon behaviour)**
- Negative exact blocks the query and its plural/singular, same word order. Negative phrase blocks any query containing the words in order.
- A negative works only in its own campaign / ad group: status per term = exact / phrase / mixed / partial (some campaigns only).
- Drop duplicates: same negative already there, or an existing phrase negative already covers the new exact.

**Never keyword list**: words or competitor ASINs that never fit the product (other sizes, materials, competitor brands).
Scope = one parent ASIN or all products ("*"). Each campaign is switched on for it; the plan lists only the negatives a campaign still lacks.

**Root analysis**: 1-, 2- and 3-word roots repeating across terms, plural = singular, stop words skipped for single words.
A term counts toward every root it contains, so **root rows overlap and must not be added up**. A root with high zero-order
spend across many terms is a phrase-negative or Never-list candidate (never a protected root).

## 4. Output
1. Summary: WAS %, Real WAS %, $ wasted, vs product and campaign limits.
2. Harvest list: term, source campaign, orders, ACoS, target campaign, suggested match, negative exact in source.
3. Negative list: term, campaign(s), negative exact / phrase, verdict, clicks, spend, reason.
4. Never list additions (scope) and roots table. Data gaps.
5. Bulk-upload file (bulk-file safety rules in `sotrics-ppc-optimization` section 7): Create rows for harvested keywords and negatives only.
6. Connected: after a clear yes, `add_negative_keywords` saves them in Sotrics (status pending, nothing is sent to Amazon);
   after the seller uploads, offer `record_action`.

## Dashboard (final output)
Build the result as a dashboard artifact in the Sotrics app look (`../../shared/dashboard-style.md`). KPI cards: spend, WAS %,
Real WAS %, $ wasted, terms to harvest, negative candidates. Sections: Harvest list, Negative candidates (with verdict),
Protected terms with no-sale evidence, Never list, Roots, Bulk-upload file, Data gaps.
