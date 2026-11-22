# Period Navigation

All time-based panes share **one period selection**: moving in time moves Summary, Transactions, Budget, and Reports together. Accounts and Recurring Txns are period-independent.

On startup the app opens on the **current month** — or, when the current month has no transactions, on the month of the journal's latest activity, with a notice ("Showing Mon YYYY — latest activity in this journal").

## Key Bindings

| Key | Effect |
|-----|--------|
| `g` | Open the **go to period** picker (Transactions, Summary, Reports, Budget) |
| `←` / `→` | Step one month (Reports shifts its whole window — see below) |
| `Shift+←` / `Shift+→` | Step one year |
| `t` | Return to the current period (today) |
| `J` | Jump to the latest activity month (Summary, also offered as a hint on empty periods) |

## The Period Picker

The picker accepts **hledger-style period expressions**:

| Expression | Meaning |
|------------|---------|
| `2024` | Whole year |
| `2024-03` | One month |
| `2024-01..2024-06` | Month range |
| `2024-03-05..2024-04-02` | Day range |
| `this month` / `last month` / `next month` | Relative months |
| `this year` / `last year` / `next year` | Relative years |
| `ytd` | Year to date |
| `all` | The whole journal |
| `march` / `mar 2024` | Month names |

Selections **outside the journal's data span are rejected**, with the actual span shown (e.g. "No transactions in that period — this journal spans 2025-07-01 to 2026-03-20"). When the selected month is empty, Transactions offers a "Jump to latest activity" hint, and Summary shows the same hint clickable or via `J`.

## Reports: Shifting the Window

In Reports, `←` / `→` move the **entire report window** by its own length (e.g. a 6-month report shifts 6 months), keeping the selected range and its label in sync. `Shift+←` / `Shift+→` shift by one year, and `t` returns the window to today. Period labels always match the actual begin/end dates of the shifted window.

## All-Time View Caveats

Selecting `all` shows the whole journal, with two caveats:

- Summary cards and breakdowns become whole-journal aggregates — month-specific figures are not visible there.
- The Transactions **"Scheduled"** split (future-dated transactions under a divider at the end of the list) only appears on the current month.

For an at-a-glance view of a single period, prefer a month or year selection.

## Startup Period (CLI and Config)

The same scoping is available at startup with the same flags as hledger:

```bash
hledger-textual -f all.journal -p 2024                        # whole year
hledger-textual -f all.journal -p "last month"                # relative period
hledger-textual -f all.journal -p ytd                         # year to date
hledger-textual -f all.journal -b 2024-01-01 -e 2024-06-30    # explicit range
```

| Flag | Meaning |
|------|---------|
| `-p`, `--period` | Any expression the period picker understands |
| `-b`, `--begin` | Start date (`YYYY-MM-DD`); takes precedence over `-p` bounds |
| `-e`, `--end` | Exclusive end date, exactly like hledger `-e` |

An invalid period aborts with a clear message and a non-zero exit code instead of opening an empty UI.

The startup period is resolved in this order:

1. `-p` / `-b` / `-e` CLI arguments
2. The `default_period` key in `~/.config/hledger-textual/config.toml` (see [[Configuration]])
3. The current month — or, when it has no transactions, the month of the journal's latest activity
