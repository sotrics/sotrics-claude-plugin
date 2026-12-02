---
name: sotrics-image-creation
description: Builds a Sotrics listing image set brief, prompts and compliance check (no API). Use when the user says create listing images, image brief, infographic prompts, or main image.
---

# Sotrics Image Creation (non-API SOP)

## 0. Pick the mode
This workflow needs no data tool. If the Sotrics tools are available (Connected mode, `../../shared/connected-mode.md`),
read product facts with `get_products` and buyer topics, complaints and wishes with `get_review_intelligence` instead of
asking for pasted reviews. Otherwise use Files mode (`../../shared/download-and-wait-protocol.md`) and the inputs below.
Say which one you use.

Before requesting any file, read `../../shared/download-and-wait-protocol.md` and follow it exactly (request all files, 5-minute check loop, validate before analysing). Ask the intake questions before doing anything else. Never invent data; log gaps.



Goal: a full listing image set brief and prompts from the product's real customer and competitor data, with a compliance check.

## 1. Intake
Product and ASIN, marketplace, brand kit (colours, fonts, logo), product photos (upload), target keyword, top 3-5 competitor ASINs.

## 2. Inputs (no API needed)
- Reviews: product and competitors (copy or export; ask the user to paste or attach)
- Listing text and keywords (from the listing audit)
- Competitor main images and image stacks

## 3. Brief
1. Customer avatars (who buys, why).
2. Complaint list from competitor reviews, buyer questions, table-stakes features.
3. Competitor shelf gaps: what no one shows.
Each image must answer a real buyer question or objection.

## 4. Default set (9 images)
1 main + 6 infographics + 2 lifestyle.
- **Main:** pure white background, product ~85% of frame, no text, props or badges.
- **Infographics:** one message each - key benefit, size/dimensions, how it works, comparison/why us, what's included, trust/social proof.
- **Lifestyle:** product in use with the avatar.
Optional: A+ module outline and a 5-beat video script (hook, problem, solution, proof, call to action).

## 5. Per-image prompt
For each slot output: slot, angle, buyer question answered, on-image text (short), layout, background, style from brand kit, and the generation prompt. Keep claims factual and from the listing.

## 6. Compliance (hard rules)
Dimensions at least 1000px on the long side (2000px recommended), square-ish 1:1; main image white (RGB 255,255,255) with no text; no prohibited claims; no competitor logos; faces and trademarks only if cleared.

## 7. Output
Table of the 9 slots with prompts, a checklist per generated image (pass/fail), and notes on what to regenerate. The user generates the images in their image tool of choice and sends them back for the compliance check.

## Dashboard (final output)
Build the result as a dashboard artifact in the Sotrics app look (../../shared/dashboard-style.md). Contents: Sections: Customer avatars, Complaint list, Competitor gaps, 9-slot image plan cards (slot, angle, buyer question, on-image text, prompt), Compliance checklist per image (pass/fail), Regenerate list.
