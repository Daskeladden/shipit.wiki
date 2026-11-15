# Keybindings

## PR Buffer

| Key | Action |
|-----|--------|
| `TAB` | Expand/collapse section |
| `S-TAB` | Cycle section visibility |
| `RET` | Open the file at point. With a worktree at the head of the pull request, the file opens in review mode. Without a worktree, the file opens read-only at the head commit |
| `C-RET` | Open the file at point in review mode, at the line of the diff. Without a worktree, ask to create one |
| `SPC` | Menu of the commands of the buffer. `SPC` closes it |
| `M-;` | Context action (dwim) |
| `n` / `p` | Next/previous section |
| `g` / `r` | Refresh buffer |
| `G` | Hard refresh: clear the caches and fetch again |
| `q` | Quit |
| `Q` | Quit and kill buffer |
| `c` | Edit the draft comment at point |
| `a` | Approve PR or apply suggestion |
| `R` | Request changes |
| `k` | Delete the comment or the draft comment at point |
| `S` | Submit the draft comments as one review |
| `K` | Discard all draft comments, after a question |
| `M-m` | Merge menu |
| `e` | Ediff file at point |
| `d` | Diff transient (plain / with comments / difftastic) |
| `D` | Diff with inline comments (direct) |
| `s` | Select different PR |
| `f` | Filter files |
| `m` | Toggle file viewed state |
| `M` | Mark/unmark all files viewed |
| `+` | Load more files |
| `Z` | Worktree menu (see below) |
| `T f` | Toggle diff-hunk fontification |
| `T r` | Toggle intra-line diff refinement |
| `L` | Toggle timestamp format |
| `O` | Toggle the order of the section at point: oldest first or newest first |
| `v` / `V` | Show the next view / choose a view by its name |
| `M-w` | Copy URL or region |
| `C-u M-w` | On a code block, copy the code of the block |
| `o` | Open in browser |
| `w` | Repository subscription menu (see below) |
| `$` | Show the git commands that shipit ran |
| `?` | Help |

### Worktree menu (`Z`)

| Key | Action |
|-----|--------|
| `c` | Check out the pull request in a worktree |
| `s` | Sync the worktree with the head of the pull request |
| `l` | Pull the LFS files of the paths that the pull request changes |
| `L` | Pull all LFS files in the worktree |
| `i` | Pull the LFS files of the paths that you choose |
| `d` | Delete the worktree |
| `o` | Open the worktree directory |

`s` and `d` act only on a worktree that shipit made. Your own worktree stays as it is. See [[Review Workflow]].

## Notifications Buffer

| Key | Action |
|-----|--------|
| `TAB` | Expand/collapse notification |
| `RET` | Open PR/issue/workflow-run directly |
| `M-;` | Action menu |
| `n` / `p` | Next/previous notification |
| `SPC` | Filter transient. `SPC` closes it |
| `m` | Mark transient (see below) |
| `f` | Filter transient (see below) |
| `z` | Snooze transient (see below) |
| `Z` | List snoozes / unsnooze |
| `w` | Subscription transient |
| `g` | Refresh (interactive `g` bypasses ETag cache) |
| `M-n` / `M-p` | Next / previous page (all scope) |
| `M-<` / `M->` | First / last page (all scope) |
| `P` | Go to a page (all scope) |
| `s` | Toggle the scope: unread or all |
| `!` | Toggle the actionable-only filter |
| `G` | Toggle group by repository |
| `t` / `c` | Set / clear the text filter |
| `r` / `R` | Select / clear repositories |
| `y` / `Y` | Select / clear types |
| `e` / `E` | Select / clear states |
| `o` / `O` | Select / clear Jira components |
| `a` / `A` | Set / clear the since filter |
| `b` / `B` | Set / clear the before filter |
| `x` | Clear all filters |
| `L` | Toggle timestamp format |
| `M-w` | Copy URL |
| `$` | Show the git commands that shipit ran |
| `q` | Quit |

Each mark waits `shipit-notifications-mark-undo-window-seconds` before it goes to the server. In that time, your undo key takes the mark back.

### Mark transient (`m`)

| Key | Action |
|-----|--------|
| `m` | Mark notification at point as read |
| `M` | Mark all as read (live strike-through preview) |
| `r` | Mark the notifications that match a regexp as read (live preview) |
| `Z` | Mark merged and closed pull requests as read |
| `N` | Mark all non-actionable as read |
| `A` | Mark all actionable as read |
| `+` | Add auto-mark rule prefilled from row at point |
| `a` | Auto-mark rules menu (see below) |

