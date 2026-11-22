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

## The Portfolio Table

The [[Summary]] tab shows the portfolio as a six-column table:

| Column | Description |
|--------|-------------|
| Symbol | Commodity name |
| Quantity | Units held |
| Avg Cost | Average cost per unit (book value ÷ quantity) |
| Market Value | Current value via pricehist |
| Unrealised P/L | Market value − book value (green/red; only when currencies match) |
| % of Portfolio | Share of total market value, with a progress bar |

Single-click a row to **drill down** into every transaction touching that commodity, regardless of account.

## Recording a Sale

When you record a sell transaction in the transaction form, a **cost-basis hint** appears automatically as you type the amount:

```
2026-03-04 Sell XEON
    assets:investments:XEON    -5 XEON @@ €742.55
    assets:bank:checking
```

As soon as you type `-5 XEON @@ €742.55` in the amount field, the hint below the postings shows:

```
XEON: 164 units · avg €148.17/unit · cost basis for 5 units ≈ €740.86 · gain ≈ +€1.69
```

The hint is derived from your journal's current positions and book values. It only shows a gain/loss estimate when a total proceeds annotation (`@@`) or unit cost annotation (`@`) is present.

See [[Transactions]] for full details on the amount syntax supported in the transaction form.

## Investments in Reports

In the [[Reports]] tab, the Income Statement includes an optional **Investments** section (press `i` to toggle). Each investment account appears as a separate row showing the monthly unit balance, so you can see buy/sell activity alongside income and expenses in a single view.
