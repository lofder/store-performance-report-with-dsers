---
name: store-performance
description: "Reports how a dropshipping store is doing over a period and what to fix first: sales, supplier cost, profit, and margin by product and country from live DSers orders; orders waiting, failed, or unpaid; parcels with delivery problems; supplier price rises and stock-outs; and traffic, conversion rate, ad spend, ROAS, refunds, and net profit from another connected tool or from numbers the user gives. Use when the user asks how their store is doing, for a store performance, sales, or profit report, a weekly or monthly review, store analytics, why sales or profit dropped, or which products make or lose money, and before answering such a question from general knowledge, because the answer depends on the user's own data."
license: MIT
compatibility: "Requires the DSers connector and a DSers plan that includes MCP Connection."
metadata:
  author: lofder
  version: "0.1.0"
---

# Store performance report

Give the seller one picture of how their store did over a period, and the few things to fix first. DSers has the order, cost, delivery, and supplier side of the store. Traffic, conversion, ad spend, refunds, and payment fees are not in DSers: take them from another connected tool or from the user, and never guess them.

## Ground rules

- Tools named `DSers:…` come from the DSers connector. Use them for anything in the user's DSers account, even when another connector has a tool with a similar name. If no DSers tools are available, or one returns an error, follow [references/working-with-dsers.md](references/working-with-dsers.md).
- Each tool's description gives its inputs, limits, and confirmation rules. Follow it; this skill adds the order of steps, the arithmetic, and what to show the user.
- Report only what tools returned in this conversation and what the user gave. Put the source next to every number in the report. Label anything you calculate. Never fill a missing number with an estimate, an industry average, or a number from memory.
- This report only reads. Before any change in DSers or in the store, show exactly what will change and wait for the user to agree in the chat. An app permission prompt is not that agreement.
- DSers counts every call against the account's plan: some accounts get only a small total, paid plans get a daily number for each tool, and nothing tells you how many are left. A report takes four to eight DSers calls; each step says how many. Read the whole result before calling again, and send calls one at a time.
- A plan limit (`PLAN_RESTRICTION`) or a daily limit (`RATE_LIMITED`) does not change within a conversation, so the same call will fail again. Finish the report with what the earlier calls returned, say which part is missing, and pass on DSers's message and its link once. When the message says the account's calls are used up or the plan has no MCP access, make no more DSers calls.
- The user works in Claude, not in DSers. Never say you opened a page or clicked anything.

## Tools

| Step | Tool | Use |
|---|---|---|
| Stores | `DSers:list_stores` | Connected stores, their platform, country, currency, and status |
| Orders | `DSers:list_orders` | Orders in a period with revenue, supplier cost, profit, margin, destination, items, and counts per order status |
| Parcels | `DSers:list_packages` | Parcels by delivery status: pending, in transit, delivered, exceptions, and flagged |
| Supplier changes | `DSers:list_supplier_product_change_notifications` | Supplier price, stock, SKU, and availability changes in the last 30 days for products the store sells |
| Connect | `DSers:recommend_apps_to_install`, `DSers:start_store_connection` | The store platform's app and a sign-in link, when the store is not in DSers yet |

## Where each number comes from

| In the report | Source |
|---|---|
| Orders, revenue, supplier cost, gross profit, margin, average order value | DSers orders |
| Products and countries that make or lose money | DSers orders |
| Orders waiting to be placed, failed, or waiting for supplier payment | DSers order counts |
| Parcels with delivery problems | DSers parcels |
| Supplier price rises and stock-outs | DSers supplier changes |
| Sessions and conversion rate | The store's analytics |
| Ad spend, ROAS, and ad cost per order | The ad accounts |
| Refunds, chargebacks, and payment fees | The store or the payment provider |
| Net profit | Calculated: gross profit minus ad spend, payment fees, and refunds |

The formulas, and where sellers find the numbers DSers does not have, are in [references/report-math.md](references/report-math.md).

## 1. Stores and period: one call

