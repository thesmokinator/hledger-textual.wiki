# Tab 2 — Transactions

Browse, search, create, edit, and delete journal transactions.

## Month Navigation

Use left/right arrow keys to browse one month at a time. The current month label is shown in the header.

## Search

Press `/` to open the search bar. It accepts **hledger query syntax** with short aliases:

| Alias | Expands to | Example |
|-------|-----------|---------|
| `d:` | `desc:` | `d:grocery` — match description |
| `ac:` | `acct:` | `ac:food` — match account name |
| `am:` | `amt:` | `am:>100` — match by amount |

Full hledger prefixes also work directly: `desc:grocery`, `acct:food`, `amt:>100`, `tag:project`.

Press `Escape` to clear the search and return to month navigation.

## CRUD Operations

The transaction form supports:

- Date picker with validation
- Status selection (unmarked, pending `!`, cleared `*`)
- Description with autocomplete from existing descriptions
- Dynamic posting rows with account autocomplete and amount input

## Sub-journal routing

When your journal uses monthly sub-files (flat or glob-based), new transactions are automatically routed to the correct file based on their date. See [[Journal Structures]] for details.

After any create, edit, or delete operation all panes (Summary, Accounts, Budget, Reports) are automatically refreshed.

## Key Bindings

| Key | Action |
|-----|--------|
| `a` | Add new transaction |
| `e` / `Enter` | Edit selected transaction |
| `d` | Delete with confirmation |
| `Left` / `Right` | Previous / next month |
| `t` | Go to current month |
| `/` | Search (hledger query syntax) |
| `r` | Refresh |
| `j` / `k` | Navigate rows |
