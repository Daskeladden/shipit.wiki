# Review Workflow

A typical code review in shipit, from opening a pull request to merging it.

## 1. Open the PR

From a git repository with an open pull request, run `M-x shipit`. The main menu opens:
- `b` opens the pull request of the current branch.
- `s` selects a pull request by number or by a search.

In the pull request buffer, `SPC` opens a menu of the commands of the buffer. Press `SPC` again to close the menu. `M-;` opens the actions for the thing at point.

## 2. See What Waits for You

The page has views. `v` shows the next view, and `V` asks for a view by its name. The normal view shows the whole page.

The overview shows:
- the title, and the State and Approval lines
- the section "Waiting for you"
- the checks

"Waiting for you" lists the reviews that ask for changes, the review threads and the general comments that wait for your answer:
- A review that asks for changes shows only on your own pull request.
- If a thread is not resolved and its newest comment is not yours, the thread waits for you.
- If a general comment came after your last general comment, it waits for you.
- On a pull request of someone else, only the threads and comments where you wrote can wait for you.

If nothing waits, the section says "Nothing waits for you". In the overview, the checks that passed or were skipped stay folded. A check that fails, runs or waits stays in sight.

`shipit-page-view` sets the view that a session starts with. `shipit-page-views` names the views and the parts of the page that each view shows.

## 3. Read the Description

The description section shows rendered markdown. Expand/collapse with `TAB`.

`O` on the general comments toggles their order between the oldest first and the newest first.

## 4. Review Files

Expand **Files Changed** to see the file list. Each file shows:
- Status (A/M/D/R), filename, comment count, additions/deletions
- Viewed state (checkmark when marked as reviewed)

**Navigate files:**
- `n`/`p` to move between files
- `TAB` to expand a file and see the diff
- `RET` opens the file. If the pull request has a worktree at its head, the file opens in review mode (see step 5). Without a worktree, the file opens read-only, as it is at the head of the pull request.
- `C-RET` opens the file in review mode, at the line of the diff (see step 5).
- `T f` / `T r` toggle diff-hunk language fontification / intra-line refinement in place

**Filter and hide files:**
- `f` opens the filter menu. You must press it inside Files Changed.
- `f` then `f`, `c` or `o` shows only the files that match a name, that have comments, or that you own in CODEOWNERS.
- `f` then `v`, `u` or `d` shows only the viewed files, the unviewed files, or the files with drafts.
- `f` then `h` hides the file at point. `f` then `H` hides each file whose name contains a text, such as `.lock`.
- `f` then `x` clears the filter and shows the hidden files again.

**Mark progress:**
- `m` on a file to toggle viewed state (syncs with GitHub)
- `M` to mark/unmark all files
- `f` then `u` to show only unviewed files

## 5. Review a File in a Worktree

A worktree is a second checkout of the repository at the head of the pull request. A file from the worktree opens in review mode. Review mode shows the file with a legend of its keys at the bottom of the frame.

`C-RET` on a file or on a diff line opens the file in review mode, at the line of the diff. If the pull request has no worktree, `C-RET` asks "No worktree for PR #12. Create one for review mode?":
- If you answer `y`, shipit makes the worktree in the background. The Worktree section shows the progress. Then the file opens at the line.
- If you answer `n`, the file of your clone opens, without review mode.

If your clone is at the head of the pull request, `C-RET` does not ask. It opens the file of your clone.

shipit makes its worktrees in the folder that `shipit-worktree-directory` names, `.worktrees/` in the clone by default. It adds that folder to the exclude file of the clone, `.git/info/exclude`. So `git status` in the clone shows no change, and the `.gitignore` of the repository stays as it is.

shipit also uses a worktree that you made yourself. That worktree must have the head branch of the pull request checked out, or be at its head commit. If your worktree is not at the head, `C-RET` asks where to open the file from: your worktree, or a new review worktree. The Worktree section names the worktree in use, and says whether it is yours or made by shipit.

If the worktree is not at the head of the pull request, `RET` asks how to open the file: from the worktree, or read-only at the head of the pull request. For a worktree that shipit made, `RET` also offers to sync the worktree first.

`Z` opens the worktree menu. "Sync worktree" and "Delete worktree" act only on a worktree that shipit made. Your own worktree stays as it is.

### Keys of Review Mode

The keys work in the legend window. Review mode binds no key in the buffer of the file.

