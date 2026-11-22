# Tab 6 — Reports

Multi-period financial reports powered by hledger, with an interactive chart. The report window is driven by the shared period selection — see [[Period Navigation]].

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

### Shifting the Window

Use `←` / `→` to shift the **entire window** backwards or forwards by its own length (e.g. a 6-month report moves 6 months at a time), `Shift+←` / `Shift+→` to shift by one year, and `t` to bring the window back to today. The period label always matches the actual dates of the displayed window.

Press `g` to jump the window to an arbitrary period with the go-to-period picker.

## Table

The report table shows accounts as rows and time periods as columns. Section headers (e.g. *Revenues*, *Expenses*, *Assets*) and totals are highlighted for readability. All currency amounts are displayed rounded to 2 decimal places.

Both the account name column and period columns resize dynamically to fit the terminal width.

### Multi-Currency Rows

With multi-commodity journals, press `M` to toggle the **stacked multi-currency display** (on by default): multi-commodity cells expand into one row per commodity per account. In flat mode, such rows are marked with a `◆` prefix instead.

## Investments Section (Income Statement only)

Press `i` to toggle an **Investments** section at the bottom of the Income Statement. It shows each investment account (e.g. XEON, XDWD, XGDU) as a separate row with the monthly unit balance. This lets you see buy/sell activity alongside income and expenses in one view.

> The Investments section requires an `assets:investments` account hierarchy in your journal. See [[Investment Tracking]] for setup.

## Tree / Flat View

Press `T` (`Shift+T`) to toggle between **tree** and **flat** view. In tree mode, accounts are displayed hierarchically (sub-accounts indented under their parent). In flat mode, every account is shown as a full path on its own row.

## Sort by Amount

Press `S` (`Shift+S`) to toggle sorting rows by amount instead of by account name. When active, accounts with the largest absolute values appear first. Press `S` again to return to alphabetical order. Not available for custom reports.

## Drill-down

Navigate to any account row and move to the desired period column, then press `Enter` (or single-click) to open the **Account Transactions** screen filtered to that account and month.

- Works in both tree and flat view — the full account path is reconstructed automatically in tree mode.
- If the cursor is on the account name column (first column), transactions are not filtered by period.
- Not available for custom reports.

## Custom Reports

Beyond the three built-in reports, you can define **custom reports** as named hledger commands and run them directly from the Reports tab.

Press `n` to create a new custom report. The form offers:

- **Name** — the label shown in the report selector
- **Command** — any hledger command with its options (e.g. `balance expenses --tree -M`)

A clickable list of common hledger report examples is included to get started quickly:

```
balance --tree              balance expenses --tree -M
balance income --tree       register expenses -M
balance assets --tree       register income -M
incomestatement -M          balancesheet
```

Selecting a custom report in the dropdown runs the command and shows its output in a scrollable area with styled totals. While in custom mode, `e` edits the report, `d` deletes it (with confirmation), and `Escape` returns to the built-in reports.

Custom reports are stored in `~/.config/hledger-textual/config.toml` under the `[custom_reports]` section:

```toml
[custom_reports]
"Monthly expenses tree" = "balance expenses --tree -M"
```

Some actions (sort by amount, drill-down) are not available for custom reports.

## Chart

Press `c` to show or hide a bar chart below the table. The chart visualizes the report data over time and updates automatically when switching report type or period range.

## Key Bindings

| Key | Action |
|-----|--------|
| `r` | Refresh data |
| `←` / `→` | Shift the report window back / forward by its own length |
| `Shift+←` / `Shift+→` | Shift the window by one year |
| `g` | Go to period picker |
| `t` | Return the window to today |
| `T` | Toggle tree / flat view |
| `M` | Toggle stacked multi-currency rows |
| `S` | Toggle sort by amount |
| `h` / `j` / `k` / `l` | Move cursor left / down / up / right |
| `Enter` | Drill down into transactions for the selected account / period |
| `c` | Toggle chart |
| `i` | Toggle Investments section (Income Statement only) |
| `n` | New custom report |
| `e` | Edit selected custom report (custom mode) |
| `d` | Delete selected custom report (custom mode) |
| `Escape` | Back to built-in reports (custom mode) |
| `x` | Export to CSV / PDF |
| `?` | Help (all shortcuts) |
