# Tab 7 — Info

Displays journal statistics, configuration, and application metadata in a two-column layout.

## Left Column

**Journal** — Path, file size, transaction count, account count, and commodities list.

**Configuration** — Config file path and current theme name.

## Right Column

**About** — Application name, version, author, license, and repository URL.

**hledger** — hledger version and pricehist installation status.

**Git** — Current branch and working tree status. This section is only visible when the journal file lives inside a git repository. See [[Git Sync]] for details.

## Theme Picker

Press `t` to open the theme picker dialog. Select a theme from the list and press `Enter` to apply it. The theme is persisted to `config.toml` automatically. Press `Escape` to cancel.

Available themes: textual-dark, textual-light, nord, dracula, gruvbox, catppuccin-mocha, catppuccin-latte, tokyo-night, monokai, flexoki, solarized-light, textual-ansi.

## Key Bindings

| Key | Action |
|-----|--------|
| `s` | [[Git Sync]] |
| `t` | Open theme picker |
| `q` | Quit |
