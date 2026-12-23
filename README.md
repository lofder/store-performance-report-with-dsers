# Store Performance Report for Dropshipping with DSers — Sales, Profit & Orders

Store performance report for your dropshipping store with DSers: sales, supplier cost, profit, and margin by product, orders stuck or failed, parcels in trouble, and supplier price rises, plus traffic, conversion, and ad spend from your other tools or your own numbers, and what to fix first.

If you dropship with DSers, ask Claude how your store did this week or this month. Claude reads your orders, supplier costs, parcels, and supplier changes from your DSers account, adds the numbers DSers does not have, and gives you one report:

- **Sales and profit**: orders, revenue, supplier cost, gross profit, margin, and average order value for the period, from live DSers orders.
- **Products and countries**: the products that made the most profit and every product that lost money, with the countries your orders went to.
- **Orders that need you**: orders waiting to be placed, failed orders, and orders waiting for supplier payment.
- **Delivery**: parcels with exceptions or flagged for attention.
- **Suppliers**: price rises, stock-outs, and products no longer available on suppliers you sell from.
- **Traffic, ads, and net profit**: sessions, conversion rate, ad spend, ROAS, refunds, and payment fees from another tool you have connected to Claude, or from numbers you paste or a report you upload. DSers does not have these, so Claude never guesses them.
- **What to fix first**, ordered by how much money each problem costs.

Every number in the report says where it came from. The report only reads: before Claude changes anything in DSers or in your store, it shows what will change and waits for you to agree in the chat.