`N` / `A` operate on visible rows by default. `M` on the snoozed-group heading scopes to that group.

### Auto-mark rules menu (`m a`)

| Key | Action |
|-----|--------|
| `a` | Add a rule, step by step |
| `+` | Add a rule from the notification at point |
| `l` | Show the list of rules |
| `d` | Remove a rule |
| `X` | Clear all rules |
| `p` | Toggle the mute of noise from pull requests that are not yours |
| `c` | Open the customize buffer of the rules |
| `q` | Back |

### Filter transient (`f` or `SPC`)

| Key | Action |
|-----|--------|
| `s` | Toggle the scope: unread or all |
| `G` | Toggle group by repository |
| `<` / `>` | First / last page (all scope) |
| `P` | Go to a page |
| `r` / `R` | Select / clear repositories |
| `b` / `B` | Set / clear the before filter |
| `a` / `A` | Set / clear the since filter |
| `y` / `Y` | Select / clear types |
| `e` / `E` | Select / clear states |
| `n` / `N` | Select / clear reasons |
| `o` / `O` | Select / clear Jira components |
| `t` / `c` | Set / clear the text filter |
| `!` | Toggle actionable only |
| `m` | Mark transient |
| `g` | Refresh now |
| `x` | Clear all filters |
| `q` / `SPC` | Quit |

The repository, type, state, reason and component selectors each keep a list of the rows to show. A selection adds the item to that list, or takes it out. With `C-u`, a selection does the same for a list of the rows to hide.

### Snooze transient (`z`)

| Key | Action |
|-----|--------|
| `s` | Snooze for `shipit-notifications-snooze-default-hours` |
| `1` / `4` / `8` | Snooze 1h / 4h / 8h |
| `d` | Snooze 1 day |
| `c` | Custom duration (prompt) |
| `p` | Permanent (ignore until manually unsnoozed) |
| `l` | List snoozes |
| `t` | Show or hide the section of snoozed rows |
| `C` | Clear all snoozes |
| `q` | Quit |

`c` asks for the number of hours. A fraction works, such as `0.5` for 30 minutes. `0` snoozes the row until you unsnooze it.

## Issue Buffer

| Key | Action |
|-----|--------|
| `RET` | Context action (open link, load more, etc.) |
| `SPC` | Menu of the commands of the buffer. `SPC` closes it |
| `M-;` | Context action (dwim) |
| `f` | Filter comments (author, date, text, reactions, bots) |
| `l` | Jump to Load more and open transient menu |
| `b` | Branch menu: create a branch from the issue (see below) |
| `w` | Manage repo/thread subscriptions |
| `R` | Toggle load direction (recent-first / oldest-first) |
| `O` | Toggle the order of the section at point: oldest first or newest first |
| `v` / `V` | Show the next view / choose a view by its name |
| `n` / `p` | Next/previous section |
| `g` / `r` | Refresh |
| `o` | Open in browser |
| `L` | Toggle timestamp format |
| `M-w` | Copy URL (on the header line) |
| `$` | Show the git commands that shipit ran |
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

### Branch menu (`b`)

| Key | Action |
|-----|--------|
| `c` | Create the branch. The working tree stays on its branch |
| `w` | Copy the branch name |
| `b` | Set the base ref |
| `t` | Set the template of the branch name |
| `d` | Set the repository directory |
| `q` | Quit |

## Actions Run Buffer

| Key | Action |
|-----|--------|
| `TAB` | Expand/collapse steps |
| `RET` | Context action |
| `M-;` | Actions menu (save log, timestamps, gap navigation) |
| `L` | Timestamps menu |
| `b` | Open in browser |
| `o` | Open the item at point in the browser: the run, a job or a step |
| `S` | Save raw log |
| `W` | Open workflows list |
| `M-w` | Copy URL |
| `g` | Refresh |
| `$` | Show the git commands that shipit ran |
| `q` | Quit |

## Workflows List Buffer

| Key | Action |
|-----|--------|
| `TAB` | Expand/collapse section |
| `RET` | Context action |
| `M-;` | Context action (dwim) |
| `L` | Timestamps menu |
| `b` | Open in browser |
| `o` | Open the item at point in the browser: a workflow, a run, a job or a step |
| `v` | Draw the run at point on a time axis, on a canvas |
| `f` | Filter menu |
| `+` | Fetch more |
| `M-w` | Copy URL |
| `g` | Refresh |
| `$` | Show the git commands that shipit ran |
| `q` | Quit |

