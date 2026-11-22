# CSV Import

Import transactions from a CSV file exported by your bank. The import flow guides you through a five-step wizard that auto-detects your file format, maps columns to journal fields, and lets you define categorisation rules before appending the transactions to your journal.

## Starting the Import

From the **Transactions** tab, press `i` to start the import flow.

You will be prompted to select a CSV file. After selecting the file, the **Rules Manager** opens.

## Rules Manager

The Rules Manager lists all previously saved rules files for the current journal. Rules files are stored in a `rules/` subdirectory alongside your journal (or in the directory configured via `[import] rules_dir` in [[Configuration]]).

| Button | Action |
|--------|--------|
| `+ New` | Create a new rules file via the wizard |
| `Use selected` | Import using the selected rules file directly |
| `Edit` | Re-open the wizard to modify the selected rules file |
| `Delete` | Permanently delete the selected rules file |

If no rules files exist yet, the manager opens the wizard automatically.

## Import Wizard

The wizard walks through five steps, shown on a **progress strip** at the top indicating the current step. You can navigate back and forward freely with **Back** / **Next** or with `Ctrl+N` / `Ctrl+P`. Focus jumps to the first input field on entering each step.

### Step 1 — CSV Preview

A preview of the first 10 rows of your CSV file. Two settings control how the file is parsed:

| Setting | Description |
|---------|-------------|
| Separator | Column delimiter: comma, semicolon, tab, or pipe. Auto-detected on open. |
| Header row | Whether the first row contains column names. Auto-detected on open. |

Changing either setting immediately refreshes the preview.

### Step 2 — Column Mapping

Map each CSV column to a hledger journal field. The wizard auto-detects common mappings based on column names and sample values, and marks each suggested mapping with a badge so you can see which fields were auto-detected. Validation prevents proceeding until the required fields are mapped.

| Field | Description |
|-------|-------------|
| `date` | Transaction date (required) |
| `date2` | Secondary date |
| `status` | Cleared/pending status |
| `code` | Transaction code or reference |
| `description` | Transaction description |
| `comment` | Inline comment |
| `amount` | Single amount column (positive = income, negative = expense) |
| `amount-in` | Credit / incoming amount column |
| `amount-out` | Debit / outgoing amount column |
| `currency` | Currency/commodity column |
| `account1` | Override the source account per-row |
| `account2` | Override the destination account per-row |
| `(skip)` | Ignore this column |

At least `date` and one of `amount` / `amount-in` must be mapped to proceed.

### Step 3 — Settings

Configure the basic parameters for the rules file:

| Field | Description |
|-------|-------------|
| Rules name | A human-readable label saved with the rules file (e.g. `UniCredit Checking`) |
| Bank account | The source account for all imported transactions (e.g. `assets:bank:checking`) |
| Currency | Default commodity for amounts (pre-filled from [[Configuration]]) |
| Date format | `strftime` format string for parsing dates (e.g. `%d/%m/%Y`). Auto-detected from sample values. |

### Step 4 — Categorisation Rules

Define pattern-based rules to automatically assign a destination account when a description matches a regular expression.

Each rule has two fields:

- **Pattern** — a regular expression matched against the transaction description (e.g. `grocery|supermarket`)
- **Account** — the destination account to assign when the pattern matches (e.g. `expenses:groceries`)

Use **[+] Add rule** and **[-] Remove last** to manage the list. Unmatched transactions fall back to `expenses:unknown` or `income:unknown`.

### Step 5 — Review & Save

The generated rules file content is shown in a text editor. You can make manual adjustments directly before saving.

The rules content follows [hledger CSV rules file syntax](https://hledger.org/hledger.html#csv-format). Clicking **Save & Continue** validates the rules against hledger before saving, and reports any syntax errors.

## Import Preview

After saving the rules file, a preview screen shows all transactions that will be imported. Review the list and confirm to append them to your journal, or go back to adjust the rules.

## Rules File Storage

Rules files are saved as `.rules` files in the `rules/` subdirectory alongside your journal:

```
~/finances/
├── 2026.journal
└── rules/
    ├── unicredit-checking.rules
    └── revolut.rules
```

The storage directory can be overridden in [[Configuration]]:

```toml
[import]
rules_dir = "~/Documents/hledger-rules"
```

## Key Bindings

| Key | Action |
|-----|--------|
| `i` | Start CSV import |
| `Ctrl+N` / `Ctrl+P` | Next / previous wizard step |
| `Escape` | Cancel / close wizard |