This plugin is not an official DSers release: the official DSers listing in the Claude directory is the [DSers connector](https://claude.ai/directory/dsers). It connects to [DSers MCP](#dsers-mcp), the official MCP server from DSers, and one reference file of its skill comes from the [DSers plugin](https://github.com/dsers/claude-dsers-plugin), used under its MIT license.

## What's included

- **DSers MCP**: a connection to `https://ai.dsers.com/mcp`, the same server as the [DSers connector in the Claude directory](https://claude.ai/directory/dsers). You sign in to DSers with OAuth.
- **Skill**:

| Skill | What it helps with |
| --- | --- |
| store-performance | A store performance report for a period: sales, profit, and margin by product and country, orders and parcels that need attention, supplier changes, traffic and ad numbers from your other tools or your own, and what to fix first |

## Try it

- "How did my store do in the last 30 days?"
- "Which products lost money this month?"
- "Weekly store report. Ad spend was $640 on Meta and $210 on TikTok, and I had 5,300 sessions."
- "Why did my profit drop compared with last month?"
- "Here is my Shopify sales export. Add supplier costs from DSers and show profit by product."

## Install

**Claude (web, desktop, and Cowork)**: once the plugin is listed in the Claude directory, open Customize → Plugins, search for Store Performance Report, and add it. Then connect DSers from the plugin's Connectors tab and sign in to DSers. On Team and Enterprise plans, an owner may need to add the plugin for the organization first.

**Claude Code**: run `/plugin install store-performance-report-with-dsers --marketplace lofder/store-performance-report-with-dsers`.

On Claude Code versions before 2.1.275, run `/plugin marketplace add lofder/store-performance-report-with-dsers` first, then `/plugin install store-performance-report-with-dsers@store-performance-report-with-dsers`.

Then run `/mcp`, select the DSers server, and sign in to DSers in the browser window that opens.

You never paste a password or API key into Claude. Check the connection with a read-only request:

> Show my DSers plan and list my connected stores. Do not make any changes.

## Requirements

- A DSers account. [Sign up](https://accounts.dsers.com/accounts/register?utm_source=claude_plugin&utm_medium=ai_assistant&utm_campaign=dsers_store_performance&utm_content=readme)
- A DSers plan that includes MCP Connection ([DSers MCP documentation](https://www.dsers.com/en/mcp-server), [DSers pricing page](https://www.dsers.com/pricing)). DSers asks you to connect a store before you choose a plan.
- A store connected to DSers, for sales, supplier cost, and profit. Without one, Claude can still work from the numbers you give it.
- Optional: another connector for your store's analytics, ad accounts, or payment provider, so Claude can read traffic, ad spend, refunds, and fees itself.

## Stores and suppliers

From the [DSers integrations page](https://www.dsers.com/en/integration):

- **Sales channels**: DSers supports Shopify, Wix, WooCommerce, eBay, TikTok Shop, Amazon, Walmart, Big Cartel, Jumpseller, Cartpanda, Square, Ecwid, BigCommerce, Squarespace, SHOPLINE, LPQV, Magento, Genstore.ai, and CSV workflows. Check the channel list inside DSers for the latest availability.
- **Sourcing**: DSers supports sourcing workflows for AliExpress, Alibaba.com, 1688, and the DSers Verified Agent Network.

DSers MCP needs at least one Shopify or Wix store connected in DSers ([DSers MCP documentation](https://www.dsers.com/en/mcp-server)).

## About DSers

From the [DSers listing in the Claude directory](https://claude.ai/directory/dsers):

DSers is an ecommerce platform founded in 2018 that helps sellers spend less time on repetitive operations and more time building their business — supporting dropshipping and wholesale through connected sourcing, automation, and fulfillment workflows. As an official Alibaba Group partner, DSers supports 10M+ dropshippers, with 100M+ SKUs in the product pool and 300M+ orders processed. DSers supports sourcing across AliExpress, 1688.com, Alibaba.com, and the DSers Agent Network, giving sellers transparent options as their sourcing needs evolve.

Technology should understand more, automate more, and stay dependable—so people can focus on judgment, creativity, relationships, and growth. [More about DSers](https://www.dsers.com/en/about-us)

## DSers MCP

From the same listing:

DSers MCP is the official MCP server from DSers for AI-powered dropshipping automation. Connect Claude to DSers and move from product discovery to listings, store operations, orders, fulfillment, and delivery tracking — all in one conversation.

What you can do with DSers MCP:

- **Discover products and logistics**: Search by keyword or image, inspect supplier products, compare logistics by country, and monitor supplier-product changes.
- **Build and optimize import drafts**: Create import-list products, then edit content, images, options, variants, prices, organization, and categories before launch.
- **Configure stores and publish**: Connect or reauthorize stores, create Shopify shipping profiles, resolve logistics choices, and publish through tracked jobs.
- **Operate catalogs and mappings**: Inspect live products, update price or stock, import store products, and manage Basic, Advanced, or AI-assisted supplier mappings.
- **Run orders and supplier fulfillment**: Validate addresses, update order details, and place or cancel supplier orders.
- **Control tracking and buyer updates**: Inspect package events, refresh supplier tracking, synchronize or replace store tracking numbers, and send buyer notifications.

DSers MCP works alongside the DSers dashboard. [DSers MCP documentation](https://www.dsers.com/en/mcp-server)

## Data, network, and approvals

- The plugin contains one skill and a connection to `https://ai.dsers.com/mcp`. It has no scripts, hooks, agents, or background processes.
- The plugin sends nothing to its publisher: it has no analytics, telemetry, or server of its own.
- When DSers is connected, Claude sends requests to DSers under your DSers sign-in, and DSers processes that data under its [privacy policy](https://www.dsers.com/en/privacy).
- Requests through this plugin's DSers connection carry one extra header, `X-Plugin-Source: store-performance-report-with-dsers@0.1.0`, so DSers can tell which plugin a connection came from. The value is fixed and does not change with later versions. The header contains nothing about you, your store, or your conversations.
- The report reads your DSers stores, orders, parcels, and supplier changes. If you have connected another tool to Claude, such as your store platform, an analytics tool, an ad platform, or a payment provider, Claude reads the report period's numbers from it with that tool's own connection. Numbers you paste and files you upload stay in your conversation.
- The DSers server has tools that act in your name, whether or not this plugin's skill uses them: publishing products to your stores and changing their prices and stock; sending tracking numbers to your stores and tracking emails to your buyers; deleting products from the DSers Import List, and options or variants from a product; placing and cancelling supplier orders and creating payment links for them, which you pay on the supplier's checkout page; and connecting or reauthorizing stores, which gives DSers access to them.
- The skill itself changes nothing. Connecting a store to DSers, when you ask for it, happens only after you agree in the chat. Claude's own tool permission prompts still apply.

## Troubleshooting

- **No DSers tools**: in Claude Code, run `/mcp` and check that the DSers server is connected; sign in if it asks. In the Claude apps, check that DSers is connected under Customize → Connectors.
- **Plan or permission errors**: Claude reports the message DSers returns. If it says your plan does not include MCP Connection, see the [DSers pricing page](https://www.dsers.com/pricing).
- **Profit is missing for some orders**: orders not yet placed with a supplier, or products with no supplier in DSers, have no supplier cost yet. Claude counts them separately.
- **Wrong DSers account**: disconnect DSers, sign out of DSers in the browser, then connect again and sign in with the account you want.

## Remove

- **Claude Code**: `/plugin uninstall store-performance-report-with-dsers@store-performance-report-with-dsers`
- **Claude apps**: remove the plugin under Customize → Plugins and disconnect DSers under Customize → Connectors.

## Support

- DSers account, plan, and DSers MCP questions: [DSers Help Center](https://help.dsers.com/) or support@dserspro.com
- Plugin issues: [GitHub Issues](https://github.com/lofder/store-performance-report-with-dsers/issues)

## License

[MIT](LICENSE)