## Files Filter (`f` in PR buffer)

`f` works in the Files Changed section.

| Key | Action |
|-----|--------|
| `f` | Filter by filename |
| `c` | Files with comments |
| `o` | Files I own (CODEOWNERS) |
| `v` | Viewed files |
| `u` | Unviewed files |
| `d` | Files with draft comments |
| `h` | Hide the file at point |
| `H` | Hide the files whose name contains a text |
| `x` | Clear the filter and show the hidden files |
| `q` | Quit |

## PR Linked Issue Section

The Issue section on a PR buffer has its own DWIM transient (see [[Linked Issues]]):

| Key | Action |
|-----|--------|
| `RET` / `M-;` | Open actions transient (heading or body) |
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
| `RET` | Open issue / configure board ID. On a board heading, draw the board on a canvas |
| `M-;` | Actions menu (board, create-issue, refresh) |
| `f` | Filter transient (Issues section only) |
| `l` | Load more (Issues section only) |
| `K` | Draw the board at point as cards on a canvas |
| `C-x C-q` | Toggle edit mode |
| `M-n` / `M-p` | In edit mode: stage a move of the card at point to the next / previous column |
| `C-c C-c` | Send the staged moves |
| `C-c C-k` | Drop the staged moves |
| `o` | Open in browser |
| `g` | Refresh |
| `$` | Show the git commands that shipit ran |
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

## Stacked Preview

`M-x shipit-stacked-preview`, `P` in the main menu, or `S` in the preview of a pull request opens the stacked preview. See [[Stacked Pull Requests]].

| Key | Action |
|-----|--------|
| `s` | Divide the layer at the commit at point, or join the two layers that meet there |
| `RET` | Open the layer at point: its pull request, or the preview to submit it. On the base, pick another base |
| `C-/` | Undo the last division, join or change of the base |
| `b` | Branch menu (see below) |
| `P` | Push menu (see below) |
| `r` | Rebase menu (see below) |
| `R` | Build the stack of pull requests again on the forge |
| `v` | Draw the stack on a canvas |
| `g` | Fetch, then read the commits and the pull requests again |
| `$` | Show the git commands that shipit ran |
| `q` | Quit |

On the canvas of `v`, `RET` opens the layer, `g` reads the stack again, and `P` opens the push menu.

### Branch menu (`b`)

| Key | Action |
|-----|--------|
| `c` | Create the layer branches |
| `m` | Rename the layer at point |
| `a` | Suggest a name for the layer at point. Another package must set `shipit-branch-name-suggester` (see [[Extending shipit]]) |

### Push menu (`P`)

| Key | Action |
|-----|--------|
| `-f` | Force with lease |
| `-n` | Dry run |
| `-h` | Skip the hooks (`--no-verify`) |
| `p` | Push the layer at point and the layers below it |
| `P` | Push every layer |

### Rebase menu (`r`)

| Key | Action |
|-----|--------|
| `-A` | Autostash (on by default) |
| `-i` | Interactive |
| `b` | Rebase the stack onto the newest base, and leave the merged layers out |
| `o` | Rebase onto the copies on the remote, after a bot rebased them |
| `f` | Fold the fixup commits into their layers |
| `r` / `s` / `a` | Continue / skip / abort a rebase that stopped |

The menu shows its plan first, and only the actions that apply. While a rebase is stopped, the menu shows only `r`, `s` and `a`.

## Review Mode

If the pull request has a worktree at its head, `RET` on a file opens review mode. `C-RET` opens it at the line of the diff. The keys of review mode are in the legend window at the bottom of the frame. Select that window, then press a key. See [[Review Workflow]].

| Key | Action |
|-----|--------|
| `n` / `p` | Next / previous hunk |
| `M-n` / `M-p` | Newer / older commit of the file |
| `\|` | Show or hide the previous version beside the file |
| `s` | Choose the side that `M-n` / `M-p` walk |
| `v` / `V` | Page down / up |
| `C-n` / `C-p` | Next / previous line |
| `C-l` | Recenter |
| `o` | Toggle the diff overlays |
| `i` | Toggle the inline comments |
| `m` | Toggle the commit message |
| `b` | Toggle blame |
| `t` | Toggle the file timeline |
| `e` | Ediff the two sides |
| `c n` / `c p` | Next / previous comment |
| `c a` | Add an inline comment |
| `c e` | Edit the comment at point |
| `c r` | Reply to the comment at point |
| `c R` | React to the comment at point |
| `c s` | Suggest a change from your edits |
| `r` | Review menu (see below) |
| `?` | Show one line of keys, or all keys |
| `$` | Show the git commands that shipit ran |
| `q` | Quit the review session |

