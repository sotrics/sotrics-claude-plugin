---
name: sotrics-product-research
description: Runs the Sotrics product research checks on a niche (market summary, price segments, brand concentration, opportunity signals, criteria pass/fail incl. the Low ticket checklist, competitor profitability, niche conversion) and gives a go / no-go, from live Sotrics pipeline data or from a Product Opportunity Explorer / Xray export. Use when the user says product research, validate this niche, is this product worth selling, market analysis, check my criteria or low ticket product check.
---

# Sotrics Product Research

Sotrics tool: Product Pipeline → Market Analysis, Competitor Analysis, Segmentation, Niche CVR (`/product-pipeline/<id>?tab=market`). SOP: Sotrics market criteria and market analysis.
Question it answers: is there enough demand, and room for a new seller, in this niche?

## 0. Pick the mode
Sotrics tools available → Connected mode (`../../shared/connected-mode.md`). Otherwise Files mode
(`../../shared/download-and-wait-protocol.md`). Say which one you use.

## 1. Intake (ask first, do not guess)
1. Marketplace and the niche / main search term (or the pipeline project name).
2. Criteria preset: **Default** or **Low ticket products** (stickers, small cheap items). Ask if unsure.
3. Planned price and landed cost if known (for the economics block); otherwise economics stays "not set".
4. Which competitors to leave out (wrong design, bundles, brand giants) before any figure is computed.

## 2. Data
| Need | Connected mode (tool) | Files mode (report) | Required? |
|---|---|---|---|
| Project list, status, IP badges | `get_product_pipeline` (`q` = search text) | — | Connected only |
| Competitors (price, sales, revenue, BSR, reviews, rating, fees), economics, conversion columns | `get_research_project` (`projectId`) | Product Opportunity Explorer niche download (Seller Central → Growth → Product Opportunity Explorer), or a Helium 10 Xray / Jungle Scout export | Yes |
| Price / BSR / reviews over time | `get_competitor_history` (`projectId`, `asin`) | Keepa CSV per ASIN (optional) | Optional |
| Keyword side of Low ticket | `get_keyword_analysis` (`projectId`) | Cerebro / Magnet export | Low ticket only |
| Criteria verdict (pass / fail / incomplete, qualifying competitors, manual checks) | `get_project_criteria` (`projectId`, preset, tolerance) | the tier tables below | Yes |
| Traffic Score per competitor (organic vs sponsored impressions) | `get_traffic_score` (`projectId`) | not available without Sotrics | Optional |
| Automated research runs | see `sotrics-research-agent` | — | Optional |
Market Analysis summary, signals and the criteria verdict have **no MCP tool**: in Connected mode read the competitors from
`get_research_project` and apply section 3, or open the app page `/product-pipeline/<id>?tab=market` (Market Analysis) for Sotrics' own figures.
Sales from a BSR need Sotrics' model: in Files mode use the export's own sales figure and label its source; never estimate one.
Every economics value carries its provenance (user / estimated / calculated / observed): keep the label in the output.

## 3. Rules
**Criteria — Default (mode "any": the first passing tier wins)**
| Tier | Competitors needed | Each must have |
|---|---|---|
| Tier 1 | 3 | monthly revenue > $10,000, reviews < 500, listing age < 365 days |
| Tier 2 | 3 | monthly revenue > $5,000, reviews < 300 |

**Criteria — Low ticket products (mode "all": every tier must pass)**
| Tier | Competitors needed | Each must have |
|---|---|---|
| Demand | 4 | reviews 100–1,000, 300–1,000 units / month, price < $15 |
| Room to enter | 4 (of the top 10) | reviews < 200 |
Manual checks: best sellers 1–50 of the category hold at least 4 products with your design; main keyword 1,000–10,000 searches,
under 10,000 competing products, total volume 5,000+ (2-word main keyword optional). A missing value = "missing", never a pass.

**Opportunity signals** (research signals, not guarantees)
| Signal | Rule |
|---|---|
| New listings are selling | listing < 365 days and sales ≥ the niche median (strong at 3+) |
| Low-review competitors with strong sales | reviews < min(median, 300) and sales ≥ median (strong at 3+) |
| Brand concentration | brand-revenue HHI < 1,500 = low (good); > 2,500 = a few brands dominate (harder) |
| Weak ratings to beat | rating < 4.2 (strong when ≥ 30% of competitors) |
| Wide price range | 5+ prices and (max − min) ÷ average ≥ 0.8 = room for a premium or differentiated version |
Also report top-3 and top-5 revenue share and the low / mid / premium price segments.

**Competitor profitability**: View 1 = revenue − (units × (FBA + referral fee)); it is not net profit. View 2 = contribution
under the scenario % of revenue (Sotrics defaults, editable):
| Scenario | Product | Freight | Ads | Returns | Storage | Other |
|---|---|---|---|---|---|---|
| Optimistic | 15% | 5% | 8% | 2% | 1% | 1% |
| Base | 20% | 7% | 12% | 3% | 2% | 2% |
| Conservative | 25% | 10% | 18% | 5% | 3% | 3% |

**Niche conversion** (from the newest POE fetch, Connected mode only): product CR, competitor CR, keyword CR. A competitor CR built
on Amazon's "bought in past month" figure is a minimum. Category Insights CR is dummy data: never present it as real.

**Go / no-go** **[P] provisional** (no Sotrics rule yet; confirm with the user): Go = criteria pass + at least one strong signal and no
"a few brands dominate"; Check = criteria incomplete or pass with HHI > 2,500; No-go = criteria fail.

## 4. Output
Verdict line, criteria table per tier (qualifying ASINs, missing ones), signals, segments, profitability per competitor, data gaps.
Offer next steps: `sotrics-review-intelligence`, `sotrics-ip-check`, `sotrics-offer-creation`. Moving the project's stage
(e.g. `market_validated`, `rejected`) uses `set_research_status` only after the user's clear yes.

## Dashboard (final output)
Build the result as a dashboard artifact in the Sotrics app look (`../../shared/dashboard-style.md`). KPI cards: niche revenue / month,
average price, average reviews, top-3 share, HHI, criteria result. Sections: criteria tiers, opportunity signals, price segments,
competitor table with profitability views, niche conversion, go / no-go with reasons, data gaps.
