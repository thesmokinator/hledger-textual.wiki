# Investment Tracking

hledger-textual can track investment portfolios and fetch live market prices.

## Setup

1. Record investment purchases in your journal using hledger cost annotations:

   ```
   2026-01-15 * Buy XDWD
       assets:investments:XDWD    10 XDWD @@ €1,185.00
       assets:bank:checking      €-1,185.00
   ```

2. Install [pricehist](https://pypi.org/project/pricehist/) for live price fetching:

   ```bash
   pipx install pricehist
   ```

3. Map your commodity names to Yahoo Finance tickers in `config.toml` (see [[Configuration]]):

   ```toml
   [prices]
   XDWD = "XDWD.MI"
   XEON = "XEON.MI"
   ```

## How It Works

On each app launch, hledger-textual:

1. Loads investment positions and book values from your journal via hledger
2. Fetches today's market prices from Yahoo Finance via pricehist (cached daily in `~/.cache/hledger-textual/prices.journal`)
3. Displays the portfolio table with book value vs market value on the [[Summary]] tab
4. Includes investment purchases in the Net calculation

If pricehist is not installed or a ticker is not configured, the Market Value column shows "—" and a hint message is displayed.
