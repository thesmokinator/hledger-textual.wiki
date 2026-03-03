# Tab 5 — Reports

Multi-period financial reports powered by hledger, with an interactive chart.

## Report types

Use the dropdown selector at the top to switch between:

| Report | Description |
|--------|-------------|
| **Income Statement** | Revenue and expenses by period (monthly columns) |
| **Balance Sheet** | Assets, liabilities, and net worth at each period end |
| **Cash Flow** | Cash inflows and outflows by period |

## Table

The report table shows accounts as rows and time periods as columns. Section headers (e.g. *Revenues*, *Expenses*, *Assets*) and totals are highlighted for readability.

Both the account name column and period columns resize dynamically to fit the terminal width.

## Chart

Below the table, a bar chart visualizes the report data over time. The chart updates automatically when switching report type or resizing the terminal.

## Key Bindings

| Key | Action |
|-----|--------|
| `r` | Refresh data |
| `j` / `k` | Navigate rows |
| `q` | Quit |
