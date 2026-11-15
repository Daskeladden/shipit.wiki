# Issues

## Opening an Issue

Open an issue from a notification (`RET`), from a PR reference (`RET` on `#123`), or with `M-x shipit-issues-open-buffer`.

If `shipit-issues-enabled` is non-nil, the main menu (`M-x shipit`) has an Issues group. `i` searches issues, `I` opens the advanced issue search and `c` creates an issue.

## Buffer Layout

The issue buffer shows:
- Header (title, state, number)
- Metadata (author, state, labels, assignees, milestone, subscription status, components and priority for Jira)
- Description with markdown rendering — headings nest as collapsible magit sections
- Attachments, with thumbnails (Jira)
- Child work items, linked work items and linked pull requests
- Pinned comment (if one exists)
- Activity changelog
- Comments (paginated for large issues)

`SPC` opens a menu of the commands of the issue buffer. `SPC` closes it again.

`M-x imenu` jumps to a section, a comment, a linked item, a linked pull request or an activity entry of the issue buffer.

## Page Views (`v` / `V`)

`v` shows the next view of the page, and `V` asks for a view by its name. The normal view shows the whole page. The overview of an issue shows its title line, its assignees and the pull requests that link to it.

A view holds for each open page and for each page that opens later, until Emacs quits. `shipit-page-views` names the views and the parts of a page that each view shows. `shipit-page-view` sets the view that a session starts with.

## Editing the Issue

`M-;` on a part of the issue offers the actions of that part:

| Part | Action |
|------|--------|
| Title line | Edit the title |
| Labels line | Set the labels. A blank answer removes all labels. |
| Assignee line | Choose the assignee, or "Unassign" |
| Metadata section | Change the state |
| Description | Edit the description, add a comment, react, or change the state |
| Comment | Add a comment, reply, react or edit |
| Linked PRs heading | Link a pull request |
| Linked Work Items heading | Link another work item (Jira) |

The GitHub and Jira backends can change the title, the labels and the assignee. shipit sets one assignee on a GitHub issue. The new assignee replaces all assignees that the issue had.

The state moves depend on the tracker:

- GitHub: an open issue closes as completed or as not planned, and a closed issue opens again.
- Jira: the transitions of the workflow of the issue.
- git-bug: a bug closes, and a closed bug opens again.

In the Activity section, `TAB` on an event that changed the description of a Jira issue shows a word diff of the change.

## Pictures and Attachments

In the editor of an issue comment, an issue description or a new issue, `C-y` pastes a picture from the clipboard. Another program must have put the picture there. The picture becomes an attachment of the issue, and the text shows it as a markdown image. If the clipboard holds text, `C-y` yanks as usual.

Only the Jira backend takes attachments, so a pasted picture works only for a Jira issue. For a new issue, shipit keeps the picture until you create the issue. Then shipit attaches it.

The images of a Jira issue show in the buffer. An issue with attachments has an Attachments section. Each row shows the name, the size, the date and the author, and a thumbnail where Jira has one. `RET` on an attachment downloads it and opens it in Emacs.

## Pinned Comments

If a maintainer has pinned a comment, it appears between the description and comments with:
- SVG pin icon and "Pinned by {user}" heading
- Truncated preview (configurable lines)
- Collapsible "View full comment" section
- Rounded background for visual prominence
- Reactions

```elisp
(setq shipit-pinned-comment-bg-color "#1a2744") ; nil to disable bg
(setq shipit-pinned-comment-preview-lines 4)
```

## Order of Comments (`O`)

`O` toggles the order of the section at point between the oldest first and the newest first. It works on the comments and on the activity.

`shipit-comments-order` sets the order of the comments at the start of a session. The default is the oldest first. `shipit-activity-timeline-order` does the same for the activity. Its default is the newest first.

## Comment Pagination

Issues with many comments show the first and last N comments with a "Load more" section in the middle. This avoids fetching and rendering hundreds of comments on open.

