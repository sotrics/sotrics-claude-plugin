---
name: sotrics-reimbursements
description: Finds money Amazon owes back for FBA (units lost or damaged in a fulfillment center, refunds where the item never came back, removal orders with missing units), checks the claim windows and writes fact-only case texts, from the Sotrics Recovery Center or exported Seller Central reports. Use when the user says reimbursements, FBA reimbursement audit, lost inventory, damaged inventory, refunded not returned or money Amazon owes me.
---

# Sotrics Reimbursements

Sotrics tool: Recovery Center (sections Returns, Inventory, Removals, Cases).
SOP: Sotrics smart-alert and Autopilot rules; claim windows versioned in Sotrics (`US-2025-10-15`).
Question it answers: which units has Amazon not paid for yet, by when must we file, and what do we write?
Words: always "reimbursements" (money back from Amazon), never "reinvestment".

## 0. Pick the mode
No MCP tool returns claim candidates. Connected mode = open the Recovery Center in the Sotrics app (it runs the checks every 6 hours and
"Check now"), plus `get_expenses` / `get_returns` for reimbursements already paid (the shared Connected Mode guide).
Otherwise, or to audit by hand, Files mode (the shared report files protocol). Say which one you use.

## 1. Intake (ask first, do not guess)
1. Marketplace (windows are verified for **US only**; elsewhere every item is "Needs review" with no deadline).
2. Period: last 180 days by default (the longest window is 135 days).
3. Landed (manufacturing) cost per SKU, used to value lost / damaged units.
4. Cases already filed (case IDs) so they are not filed twice.

## 2. Data
| Need | Connected mode | Files mode (Seller Central report, range) | Required? |
|---|---|---|---|
| Claim candidates, statuses, case texts | Recovery Center page | built from the files below | Yes |
| Reimbursements already paid | `get_expenses`, `get_returns` (reimbursements block) | Reports → Fulfillment → Reimbursements | Yes |
| Lost (reason M), found (F), damaged (E) adjustments | Recovery Center, Inventory section | Inventory Ledger, Detailed view | Yes |
| Refunds per order | Recovery Center, Returns section | Payments → Date Range Report (transaction view) | Yes |
| Returns received | `get_returns` | Fulfillment → Customer returns | Yes |
| Removal orders and shipments | Recovery Center, Removals section | Removal Order Detail + Removal Shipment Detail | Yes |
| Unit cost | in Sotrics product costs | seller's cost sheet | For value |

## 3. Checks (US windows, days from the event)
| Claim | Evidence it is owed | Wait | Last day | Counted from |
|---|---|---|---|---|
| Lost in fulfillment center | Ledger "misplaced" (M) units not found (F) within 45 days and not reimbursed | 30 | 60 | loss date |
| Damaged in fulfillment center | Ledger damaged (E) units not reimbursed | 14 | 60 | damage date |
| Refunded, item not returned | FBA SKU refunded, no return received, not reimbursed | 45 | 105 | refund date |
| Removal order shortage | Completed Return removal: requested − shipped − cancelled − disposed > 0 | 15 | 135 | removal order date |
- The waits exist because Amazon reimburses most warehouse losses itself: never flag before the wait ends.
- Each reimbursement is used once (oldest first), so one payment never covers two claims.
- Value: lost / damaged = unit cost (Amazon pays manufacturing cost); refunds = the refunded amount. Values are estimates.
- Window closed → "Window closed", list but do not file. Already compensated → "Already compensated".

## 4. Statuses
Potential → Ready to file → Submitted → Approved / Partly approved / Rejected → Paid & reconciled. Also Dismissed (reason
required) and Already compensated. **Paid** is set only when a reimbursement row matches (case ID, order ID, or FNSKU
approved after filing), never by a person. Estimates are never added to "Paid & reconciled".

## 5. Case text (Amazon has no API to open cases)
Facts only, ready to paste in Seller Central: subject naming units and FNSKU / order / removal ID; the SKU, FNSKU, ASIN;
event date and reference; evidence lines (label: value, source report); the policy asked for (FBA lost and damaged
inventory / customer returns / removal order reimbursement). No buyer names, addresses or messages. The seller files it and
gives back the case ID (6-15 digits); then status = Submitted. Never file for the seller.

## 6. Output
1. Claims table: type, SKU / FNSKU / order, units owed, estimated value, earliest date, deadline, status, evidence.
2. "File this week" list sorted by deadline (7 days or less first). 3. One case text per Ready claim.
4. After filing, the seller enters the case ID in the Cases section of the Recovery Center (that writes the Action Log). Data gaps (missing
   costs, missing reports).

## Dashboard (final output)
Build the result as a dashboard artifact in the Sotrics app look (the shared dashboard style guide). KPI cards: ready to
file (count, estimated value), deadlines in 7 days, submitted, paid & reconciled (actual money only), window closed.
Sections: claims by category (returns, inventory, removals), deadline list, case texts with copy buttons, data gaps.
Estimates in grey, paid amounts in full colour.
