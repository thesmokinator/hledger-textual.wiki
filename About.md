# About

Press `i` from any tab to open the About modal. It shows journal metadata, application information, and tool versions — all loaded fresh each time.

## Sections

**App** — Version (with PyPI update check), author, license, and a clickable GitHub link. The update check runs automatically and results are cached for 24 hours at `~/.cache/hledger-textual/update_check.json`. If a newer version is available, a toast notification is also shown on startup.

**Journal** — Path, file size, transaction count, account count, and commodities list.

**Tools** — hledger version and pricehist installation status.

**Git** — Current branch and working tree status. This line is only visible when the journal file lives inside a git repository. See [[Git Sync]] for details.

## Key Bindings

| Key | Action |
|-----|--------|
| `Escape` / `i` | Close the About modal |
