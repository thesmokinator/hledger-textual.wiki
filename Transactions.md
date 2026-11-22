# Tab 3 — Transactions

Browse, search, create, edit, clone, move, and delete journal transactions.

## Table Columns

| Column | Description |
|--------|-------------|
| Date | Transaction date |
| Type | `I` for income, `E` for expense, `-` for transfers or mixed |
| Status | Cleared `*`, pending `!`, or blank (unmarked) |
| Description | Transaction description |
| Accounts | Accounts involved in the transaction |
| Amount | Sum of positive amounts |

The **Type** column is derived from the posting accounts: a transaction with any `income:` / `revenues:` account is `I`, any `expenses:` account is `E`, both or neither shows `-`.

## Period Navigation

Use left/right arrow keys to browse one month at a time, `Shift+Left`/`Shift+Right` for a year, and `g` to open the go-to-period picker. The current period label is shown in the header. Press `t` to jump back to the current month.

See [[Period Navigation]] for the full reference, including the `all` view and the shared period selection across panes.

## Search

Press `/` to open the search bar. It accepts **hledger query syntax** with short aliases:

| Alias | Expands to | Example |
|-------|-----------|---------|
| `d:` | `desc:` | `d:grocery` — match description |
| `ac:` | `acct:` | `ac:food` — match account name |
| `am:` | `amt:` | `am:>100` — match by amount |
| `t:` | `tag:` | `t:project` — match by tag |
| `st:` | `status:` | `st:*` — cleared, `st:!` — pending |

Full hledger prefixes also work directly: `desc:grocery`, `acct:food`, `amt:>100`, `tag:project`, `status:*`.

Press `Escape` to clear the search and return to period navigation.

## Saved Filters

Frequently used searches can be saved as named filters and quickly reapplied.

**Save the current filter** — while a search is active, press `ctrl+s` to open the Save Filter dialog. Enter a name and press `Enter` to persist it.

**Browse saved filters** — press `f` to open the Saved Filters list. Use the arrow keys to navigate, `Enter` to apply a filter (single click works too), `d` to delete it, and `Escape` to close without selecting.

Saved filters are stored in `~/.config/hledger-textual/config.toml` under the `[filters]` section:

```toml
[filters]
groceries = "ac:expenses:food"
"big expenses" = "am:>500"
```

## Period Summary Cards

Above the table, compact cards show **Income**, **Expenses**, and **Net** for the selected period, updating as you navigate. See [[Period Navigation]] for how the shared period selection works.

## CRUD Operations

The transaction form supports:

- Date picker with validation
- Status selection (unmarked, pending `!`, cleared `*`)
- Description with autocomplete from existing descriptions
- Dynamic posting rows with account autocomplete and amount input

### Date Input

Date fields accept digits only and auto-insert dashes (typing `20260315` becomes `2026-03-15`). On blur, invalid dates are highlighted with a red border and a tooltip explains which part is wrong; additional validation runs on save.

### Posting Rows

Each posting row is labelled `#1:`, `#2:`, `#3:`, … and contains an account field (with autocomplete) and an amount field.

**Amount syntax** — the amount field accepts standard hledger notation, including European-style numbers (`1.234,56`):

| Format | Example | Notes |
|--------|---------|-------|
| Plain number | `50.00` | Uses the default commodity shown below the form |
| Commodity prefix | `€50.00` | Symbol before the number |
| Named commodity | `-5 XEON` | Negative = sell, positive = buy |
| Commodity with total cost | `-5 XEON @@ €742.55` | Total proceeds annotation |
| Commodity with unit cost | `-5 XEON @ €148.51` | Per-unit cost annotation |

Amounts already present in your journal keep their original formatting style when edited (European `1.234,56` stays European, `1,234.56` stays US).

**Copy / paste postings** — focus a posting row and press `ctrl+c` to copy it, then `ctrl+v` on another row to overwrite it or on a new empty row to append it. The clipboard lives for the duration of the form session.

