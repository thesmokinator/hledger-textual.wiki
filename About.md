# About

Press `?` from any tab to open the help screen — a modal with two tabs: **Shortcuts** and **About**. The About tab shows journal metadata, application information, and tool versions — all loaded fresh each time.

## About Tab

**App** — Version (with PyPI update check), author, license, and a clickable GitHub link. The update check runs automatically and results are cached for 24 hours at `~/.cache/hledger-textual/update_check.json`. If a newer version is available, a toast notification is also shown on startup.

**Journal** — Path, file size, transaction count, account count, and commodities list.

**Tools** — hledger version and pricehist installation status.

**Git** — Current branch and working tree status. This line is only visible when the journal file lives inside a git repository. See [[Sync]] for details.

## Shortcuts Tab

The Shortcuts tab lists every key binding, grouped by pane (Global, Summary, Accounts, Transactions, Budget, Recurring Txns, Reports, and the forms). The list is **generated automatically from the app's binding declarations**, so it always stays in sync with the current version.

## Key Bindings

| Key | Action |
|-----|--------|
| `?` | Open the help screen |
| `Escape` / `?` | Close the help screen |
