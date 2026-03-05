# Tab 4 — Budget

Define monthly budget rules and compare actual spending against targets.

![Budget tab](https://raw.githubusercontent.com/thesmokinator/hledger-textual/main/screenshots/005.png)

## Budget Rules

Budget rules are stored in a separate file (automatically managed alongside your journal). Each rule maps an account to a monthly budget amount using hledger's periodic transaction syntax:

```
~ monthly
    expenses:food:groceries    €400.00
    expenses:housing:rent      €800.00
    assets:budget
```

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
| `t` | Go to current month |
| `/` | Filter by account name |
| `r` | Refresh |
| `j` / `k` | Navigate rows |
