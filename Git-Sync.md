# Git Sync

If your journal file lives inside a git repository, you can commit, pull, and push changes directly from the TUI by pressing `s` from any tab.

## How It Works

1. Press `s` — a confirmation dialog appears
2. Confirm to start the sync
3. hledger-textual runs the following git commands:
   - `git add` the journal file (and `budget.journal` if present)
   - `git commit` with an automatic timestamped message (skipped if nothing changed)
   - `git pull --rebase` to fetch remote changes
   - `git push` to push local commits
4. A notification shows the result

## Info Tab

When the journal is inside a git repository, the [[Info]] tab shows a **Git** section with the current branch name and working tree status (e.g. "Clean" or "3 changed files"). This section is automatically hidden for non-git journals.

## Conflict Handling

If `git pull --rebase` encounters a merge conflict, hledger-textual automatically aborts the rebase (`git rebase --abort`) and displays an error notification. You will need to resolve the conflict manually in a terminal.

## Safety

- **Authentication**: `GIT_TERMINAL_PROMPT=0` is set to prevent git from prompting for credentials. If authentication fails, a notification is shown instead of hanging.
- **Timeout**: All git commands have a 30-second timeout.
- **Non-git repositories**: If the journal is not in a git repo, pressing `s` shows a "Not a git repository" warning.
