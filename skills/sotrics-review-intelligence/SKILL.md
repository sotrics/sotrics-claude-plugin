---
name: sotrics-review-intelligence
description: Turns what buyers say about a product (Amazon review topics, category benchmark, trends, return reasons, imported reviews) into a buyer profile, likes, complaints, category gaps and improvement ideas, from live Sotrics data or from a review export. Use when the user says review analysis, voice of customer, what do buyers complain about, review intelligence, VOC report or how can I improve this product.
---

# Sotrics Review Intelligence

Sotrics tool: Review intelligence (`/review-intelligence`) and Product Pipeline → Review analysis tab. SOP: Sotrics review analysis. No AI decides a number: groups come from stars, themes from word lists.
Question it answers: what do buyers love, hate and wish for, and where is this product worse than its category?

## 0. Pick the mode
Sotrics tools available → Connected mode (`../../shared/connected-mode.md`). Otherwise Files mode
(`../../shared/download-and-wait-protocol.md`). Say which one you use.

## 1. Intake (ask first, do not guess)
1. Marketplace and the child ASIN (own product, or a competitor in a pipeline project).
2. Up to 4 competitor ASINs to compare (optional).
3. Goal: product change (next version), listing change, or both.

## 2. Data
| Need | Connected mode (tool) | Files mode (report) | Required? |
|---|---|---|---|
| Topics (positive / negative, % of reviews, star impact, subtopics, snippets), category benchmark (all + top 25%), 6-month trends, return topics, customer profile, gap findings, latest AI report | `get_review_intelligence` (`product`, `compare`, `marketplace`) | — (Amazon Customer Feedback API: needs Sotrics) | Connected only |
| Imported reviews of pipeline competitors | `get_research_project` (competitor list) + app tab `/product-pipeline/<id>?tab=reviews` | Any review CSV / Excel (rating, title, text, date; no reviewer names) | Files mode |
| Return reasons of own ASIN | `get_returns` | FBA customer returns report (Seller Central → Reports → Fulfillment) | Optional |
| Review analysis of a pipeline project (themes, phrases, requests, ideas) | `get_review_analysis` (projectId); missing reviews: `fetch_competitor_reviews` (spends credit, ask first) | Review CSV import | Optional |
Customer Feedback covers US, UK, DE, FR, IT, ES, JP only and needs the Selling Partner Insights or Brand Analytics role. "Too few
reviews" or a 403 part = say so; never fill it. Refreshing the data is done in the app (no MCP tool). In Files mode the category
benchmark, star impact and trends are **not available without Sotrics**: say so and work from the reviews only.

## 3. Rules
**Review groups (Files and Connected)**: 1–2★ critical, 3★ neutral, 4–5★ positive. Themes are keyword lists; quotes are real
sentences copied as written. Analyse the newest 20,000 reviews at most. Remove reviewer names before anything is stored or shown.

**Gap findings** (Connected mode reads them finished; Files mode can only do the review-based ones)
| Finding | Rule |
|---|---|
| Worse than category | negative topic share ≥ 3 points above the category and ≥ 1.25× it |
| Costs you stars | star-rating impact ≤ −0.05 stars |
| Top sellers win here | category top-25% positive topic ≥ 5 points above yours (or missing for you) |
| Strength to show | positive topic ≥ 3 points above the category → put it in the listing |
| Complaint rising / falling | negative topic moved ≥ 4 points across the 6-month trend (3+ points of data) |
| One variation drives it | one child ASIN has ≥ max(3, 2×) the mentions of the least affected one |
| Market-wide complaint | competitors average ≥ 5% on a complaint and you are ≥ 3 points below → our edge to show |
| Competitor strength | a competitor's positive topic ≥ 8% and ≥ 5 points above yours |
| Category return reason | a category return topic that matches one of your complaints |
Each finding says where to act: product, listing, or check.

**Customer profile**: who, when, where, what for, why bought, wishes; split 1–3★ vs 4–5★ buyers.

**Ideas**: one per high finding, stated as product change or listing change, each citing its numbers. The AI report (if present)
only explains; it never adds numbers. A new AI report runs in the app with the organization's own AI key.

## 4. Output
Top 5 complaints and top 5 likes with share and a real quote each, the gap table sorted by severity, profile, idea list split
product / listing, data gaps. After the user agrees on a change, offer `record_action` (Action Log) with their yes.

## Dashboard (final output)
Build the result as a dashboard artifact in the Sotrics app look (`../../shared/dashboard-style.md`). KPI cards: reviews analysed,
average rating, critical %, top complaint, top like, biggest category gap. Sections: topic table (ours vs category vs top 25%),
gap findings, 6-month complaint trend, customer profile, competitor comparison matrix, improvement ideas, data gaps.
