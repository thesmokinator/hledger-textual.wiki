# Tab 3 — Recurring

Define recurring transaction rules and generate pending transactions in batch.

## Recurring Rules

Recurring rules are stored in a separate file (`recurring.journal`, automatically managed alongside your journal). Each rule uses hledger's periodic transaction syntax with a unique `rule-id` tag:

```
~ monthly from 2026-01-01  ; rule-id:rent-001 Rent payment
    expenses:rent                       €800.00
    assets:bank:checking
```

Rules support an optional **end date** to stop generating after a given date:

```
~ monthly from 2026-01-01 to 2026-12-31  ; rule-id:lease-001 Office lease
    expenses:office                     €500.00
    assets:bank:checking
```

Generated transactions carry the same `rule-id` tag in their comment, so the app can track which occurrences have already been generated.

## Period Expressions

You can choose from built-in periods or enter a custom hledger period expression:

| Period | Description |
|--------|-------------|
| `daily` | Every day |
| `weekly` | Every week |
| `biweekly` | Every two weeks |
| `monthly` | Every month |
| `bimonthly` | Every two months |
| `quarterly` | Every three months |
| `yearly` | Every year |
| Custom | Any valid hledger period expression (e.g. `every 2 weeks`) |

Custom expressions are validated against hledger before saving.

## Recurring Table

| Column | Description |
|--------|-------------|
| Period | The period expression (e.g. `monthly`) |
| Description | Rule description |
| Start | Start date for the rule |
| End | Optional end date (rule stops generating after this date) |
| Postings | Accounts involved in the transaction |

## Generating Transactions

Press `g` to generate all pending transactions. The app computes which occurrences are due between each rule's start date and the **end of the current month**, and subtracts any already generated. A preview screen shows all transactions about to be created — confirm to append them to your journal.

This means you can generate all monthly transactions in advance at the beginning of the month, including those with future dates within the same month. Future-dated transactions appear in the Transactions tab with dimmed styling under a "Scheduled" divider.

### Auto-generate on startup

Set `auto_generate_recurring = true` in your [[Configuration]] to have the app automatically generate all pending recurring transactions when it starts. A toast notification shows how many transactions were created. This is disabled by default.

## Key Bindings

| Key | Action |
|-----|--------|
| `a` | Add new recurring rule |
| `e` / `Enter` | Edit selected rule |
| `d` | Delete with confirmation |
| `g` | Generate pending transactions |
| `x` | Export to CSV / PDF |
| `r` | Refresh |
| `j` / `k` | Navigate rows |
| `?` | Help (all shortcuts) |
