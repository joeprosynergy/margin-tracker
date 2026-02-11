# Monthly Margin Tracker

A single-file P&L tracker built for manufacturing businesses that need to monitor COGS margins and model profitability scenarios.

## What It Does

- **Bidirectional data entry** — Set any line item by % of revenue or dollar amount. Editing one updates the other instantly.
- **Live scorecard** — Revenue, COGS %, Gross Margin, and Net Income with color-coded health indicators.
- **Charts** — Revenue vs COGS bar chart, COGS % trend line with break-even/target/healthy thresholds, COGS breakdown donut.
- **Cash flow waterfall** — Visual breakdown of where every dollar goes from revenue to net income.
- **Scenario modeler** — Matrix showing net income at different revenue x COGS % combinations.
- **Monthly P&L comparison** — Full P&L table with YTD totals across all entered months.
- **PDF export** — Clean, print-ready report with charts rendered as images. Just click Export PDF and save from the print dialog.
- **CSV export** — Download all month data as a spreadsheet.
- **Revenue change modes** — Toggle between "keep dollar amounts" (for entering actuals) and "keep percentage splits" (for forecasting).

## How to Use

1. Open `index.html` in any browser
2. Enter your revenue for the month
3. Set each COGS and expense line by % or $
4. Click month tabs to add more months
5. Click **Export PDF** to generate a report

Data saves to `localStorage` automatically — it persists between browser sessions.

## Structure

```
index.html    ← The entire app (zero dependencies besides Chart.js CDN)
```

That's it. One file. No build step. No framework. No server.

## Customization

The line items are defined in two arrays near the top of the `<script>` tag:

- `cogsFields` — Cost of Goods Sold categories
- `expFields` — Operating Expense categories

Edit these to match your chart of accounts. The rest of the app adapts automatically.

## License

MIT
