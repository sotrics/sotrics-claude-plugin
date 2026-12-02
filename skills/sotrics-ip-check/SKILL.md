---
name: sotrics-ip-check
description: Screens a product idea for US trademark and patent risk (brand name ideas, listing keywords, product phrases) against USPTO trademark and patent records, with class relation, the everyday-word rule and estimated patent expiry, from the Sotrics Trademark / Patent Check or by searching the public USPTO sites in the browser. Not legal advice. Use when the user says trademark check, patent check, can I use this brand name, is this keyword trademarked, IP risk or is this product patented.
---

# Sotrics Trademark Check and Patent Check

Sotrics tool: Product Pipeline → Trademark Check / Patent Check (`/product-pipeline/<id>?tab=trademark|patent`). SOP: Sotrics IP-check rules. Sources: USPTO trademark search (tmsearch.uspto.gov) and USPTO Patent Public
Search (ppubs.uspto.gov), both free and public. Question it answers: could this name, keyword or product design get me into trouble?
**Always say: "A screening aid, not legal advice. Confirm with a trademark or patent attorney before you file or launch."**

## 0. Pick the mode
Sotrics tools available → Connected mode (`../../shared/connected-mode.md`). Otherwise Files mode
(`../../shared/download-and-wait-protocol.md`). Say which one you use.
Connected mode: `get_product_pipeline` shows each project's trademark and patent risk badge and check date. There is **no MCP tool**
to run a check or read every mark: the person runs it on the tab above (research.edit, 12 runs / min) and shares the result.
Files mode: Claude searches tmsearch.uspto.gov and ppubs.uspto.gov in the user's browser (read only, one search at a time,
at most 5 tabs) or the user pastes the results. Google Patents may be opened by the user for reading; never call its API.

## 1. Intake (ask first, do not guess)
1. Brand name ideas (up to 5) and the main listing keywords / competitor terms to check.
2. Product phrase for patents (2–4 words, e.g. "taco holder") and the classes you sell in (Nice class, e.g. 21 housewares,
   24 textiles, 28 toys). Ask if unsure; suggest from the product type.
3. Include dead (abandoned / cancelled) marks? Default no.

## 2. Data
| Need | Connected mode | Files mode | Required? |
|---|---|---|---|
| Risk badges per project | `get_product_pipeline` (`ipSummary`) | — | Optional |
| Marks found, classes, owner, status, verdict per term | App tab `?tab=trademark` | tmsearch.uspto.gov: wordmark search per term, live marks, note classes + owner | Yes |
| Patents (design / utility / application), dates, CPC | App tab `?tab=patent` | ppubs.uspto.gov: title search for the phrase | Yes |
| Competitor brands in the niche | `get_research_project` (competitor brands) | Xray / pipeline export | For the everyday-word rule |
| Saved trademark and patent checks of a project | `get_ip_checks` (projectId) | — | Optional |
| Run a new check (USPTO, free, saved on the project) | `run_trademark_check` (terms, classes), `run_patent_check` (≤ 5 phrases) - changes Sotrics data: ask first | the manual searches above | Optional |

## 3. Rules
**Class relation**: same class = same; related = classes USPTO often treats as related (sold together, same buyers, e.g. 21 with 8 / 11 /
20, 25 with 18 / 24 / 14) and retail services (class 35) next to goods; anything else = other.

**Trademark verdicts — brand name idea**
| Risk | When |
|---|---|
| High | a live mark in your class is the same or sounds the same → pick another name |
| Check (medium) | very close to a live mark in a related class, or close in your class → ask an attorney or change the spelling |
| Low | similar marks only in other classes, or only dead marks are close |
| Looks clear | no live mark in your classes is the same, sounds the same or contains the name |

**Trademark verdicts — keyword**
| Risk | When |
|---|---|
| High | contains a live mark in your class (e.g. a brand in "brand cup dupe") → keep it out of title, bullets, backend; PPC competitor targeting only |
| Check | contains a live mark in a related class → avoid in listing text |
| Low | the registered word is an **everyday word** (fine to describe the product, never as your brand), or marks only in other classes |
Everyday-word rule: a common English word counts as a brand only when it is a multi-word mark, the owner trades under it in your
class, or a competitor brand in this niche uses it.

**Patent verdicts and expiry**
| Risk | When | What to do |
|---|---|---|
| High | active utility patent strongly matching the product | read claim 1: if your product has every part, change the design or get an attorney's opinion |
| Check | active design patent or published application matching | design = the LOOK only: compare drawings, make yours clearly different |
| Low | only expired patents, or weak title matches | expired designs are free to use; skim the list |
| Clear | nothing matches | — |
Estimated expiry: design = 15 years from grant (14 if filed before 2015-05-13); utility = 20 years from filing. Applications have none.
Expiry is an estimate (fees, extensions, terminal disclaimers change it).

## 4. Output
Per term: risk, verdict, top marks (wordmark, serial, classes, owner, live / dead, class relation). Patents: counts by kind and status,
top matches with number, title, owner, estimated expiry, link. Overall risk = the worst one. End with the disclaimer above.
Moving the project to `rejected` uses `set_research_status` only after a clear yes.

## Dashboard (final output)
Build the result as a dashboard artifact in the Sotrics app look (`../../shared/dashboard-style.md`). KPI cards: trademark risk, patent
risk, terms checked, live marks in your class, active utility patents, active design patents. Sections: term verdicts, marks table,
patent table, keywords to keep out of the listing, disclaimer, data gaps.
