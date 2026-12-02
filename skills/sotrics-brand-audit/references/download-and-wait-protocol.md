# Sotrics Download and Wait Protocol (shared by all non-API workflows)

Non-API users do not connect SP-API or the Ads API. Claude gets the Amazon reports **through the user's own signed-in browser (Claude in Chrome)**, waits for Amazon to build them, reads them, and builds the output. Amazon builds reports on request, so they are **not instant**.

## Expected wait
| File | Wait |
|---|---|
| Ads bulk file (campaigns) | up to ~30 minutes |
| SP Search Term Report, other Ads reports | at least ~15 minutes |
| Business Report, inventory, LTSF, SQP (Brand Analytics) | a few minutes; allow 15 |

## Step 1: Confirm the request list
State marketplace, date range and the exact files needed (the workflow lists them). Get a yes before requesting. A wrong date range means redoing the wait.
Standard ranges unless the workflow says otherwise: last **4 complete weeks** (exclude the partial week) for weekly work; 30 days for optimization; 60 to 90 days for audits.

## Step 2: Open Amazon in the user's browser
1. Use Claude in Chrome. Start by checking the user's open tabs; work in a new tab. **Never open more than 5 tabs**; work one report at a time otherwise.
2. The user must already be signed in to **Seller Central** and the **Amazon Ads console** in Chrome. If a sign-in or two-step prompt appears, stop and ask the user to complete it. **Never type or store a password or code.**
3. Only read and request reports. Never change campaigns, prices or settings in the browser. Uploads happen only when the user does them.

Where each report lives (menu names can change; use the closest match):
| File | Location |
|---|---|
| Ads bulk file | Ads console > Bulk operations (Sponsored Products), create and download a spreadsheet for the date range |
| SP Search Term Report | Ads console > Measurement and reporting > Sponsored ads reports > Create report > Search term |
| Placement report | Same place, report type Placement |
| Business Report by child ASIN | Seller Central > Reports > Business Reports > Detail Page Sales and Traffic by Child Item |
| SQP | Seller Central > Brand Analytics > Search Query Performance |
| Inventory / LTSF | Seller Central > Inventory > Inventory reports (and FBA storage fees / aged inventory) |
Request all needed reports before waiting, slowest first (bulk file), so the waits run in parallel.

## Step 3: Check every 5 minutes
Set a **5-minute timer**. Each time it fires:
1. Reload the reports page.
2. Check each requested report: Ready / Still processing / Failed.
3. Download every Ready file. Name it `<type>_<marketplace>_<from>_<to>`.
4. Tell the user: "Ready: X, Y. Waiting: Z. Next check in 5 minutes." Restart the timer for any file still waiting.
5. If a report Failed, request it again with a narrower date range.
Escalate: still processing after 45 minutes (bulk) or 30 minutes (others) means re-request once; after a second failure, tell the user to check the Ads console directly.
Do not start analysis until every **required** file is in. Optional files can be skipped and logged as a data gap.

## Step 4: Get the files into the analysis
Chrome saves downloads to the user's Downloads folder. Read them from the connected computer folder if one is linked. If the folder is not reachable, ask the user to attach the downloaded files to the chat. Work on copies; never edit the originals.

## Step 5: Validate before analysing
Date range and marketplace match; required tabs and columns exist; row count is not zero; currency is consistent. If any check fails, say what is wrong and re-request. Never analyse a partial or wrong file.

## Step 6: Build the dashboard
Always finish by building the dashboard artifact in the Sotrics app look. Follow `references/dashboard-style.md` and the workflow's "Dashboard" section. The dashboard shows numbers computed from the files only, and carries a note: "Snapshot from files dated <range>, no live connection."

## If the browser is not available
Give the user the exact report list above to download by hand, keep the same 5-minute reminder loop, and continue at Step 4.
