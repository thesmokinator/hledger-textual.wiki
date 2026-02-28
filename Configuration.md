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
| `default_commodity` | Set default commodity for your transactions |
| `[prices]` | Mapping of journal commodity names to Yahoo Finance tickers |

The `[prices]` section enables live market price fetching for investment tracking (see [[Investment Tracking]]).
