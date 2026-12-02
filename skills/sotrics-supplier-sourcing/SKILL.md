---
name: sotrics-supplier-sourcing
description: Runs the Sotrics supplier sourcing tracker (SRC-01) for one product - landed cost per quote (EXW/FOB and DDP), margin and ROI, supplier score out of 100, failed checks, a top-3 shortlist and the follow-up message for missing details - from quotes the seller pastes plus Sotrics price and fee data. Use when the user says compare supplier quotes, supplier tracker, landed cost per supplier, which supplier should I pick, shortlist suppliers or sourcing.
---

# Sotrics Supplier Sourcing

Sotrics tool: Supplier tracker (`/supply-chain/supplier-tracker`). SOP: Library SRC-01 (Sotrics "SotricsOS Sourcing Suppliers
Tracker" sheet). Question it answers: which suppliers are worth a sample, and what to ask each one next.

## 0. Pick the mode
Sotrics tools available → Connected mode (`../../shared/connected-mode.md`). Otherwise Files mode
(`../../shared/download-and-wait-protocol.md`). Say which one you use.
There is **no MCP tool for the tracker's quotes**: quotes come from the seller (pasted sheet rows, Alibaba chats, a CSV) in
both modes. Connected mode adds the selling price and Amazon fees from Sotrics. Saving quotes, statuses and "Add to
Suppliers" happen on the app page `/supply-chain/supplier-tracker`.

## 1. Intake (ask first, do not guess)
1. Product, marketplace, target selling price. Linked Product Pipeline project, if any.
2. Amazon fees per unit (FBA + referral) or let Connected mode read them.
3. Clearance / broker fee per shipment (the sheet uses $125; confirm) and the tariff % / HTS code if known.
4. The quotes: supplier, MOQ, unit cost EXW and/or FOB, add-ons, pieces per carton, carton size and weight, freight
   quote (and whether it starts at EXW or FOB), DDP quote, lead time, years on Alibaba, communication 1-5, can customize,
   sample ordered / sample quality 1-5.

## 2. Data
| Need | Connected mode (tool) | Files mode | Required? |
|---|---|---|---|
| Quotes | Seller pastes / attaches | Seller pastes / attaches | Yes |
| Price and Amazon fees | `get_research_project` (pipeline product) or `get_products` + `get_pricing` (live product) | Seller types them, or the FBA revenue calculator figure | Yes for margin / ROI |
| Existing suppliers and POs | `get_purchase_orders` | Seller's list | No |

Typed values win over values read from Sotrics. Fee schedules are not rebuilt here: no fee figure = margin / ROI shown as missing.

## 3. Rules (SRC-01)
| Item | Rule |
|---|---|
| Cartons | ceil(MOQ ÷ pieces per carton) |
| Landed (EXW / FOB) | (EXW, or FOB when the freight quote starts at the port) + add-ons, × (1 + tariff %), + (freight + clearance fee) ÷ MOQ |
| Landed (DDP) | DDP unit price + add-ons, or unit + add-ons + (DDP quote + clearance) ÷ MOQ |
| Profit / margin / ROI | profit = price − Amazon fees − landed; margin = profit ÷ price; ROI = profit ÷ landed |
| Target unit cost | 1/5 to 1/7 of the selling price; above 20% of price → "negotiate" |
| FBA carton (SRC-01-R5) | no side over 63.5 cm (25 in), no more than 22.7 kg (50 lb); over → ask for a new carton |
| Score /100 | cost / ROI 40, sample quality 15, communication 15, customization 10, years on Alibaba 10 (10+ years = full), FBA-ready carton 10; an unknown factor counts half |
| Failed checks (bad) | carton over FBA limits, loses money at this price, sample quality ≤ 2 |
| Warnings | unit cost > 20% of price, cannot customize, communication ≤ 2 |
| Shortlist | best 3 by score among complete quotes with no failed check |

Quick Quote is complete only with: unit cost at MOQ, MOQ, pieces per carton, carton size, carton weight, HS/HTS code,
tariff %, and a DDP quote or freight estimate.

## 4. Stages and next step (SRC-01)
| Stage | Next step |
|---|---|
| Phase 1 Quick Quote | collect 10-15 quotes; send each the follow-up asking for its missing details |
| Ready to shortlist | move the top 3 to Phase 2 |
| Phase 2 partnership | negotiate, send the Purchase Review, order refundable samples from the best 3 |
| Samples | score each sample 1-5 on arrival; best sample with a good landed cost wins |
| Supplier chosen | record the purchase order; add the supplier to Suppliers |
| Every quote loses money | negotiate, change the pack or price, or reject the product (SRC-01 step 6) |

Statuses: Contacted → Quoted → Shortlisted → Sample ordered → Sample approved → Selected (one per product) / Rejected.

## 5. Output
Quote table (supplier, basis, landed EXW/FOB, landed DDP, margin, ROI, score, flags, missing, rank, next step), the
shortlist, one follow-up message per incomplete quote (polite, lists only the missing items), and a CSV the seller can
paste into the tracker page.

## Dashboard (final output)
Build the result as a dashboard artifact in the Sotrics app look (`../../shared/dashboard-style.md`). KPI cards: quotes
collected, complete quotes, best landed cost, best ROI, stage. Sections: Quote comparison table, Score breakdown per
supplier, Shortlist (top 3), Flags and missing details, Follow-up messages, Assumptions (price, fees, clearance, tariff), Data gaps.
