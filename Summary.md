# Tab 1 — Summary

A financial dashboard showing an all-time overview and current-month breakdowns.

## Overview Cards

Three cards at the top show all-time **Income**, **Expenses**, and **Net**. Amounts are formatted using the configured locale (see [[Configuration#number-locale]]).

When viewing the current month, the cards only count transactions up to today — scheduled future transactions within the month are excluded from the totals.

Net represents disposable income: `income - expenses - investments`. When investments are present, a note below the Net card shows the invested amount (e.g. *incl. €6,817.00 invested*).

The **saving rate** (percentage of income saved) is displayed below the Net card when income is positive.

- Green Net = you saved money
- Red Net = you spent more than you earned (including investments)

## Liabilities

Shows total outstanding balances for all liability accounts (mortgage, loans, credit cards). Each row includes a visual progress bar and percentage of total debt.

| Column | Description |
|--------|-------------|
| Account | Liability account name |
| Amount | Current outstanding balance |
| % of total | Share of total liabilities |

This section is **hidden automatically** when no liability accounts exist in the journal.

## Investments

A portfolio table showing all non-EUR holdings:

| Column | Description |
|--------|-------------|
| Asset | Commodity name (e.g. XDWD) |
| Quantity | Number of units held |
| Balance | Purchase cost (book value) |
| Market Value | Current value in EUR via pricehist |

Market values are color-coded: green for gains, red for losses relative to book value.

This section is hidden automatically when no investment accounts exist.

See [[Investment Tracking]] for setup instructions.

## This Month's Income

A breakdown of income by account for the current month, sorted by amount descending. Each row includes a visual progress bar and percentage of total income.

## This Month's Expenses

A breakdown of expenses by account for the current month, sorted by amount descending. Each row includes a visual progress bar and percentage of total spending.

> The all-time sections (Liabilities, Investments) and monthly sections (Income, Expenses) are visually separated by a divider.

## Key Bindings

| Key | Action |
|-----|--------|
| `r` | Refresh all data |
| `?` | Help (all shortcuts) |
