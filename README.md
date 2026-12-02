# Sotrics for Claude

A library of 48 guided workflows (skills) for Amazon, eBay and Etsy sellers and agencies: PPC audit and optimization,
keyword research and rank tracking, listing audit and optimization, product research, supplier sourcing, P&L review,
inventory and restock planning, cash flow, returns, reimbursements and brand audits.

Start with `sotrics-menu` (say "Sotrics" or "show workflows") to see what is available.

## Two ways to run every skill

- **Connected mode**: live data from your Sotrics account through the Sotrics connector (`https://app.sotrics.com/api/mcp`,
  OAuth sign-in, registered by this plugin's `.mcp.json`). Needs a Sotrics account (https://sotrics.com) with your seller account connected.
- **Files mode**: no Sotrics account or API access needed. Claude helps you download the reports from Seller Central or the
  Ads console, waits for them to build, and runs the same analysis on the files you provide.

Both modes finish with a dashboard in the Sotrics look.

## Install

In Claude, open **Plugins**, find **Sotrics** in the directory and select **Add**. Claude Code users can also run
`/plugin install sotrics --marketplace sotrics/sotrics-claude-plugin`.

## What it does with your data

- The skills never change anything on Amazon, eBay or Etsy.
- In Connected mode, anything that would change data in your Sotrics account (notes, tracked keywords, costs, negative keywords)
  is shown to you first and happens only after you say yes.
- Your Sotrics password and your Amazon keys are never shared with Claude. Sign-in uses OAuth.
- Privacy policy: https://app.sotrics.com/legal/privacy

## External services

Besides the Sotrics connector, one skill contacts an outside service: `sotrics-ip-check` searches the public USPTO trademark
(tmsearch.uspto.gov) and patent (USPTO Patent Public Search) databases for the product terms you give it. No account data is sent.
In Files mode, reports are downloaded from your own Seller Central, Ads console or marketplace seller hub in your browser.

## Skills

PPC and advertising, keywords and listings, product research and sourcing, finance and inventory, brand and company, and
marketplace-specific workflows (eBay, Etsy, all channels). Each skill's `SKILL.md` describes what it asks for and what it delivers.

## Support

hello@sotrics.com · https://app.sotrics.com/docs/ai

## License

MIT. See `LICENSE`.
