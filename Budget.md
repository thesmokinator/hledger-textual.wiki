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

## Key Bindings

| Key | Action |
|-----|--------|
| `a` | Add new budget rule |
| `e` / `Enter` | Edit selected rule |
| `d` | Delete with confirmation |
| `Left` / `Right` | Previous / next month |
| `g` | Go to period picker |
| `t` | Go to current month |
| `/` | Filter by account name |
| `x` | Export to CSV / PDF |
| `r` | Refresh |
| `j` / `k` | Navigate rows |
| `?` | Help (all shortcuts) |