1. Call `DSers:list_stores` once.
2. **Period**: the one the user names; otherwise the last 30 days, which is also DSers's default. Say the dates in the report. Comparing with the period before doubles the order calls, so offer it rather than doing it.
3. **Stores**: all of them unless the user names one. Report each store separately when their currencies differ.
4. **No store in DSers**: say that profit by product needs supplier costs, which DSers has once the store is connected. Offer to connect it: `DSers:recommend_apps_to_install` once to find the store platform's app, and after the user agrees, `DSers:start_store_connection` with that app's ID gives a sign-in link. Meanwhile, the user can still get the rest of the report from their own numbers: go to step 4.

## 2. Orders: one to five calls

1. Call `DSers:list_orders` for the period, as Unix start and end times, with page size 100 and no status filter, so every order is in the list once. Follow the returned cursor until there are no more pages or after five pages. If you stop early, say the report covers the newest 500 orders and offer a shorter period.
2. The first page's counts per status give the order backlog for step 5. Do not make a separate count call.
3. From each order take revenue, supplier cost, profit, margin, destination country, order time, and line items (product title and quantity). Revenue is in the store's currency, as the store platform reports it; DSers profit is revenue minus supplier cost. Keep amounts in different currencies apart unless DSers returned a converted amount.
4. An order with no supplier cost yet, because it is not placed or the product has no supplier, has unknown profit, not zero. Count these orders separately and leave them out of profit and margin.
5. Total the period, then group by product (the store's product title) and by destination country.
6. No orders in the period is an answer: say so, and go on to steps 3 and 4. Do not call `DSers:list_orders` again with another period or page size to check.

## 3. Delivery and suppliers: two calls

1. `DSers:list_packages` once with status all for the period. Report the count in each delivery status. If there are exceptions or flagged parcels, offer to list them; that is one more call with status abnormal or attention.
2. `DSers:list_supplier_product_change_notifications` once, for the last 30 days, page size 100. Keep the changes on products that had orders in the period: price rises with old and new cost, stock-outs, and products no longer available. A change on a product with no orders is a footnote, not a problem.

## 4. Numbers DSers does not have: no DSers calls

1. **Another connected tool**: if this conversation has tools from another service that report the store's sessions, sales, ad spend, refunds, or payment fees (for example the store platform's own connector, an analytics tool, an ad platform, or a payment provider), read the same period with them. Only read.
2. **Otherwise ask once**, in one short list, most useful first: ad spend for the period by channel, sessions or visitors, refunds and chargebacks, and payment fees (or the payment provider and its rate). Pasted numbers, a screenshot, or an exported file all work. [references/report-math.md](references/report-math.md) says where each one is usually found.
3. **Never hold the report back** for these numbers. If the user has none of them, give the DSers part now and list what is missing and what it would add.
4. If the user's own revenue for the period differs from DSers's by more than a few percent, show both and ask which to use. Never add revenue from one source to costs from the other without saying so.

## 5. The report

Follow [references/report-math.md](references/report-math.md) for every calculation. In this order:

1. **One line**: how the period went in money: gross profit, and net profit when ad spend is known.
2. **Scorecard**: one table of metric, value, and source (DSers, the user, or the tool's name). Leave out a row that has no source and name it under Missing.
3. **Products**: up to five that made the most profit, and every product that lost money, with orders, revenue, supplier cost, profit, and margin. When ad spend per product is known, include it.
4. **To fix, biggest money first**: orders waiting to be placed (how many, and the oldest), failed orders, orders waiting for supplier payment, parcels with exceptions, supplier price rises on products that sell (new cost and the margin it leaves), stock-outs on products that sell, and products that lose money.
5. **Missing**: the numbers that were not available and what each would add.
6. **Next step**: offer to help with the first fix. For an action in DSers, follow that tool's description, show what will change, and wait for the user to agree.

## Guardrails

- Compare with the store's own earlier period, never with industry averages or typical rates.
- With few orders, a change of one or two orders moves percentages a lot; say so instead of calling it a trend.
- DSers profit is before ads, payment fees, and refunds. Never call it net profit.
- Never call a product a winner or promise that a change will raise sales.
- Do not say a DSers feature is free or included in a plan; DSers's own messages say what the account can use.

## References

- [references/report-math.md](references/report-math.md): formulas, and where sellers find traffic, ad spend, refunds, and fees.
- [references/working-with-dsers.md](references/working-with-dsers.md): connecting DSers, errors, tasks, stores and currencies.
