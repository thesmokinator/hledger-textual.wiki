# Demo Journal

A demo journal is included for testing and exploration:

```bash
hledger-textual -f examples/demo.journal
```

Or with the demo config (enables investment price fetching):

```bash
hledger-textual --config examples/demo-config.toml
```

## Content

The demo covers **nine months** of realistic personal finance data (July 2025 – March 2026) with 142 transactions across 18 accounts.

**Recurring monthly**: salary (EUR 3,200), rent (EUR 800), savings transfer (EUR 500), train pass, streaming and cloud subscriptions.

**Variable**: groceries (4-5 trips/month), restaurants, utility bills, occasional taxis.

**Periodic**: freelance income in selected months, investment purchases (XDWD, XEON, XGDU) rotating every 1-2 months.

**Seasonal highlights**:
- August — summer vacation (flights + hotel)
- October — annual insurance premium
- December — Christmas gifts and holiday dinner
- January — gym membership start

## Budget rules

The demo includes budget rules for all expense categories: groceries, restaurants, rent, utilities, transport, subscriptions, entertainment, gifts, health, travel, and insurance.
