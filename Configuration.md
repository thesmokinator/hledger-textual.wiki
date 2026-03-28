# Configuration

The configuration file lives at `~/.config/hledger-textual/config.toml`.

```toml
journal_file = "/path/to/your.journal"
theme = "textual-dark"
default_commodity = "$"
accounts_view = "flat"
auto_generate_recurring = false
number_locale = "en_US"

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

[budget]
alert_threshold = 80
```

| Key | Description |
|-----|-------------|
| `journal_file` | Path to the hledger journal file |
| `theme` | Textual theme name (see available themes in the [[About]] modal) |
| `default_commodity` | Default commodity used when entering plain numbers in the transaction form (shown as a hint in the form) |
| `accounts_view` | Accounts tab view mode: `"flat"` (default) or `"tree"`. Automatically updated when toggling with `t` in the [[Accounts]] tab |
| `auto_generate_recurring` | When `true`, automatically generates all pending recurring transactions on app startup (default `false`). See [[Recurring]] |
| `number_locale` | Locale used for formatting financial amounts throughout the app (default `"en_US"`). Accepts any [babel-compatible locale](https://babel.pocoo.org/en/latest/locale.html) string such as `"it_IT"`, `"de_DE"`, `"de_CH"`, `"fr_FR"`. Controls the thousands separator and decimal separator for all displayed amounts |
| `[filters]` | Named saved search filters for the Transactions tab. Keys are filter names, values are hledger query strings. Managed via `ctrl+s` (save) and `f` (browse) in the app — see [[Transactions]] |
| `[export]` | Export settings. `dir` sets the default export directory (default: `~/Documents/hledger-exports/`) |
| `[sync]` | Sync settings. See [[Sync]] for full details |
| `[prices]` | Mapping of journal commodity names to Yahoo Finance tickers |
| `[budget]` | Budget settings. See [[Budget]] for full details |

The `[prices]` section enables live market price fetching for investment tracking (see [[Investment Tracking]]).

## Number Locale

The `number_locale` key controls how financial amounts are formatted throughout the app — in summary cards, transaction lists, budget tables, accounts, and reports.

```toml
number_locale = "it_IT"   # Italian: €1.234,56
number_locale = "de_DE"   # German: €1.234,56
number_locale = "de_CH"   # Swiss: 1'234.56
number_locale = "fr_FR"   # French: 1 234,56
number_locale = "en_US"   # US English (default): €1,234.56
```

The value must be a valid [babel locale identifier](https://babel.pocoo.org/en/latest/locale.html). If the value is missing or invalid, the app falls back to `en_US` silently.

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
