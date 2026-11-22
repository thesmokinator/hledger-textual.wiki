# Journal Structures

hledger-textual supports three journal layouts. When you create a new transaction, it is automatically routed to the correct file based on the structure of your main journal.

## 1. Single file

All transactions live in one file. This is the default when no date-based `include` directives are found.

```
finances/
└── main.journal          ← all transactions here
```

New transactions are appended directly to the main journal.

## 2. Flat monthly sub-journals

One file per month, stored alongside the main journal. The main journal uses explicit `include` directives:

```
finances/
├── main.journal
│     include budget.journal
│     include recurring.journal
│     include 2025-07.journal
│     include 2025-08.journal
│     include 2026-01.journal
│     ...
├── budget.journal
├── recurring.journal
├── 2025-07.journal       ← Jul 2025 transactions
├── 2025-08.journal       ← Aug 2025 transactions
├── 2026-01.journal       ← Jan 2026 transactions
└── ...
```

**Routing**: a transaction dated `2026-03-15` is appended to `2026-03.journal`. If the file doesn't exist yet, it is created and a sorted `include 2026-03.journal` directive is inserted into the main journal.

## 3. Glob-based subdirectory layout

Sub-journals organized in year directories. The main journal uses glob includes:

```
finances/
├── main.journal
│     include budget.journal
│     include recurring.journal
│     include 2025/*.journal
│     include 2026/*.journal
├── budget.journal
├── recurring.journal
├── 2025/
│   ├── 07.journal        ← Jul 2025
│   ├── 08.journal        ← Aug 2025
│   └── ...
└── 2026/
    ├── 01.journal        ← Jan 2026
    ├── 02.journal        ← Feb 2026
    └── ...
```

**Routing**: a transaction dated `2026-03-15` is appended to `2026/03.journal`. If the year directory doesn't exist yet, it is created along with the month file and a sorted `include 2026/*.journal` directive is added to the main journal.

Since glob patterns (`*.journal`) automatically cover new files, no include update is needed when adding a month to an existing year.

## Auto-detection

hledger-textual detects the routing strategy automatically by scanning the main journal for include patterns:

| Pattern found | Strategy |
|---|---|
| `include YYYY/*.journal` | Glob-based subdirectory |
| `include YYYY-MM.journal` | Flat monthly |
| Neither | Single file (fallback) |

Detection is prioritized: glob takes precedence over flat if both patterns are present.

## Safety

All write operations (create, edit, delete) follow a safe atomic pattern:

1. Back up the target file
2. Perform the modification
3. Validate the entire journal with `hledger check`
4. On success: clean up the backup
5. On failure: restore from backup and report the error

This ensures your journal is never left in an invalid state.

## When files are created

`budget.journal`, `recurring.journal` and their `include` lines are **never created at startup**. They are only written on your first "add rule" action in the [[Budget]] or [[Recurring|Recurring Txns]] tab — and only after you confirm the preview dialog showing the exact lines to be written. See [[Files Written]] for the complete list of files the app may write.
