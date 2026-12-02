---
name: sotrics-external-traffic
description: Shows which outside sites send traffic to an Amazon listing or brand (deal and coupon sites, social, YouTube, influencers, blogs, other retailers), how dependent it is on deals or one source, BSR spikes linked to outside links, and Google demand, from the last Sotrics lookup or from SmartScout / Glimpse / Amazon Attribution files. Use when the user says external traffic, where does this competitor get outside traffic, deal site dependence, influencer traffic, Google demand for this brand or traffic outside Amazon.
---

# Sotrics External Traffic Intelligence

Sotrics tool: External traffic (`/external-traffic`, also Product Pipeline → External Traffic tab). SOP: method in Sotrics, versioned assumptions `XT-2026-10-22`. Every figure is an estimate.
Question it answers: how much of this listing's demand comes from outside Amazon, from where, and how lasting is it?

## 0. Pick the mode
Sotrics tools available → Connected mode (`../../shared/connected-mode.md`). Otherwise Files mode
(`../../shared/download-and-wait-protocol.md`). Say which one you use.

## 1. Intake (ask first, do not guess)
1. Marketplace and the ASIN or the brand (own or competitor).
2. Main keyword (for the Google demand panel).
3. Goal: judge a competitor's sales quality, or plan our own outside traffic.

## 2. Data
| Need | Connected mode (tool) | Files mode (report) | Required? |
|---|---|---|---|
| Visits / month (low-mid-high), % of total traffic, referring pages with type, visits, confidence, first / last seen, 12-month timeline with BSR spikes, cross-check, Google demand | `get_external_traffic` (`asin` or `brand`) | SmartScout "Link Traffic" CSV (source domain + visits or share) | Yes |
| Google demand outside Amazon | in `get_external_traffic` | Glimpse "Download data" file (Google Trends add-on) | Optional |
| Real outside traffic of OWN listings | — | Amazon Attribution report CSV (Ads console → Attribution) | Optional, own ASINs only |
| BSR history for spikes | `get_competitor_history` (pipeline competitor) | Keepa CSV (BSR, 12 months) | Optional |
`get_external_traffic` only reads stored lookups; it never buys data. A new lookup (paid, research.edit, not on demo accounts, capped
per day) is the **Lookup** button on `/external-traffic`; weekly tracking is the **Track** button. No stored lookup = say so and
offer the app button or Files mode. Visit estimates (page visitors × click-out rate) **need Sotrics**: in Files mode use only the
visits or shares in the file and say the rest is not available without Sotrics.

## 3. Rules
**Source types**: deals, coupons and cashback, social, YouTube / video, influencer storefronts, blogs and reviews (content), email,
other retailers, other. Merge duplicates by host.

**Flags** (Sotrics decision rules; same in Files mode)
| Flag | Rule | Meaning |
|---|---|---|
| One source drives most traffic | top source ≥ 50% of external visits | losing that link loses most outside traffic |
| Depends on deals and coupons | deal + coupon + cashback ≥ 40% | stops when the discount ends; sales without lasting rank |
| Mostly brand-building sources | social + video + influencer + content ≥ 50% | usually lasts longer than discount traffic |
| Well spread across sources | 8+ sources and the top one < 25% | low dependence |
| No external traffic found | no sources | demand is Amazon search / ads |

**% of total** = external visits ÷ (external visits + Amazon search sessions). The cross-check shows "unexplained demand"
(BSR units − search units, never below 0) next to the external estimate; never add the two, never call it measured.

**BSR spikes**: a day with BSR ≥ 40% better than the trailing 14-day median. Linked to a referring page first seen within ±3 days
(likely external), else to a rank move of 5+ positions (search or ads), else "unexplained".

**Confidence**: high = sized and calibrated; medium = sized from page traffic or views; low = rough fallback. Show low-confidence
rows grey. Verify an important source by opening it in the browser before acting on it.

## 4. Output
Visits range and share, top sources table, flags, timeline with spikes, Google demand trend, what it means for the goal
(e.g. a competitor's rank bought with deal traffic is fragile), data gaps. Logging a decision uses `record_action` after a clear yes.

## Dashboard (final output)
Build the result as a dashboard artifact in the Sotrics app look (`../../shared/dashboard-style.md`). KPI cards: external visits /
month (low-mid-high), % of total traffic, top source and its share, deal + coupon share, sources found, Google demand trend.
Sections: sources table, category split, flags, 12-month timeline with BSR spikes, Google demand, data gaps.
