# Sotrics Dashboard Style (for the output artifact)

Build every result as one self-contained HTML dashboard artifact that looks like the Sotrics app. If an Artifact "Dashboard" type is listed, create it from that type and apply this style. Otherwise write the HTML by hand. Load the artifact-design skill first. Do not use outside images.

## Look
- Font: Inter (system sans fallback). Numbers in tabular style.
- Page background `#F3F5F9`, cards white `#FFFFFF`, border `#E3E7EE`, radius 12px (cards) and 8px (inputs/badges), soft shadow only.
- Text `#0E1A2F`, muted text `#667085`.
- Primary blue `#1764E8`, blue tint `#E6EFFD` (selected, chips), navy `#123A78`.
- Left sidebar: navy `#0A1830`, text `#C3CEDF`, active item `#123A78` white text, group labels `#7F8DA6`. Brand mark "Sotrics" at the top. Items = the dashboard's sections.
- Status colors (always paired with a text label, never colour alone): good `#0B7A3B` on `#E4F5EB`; warn `#9A5B07` on `#FFF1D6`; bad `#C0292B` on `#FCE9E9`.
- Chart colors in order: `#2A78D6`, `#EB6834`, `#1BAF7A`, `#EDA100`, `#E87BA4`.
- Dark mode: define the same tokens in `:root` and again for the dark color scheme (prefers-color-scheme: dark): background `#0A1120`, card `#111B30`, text `#E8EEF9`, border `#223253`, primary `#4B8DFF`, sidebar `#060D1D`, good `#4CD07F`, warn `#F5BE5A`, bad `#FF8383`.

## Layout
1. Sidebar (collapses to a top bar on phones) with one item per section.
2. Header bar: title, product/account, marketplace, date range, and the snapshot note.
3. KPI card row (4 to 6 cards): label, big value, delta vs target with a status badge.
4. Main sections as cards: charts (simple SVG bars/lines), sortable tables with status badges, and a ranked "Actions" list (priority, action, owner, rule ID, $ impact).
5. Data gaps card at the bottom, listing anything missing and the effect.
Keep it readable at phone width with a 16px gutter and no sideways page scroll.

## Rules
- Only numbers computed from the exported files. No invented values; show "n/a" with a data-gap note.
- Show the rule level ([S] standard, [P] provisional, [I] industry) next to thresholds.
- Every table row action cites the rule ID or threshold used.
- The user can print the page or save it as PDF.
