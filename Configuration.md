# Configuration

The configuration file lives at `~/.config/hledger-textual/config.toml`.

```toml
journal_file = "/path/to/your.journal"
theme = "textual-dark"
default_commodity = "$"
accounts_view = "flat"
auto_generate_recurring = false

[filters]
groceries = "ac:expenses:food"
"big expenses" = "am:>500"

[export]
dir = "~/Documents/hledger-exports"

[sync]
enabled = "true"
method = "git"            # "git" or "rclone"
# rclone-specific (method = "rclone"):
# remote = "gdrive"
# path = "hledger-backup"

[prices]
XDWD = "XDWD.MI"
XEON = "XEON.MI"
XGDU = "XGDU.MI"
```

| Key | Description |
|-----|-------------|
| `journal_file` | Path to the hledger journal file |
| `theme` | Textual theme name (see available themes in the [[About]] modal) |
| `default_commodity` | Default commodity used when entering plain numbers in the transaction form (shown as a hint in the form) |
| `accounts_view` | Accounts tab view mode: `"flat"` (default) or `"tree"`. Automatically updated when toggling with `t` in the [[Accounts]] tab |
| `auto_generate_recurring` | When `true`, automatically generates all pending recurring transactions on app startup (default `false`). See [[Recurring]] |
| `[filters]` | Named saved search filters for the Transactions tab. Keys are filter names, values are hledger query strings. Managed via `ctrl+s` (save) and `f` (browse) in the app — see [[Transactions]] |
| `[export]` | Export settings. `dir` sets the default export directory (default: `~/Documents/hledger-exports/`) |
| `[sync]` | Sync settings. See [[Sync]] for full details |
| `[prices]` | Mapping of journal commodity names to Yahoo Finance tickers |

The `[prices]` section enables live market price fetching for investment tracking (see [[Investment Tracking]]).

You can also pass a config file explicitly:

```bash
hledger-textual --config path/to/config.toml
```

## Journal file resolution

The journal file is resolved in this order:

1. `-f` / `--file` CLI argument
2. `LEDGER_FILE` environment variable
3. `journal_file` key in `~/.config/hledger-textual/config.toml`
4. `~/.hledger.journal`

See [[Journal Structures]] for the supported journal layouts and how hledger-textual routes new transactions.