`shipit-review-mode-map` binds no keys in the file buffer. You can bind your own keys there, for example to `shipit-review-menu`.

### Review menu (`r`)

| Key | Action |
|-----|--------|
| `n` / `p` | Next / previous commit |
| `M` / `N` | Extend the range to the left / right |
| `=` | Reset to the full range |
| `c` | Compare target menu: base, HEAD, previous or a custom SHA |
| `d` | Diff in the main window |
| `e` | Ediff against the newest commit of the file |
| `t` | File timeline |
| `v` | View the file at the current commit |
| `i` | Toggle the inline comments |
| `b` | Toggle blame |
| `q` | Quit the menu |

### File timeline

| Key | Action |
|-----|--------|
| `RET` | View the file at the commit on the line |
| `=` | Ediff the file at that commit against HEAD |
| `m` | Mark the commit on the line for a comparison |
| `c` | Ediff the marked commit against the commit on the line |
| `b` | Blame the file at the commit on the line |
| `g` | Refresh |
| `$` | Show the git commands that shipit ran |
| `q` | Quit |

## Branches Buffer

`M-x shipit-branches`, or `B` in the main menu, opens the branches buffer. See [[Repositories]].

| Key | Action |
|-----|--------|
| `RET` | Open the branch at point: its pull request, the repository page for the default branch, or a view of how the branch differs from the default branch. On a group heading, fold or unfold the group |
| `f` | Filter the branches by name or author as you type |
| `o` | Open the page of the branch in the browser |
| `M-w` | Copy the name of the branch |
| `w` | Watch the repository for new branches, or stop |
| `L` | Toggle timestamp format |
| `g` | Refresh |
| `SPC` | Menu of the commands. `SPC` closes it |
| `q` | Quit |

The menu also has `c` to compare the branch in the browser, `y` to copy its name and `u` to copy its URL. In the view of a branch, `o` opens the compare page in the browser, or the commit at point.

## Explore Buffer

`M-x shipit-explore`, or `e` in the main menu, opens the explore buffer. See [[Repositories]].

| Key | Action |
|-----|--------|
| `RET` | Open the repository of the line. A release opens the releases of its repository at its tag |
| `SPC` / `f` | Menu of what the feed shows. `SPC` closes it |
| `L` | Toggle timestamp format |
| `g` | Refresh |
| `q` | Quit |

### Explore menu (`SPC` or `f`)

| Key | Action |
|-----|--------|
| `s` | Show or hide the stars |
| `f` | Show or hide the forks |
| `c` | Show or hide the new repositories |
| `r` | Show or hide the releases |
| `p` | Show or hide the repositories that were made public |
| `a` | Choose whose repositories: all, yours or those of others |
| `g` | Refresh |
| `SPC` | Close |

## Repository Page

`H` in the main menu opens the page of a repository. See [[Repositories]].

| Key | Action |
|-----|--------|
| `RET` | Open the item at point: a pull request, an issue, a discussion, a link or a file. On Load more, load more items. Elsewhere, expand or collapse the section |
| `SPC` / `M-;` | Context action. On the subscription line, open the subscription menu |
| `f` | Filter the pull requests, issues or discussions section: `f` by title, `m` mine, `x` clear |
| `+` | Load more closed items in the section at point |
| `w` | Repository subscription menu (see below) |
| `o` | Open the repository in the browser |
| `M-w` | Copy the URL of the repository on the header, or the region |
| `g` / `r` | Refresh |
| `$` | Show the git commands that shipit ran |
| `q` | Quit |

### Repository subscription menu (`w`)

`w` opens this menu in a PR buffer, an issue buffer, the notifications buffer and the repository page.

| Key | Action |
|-----|--------|
| `w` | Watch the repository |
| `p` | Get only the notifications where you take part |
| `i` | Ignore the repository |
| `s` | Star or unstar the repository |
| `M` | Mute the noise of pull requests that are not yours, in this repository |
| `t` | Subscribe to or unsubscribe from this pull request or issue |
| `T` | Mute the noise of this pull request of another author |

If the forge has stars, the menu shows `s`. On one pull request, issue or discussion, the menu shows `t`. On one pull request, it also shows `T`.
