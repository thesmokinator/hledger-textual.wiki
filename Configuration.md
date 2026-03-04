# Configuration

The configuration file lives at `~/.config/hledger-textual/config.toml`.

```toml
journal_file = "/path/to/your.journal"
theme = "textual-dark"
default_commodity = "$"

[prices]
XDWD = "XDWD.MI"
XEON = "XEON.MI"
XGDU = "XGDU.MI"
```

| Key | Description |
|-----|-------------|
| `journal_file` | Path to the hledger journal file |
| `theme` | Textual theme name (can also be changed via the theme picker, see [[Info]]) |
| `default_commodity` | Default commodity used when entering plain numbers in the transaction form (shown as a hint in the form) |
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
