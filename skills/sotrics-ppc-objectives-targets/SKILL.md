---
name: sotrics-ppc-objectives-targets
description: Classifies each PPC campaign's objective (Ranking, Market Share, Defensive, Conquesting, Conversion, Discovery), sets its ACoS target and ceiling from the approved Sotrics benchmark register with the CM2 margin guard, and diagnoses the gap, in Connected mode (Sotrics MCP) or Files mode (downloaded Ads bulk file). Use when the user says set campaign objectives, ACoS targets per campaign, PPC benchmarks, objectives and targets, why is this campaign off target or gap diagnosis.
---

# Sotrics PPC Objectives & Targets

Sotrics tool: PPC benchmarks (`/ppc-benchmarks`), PPC management → Objectives & targets, PPC overview → Performance against benchmarks.
SOP: PPC benchmark register v1, approved 2026-10-16. Stage thresholds are **[P] provisional**.
Question it answers: what is each campaign for, what ACoS may it run at, and what is the first thing broken.

## 0. Pick the mode
Sotrics tools available → Connected mode (`../../shared/connected-mode.md`). Otherwise Files mode
(`../../shared/download-and-wait-protocol.md`). If the Ads API is pending, campaign numbers come from the bulk file while
CM2 %, sales, SQP and rank still come from Sotrics. Say which mode each part uses.

## 1. Intake (ask first, do not guess)
1. Account, marketplace, products in scope; brand terms and own ASINs.
2. CM2 % per product (net revenue − COGS − Amazon fees, before ads = break-even ACoS). Missing → "margin unknown" gap.
3. Product stage (Launch / Scale) and product type (Non-, Semi-, Subjective).
4. Any account, product or campaign overrides of the register.

## 2. Data
| Need | Connected mode (tool) | Files mode (report, range) | Required? |
|---|---|---|---|
| Register, statuses, objective suggestions, diagnosis | `get_ppc_benchmarks` | rules below | yes |
| Campaigns, budget, spend, sales, objective | `get_ppc_campaigns`, `get_ppc_overview` | Ads bulk file, 30 days | yes |
| CM2 %, prices, AOV | `get_product_health_checkup`, `get_profit_and_loss` | Business Report + cost sheet | yes |
| Search volume of targeted keywords | `get_search_query_performance`, `get_rank_tracker` | SQP report | for Ranking / MS |
| Impression / click share | `get_search_query_performance` | SQP report | optional |

## 3. Objective classification
1. **Name token first (high confidence):** Rank, MS, Def, Conq, Conv, Disc in the campaign name (Sotrics naming convention). Two different tokens = ambiguous.
2. **Otherwise the waterfall (low confidence, user confirms):** Defensive (brand term or own ASIN) → Conquesting (only ASIN
   targets that are not ours; could be complementary) → Discovery (only auto / broad / phrase / category) → Ranking (exact,
   ≤3 keywords, top keyword ≥500 searches/month) → Conversion (exact, all keywords <500) → Market Share (2+ match types on a root >1,000).
3. A suggestion is never applied without a yes. Setting an objective never changes a bid. Provider-only ("Est.") volumes count as unknown.

SV tags: VHSV >10,000 · HSV 500-10,000 · MSV 300-500 · LSV 100-300 · VLSV <100 searches/month.

## 4. Register v1 per objective
| Objective | Target ACoS | Ceiling | Margin guard | WAS ceiling | Min clicks 7d | Min orders 7d | TOS click share min | Sponsored rank | Budget use min | Max spend share | Budget step |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Ranking | 50% | 80% | Scale stage only | tracked | 15 | daily sales target | 30% | top 5 | 80% | 55% | +20-30% |
| Market Share | 25% | 50% | Scale stage only | tracked | 15 | daily sales target | 30% | top 10 | 80% | 20% | +20-30% |
| Defensive | 10% | 15% | always | 10% | 10 | 7 | 30% | top 5 | 100% | 5% | +10-20% |
| Conquesting | 15% | 25% | always | 10% | 15 | — | — | — | 70% | 5% | +20-30% |
| Conversion | 15% | 25% | always | 10% | 15 | — | — | — | 70% | 5% | +20-30% |
| Discovery | 15% | 30% | always | 40% (warn 30%) | 15 | 7 | — | — | 70% | 20% | +20-30% |

**Resolving one campaign:** campaign override > product override > register. Then the **margin guard last**: where it
applies, ceiling = the lower of ceiling and CM2 %; target never above the ceiling. Launch Ranking / Market Share may sit above CM2 %.
ACoS targets are ceilings, never spending goals. Target CPA = target ACoS × AOV; target CPC = revenue per click × target ACoS (decision support, not a bid). Max bid step 15%.

**Stages [P]:** launch period 60 days; P1 while organic share < 40%; Scale when organic share > 50%; 10 orders in the window to judge.

## 5. Status and gap
- Lower-is-better (ACoS, WAS %): ≤ target on target · ≤ ceiling watch · above ceiling off target.
- Higher-is-better (TOS %, budget use, CTR, CVR): ≥ target on target · within 20% short watch · else off target.
- $ gaps: ACoS gap = spend − sales × ceiling; WAS gap = WAS − spend × WAS ceiling (never negative).
- **Diagnosis order, stop at the first "no"** (never cut bids for high ACoS before these): traffic (clicks < min → raise bids
  15-25%, check budget) → waste (WAS > ceiling → negatives first) → visibility (SQP impression share < 3%) → clicks (SQP click
  share < 3% or CTR under target → placements, image, price, reviews) → conversion (CVR under target → placement bleed, then
  listing) → cost (ACoS > ceiling → bid toward RPC × target, one step) → scale (budget use under min → objective's budget step) → on track.
  Name every check skipped for missing data.

## 6. Output
Objective table (campaign, suggested objective, basis, confidence, confirmed?), target / ceiling with the resolution trail,
status per metric, $ gap, diagnosis step and action, data gaps. Connected: changing objectives or the register happens on
`/ppc-benchmarks` (no MCP change tool for it); after the seller changes it, offer `record_action`.

## Dashboard (final output)
Build the result as a dashboard artifact in the Sotrics app look (`../../shared/dashboard-style.md`). KPI cards: campaigns
classified, unconfirmed suggestions, off target, total ACoS $ gap, WAS $ gap, margin unknown. Sections: Objective table,
Register in use (with overrides), By objective roll-up, Diagnosis per campaign, Data gaps.
