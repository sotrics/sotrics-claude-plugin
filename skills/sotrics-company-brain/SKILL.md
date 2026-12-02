---
name: sotrics-company-brain
description: Answers company questions from the seller's Sotrics company brain (written rules, decisions, owners, suppliers, policies) and reviews what the AI agent team learned and which work orders wait for approval, always citing the note. Use when the user says company brain, what is our policy, who owns this, what did the AI team learn, work orders waiting or weekly team review.
---

# Sotrics Company Brain

Sotrics tool: Company brain (`/brain`), AI agent team (`/agent-team`), Work orders (`/work-orders`).
SOP: librarian rule (DR-BRAIN-1): company questions start at the context page and cite the note path.
Question it answers: what has the company decided, and what has the AI team done and learned since?

## 0. Pick the mode
Connected mode only (`../../shared/connected-mode.md`). Without it, ask the user to paste the note; never answer company
rules from memory.

## 1. Intake (ask first, do not guess)
1. Seller account.
2. Question: a rule / policy / owner / supplier fact, or a review of the team's learnings and work orders.
3. For a review: since when (default last 7 days).

## 2. Data
| Need | Connected mode (tool) |
|---|---|
| Context page and folder map - read FIRST | `get_brain_context` |
| Find notes by words in the path | `search_brain` (query) |
| One note in full | `get_brain_note` (path) |
| What the AI team saved (lessons, tests, brand profiles) | `get_agent_learnings` (since, limit) |
| Work orders and their state | `get_work_orders` |
| Decisions logged | `get_action_log` |

## 3. Rules
| Rule | Detail |
|---|---|
| Cite | Every company fact names the note path it came from |
| Missing | "The brain does not hold it" - never fill a rule from general knowledge |
| Fact vs proposal | Keep the note's labels: Fact, Inference, Proposal; a Proposal is not a decision |
| Live numbers | Sales, stock, profit come from the data tools, not the brain |
| Learnings | A lesson says what FOLLOWED a change, never that it caused it; outcomes are judged by the owner |
| Work orders | Planned orders wait for your approval in Sotrics; Claude never approves them |
| Owner-only notes | Never fetched or shown |
Nothing in Claude writes to the brain; new rules are proposed for the owner to file.

## 4. Output
1. Answer with the note path(s) cited, or "not in the brain" with where it should live.
2. For a review: learnings grouped by department (works / failed / notes / tests), work orders waiting / failed / done,
   decisions logged.
3. Proposals: rules worth adding to the brain (text + the folder it belongs in), for the owner to approve.

## Dashboard (final output)
Build the result as a dashboard artifact in the Sotrics app look (`../../shared/dashboard-style.md`). KPI cards: notes read,
learnings this period, work orders waiting, failed. Sections: answer with citations, learnings by department, work order
table, proposed rules, data gaps.
