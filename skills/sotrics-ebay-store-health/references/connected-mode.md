# Sotrics Connected Mode (Sotrics MCP, live data)

Use this mode when the Sotrics tools are available in Claude (tool names start with the Sotrics connector, e.g. `get_ppc_overview`).
If they are not available, use Files mode (`references/download-and-wait-protocol.md`) or ask the user to connect Sotrics:
Settings → "AI connections (MCP)" in app.sotrics.com, or in Claude Code: `claude mcp add --transport http sotrics https://app.sotrics.com/api/mcp`.

## Rules
1. Start with `list_accounts`. Confirm the seller account and marketplace with the user when there is more than one. Pass `account` on every call.
   An account can sell on several channels, or not on Amazon at all: `list_accounts` shows `amazonSellerConnected` and `otherChannelsConnected`, and `get_connected_channels` gives each channel's state. Read the channel the seller uses (`get_ebay_*`, `get_etsy_*`, `get_walmart_data`, `get_tiktok_shop_data`, `get_shopify_data`, `get_all_channels_summary`); never answer "not connected" just because Amazon is not connected.
2. Dates are `YYYY-MM-DD` in marketplace time; ranges are at most 366 days. Use complete periods (exclude today and the partial week).
3. Read every response's `source`:
   - `live` = real Amazon data. Use it.
   - `demo` = sample account. Say so in the first line of the output; never present it as the seller's numbers.
   - `unavailable` / `notConnected` / "Ads API pending" = no data. Say which part is missing, switch that part to Files mode, and never fill the gap with guesses.
4. Sotrics computes the numbers (verdicts, ranks, forecasts, benchmarks). Use the finished figures from the tools; do not recompute them with a second formula. Only add maths the skill itself defines for Files mode when a tool has no answer.
5. Change tools change data in Sotrics (never on Amazon or eBay listings): `update_alert`, `record_action`, `update_product_costs`, `add_tracked_keywords`, `set_tracked_keywords_active`, `add_negative_keywords`, `set_research_status`, the research tools (`start_research_run`, `decide_research_run`, `recheck_research_run`, `continue_research_run`, `update_research_settings`, `search_product_ideas`, `add_ideas_to_pipeline`, `fetch_competitor_reviews`, `run_keyword_agent`, `run_trademark_check`, `run_patent_check`), the sourcing tools (`add_sourcing_product`, `add_supplier_quote`, `update_supplier_quote`, `start_/pause_/resume_/stop_/search_again_sourcing_automation`), `request_brand_analytics_report`, and `add_ebay_media_photo` / `create_ebay_media_upload_link` (photos into the eBay Media Library). Before calling one: show the exact change, wait for a clear yes. Never call them on your own initiative. Tools that spend provider credit (research runs, ideation, reviews, keyword agent) say so: give the user the count first. They need the person's AI app access to be "change"; a 403 `AI_APP_VIEW_ONLY` means an admin must raise it.
6. Nothing in Sotrics writes to Amazon from Claude. Bids, budgets, negatives in Amazon are changed by the seller (bulk upload or console) unless the skill says otherwise.
7. After the user approves and applies a change, offer `record_action` so it lands in the Action Log (later impact checks read it).
8. Answers are shortened for the model ("N more rows"). If a list is cut, narrow the request (one ASIN, one campaign, shorter range) instead of guessing the rest.

## Mixing modes
Connected and Files mode can be combined: e.g. sales, inventory and SQP from Sotrics, plus the Ads bulk file downloaded by hand while the Ads API is pending. Label every figure with where it came from (Sotrics live / file name).
