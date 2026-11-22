# Sync

hledger-textual supports syncing your journal with a remote via a pluggable backend. Press `s` from any tab to trigger a sync.

> Sync is **disabled in read-only mode** — a download could rewrite the journal. See [[Files Written]].

The sync backend is chosen by the `method` key in the `[sync]` section of `config.toml`:

```toml
[sync]
enabled = "true"
method = "git"   # "git" (default) or "rclone"
```

If the `[sync]` section is absent or `enabled` is not `"true"`, the `s` keybinding is hidden and sync is disabled.

---

## Git Backend

When `method = "git"`, hledger-textual performs a full commit → pull → push cycle using git.

### How It Works

1. Press `s` — a confirmation dialog appears
2. Confirm to start the sync
3. hledger-textual runs the following git commands:
   - `git add` the journal file (and `budget.journal` if present)
   - `git commit` with an automatic timestamped message (skipped if nothing changed)
   - `git pull --rebase` to fetch remote changes
   - `git push` to push local commits
4. A notification shows the result

No extra configuration keys are needed beyond `method = "git"`.

### About Modal

When the journal is inside a git repository, the [[About]] modal shows a **Git** line with the current branch name and working tree status (e.g. "Clean" or "3 changed files"). This line is automatically hidden for non-git journals.

### Conflict Handling

If `git pull --rebase` encounters a merge conflict, hledger-textual automatically aborts the rebase (`git rebase --abort`) and displays an error notification. You will need to resolve the conflict manually in a terminal.

### Safety

- **Authentication**: `GIT_TERMINAL_PROMPT=0` is set to prevent git from prompting for credentials. If authentication fails, a notification is shown instead of hanging.
- **Timeout**: All git commands have a 30-second timeout.
- **Non-git repositories**: If the journal is not in a git repo, pressing `s` shows a "Not a git repository" warning.

---

## rclone Backend

When `method = "rclone"`, hledger-textual uses [rclone](https://rclone.org) to copy journal files to and from any cloud storage rclone supports (Google Drive, S3, Dropbox, SFTP, etc.).

### Configuration

```toml
[sync]
enabled = "true"
method = "rclone"
remote = "gdrive"          # rclone remote name (from rclone config)
path = "hledger-backup"    # destination path on the remote
```

`remote` must match a remote name already configured in rclone (`rclone config`). `path` is the folder on that remote where `*.journal` files will be stored.

### How It Works

Pressing `s` opens a dialog with two choices:

- **Upload** — copies all `*.journal` files from your journal directory to `<remote>:<path>` using `rclone copy`
- **Download** — copies all `*.journal` files from `<remote>:<path>` back to your journal directory (a local backup is created before overwriting)

A notification shows the result or any error.

### Prerequisites

- rclone must be installed and available on your `PATH` (`rclone version` should work)
- At least one remote must be configured via `rclone config`
- `RCLONE_ASK_PASSWORD=false` is set automatically to prevent interactive prompts
