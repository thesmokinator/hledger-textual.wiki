# Files Written

Everything hledger-textual may write, when, and how to prevent it. The journal stays a plain-text file you own — there is no database.

## Overview

| File | Purpose | When written | Confirmation | Opt-out |
|------|---------|--------------|--------------|---------|
| Your journal (transactions) | Add, edit, delete, clone, move, status toggles, CSV import | Only from explicit actions in the Transactions view | The edit/add forms show the full transaction before saving | `--read-only` |
| `budget.journal` (next to the journal) | Budget rules as `~ monthly` periodic transactions | Created on the first "add rule" action only — never on launch | Preview modal (file + diff) before the write | `--read-only`, or Cancel in the preview |
| `recurring.journal` (next to the journal) | Recurring transaction rules | Created on the first "add rule" action, or when the opt-in `auto_generate_recurring` generates pending transactions | Preview modal for the first rule; auto-generation writes only transactions it computed | `--read-only`, or Cancel in the preview |
| `include` lines in your journal | `include budget.journal` / `include recurring.journal` so hledger sees the rule files | Inserted together with the first rule of each kind | Preview modal (exact lines shown) | `--read-only`, or Cancel in the preview |
| `account` directives (notes) | Account notes, written into the file that owns the account's postings | Only when you save a note | Preview modal (exact lines shown) | `--read-only`, or Cancel in the preview |
| CSV rules files (e.g. `bank.csv.rules` next to the CSV) | Mapping rules for CSV import | Saved from the import wizard | The full rules content is visible and validated (hledger dry-run) before saving | `--read-only` |
| Export directory (configurable) | CSV / PDF exports of table data | On an explicit export action, after choosing file and format | The export modal asks for directory and filename | Not applicable |
| Disk cache (system cache directory) | Raw hledger output keyed by journal signature, to make restarts fast | Automatic, on first load of each query | None (transparent cache) | Delete the cache directory; it is rebuilt on demand |
| Prices cache (`~/.cache/hledger-textual/prices.journal`) | Market prices fetched via pricehist, refreshed daily | When pricehist is installed and `[prices]` tickers are configured | None (transparent cache) | Uninstall pricehist or remove the `[prices]` section |
| Config file (`~/.config/hledger-textual/config.toml`) | Theme, default commodity/period, tab order, saved filters, the "Don't ask again" choice | When you change a preference in the app | None (it is your own preference change) | Edit the file manually |

The app **never writes on launch**, never keeps a database, and only touches transactions from actions you perform in the UI.

## Directive Writes

The app only writes directives (`include` lines, `account` notes, new rule files) from explicit user actions, and **previews them first**. When you add the first budget/recurring rule or save an account note, a **"Confirm journal changes"** dialog shows:

- The human-readable **reason** (e.g. "Budget rules live in budget.journal; hledger needs the include directive to see them.")
- A **file-by-file diff**: the target file path relative to the journal directory, `**Create budget.journal (new file)**` when the file is brand-new, and the exact added (`+`) and removed (`−`) lines
- A **Don't ask again** checkbox

Confirm applies the write; **Cancel leaves every file byte-identical**.

Checking **Don't ask again** persists `confirm_directive_writes = false` in the config; setting the key back to `true` restores the prompt. When the key is `false`, writes run immediately without the modal.

Account notes are written into the **file that owns the account's postings** (respecting your `include` structure), not always the main journal.

## Atomic Journal Writes

Every journal write follows a safe atomic pattern: the file is modified, validated with `hledger check`, and the original bytes are restored on failure — the journal is never left in an invalid state. See [[Journal Structures]] for the routing rules.

## Read-Only Mode

Open the journal for viewing only — every write path listed above is disabled:

```bash
hledger-textual --read-only
```

When enabled:

- Adding, editing, deleting, cloning, moving and status toggles are refused with a toast
- Account note editing, CSV import, budget and recurring rules and the recurring auto-generation are disabled
- Sync is disabled (a download could rewrite the journal)
- The footer carries a persistent `READ-ONLY` marker
- Exports, search, saved filters, period navigation and drill-down keep working

The mode can also be enabled with `read_only = true` in the config file or the `HLEDGER_TEXTUAL_READ_ONLY=1` environment variable; the `--read-only` flag takes precedence.

## Disk Cache

Raw hledger query output is cached in the platform cache directory (`~/Library/Caches/hledger-textual` on macOS, `$XDG_CACHE_HOME/hledger-textual` on Linux), keyed by journal content and hledger version. Restarting on an unchanged journal is effectively instant. Disable it with `HLEDGER_TEXTUAL_NO_DISK_CACHE=1` or move it with `HLEDGER_TEXTUAL_CACHE_DIR=/path`. 

Market prices are cached separately in `~/.cache/hledger-textual/prices.journal` (see [[Investment Tracking]]).
