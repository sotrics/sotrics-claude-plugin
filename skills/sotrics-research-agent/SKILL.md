---
name: sotrics-research-agent
description: Runs and steers the Sotrics R&D Agent (Research Automation) - start runs for keywords or product ideas, follow each run's stage, explain why a product was validated or rejected, re-check a run with looser limits, continue past a hold, and record the one decision. Use when the user says R&D agent, research automation, find me products, start a research run, why was this rejected, validate this keyword or product ideas.
---

# Sotrics R&D Agent

Sotrics tool: R&D Agent (`/research-automation`), Product Ideation, Product pipeline. SOP: the Sotrics research plan
(decisions DR-RD-1…14) and the R&D Rules Store.
Question it answers: which keywords turn into a validated product with an offer and landed cost, and why?

## 0. Pick the mode
Connected mode only (`../../shared/connected-mode.md`): runs happen inside Sotrics. Without it, use `sotrics-product-research`
in Files mode instead.

## 1. Intake (ask first, do not guess)
1. Seller account and marketplace (US default).
2. Start from: typed keywords (≤ 10 per call), or Product Ideation with a criteria preset (e.g. sotrics-low-ticket).
3. Criteria type and tolerance: Sotrics Basic / Standard / Low ticket; near-miss tolerance 0-50% (Sotrics rule: strict first, 20% for a near miss).
4. Budget: every run spends provider credit (search page, Keepa, AI). Confirm the count before starting.

## 2. Data and actions
| Step | Tool | Kind |
|---|---|---|
| Set-up, providers, daily limit, thresholds | `get_research_setup` | read - do this first |
| Find ideas | `search_product_ideas` (preset) | spends Keepa tokens: ask |
| Ideas into the pipeline | `add_ideas_to_pipeline` (asins, mode separate / together) | change: ask |
| Start runs | `start_research_run` (keywords, marketplace) | spends credit: ask |
| Runs and their stage | `get_research_runs` (status open / all) | read |
| One run in full | `get_research_run` (runId) | read |
| Why chosen, risks, re-checked numbers | `get_research_run_brief` (runId) | read |
| Project against the criteria | `get_project_criteria` (projectId, preset, tolerance) | read |
| Differentiation brief, offers | `get_differentiation_brief`; reviews `fetch_competitor_reviews` (spends credit) | read / ask |
| Re-judge with other limits | `recheck_research_run` (mode recheck = free; other modes spend) | ask |
| Continue past the concentration gate | `continue_research_run` | spends credit: ask |
| Settings for NEW runs | `update_research_settings` (basicTolerancePct, concentrationAction) | change: ask |
| The decision | `decide_research_run` (approve / reject / hold, note) | change: ask |

## 3. Rules the agent follows (explain them, do not override them)
| Gate | Rule |
|---|---|
| Sharia | Markets against Islamic Sharia law are never researched (hard rule) |
| Basic check | Revenue, reviews, price, size, fees, age limits; nothing passing = rejected before AI is paid |
| Concentration | A market owned by big sellers is rejected (or held) unless a person continues it |
| Reviews / clicks | Top-10 reviews 100,000+ or five with 10,000+, or a POE click share of 30%+ = rejected |
| Offer gate | Margin ≥ 25%, ROI ≥ 150% on landed cost, FBA fee ≤ 25%, standard size (target 30% / 200%) |
| IP | Trademark high risk = rejected, medium = asks |
| Validated | Data complete → winning segment → passing offer → IP check → Final Review approved |
A rejection always carries its category; never present a rejected product as validated. Sponsored-only listings are never counted.

## 4. Output
1. Run table: keyword, stage, status (Running / Needs you / Validated / Rejected), the one-line reason.
2. For a validated run: segment, offer (price, pack, landed cost, margin, ROI), IP status, next step (sourcing → `sotrics-sourcing-automation`).
3. For Needs you: the exact question and the options, with what each costs.
4. For rejected: the category and the number that failed; offer a free `recheck` only if the user wants other limits.

## Dashboard (final output)
Build the result as a dashboard artifact in the Sotrics app look (`../../shared/dashboard-style.md`). KPI cards: runs
running, needs you, validated, rejected, credit used today vs limit. Sections: runs table, validated products with offers,
decisions waiting, rejection reasons, data gaps.
