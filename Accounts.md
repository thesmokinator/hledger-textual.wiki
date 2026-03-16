# Tab 6 — Accounts

A list of all accounts with their current balances. Supports two view modes: **flat** (default) and **tree**.

## View Modes

### Flat View

The classic flat list showing all accounts with their full colon-separated names (e.g. `Assets:Bank:Checking`). Accounts are grouped by top-level category with blank separator rows between groups.

### Tree View

A hierarchical view that reflects the account structure. Parent accounts show subtotals and can be expanded or collapsed:

- `▼` indicates an expanded parent node (press `Space` or `Enter` to collapse)
- `▶` indicates a collapsed parent node (press `Space` or `Enter` to expand)
- Leaf accounts open the detail screen on `Enter`

Toggle between views with `t`. The selected view mode is persisted in `config.toml` (see [[Configuration]]).

## Account Detail Screen

Opens a full-screen view filtered to a single account, showing its transaction history. Supports the same edit, delete, and search operations as the main [[Transactions]] tab. Press `Escape` to go back.

### Account Notes

Accounts can have notes attached via hledger `account` directives. If a note exists, it is displayed at the bottom of the detail screen. Press `n` to add or edit a note.

## Key Bindings

| Key | Action |
|-----|--------|
| `Enter` | Drill into account (leaf) / expand-collapse (parent in tree mode) |
| `Space` | Expand/collapse node (tree mode) |
| `t` | Toggle flat/tree view |
| `n` | Edit account note (detail screen) |
| `/` | Filter by account name |
| `r` | Refresh |
| `Escape` | Dismiss filter |
| `x` | Export to CSV / PDF |
| `j` / `k` | Navigate rows |
| `?` | Help (all shortcuts) |
