# Tab 4 — Budget

Define monthly budget rules and compare actual spending against targets.

## Budget Rules

Budget rules are stored in `budget.journal` next to your journal. The file is **created on the first "add rule" action** — never on launch — together with an `include budget.journal` line in your journal, and both writes are preceded by a confirmation preview (see [[Files Written]]).

Each rule maps an account to a monthly budget amount using hledger's periodic transaction syntax:

```
~ monthly
    expenses:food:groceries    €400.00
    expenses:housing:rent      €800.00
    assets:budget
```

## Budget Form

When adding or editing a rule, the account field warns **inline as you type** (yellow indicator) when the entered account does not exist in your journal yet — useful to catch typos before saving.

## Budget Table

| Column | Description |
|--------|-------------|
| Account | The budgeted account |
| Budget | Monthly budget amount |
| Actual | Actual spending this month |
| Remaining | Budget minus actual |
| % Used | Usage percentage |

Color coding: green (< 75%), yellow (75–100%), red (> 100% — over budget).

## Categories

Budget rules can be grouped into named categories. Assign a category when adding or editing a rule via the **Category** field in the form. Rules with the same category are displayed together under a section header:

```
── Food ──
  expenses:food:groceries    €400.00  €320.00  €80.00   80%
  expenses:food:restaurants  €150.00  €90.00   €60.00   60%
── Housing ──
  expenses:housing:rent      €800.00  €800.00  €0.00   100%
```

Rules without a category are grouped at the bottom under **Other** (only when at least one categorised rule exists). Categories are stored as inline comments in `budget.journal`:

```
~ monthly
    expenses:food:groceries    €400.00  ; category: Food
    expenses:housing:rent      €800.00  ; category: Housing
    assets:budget
```

## Multi-period Overview

Press `o` (or click the **Overview** button) to open a modal showing budget vs actual side by side. Each row is a budgeted account; each column is a calendar month. Cells are color-coded by usage percentage (green / yellow / red).

Use the period selector at the top to switch between **3, 6, or 12 months** (default: 3). The view reloads automatically on selection change. This view is read-only — use it to spot spending trends at a glance.

## Budget Alerts

When a budget threshold is configured, hledger-textual displays a warning notification the first time a budgeted account exceeds that percentage in the current session. Add to `~/.config/hledger-textual/config.toml`:

```toml
[budget]
alert_threshold = 80
```

With `alert_threshold = 80`, a warning appears when any account reaches 80% or more of its monthly budget. Alerts are deduplicated per session — navigating to a different month resets them.

## Key Bindings

| Key | Action |
|-----|--------|
| `a` | Add new budget rule |
| `e` / `Enter` | Edit selected rule |
| `d` | Delete with confirmation |
| `o` | Open multi-period overview |
| `Left` / `Right` | Previous / next month |
| `g` | Go to period picker |
| `t` | Go to current month |
| `/` | Filter by account name |
| `x` | Export to CSV / PDF |
| `r` | Refresh |
| `j` / `k` | Navigate rows |
| `?` | Help (all shortcuts) |
