# Keybindings

## PR Buffer

| Key | Action |
|-----|--------|
| `TAB` | Expand/collapse section |
| `S-TAB` | Cycle section visibility |
| `RET` | Open file at point (worktree-aware; falls back to SHA blob) |
| `C-RET` | Open file from working tree via `find-file` (LSP/xref work) |
| `SPC` | Context action (dwim) |
| `M-;` | Context action (dwim) |
| `n` / `p` | Next/previous section |
| `g` / `r` | Refresh buffer |
| `q` | Quit |
| `Q` | Quit and kill buffer |
| `c` | Add comment |
| `a` | Approve PR or apply suggestion |
| `R` | Request changes |
| `e` | Ediff file at point |
| `d` | Diff transient (plain / with comments / difftastic) |
| `D` | Diff with inline comments (direct) |
| `s` | Select different PR |
| `f` | Filter files |
| `m` | Toggle file viewed state |
| `M` | Mark/unmark all files viewed |
| `+` | Load more files |
| `T f` | Toggle diff-hunk fontification |
| `T r` | Toggle intra-line diff refinement |
| `L` | Toggle timestamp format |
| `M-w` | Copy URL or region |
| `?` | Help |

## Notifications Buffer

| Key | Action |
|-----|--------|
| `TAB` | Expand/collapse notification |
| `RET` | Open PR/issue/workflow-run directly |
| `M-;` | Action menu |
| `n` / `p` | Next/previous notification |
| `m` | Mark transient (see below) |
| `f` | Filter transient (see below) |
| `z` | Snooze transient (see below) |
| `Z` | List snoozes / unsnooze |
| `w` | Subscription transient |
| `g` | Refresh (interactive `g` bypasses ETag cache) |
| `L` | Toggle timestamp format |
| `M-w` | Copy URL |
| `q` | Quit |

### Mark transient (`m`)

| Key | Action |
|-----|--------|
| `m` | Mark notification at point as read |
| `M` | Mark all as read (live strike-through preview) |
| `N` | Mark all non-actionable as read |
| `A` | Mark all actionable as read |
| `a` | Add auto-mark rule prefilled from row at point |

`N` / `A` operate on visible rows by default. `M` on the snoozed-group heading scopes to that group.

### Filter transient (`f`)

Three columns: **View** (group-by, sort), **Selector** (repo, scope), **Filter** (type, state, reason, Jira component). Selectors hold list-valued allow + deny — toggle to add to allow, `C-u` toggle to add to deny.

### Snooze transient (`z`)

| Key | Action |
|-----|--------|
| `1` / `4` / `8` | Snooze 1h / 4h / 8h |
| `d` | Snooze 1 day |
| `c` | Custom duration (prompt) |
| `p` | Permanent (ignore until manually unsnoozed) |
| `l` | List snoozes |
| `C` | Clear all snoozes |

Prefix arg before `z` sets hours; fractions allowed (`C-u 0.5 z` for 30 minutes).

## Issue Buffer

| Key | Action |
|-----|--------|
| `RET` | Context action (open link, load more, etc.) |
| `M-;` | Context action (dwim) |
| `f` | Filter comments (author, date, text, reactions, bots) |
| `l` | Jump to Load more and open transient menu |
| `b` | Branch creation transient (Jira issues) |
| `w` | Manage repo/thread subscriptions |
| `R` | Toggle load direction (recent-first / oldest-first) |
| `n` / `p` | Next/previous section |
| `g` / `r` | Refresh |
| `o` | Open in browser |
| `L` | Toggle timestamp format |
| `M-w` | Copy URL |
| `q` | Quit |
| `Q` | Quit and kill buffer |

### Load More Transient (`l` or `RET` on Load more)

| Key | Action |
|-----|--------|
| `RET` | Load next batch |
| `a` | Load all comments |
| `n` | Load N comments (prompt) |
| `r` | Toggle direction (recent-first / oldest-first) |

### Comment Filter Transient (`f`)

| Key | Action |
|-----|--------|
| `a` | Filter by author |
| `d` | Since date (last N days) |
| `s` | Search text |
| `b` | Hide/show bot comments |
| `r` | Min total reactions |
| `+` | Min positive reactions |
| `-` | Min negative reactions |
| `c` | Clear all filters |

## Actions Run Buffer

| Key | Action |
|-----|--------|
| `TAB` | Expand/collapse steps |
| `RET` | Context action |
| `M-;` | Navigation menu |
| `L` | Timestamps menu |
| `b` | Open in browser |
| `S` | Save raw log |
| `W` | Open workflows list |
| `M-w` | Copy URL |
| `g` | Refresh |
| `q` | Quit |

## Workflows List Buffer

| Key | Action |
|-----|--------|
| `TAB` | Expand/collapse section |
| `RET` | Context action |
| `M-;` | Context action (dwim) |
| `L` | Timestamps menu |
| `b` | Open in browser |
| `f` | Filter menu |
| `+` | Fetch more |
| `M-w` | Copy URL |
| `g` | Refresh |
| `q` | Quit |

## Files Filter (`f` in PR buffer)

| Key | Action |
|-----|--------|
| `f` | Filter by filename |
| `c` | Files with comments |
| `o` | Files I own (CODEOWNERS) |
| `v` | Viewed files |
| `u` | Unviewed files |
| `x` | Clear filter |
| `q` | Quit |

## PR Linked Issue Section

The Issue section on a PR buffer has its own DWIM transient (see [[Linked Issues]]):

| Key | Action |
|-----|--------|
| `RET` / `SPC` / `M-;` | Open actions transient (heading or body) |
| RET on `Status:` line | Short-circuit to transition picker |

### Linked Issue transient

| Key | Action |
|-----|--------|
| `l` | Link to issue… (dynamic Jira search) |
| `c` | Clear manual override |
| `o` | Open issue buffer |
| `b` | Browse externally |
| `y` | Copy URL |
| `t` | Transition status… |
| `n` | New issue & link (opens rich create buffer) |
| `g` | Refresh details |

## Atlassian Dashboard

See [[Atlassian Dashboard]] for the full cheat sheet. Quick keys:

| Key | Action |
|-----|--------|
| `TAB` | Expand/collapse section |
| `RET` | Open issue / configure board ID |
| `M-;` | Actions menu (board, create-issue, refresh) |
| `f` | Filter transient (Issues section only) |
| `l` | Load more (Issues section only) |
| `o` | Open in browser |
| `g` | Refresh |
| `q` | Quit |

### Filter transient (`f` on Issues section)

| Key | Filter |
|-----|--------|
| `a` | Assignee (dynamic completion) |
| `r` | Reporter (dynamic completion) |
| `y` | Issue Type |
| `s` | Status (dynamic completion) |
| `p` | Priority |
| `R` | Resolution |
| `m` | Component (dynamic completion) |
| `t` | Text search |
| `c` | Comment contains |
| `h` | Has any comment |
| `u` / `U` | Updated since / before |
| `n` / `N` | Created since / before |
| `S` | Sort order |
| `RET` | Apply |
| `C` | Clear filter |

## Code References (in code buffers with `shipit-code-refs-mode`)

| Key       | Action                                   |
|-----------|------------------------------------------|
| `RET`     | Open the issue in shipit (on a ref)      |
| `C-u RET` | Show the code-refs action menu            |
| `M-;`     | Show the code-refs action menu            |
| `mouse-1` | Open the issue in shipit                 |

When typing `PRJ-` inside a comment, the auto-picker opens a completion prompt; see [[Code Refs]] for the full action list and the insert-format placeholders.

Manual insertion from anywhere in a comment:

```
M-x shipit-code-refs-insert-issue-key
```
