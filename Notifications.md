# Notifications

## Setup

Enable notification polling:

```elisp
(setq shipit-notifications-enabled t)
(setq shipit-notifications-visual-indicator 'modeline)
(setq shipit-notifications-poll-frequency 300) ; seconds
```

The modeline shows notification count (e.g., `@2 🔔 15` means 2 mentions, 15 total).

## Notification Buffer

Open with `M-x shipit-notifications` or from the main menu (`C-c S` then `N`).

Each notification shows:
- Source icon (GitHub/GitLab/Jira/RSS)
- Type icon (PR/issue/discussion/workflow-run) with draft/merged/closed state
- Repo, number, title, reason, timestamp

Expand a notification (`TAB`) to see:
- PR details (author, status, branch, labels, description)
- Activity section with recent events that triggered the notification (PRs and issues)
- For Jira issues: Author, components, and the most recent comment or status change

Issue notifications show timeline activity (comments, label changes, state changes) just like PR notifications. The activity fetch jumps to the last timeline page via the Link header for fast loading on busy issues.

`RET` on a workflow-run notification opens its actions buffer.

## Filter Menu (`f`)

Three-column transient:

- **View** — group-by, sort
- **Selector** — what to fetch (repo, scope `unread` / `participating` / `all`)
- **Filter** — narrow further on the client (type, state, reason, Jira component)

Each selector holds an allow list and a deny list. Toggle a value to add it to the allow list. `C-u` on the toggle flips it into the deny list. The same UI handles "only these" and "everything but these".

The header shows the exact server total via a `per_page=1` probe. When client filters narrow a page, the header annotates `12 of 50 shown`.

Server-side: the repo selector pushes filtering into the GitHub request — no paginating-then-discarding.

## Mark Actions (`m`)

The `m` transient consolidates mark commands:

| Key | Action |
|-----|--------|
| `m` | Mark notification at point as read |
| `M` | Mark all as read (live strike-through preview) |
| `N` | Mark all non-actionable as read |
| `A` | Mark all actionable as read |
| `a` | Add auto-mark rule prefilled from row at point |

`N` and `A` operate on visible rows by default. `M` on the snoozed-group heading scopes to that group.

## Auto-Mark Rules

`m a` opens a minibuffer prefilled from the row at point. A live strike-through preview shows which rows the in-progress rule would mark.

Rules support:
- `:not` to invert a condition
- AND-compose for multiple conditions
- Jira component as a condition
- Edit in place via `M-x shipit-notifications-edit-rules`

Rules apply on add — no separate update step. They apply to Jira activities, not just GitHub threads.

## Snooze (`z` / `Z`)

`z` hides the row at point for a duration. Prefix arg sets hours; fractions allowed (`C-u 0.5 z` for 30 minutes).

The `z` transient offers quick durations (1h / 4h / 8h / 1d / custom) and `p` for permanent (ignore until manually unsnoozed).

`Z` lists snoozes and unsnoozes the one at point.

Snoozed rows live in a collapsible group with a time-left column. Counts show in the header bracket and the group footer. The modeline bell ignores snoozes.

Snoozes persist across Emacs restarts and auto-clean when the item is resolved (PR merged/closed, Jira `statusCategory = done`).

```elisp
(setq shipit-notifications-snooze-default-hours 4)
(setq shipit-notifications-snoozes-file "~/.emacs.d/shipit-snoozes.el")
```

## Jira Component as a First-Class Dimension

Jira components are wired into both filtering and auto-mark:

- **Filter selector** — toggle components in the filter transient
- **Auto-mark condition** — `:jira-component "Backend"` matches any activity tagged with that component
- **Involvement reason** (mention / commented / assigned / updated) is inferred from the issue's recent activity and shown alongside the timestamp

## Activity navigation

Pressing `RET` on a specific activity line within an expanded PR notification opens the PR buffer and jumps directly to that event — the inline comment, review entry, commit, or cross-reference. The landing line pulses briefly (via `pulsar` if installed, else Emacs's built-in `pulse.el`) as visual confirmation.

Navigation waits for the PR buffer to finish its async section fetches before moving point, so you don't land mid-render and have the position drift as sections load in. A 10-second safety timeout keeps the flow snappy if a section never reports back.

## Thread Subscriptions

Press `w` on a notification to open the subscription transient. Press `t` to subscribe or unsubscribe from the specific PR, issue, or discussion thread. This uses the GitHub GraphQL Subscribable interface.

Watch a repo at "Participating" level and selectively subscribe to threads you care about, instead of getting notifications for all activity.

Thread subscriptions only apply to GitHub-tracked issues (integer IDs). Jira-tracked issues (string keys like `PRJ-12624`) elide the thread row — the repo-level subscription controls are still available.

## PR Enrichment

PR notifications are enriched with a single GraphQL query that fetches `isDraft`, `state`, and `author` for all PR notifications at once. This gives correct type icons (green for open, grey for draft, purple for merged, red for closed) without expanding each notification.

## Alert Backends

Desktop alerts for specific notification reasons:

```elisp
(setq shipit-notification-alert-backend 'dbus)  ; or 'message, 'alert
(setq shipit-notification-alert-reasons '("mention" "review_requested"))
```

## RSS Feeds

Monitor external feeds alongside GitHub notifications:

```elisp
(setq shipit-rss-feeds
      '((:url "https://status.claude.com/history.rss"
         :name "Claude Status")))
```

RSS entries appear in the notification buffer with their own source icon.