```elisp
(setq shipit-comments-pagination-threshold 30)  ; paginate above this
(setq shipit-comments-initial-count 10)         ; head comments
(setq shipit-comments-tail-count 10)            ; tail comments
(setq shipit-comments-load-more-default 50)     ; batch size
```

### Load More

Press `l` from anywhere in the issue buffer to jump to the Load more section and open the transient menu:

- `RET` — load next batch
- `a` — load all comments (fetches everything from the API)
- `n` — load N comments (prompt for count)
- `r` — toggle between recent-first and oldest-first loading

**Recent-first** (default) loads the newest unloaded comments first, so you can catch up on recent activity without scrolling through old discussion.

### Comment Position

The mode line shows your position when navigating comments:

```
[42/315 ####------]
```

## Filtering

Press `f` to open the comment filter transient. All filters stack (AND logic).

| Filter | Description |
|--------|-------------|
| Author | Select from commenters, show only their comments |
| Since date | Comments from the last N days |
| Search text | Match against comment body |
| Hide bots | Toggle bot comments (users ending in `[bot]`) |
| Min reactions | Comments with at least N total reactions |
| Positive reactions | Min thumbsup, heart, hooray, rocket |
| Negative reactions | Min thumbsdown, confused |

When a filter is applied, all comments are fetched from the API (if not already loaded), filtered, and the comments section is re-rendered with only matching comments. The heading shows "Comments (N of M)".

Press `c` in the filter transient to clear all filters.

## Subscriptions

Press `w` to manage the repo subscription. If viewing a specific issue, press `t` to subscribe or unsubscribe from that issue's thread notifications.

## Embark Actions in the Issue Search

With `embark`, a row of the issue search (`i` or `I` in the main menu) has five actions:

| Key | Action |
|-----|--------|
| `o` | Open the issue in shipit |
| `b` | Show the web page of the issue |
| `u` | Copy the web address of the issue |
| `w` | Copy the key of the issue, such as `PRJ-12` or `#12` |
| `s` | Change the state of the issue |

Each action works on the row at point, on the rows that you marked with `embark`, or on all rows. With an active region, the action works on each row that the region touches. This also works in a buffer that `embark` exported. The default action of `embark` on a row opens the issue.

Each action uses the repository that its row names. For `s`, all rows must be of one repository.

`s` asks one time for the new state of all the issues. If a move in Jira takes a resolution, `s` asks for the resolution too. The last message says how many issues moved and which ones did not.

## git-bug

git-bug keeps bugs in the git repository itself. shipit can list, search, read, create and comment on these bugs. It can also edit the description and the comments, and close and reopen a bug. The search can filter by state, author, label and title.

If the checkout of the buffer keeps bugs of git-bug, shipit uses the git-bug backend for its repository. You need no setting for this. An entry in `shipit-issue-repo-backends` comes first. See [[Backend Configuration]].

A bug has a short id, such as `5ad82e0`. Its first comment is its description.

The backend has these limits:

- A bug has no web page and no reactions.
- shipit does not link a short id in text, because a short id looks like a commit hash.
- A comment shows no time, because git-bug gives none.
- shipit does not sync the bugs with a remote. Run `git bug pull` and `git bug push` yourself.

`shipit-issue-gitbug-executable` names the git-bug program (`git-bug` by default).

## Branch Creation (Jira issues)

Press `b` to open a transient that creates a git branch named from the issue. The branch lands in the configured repo dir, off a configurable base ref. The working tree is left alone — run `git checkout NAME` yourself when you're ready.

```elisp
;; Default branch name template; %k = issue key, %t = slugged title, %u = full URL
(setq shipit-issue-branch-template "%k-%t")

;; Truncate long branch names
(setq shipit-issue-branch-max-length 80)

;; Optional default base ref (e.g. "origin/main"); nil = HEAD
(setq shipit-issue-branch-default-base nil)
```

The transient also offers per-buffer overrides for the template, repo dir, and base ref.
