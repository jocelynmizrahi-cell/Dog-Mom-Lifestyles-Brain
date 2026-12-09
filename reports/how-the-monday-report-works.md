# How the Monday report works

Runs every Monday at 7:41am Eastern as a scheduled task. Each run:

1. Read every file in `brain/` first, plus `reports/weekly-log.md`.
2. Pull last week (Monday to Sunday, Eastern) from:
   - **Klaviyo** campaign report, email only, conversion metric Placed Order `WKBkda`: each email's open rate, click rate, orders, revenue.
   - **Shopify** orders: paid orders, revenue, and first-time customers (customer with 1 order). Leave out batches of tiny same-second orders that look like an in-person sale, and say so.
   - **Stripe**: no connection. Use the latest monthly numbers in `reports/weekly-log.md`.
3. Judge everything against the break-even number: about **26 new subscribers a month**.
4. Write **three things to work on this week**, grounded in the brain and the numbers. Follow `voice-and-standards.md`: no em dashes, no banned words, invitations not "join".
5. Add a row to `reports/weekly-log.md`, update `monday-report.html` (new week, new three things, new history row), commit and push to main.
6. Republish the report page at https://claude.ai/artifact/5N7W2yjb5bZaptADehnYJj
7. First Monday of the month: remind Jocelyn to send her two Stripe numbers (last month's gross volume, active subscriptions).

Never send emails, change Klaviyo, Shopify or ads, or spend money. Report only.
