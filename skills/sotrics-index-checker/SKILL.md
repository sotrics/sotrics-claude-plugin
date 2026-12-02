---
name: sotrics-index-checker
description: "Checks whether an ASIN is indexed (discoverable) on Amazon for each exact keyword and gives Indexed / Not indexed / Unknown with the evidence and the fix, from Sotrics evidence or from manual ASIN-scoped searches. Use when the user says index check, am I indexed, keyword indexing, not indexed for or lost indexing."
---

# Sotrics Keyword Index Checker

Sotrics tool: Keyword Index Checker (`/index-checker`, Brand management). SOP: Index Checker verdict rules.
Question it answers: can shoppers find this ASIN when they search this exact keyword? Indexing, not rank: a product can be
indexed and sit on page 9.

## 0. Pick the mode
Sotrics tools available → Connected mode (`../../shared/connected-mode.md`). Otherwise Files mode
(`../../shared/download-and-wait-protocol.md`). Say which one you use.
There is no MCP tool for Index Checker runs: Connected mode reads the free evidence below; the paid ASIN-scoped search
and monitoring run in the app (`/index-checker`). Ask the user to run it there or do the manual search (Files mode).

## 1. Intake (ask first, do not guess)
1. Marketplace, ASIN (child; note if it has variations).
2. Keywords to check, exact as shoppers type them (main keywords first; manual searches are slow).
3. Is the listing active and in stock? (Inactive listings prove nothing.)

## 2. Data
| Need | Connected mode (tool) | Files mode (report, range) | Required? |
|---|---|---|---|
| SQP impressions for the exact query | `get_search_query_performance` | SQP (Brand Analytics), last 3 weeks | No |
| Product on a stored search page | `get_rank_tracker` | Rank Collector / rank tool export, last 7 days | No |
| Organic rank in keyword data | `get_keyword_analysis` (project) | Reverse-ASIN export (Cerebro / DataDive), last 30 days | No |
| ASIN-scoped search | app `/index-checker` result | Manual search in the user's browser (below) | For a "Not indexed" verdict |
| Listing status | `get_products` | Seller Central → Manage inventory | Yes |

## 3. Verdict rules
Evidence is fresh only for: SQP 21 days · rank page 7 days · keyword data 30 days. Older evidence is ignored.
| Status | Only when |
|---|---|
| **INDEXED** | any fresh positive: organic rank in keyword data, product on a checked search page, ASIN-scoped search returns it; SQP impressions decide only when no organic evidence exists (ads can show for words the listing is not indexed for) |
| **NOT INDEXED** | the search "`<ASIN> <keyword>`" does NOT return the product, Amazon did not rewrite the query ("did you mean" / "showing results for"), AND the control search "`<ASIN>`" alone DOES return it |
| **UNKNOWN** | everything else, with the reason |

Unknown reasons: not found in checked results (missing from a rank page is never "not indexed"), query rewritten, shown
only as a sponsored result, control search failed or not run, search failed, not checked. Same day: proof of indexing beats a miss.
**Lost indexing:** a first miss after INDEXED is re-checked with a fresh search (at least 30 minutes later) before it is
reported as LOST. Sotrics raises an in-app alert INDEX_LOST.

**Manual ASIN-scoped search (Files mode).** In the user's signed-in browser, on the marketplace's Amazon site:
1. Search the ASIN alone. Product shown? If not, stop: Unknown (control failed).
2. Search `<ASIN> <keyword>`. Note a rewrite banner (= Unknown), a sponsored-only result (= Unknown), the product found
   (= Indexed) or not found (= Not indexed). Read only; never click ads.

## 4. Fixes
| Result | Fix |
|---|---|
| Not indexed | find the word Amazon does not match; add it (or its exact form) to title, bullets or backend terms; check backend ≤ 249 bytes and no repeats; re-check once the edit is live |
| Lost indexing | check recent listing edits (`get_action_log`), suppressed words, attribute changes; restore, then re-check |
| Unknown | get the missing evidence (manual search, or run the app check) before changing anything |
| Indexed, poor rank | not an indexing issue → `sotrics-rank-tracking` / `sotrics-ppc-optimization` |

Connected: after the seller applies a fix, offer `record_action` (clear yes first).

## 5. Output
Table: keyword, status, reason, evidence source and date, fix. Summary: indexed / not indexed / unknown counts.
Data gaps: keywords with no fresh evidence.

## Dashboard (final output)
Build the result as a dashboard artifact in the Sotrics app look (`../../shared/dashboard-style.md`). KPI cards: keywords
checked, indexed, not indexed, unknown, lost. Sections: Keyword status table with evidence, Fix list, Unknown reasons,
Data gaps.
