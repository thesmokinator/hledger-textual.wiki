# Tab 1 — Summary

A financial dashboard for the current calendar month.

## Cards

Three cards at the top show **Income**, **Expenses**, and **Net** for the current month.

Net represents disposable income: `income - expenses - investments`. When investments are present, a note below the Net card shows the invested amount (e.g. *incl. €1,069.00 invested*).

- Green Net = you saved money this month
- Red Net = you spent more than you earned (including investments)

## Investments

A portfolio table showing all non-EUR holdings:

| Column | Description |
|--------|-------------|
| Asset | Commodity name (e.g. XDWD) |
| Quantity | Number of units held |
| Balance | Purchase cost (book value) |
| Market Value | Current value in EUR via pricehist |

Market values are color-coded: green for gains, red for losses relative to book value.

See [[Investment Tracking]] for setup instructions.

## This Month's Expenses

A breakdown of expenses by account, sorted by amount descending. Each row includes a visual progress bar and percentage of total spending.

## Key Bindings

| Key | Action |
|-----|--------|
| `r` | Refresh all data |
