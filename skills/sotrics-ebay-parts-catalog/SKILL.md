---
name: sotrics-ebay-parts-catalog
description: Finds which supplier parts to list on eBay next - supplier catalog profit per part, what followed competitor stores sell, competitor listings for an OE number with their vehicle tables, and which product folders still lack photos in the Media Library. Use when the user says what should I list on eBay, supplier catalog, OE lookup, competitor store, fitment check, car parts to list or media library photos.
---

# Sotrics eBay Parts Catalog

Sotrics tool: eBay → Supplier catalog, Competitors, Bundle finder, Media Library (`/channels/ebay/suppliers`, `/competitors`,
`/bundles`, `/media`). SOP: supplier P&L, OE lookup.
Question it answers: which parts are worth listing, who already sells them, and is everything ready to list (photos, fitment)?

## 0. Pick the mode
This workflow needs Connected mode (`../../shared/connected-mode.md`): the catalog, competitor reads and photo hosting live
in Sotrics. Without it, ask the seller for the supplier price list and work only on the sheet (no competitor or fitment data).

## 1. Intake (ask first, do not guess)
1. Seller account, eBay connection, which supplier (from `get_ebay_suppliers`).
2. Goal: new parts to list / check one OE number / photo gaps / competitor moves.
3. Filters: part type, make, minimum profit or margin, price band.

## 2. Data
| Need | Connected mode (tool) | Notes |
|---|---|---|
| Suppliers with a price list | `get_ebay_suppliers` | id for the next call |
| Supplier parts with profit per part | `get_ebay_supplier_products` (partnerId, filters, sort) | profit worked out on the server with the catalog's saved fee / ad / return rates |
| Followed competitor stores and their changes | `get_ebay_competitor_stores` | new listings, price drops, ended |
| One store's listings | `get_ebay_competitor_items` (storeId) | units / revenue are the seller's own file ESTIMATES: label them so |
| Competitor listings carrying one OE number | `get_ebay_oe_lookup` (oe) | uses the daily eBay allowance; only listings that carry the number count |
| One listing's vehicle table and part numbers | `get_ebay_listing_fitment` (itemId, vehicles, verify) | one live read per call; never returns the other seller's price, text or photos |
| Photo folders per OE number | `get_ebay_media_library` | 5 photos expected per product |
| eBay allowance left | `get_ebay_api_limits` | check before many lookups |

## 3. Rules
| Check | Rule |
|---|---|
| Worth listing | Profit per kept sale positive at the target margin; a part with no cost ("no price") is never free |
| Returns | Return / refund rates "not set" = profit is before returns: say so |
| Proof a competitor sells it | Only a listing that carries the OE / Partslink number; never guess from a title |
| Fitment | A table read as incomplete is never called complete; prefer the competitor with the most vehicles |
| Photos | Folder with fewer than 5 photos = warning; none = cannot list; expired photos must be uploaded again |
| Other sellers' data | Use it to recognise a part and copy the vehicle table through Sotrics; never copy their title, description, photos or price |

## 4. Changes (only after a clear yes)
- `add_ebay_media_photo` (folder = OE number, one public https picture or a small base64 picture) or
  `create_ebay_media_upload_link` (for files the user made) put photos into the Media Library. Show folder and position first.
- Listings are created and published only in Sotrics (eBay → Products → Add listing, or a Bulk listing file), approved by
  a person. Claude never publishes on eBay.

## 5. Output
1. Shortlist of parts to list: part, OE / Partslink, cost, suggested price, profit and margin, competitors found, photos ready.
2. Competitor watch: new listings and price drops in followed stores, and what it means for the seller's parts.
3. Readiness per shortlisted part: photos (x / 5), fitment source listing, missing item specifics.
4. Next steps: upload photos, build the bulk file, then approve in Sotrics.

## Dashboard (final output)
Build the result as a dashboard artifact in the Sotrics app look (`../../shared/dashboard-style.md`). KPI cards: parts in
catalog, parts with positive profit, parts already sold by competitors, folders missing photos. Sections: shortlist table,
competitor changes, readiness checklist, data gaps (estimates, rates not set, allowance used).
