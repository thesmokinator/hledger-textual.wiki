# Getting Started

## Prerequisites

- Python 3.12+
- [hledger](https://hledger.org/install.html) installed and available in `PATH`
- [uv](https://docs.astral.sh/uv/getting-started/installation/) package manager
- (Optional) [pricehist](https://pypi.org/project/pricehist/) for live market prices

## Installation

```bash
# With pipx
pipx install hledger-textual

# With uv
uv tool install hledger-textual
```

Or from source:

```bash
git clone https://github.com/thesmokinator/hledger-textual.git
cd hledger-textual
uv sync
```

## Running

```bash
hledger-textual -f path/to/your.journal
```

The journal file is resolved in this order:

1. `-f` / `--file` CLI argument
2. `LEDGER_FILE` environment variable
3. `journal_file` key in `~/.config/hledger-textual/config.toml`
4. `~/.hledger.journal`
