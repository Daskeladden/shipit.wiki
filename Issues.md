# Issues

## Opening an Issue

Open an issue from a notification (`RET`), from a PR reference (`RET` on `#123`), or with `M-x shipit-issues-open-buffer`.

## Buffer Layout

The issue buffer shows:
- Header (title, state, number)
- Metadata (author, labels, assignees, milestone, subscription status, components for Jira)
- Description with markdown rendering — headings nest as collapsible magit sections
- Pinned comment (if one exists)
- Activity changelog
- Comments (paginated for large issues)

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