| Key | Action |
|-----|--------|
| `n` / `p` | Next / previous hunk |
| `M-n` / `M-p` | Newer / older commit that changed the file |
| `\|` | Show or hide the previous version beside the file |
| `s` | Choose the side that `M-n` and `M-p` walk |
| `e` | Run ediff on the two sides |
| `t` | Show or hide the timeline of the commits that changed the file |
| `c a` | Add an inline comment on the line at point |
| `r` | Open the review menu |
| `?` | Show all keys, or the short legend again |
| `q` | End the review session |

Example: review `src/coffee.c` of pull request #12.

1. In Files Changed, move to a diff line of `src/coffee.c` and press `C-RET`.
2. shipit asks "No worktree for PR #12. Create one for review mode?". Press `y`.
3. When the worktree is ready, `src/coffee.c` opens in review mode at that line.
4. Press `n` to go to the next hunk. Press `M-p` to see the older commits that changed the file.
5. Press `c a` to write a comment on the line at point. `C-c C-c` saves it as a draft (see step 6).
6. Press `q` to end the review session.

## 6. Add Comments

A new inline comment waits as a draft in a review queue. shipit sends all drafts together as one review (see step 7).

**Inline comments** — expand a file, position point on a diff line:
- `M-;` opens the actions of the line. Choose "Add comment" to open the comment editor.
- `C-c C-c` saves the comment as a draft.
- `C-c C-k` cancels the comment.

A draft shows below its diff line and in the Pending Review section. The header line of the buffer counts the drafts. shipit keeps the queue on disk for each pull request, so a refresh or a restart keeps the drafts. `shipit-review-queue-persistence-file` names the file.

To change the drafts:
- `c` on a draft opens it in the editor.
- `k` on a draft removes it, after a question.
- `K` discards all drafts. It asks first, and you type "yes" to confirm.
- `M-;` on a draft opens the draft menu. The menu can edit or remove the draft, submit the review (`S`), or discard all drafts (`K`).
- `f` then `d` in Files Changed shows only the files with drafts.

**General comments:**
- `M-;` on the General Comments heading opens the editor for a new comment.
- `M-;` on a comment, then "Add new comment", does the same.
- `C-c C-c` posts a general comment at once. It does not wait in the review queue.

**Reply to comments:**
- `M-;` on an existing comment, then choose "Reply to comment". The reply goes to the forge at once.

## 7. Submit Review

If you have drafts, press `S` in the pull request buffer. shipit asks for the kind of review: "Comment only", "Approve" or "Request changes". Then it asks for an optional review body, and sends the drafts as one review.

Example: with two drafts on `src/coffee.c`, `S` asks `Submit 2 comments -- review event:`. Choose "Approve" to approve the pull request and send both comments.

Without drafts:
- `a` — approve the PR
- `R` — request changes (opens editor for review body)

`a` and `R` send no drafts. To approve with your drafts, press `S` and choose "Approve".

## 8. Merge

`M-m` opens the merge menu. If the pull request can merge, the menu shows the merge methods that the repository allows:
- `m` Merge commit
- `s` Squash and merge
- `r` Rebase and merge

If the pull request cannot merge, the menu lists the reasons, such as missing approvals, failed checks or a merge conflict.

shipit asks before it merges, for example "Merge PR #12 via squash?". For a pull request in a stack, the question names the open pull requests below it, because GitHub merges them too.

On GitHub, shipit sends the merge through the asynchronous merge API. It asks GitHub every second, for up to 60 seconds, how the merge went. Then it says one of these:
- "PR #12 merged via squash"
- "PR #12 was added to the merge queue"
- "Merge of PR #12 failed:", followed by the reason that GitHub gives

If GitHub gives no result after 60 seconds, shipit says so. Then press `g` to see how the merge went.

shipit sends the head commit that the page shows. If the branch got new commits that the page does not show, GitHub does not merge. shipit then gives the reason of GitHub: "API error: HTTP 400: Pull request head branch was modified.". Press `g` to show the new commits, and merge again.

If the pull request is a draft, `M-m` asks whether to mark it ready for review and merge it.

## 9. Other Actions

- `e` on a file — open ediff comparison
- `d` on a file — diff transient (plain / with inline comments / difftastic)
- `D` on a file — diff with inline comments (direct)
- `M-;` on labels/assignees — modify them
- `o` or `M-;` on the PR header — open in browser

The difftastic option in the `d` transient only shows when [difftastic](https://github.com/pkryger/difftastic.el) is installed. Difftastic gets the file via `git show` to temp files and prompts to fetch missing PR SHAs.
