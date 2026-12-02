---
name: sotrics-sourcing-automation
description: Runs the Sotrics sourcing flow for an approved product - Supplier Tracker product and quotes with landed cost, margin, ROI and score, freight for cartons, and the Alibaba sourcing automation (start, pause, resume, stop, search again) up to 3 suppliers that pass 25% margin and 150% ROI. Use when the user says source this product, find suppliers, supplier quotes, landed cost per supplier, start sourcing automation or which supplier should I pick.
---

# Sotrics Sourcing Automation

Sotrics tool: Supply chain → Supplier tracker and Sourcing automation (`/supply-chain/supplier-tracker`,
`/supply-chain/sourcing-automation`). SOP: Library SRC-01, sourcing gate.
Question it answers: which suppliers can make this product at a cost that passes the gate, and what is the next message?

## 0. Pick the mode
Connected mode (`../../shared/connected-mode.md`) for the tracker and automation. Without it, use `sotrics-supplier-sourcing`
on the seller's own quote sheet.

## 1. Intake (ask first, do not guess)
1. Seller account and the product (pipeline project or R&D Agent run that was validated).
2. Differentiation level: 2 (better offer, quote 300 units) or 3 (design, quote 1,000). Level 1 is never sourced.
3. Gate: margin floor 25% and ROI floor 150% (can be raised, never lowered); target 35% / 200%.
4. Mode: draft only (default: Sotrics drafts, a person sends) or approval (each message approved, then sent).

## 2. Data and actions
| Step | Tool | Kind |
|---|---|---|
| Products being sourced | `get_supplier_tracker` | read |
| One product with every quote and Sotrics' maths | `get_supplier_quotes` (productId) | read |
| Create a tracker product (linked to the project) | `add_sourcing_product` | change: ask |
| Add / update a quote, move its status | `add_supplier_quote`, `update_supplier_quote` | change: ask |
| Freight for cartons (Freightos) | `quote_freight_cartons` (projectId, origin, destination, cartons, size, kg) | read, stores nothing |
| Automation overview and one product | `get_sourcing_automation`, `get_sourcing_product` | read |
| Start / pause / resume / stop / search again | `start_sourcing_automation` (productId, waveSize, gate), `pause_…`, `resume_…`, `stop_…`, `search_again_…` | change: ask |

## 3. Rules
| Rule | Detail |
|---|---|
| Landed cost | EXW (or FOB) + add-ons, × (1 + tariff), + (freight + clearance) ÷ MOQ; DDP = delivered price + add-ons |
| Gate met | 3 suppliers pass with REAL freight; a pass on estimated freight or tariff is provisional and does not count |
| Waves | Suppliers contacted in waves; a finished wave below the gate asks the owner before the next one |
| Never by itself | No payment talk, deposits, sample orders, terms or Phase 2 price pushback without your approval |
| Alibaba | Only Trade Assurance + Verified suppliers; a verification page pauses the account, never bypassed |
| Score | /100: cost / ROI 40, sample 15, communication 15, customization 10, years 10, FBA carton 10; unknown counts half |
| Selection | Moving a quote to SELECTED or SAMPLE_ORDERED hands the chat to a person |
Sotrics computes landed cost, margin, ROI and score; use them, never a second formula.

## 4. Output
1. Gate status: suppliers passing (real / provisional) vs 3 needed.
2. Quote table: supplier, MOQ, route (EXW / FOB / DDP), landed cost, margin, ROI, score, failed checks, status.
3. Shortlist (best 3 complete quotes with no failed check) and the next message per supplier.
4. Approvals waiting for the owner and what each one decides.
5. Next steps: samples, freight quote, purchase order (reminders only; Sotrics never pays).

## Dashboard (final output)
Build the result as a dashboard artifact in the Sotrics app look (`../../shared/dashboard-style.md`). KPI cards: suppliers
contacted, quoted, passing the gate, best landed cost, best ROI. Sections: quote table, shortlist, gate progress, approvals
waiting, freight options, data gaps (provisional freight, estimated tariff).
