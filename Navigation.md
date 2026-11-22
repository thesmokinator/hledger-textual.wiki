# Navigation

Tabs are ordered and renumbered dynamically: number keys (`1`–`6`) follow the **visual tab order**, which can be customized with `tab_order` in the configuration (see [[Configuration]]). The default order is shown below.

## Global Keys

| Key | Action |
|-----|--------|
| `1`–`6` | Switch to the Nth tab in the current order (default: Summary, Accounts, Transactions, Budget, Recurring Txns, Reports) |
| `s` | [[Sync]] (git or rclone, when configured) |
| `?` | Help (all shortcuts, plus an About tab) |
| `q` | Quit |

## Time Navigation

Time-based panes share one period selection — moving in time moves Summary, Transactions, Budget, and Reports together.

| Key | Action |
|-----|--------|
| `g` | Open the "go to period" picker (Transactions, Summary, Reports, Budget) |
| `←` / `→` | Step one month (Reports shifts its whole window) |
| `Shift+←` / `Shift+→` | Step one year |
| `t` | Return to the current period (Accounts: toggle flat/tree view) |
| `J` | Jump to latest activity (Summary) |

See [[Period Navigation]] for the full reference, including hledger-style period expressions and the CLI `-p` / `-b` / `-e` flags.

## Pane-Specific Keys

| Key | Action |
|-----|--------|
| `i` / `l` | Fold/unfold Investments / Liabilities sections ([[Summary]]) |

Each tab shows context-specific key hints in the footer bar. Press `?` to see all shortcuts in the help screen, which also includes an **About** tab with app, journal, and tool information.