**Running balance** — below the posting rows, a live sum updates as you type: per-commodity totals with a green ✓ when a commodity sums to zero and a red ✗ when it does not. An "incomplete" marker appears while any amount is unparsable.

**Auto-balance** — leave one posting's amount blank and hledger will calculate it automatically to make the transaction balance. For example, fill `#1` with `€-100.00` and leave `#2` blank; hledger fills in `€100.00`.

**Balance validation** — if every posting has an explicit amount and they all share the same commodity, the form checks that they sum to zero before saving. An unbalanced transaction is rejected with the computed sum shown and a tip to leave one amount blank.

### Cost-Basis Hint

When recording a sale of a named commodity (e.g. `-5 XEON @@ €742.55`), a contextual hint appears below the postings showing:

- Total units currently held
- Average cost per unit (book value ÷ units)
- Cost basis for the quantity being sold
- Estimated capital gain or loss (only for sells with a proceeds annotation)

Example hint:
```
XEON: 164 units · avg €148.17/unit · cost basis for 5 units ≈ €740.86 · gain ≈ +€1.69
```

This data is loaded from your journal in the background when the form opens.

### Unsaved Changes Warning

If a form has unsaved changes, the first `Escape` shows a warning ("Unsaved changes — press Esc again to discard"); a second `Escape` within a few seconds actually discards. Unchanged forms close immediately.

## Clone

Press `c` to clone the selected transaction. A new transaction form opens pre-filled with the original's description, status, code, comment, and postings — but with an **empty date** so you can choose when to place the clone. On save, the cloned transaction is appended to the journal as a new entry.

## Move

Press `m` to move the selected transaction to a different date. A dialog shows the current transaction summary and a date picker defaulting to +1 month. Use `Left`/`Right` arrows to shift the date by one month at a time, or type a custom date directly. On confirm, the transaction date is updated in place.

## Scheduled Transactions

When recurring transactions are generated for future dates within the current month, they appear in the transactions table with **dimmed styling** below a "Scheduled" divider row. This visual separation makes it easy to distinguish past transactions from upcoming ones.

> The Scheduled split only appears on the **current month** view. When browsing other months or the `all` view, future-dated transactions are not separated out. See [[Period Navigation]].

## Sub-journal routing

When your journal uses monthly sub-files (flat or glob-based), new transactions are automatically routed to the correct file based on their date. See [[Journal Structures]] for details.

After any create, edit, clone, move, or delete operation all panes (Summary, Accounts, Budget, Reports) are automatically refreshed.

## Export

Press `x` to export the currently visible transactions to a file. A dialog lets you choose:

- **Format** — CSV or PDF
- **Directory** — destination folder (defaults to `~/Documents/hledger-exports/`, configurable via `[export] dir` in [[Configuration]])
- **Filename** — suggested automatically (e.g. `transactions-2026-03.csv`); the extension updates automatically when switching format

The export includes the transactions currently shown in the table (respecting the active period and any search filter).

## Key Bindings

| Key | Action |
|-----|--------|
| `a` | Add new transaction |
| `e` / `Enter` | Edit selected transaction |
| `d` | Delete with confirmation |
| `c` | Clone transaction |
| `m` | Move to another date |
| `*` | Toggle cleared status |
| `!` | Toggle pending status |
| `Left` / `Right` | Previous / next month |
| `Shift+Left` / `Shift+Right` | Previous / next year |
| `g` | Go to period picker |
| `t` | Go to current month |
| `/` | Search (hledger query syntax) |
| `f` | Saved filters |
| `ctrl+s` | Save current filter |
| `x` | Export to CSV / PDF |
| `i` | Start CSV import |
| `r` | Refresh |
| `?` | Help (all shortcuts) |

In the transaction form:

| Key | Action |
|-----|--------|
| `ctrl+c` | Copy the focused posting row |
| `ctrl+v` | Paste the copied posting (overwrites the focused row or appends a new one) |
