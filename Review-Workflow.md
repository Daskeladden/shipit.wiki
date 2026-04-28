# Review Workflow

A typical code review workflow in shipit.

## 1. Open the PR

From a git repo with an open PR:
- `C-c S` then `b` — open PR for current branch
- `C-c S` then `s` — select a PR by number or search

## 2. Read the Description

The description section shows rendered markdown. Expand/collapse with `TAB`.

## 3. Review Files

Expand **Files Changed** to see the file list. Each file shows:
- Status (A/M/D/R), filename, comment count, additions/deletions
- Viewed state (checkmark when marked as reviewed)

**Navigate files:**
- `n`/`p` to move between files
- `TAB` to expand a file and see the diff
- `RET` opens the file (worktree if synced, otherwise SHA blob)
- `C-RET` opens the file from the working tree via `find-file` — LSP/xref/flycheck attach normally; echo area warns when HEAD differs from the PR head SHA
- `f` to filter (by name, comments, CODEOWNERS, viewed/unviewed)
- `T f` / `T r` toggle diff-hunk language fontification / intra-line refinement in place

**Mark progress:**
- `m` on a file to toggle viewed state (syncs with GitHub)
- `M` to mark/unmark all files
- `f` then `u` to show only unviewed files

## 4. Add Comments

**Inline comments** — expand a file, position point on a diff line:
- `M-;` opens the comment editor
- `C-c C-c` to submit, `C-c C-k` to cancel

**General comments:**
- `c` from anywhere in the PR buffer
- Or `M-;` on the General Comments section header

**Reply to comments:**
- `M-;` on an existing comment, choose "Reply"

## 5. Submit Review

- `a` — approve the PR
- `R` — request changes (opens editor for review body)

## 6. Other Actions

- `e` on a file — open ediff comparison
- `d` on a file — diff transient (plain / with inline comments / difftastic)
- `D` on a file — diff with inline comments (direct)
- `M-;` on labels/assignees — modify them
- `o` or `M-;` on the PR header — open in browser

The difftastic option in the `d` transient only shows when [difftastic](https://github.com/pkryger/difftastic.el) is installed. Difftastic gets the file via `git show` to temp files and prompts to fetch missing PR SHAs.
