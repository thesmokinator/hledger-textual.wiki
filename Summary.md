# Tab 1 — Summary

A financial dashboard with an overview for the selected period and income/expense breakdowns. It shares the period selection with the other panes — see [[Period Navigation]].

## Period Navigation

| Key | Action |
|-----|--------|
| `←` / `→` | Previous / next month |
| `Shift+←` / `Shift+→` | Previous / next year |
| `g` | Go to period picker (hledger-style expressions) |
| `t` | Return to the current month |
| `J` | Jump to the latest activity month |

On startup the app opens on the current month, or — when it has no transactions — on the month of the journal's latest activity. When the selected month is empty, a "Jump to latest activity" hint appears (click it or press `J`).

## Overview Cards

Three cards at the top show **Income**, **Expenses**, and **Net** for the selected period. Amounts are formatted using the configured locale (see [[Configuration#number-locale]]).

When viewing the current month, the cards only count transactions up to today — scheduled future transactions within the month are excluded from the totals.

Net represents disposable income: `income - expenses - investments`. When investments are present, a note below the Net card shows the invested amount (e.g. *incl. €6,817.00 invested*).

The **saving rate** (percentage of income saved) is displayed below the Net card when income is positive.

- Green Net = you saved money
- Red Net = you spent more than you earned (including investments)

### Multi-Currency Cards

Cards always show totals in the **default commodity** (see `default_commodity` in [[Configuration]]). With journals in multiple currencies, a marquee line under each card lists the per-commodity totals (shown only when two or more commodities are present).

## Liabilities

Shows total outstanding balances for all liability accounts (mortgage, loans, credit cards). Each row includes a visual progress bar and percentage of total debt.

| Column | Description |
|--------|-------------|
| Account | Liability account name |
| Amount | Current outstanding balance |
| % of total | Share of total liabilities |

This section is **hidden automatically** when no liability accounts exist in the journal.

## Investments

A portfolio table showing all non-default-commodity holdings:

| Column | Description |
|--------|-------------|
| Symbol | Commodity name (e.g. XDWD) |
| Quantity | Number of units held |
| Avg Cost | Average cost per unit (book value ÷ quantity) |
| Market Value | Current value via pricehist (`—` when no ticker is configured) |
| Unrealised P/L | Market value − book value (green when positive, red when negative; only when book and market currencies match) |
| % of Portfolio | Share of the total market value, with a progress bar |

Single-click a row to **drill down** into every transaction touching that commodity.

Market values are fetched in a second load phase — the "⏳ Fetching market prices…" indicator appears while pricehist runs. If a commodity has no ticker in the `[prices]` config section, a warning suggests adding one.

This section is hidden automatically when no investment accounts exist. See [[Investment Tracking]] for setup instructions.

## This Period's Income

A breakdown of income by account for the selected period, sorted by amount descending. Each row includes a visual progress bar and percentage of total income.

## This Period's Expenses

A breakdown of expenses by account for the selected period, sorted by amount descending. Each row includes a visual progress bar and percentage of total spending.

### Multi-Currency Breakdowns

In multi-currency journals, breakdown amounts stay in their original commodity. Percentages are shown **only when amounts are comparable** (same commodity, or converted via `default_commodity` with known prices). Otherwise a yellow note explains which commodities were excluded from the percentages and how to fix it.

## Foldable Sections

The Investments and Liabilities sections can be collapsed or expanded:

| Key | Action |
|-----|--------|
| `i` | Fold / unfold the Investments section |
| `l` | Fold / unfold the Liabilities section |

Collapsed sections show a `▸` prefix on the section title.

## Key Bindings

| Key | Action |
|-----|--------|
| `←` / `→` | Previous / next month |
| `Shift+←` / `Shift+→` | Previous / next year |
| `g` | Go to period picker |
| `t` | Return to current month |
| `J` | Jump to latest activity |
| `i` | Fold Investments section |
| `l` | Fold Liabilities section |
| `r` | Refresh all data |
| `?` | Help (all shortcuts) |
