# Tab 5 — Reports

Multi-period financial reports powered by hledger, with an interactive chart.

## Report types

Use the dropdown selector at the top to switch between:

| Report | Description |
|--------|-------------|
| **Income Statement** | Revenue and expenses by period (monthly columns) |
| **Balance Sheet** | Assets, liabilities, and net worth at each period end |
| **Cash Flow** | Cash inflows and outflows by period |

## Period Range

A second dropdown controls how many months are shown:

| Option | Description |
|--------|-------------|
| 3 months | Last 3 calendar months |
| 6 months | Last 6 calendar months (default) |
| 12 months | Last 12 calendar months |
| Year to date | From 1 January of the current year |

## Table

The report table shows accounts as rows and time periods as columns. Section headers (e.g. *Revenues*, *Expenses*, *Assets*) and totals are highlighted for readability. All currency amounts are displayed rounded to 2 decimal places.

Both the account name column and period columns resize dynamically to fit the terminal width.

## Investments Section (Income Statement only)

Press `i` to toggle an **Investments** section at the bottom of the Income Statement. It shows each investment account (e.g. XEON, XDWD, XGDU) as a separate row with the monthly unit balance. This lets you see buy/sell activity alongside income and expenses in one view.

> The Investments section requires an `assets:investments` account hierarchy in your journal. See [[Investment Tracking]] for setup.

## Tree / Flat View

Press `t` to toggle between **tree** and **flat** view. In tree mode, accounts are displayed hierarchically (sub-accounts indented under their parent). In flat mode, every account is shown as a full path on its own row.

## Sort by Amount

Press `S` (`Shift+S`) to toggle sorting rows by amount instead of by account name. When active, accounts with the largest absolute values appear first. Press `S` again to return to alphabetical order. Not available for custom reports.

## Drill-down

Navigate to any account row and move to the desired period column, then press `Enter` to open the **Account Transactions** screen filtered to that account and month.

- Works in both tree and flat view — the full account path is reconstructed automatically in tree mode.
- If the cursor is on the account name column (first column), transactions are not filtered by period.
- Not available for custom reports.

## Chart

Press `c` to show or hide a bar chart below the table. The chart visualizes the report data over time and updates automatically when switching report type or period range.

## Key Bindings

| Key | Action |
|-----|--------|
| `r` | Refresh data |
| `t` | Toggle tree / flat view |
| `S` | Toggle sort by amount |
| `Enter` | Drill down into transactions for the selected account / period |
| `c` | Toggle chart |
| `i` | Toggle Investments section (Income Statement only) |
| `x` | Export to CSV / PDF |
| `j` / `k` | Navigate rows |
| `?` | Help (all shortcuts) |
