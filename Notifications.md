# Notifications

## Setup

Enable notification polling:

```elisp
(setq shipit-notifications-enabled t)
(setq shipit-notifications-visual-indicator 'modeline)
(setq shipit-notifications-poll-frequency 300) ; seconds
```

The mode line shows the number of notifications. For example, `@2🔔15` means 2 mentions and 15 notifications in total.

## Notification Buffer

To open the buffer, press `n` in the main menu (`M-x shipit`). A click on the count in the mode line opens it too. If you have mentions, the click first asks what to show.

Each notification shows:
- Source icon (GitHub, GitLab, Jira, RSS, Confluence or another package)
- Type icon (PR/issue/discussion/workflow-run) with draft/merged/closed state
- Repo, number, title, reason, timestamp

Expand a notification (`TAB`) to see:
- PR details (author, status, branch, labels, description)
- Activity section with recent events that triggered the notification (PRs and issues)
- For Jira issues: Author, components, and the most recent comment or status change

Issue notifications show timeline activity (comments, label changes, state changes) just like PR notifications. The activity fetch jumps to the last timeline page via the Link header for fast loading on busy issues.

An expanded notification stays expanded after a redraw, for example after a poll or a mark. The cursor stays on its notification.

`RET` on a workflow-run notification opens its actions buffer.

`RET` on a check suite notification opens the Actions list of the repository. The list shows the workflow that the title of the notification names.

`RET` on a release notification opens the releases buffer of the repository at that release. If shipit can show the target of a link in the release text, the link opens in shipit.

## Filter Menu (`f` or `SPC`)

`f` opens the filter menu. `SPC` opens it too, and `SPC` closes it again.

The menu has three kinds of groups:

- View: the scope (`unread` or `all`), the grouping by repository, and the pages of the `all` scope
- Selector: the repository, the type, the state, the reason and the Jira component
- Filter: the time window, the text and the actionable notifications only

Each selector holds an allow list and a deny list. Toggle a value to add it to the allow list. `C-u` on the toggle flips it into the deny list. The same UI handles "only these" and "everything but these".

The header shows the exact server total via a `per_page=1` probe. When filters hide some of the loaded rows, the header shows both numbers. For example, `12/50 (of 300)` means 12 rows shown, 50 loaded and 300 on the server.

Server-side: the repo selector pushes filtering into the GitHub request — no paginating-then-discarding.

`x` clears all filters.

## Mark Actions (`m`)

The `m` transient consolidates mark commands:

| Key | Action |
|-----|--------|
| `m` | Mark notification at point as read, or each notification in the region |
| `M` | Mark all as read (live strike-through preview) |
| `r` | Mark by regex, with a live preview |
| `Z` | Mark merged and closed pull requests as read |
| `N` | Mark all non-actionable as read |
| `A` | Mark all actionable as read |
| `+` | Add an auto-mark rule from the row at point |
| `a` | Open the menu of the auto-mark rules |

`N` and `A` operate on visible rows by default. With a prefix argument, they act on all notifications that shipit holds. `M` on the snoozed-group heading scopes to that group. `M` on a repository heading marks only that repository.

`shipit-notifications-actionable-reasons` names the reasons that count as actionable.

### Undo Window

A mark does not go to the server at once. The rows hide, and shipit waits `shipit-notifications-mark-undo-window-seconds` (30 by default). During this time, `undo` brings the rows back and cancels the mark. The undo commands of undo-tree and undo-fu work too.

When the time is over, shipit sends the marks. GitHub cannot mark a notification as unread again, so the mark is then final. `g` sends the waiting marks at once.

All mark commands of the table use this window.

### Mark by Regex (`m r`)

`m r` asks for a regular expression. It matches the name of the repository or the title of a notification. While you type, the matching rows show struck through, and the prompt shows the number of matches. `RET` marks those rows as read.

`m r` saves no rule. To keep a rule, use `m +` or `m a`.

## Auto-Mark Rules

`m +` opens a minibuffer prefilled from the row at point. While you type, a strike-through preview shows the rows that the rule marks.

`m a` opens the menu of the rules:

| Key | Action |
|-----|--------|
| `a` | Add a rule, one condition at a time |
| `+` | Add a rule from the row at point |
| `l` | Show the list of rules |
| `d` | Remove a rule |
| `X` | Remove all rules |
| `p` | Mute pull requests of others in every repository (see Mute Rules) |
| `c` | Edit `shipit-notifications-auto-mark-read-rules` in Customize |

Rules support:
- `:not` to invert a condition
- AND-compose for multiple conditions
- Jira component as a condition
- Labels, changed files and replies to you as conditions

Rules apply on add — no separate update step. They apply to Jira activities, not just GitHub threads.

### Labels, Paths and Replies

Three conditions read data of the pull request itself. So they match pull request notifications only.

- `:label "dependencies"` matches a pull request with that label. Case does not matter.
- `:path "^docs/"` is a regular expression. If a changed file of the pull request matches it, the condition matches. shipit reads the first 100 files.
- `:reply-to-me t` matches a pull request with a review thread where you wrote and someone else wrote the newest comment.

```elisp
(setq shipit-notifications-auto-mark-read-rules
      '((:type "pr" :label "dependencies")
        (:repo "acme/coffee" :path "^docs/")
        (:type "pr" :reason "subscribed" :not (:reply-to-me t))))
```

## Mute Rules

When noise on the pull requests of other people arrives, a mute rule marks it as read. The noise is a notification with the reason `subscribed` or `commented` on a pull request that you did not open. Mentions and review requests have other reasons, so they still come.

A mute rule can apply to every repository, to one repository or to one pull request:

| Scope | How to switch it | Option |
|-------|------------------|--------|
| Every repository | `m a p` | `shipit-notifications-mute-non-authored-pr-noise` |
| One repository | `w` on a row or a repository heading, then `M` | `shipit-notifications-mute-non-authored-pr-noise-repos` |
| One pull request | `w` on its row, then `T` | `shipit-notifications-mute-non-authored-pr-noise-threads` |

shipit saves each switch with Customize. When a muted pull request merges or closes, shipit removes it from the list.

shipit also marks the notifications that your own actions caused as read, without a rule. To see them, set `shipit-notifications-auto-mute-own-activity` to nil.

## Snooze (`z` / `Z`)

`z` opens the snooze menu for the row at point. `s` snoozes it for `shipit-notifications-snooze-default-hours`. `c` asks for the hours, and a fraction works, such as `0.5` for 30 minutes.

The `z` transient offers quick durations (1h / 4h / 8h / 1d / custom) and `p` for permanent (ignore until manually unsnoozed).

`Z` (or `z l`) lists the snoozes and unsnoozes the one that you choose. `z C` removes all snoozes.

Snoozed rows live in a collapsible group with a time-left column. Counts show in the header bracket and the group footer. The modeline bell ignores snoozes.

`z t` hides or shows the group of snoozed rows. The header still shows `[snoozed: N]`.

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

`w` on a repository heading opens the subscription transient of that repository. The transient also holds the mute rules (see Mute Rules).

Watch a repo at "Participating" level and selectively subscribe to threads you care about, instead of getting notifications for all activity.

Thread subscriptions only apply to GitHub-tracked issues (integer IDs). Jira-tracked issues (string keys like `PRJ-12624`) elide the thread row — the repo-level subscription controls are still available.

The subscriptions buffer (`S` in the main menu) lists your own repositories that you do not watch, in the section "Yours, not watched".

## PR Enrichment

PR notifications are enriched with a single GraphQL query that fetches `isDraft`, `state`, and `author` for all PR notifications at once. This gives correct type icons (green for open, grey for draft, purple for merged, red for closed) without expanding each notification.

The same query fetches the labels, the changed files and the review threads. The auto-mark conditions `:label`, `:path` and `:reply-to-me` use them.

## Alert Backends

Desktop alerts for specific notification reasons:

```elisp
(setq shipit-notification-alert-backend 'dbus)  ; or 'message, 'alert
(setq shipit-notification-alert-reasons '(mention review_requested))
```

## RSS Feeds

Monitor external feeds alongside GitHub notifications:

```elisp
(setq shipit-rss-feeds
      '((:url "https://status.example.com/history.rss"
         :name "Example Status")))
```

RSS entries appear in the notification buffer with their own source icon.

## Confluence

A change to a page of Confluence Cloud that mentions you or that you watch can give a notification. See [[Confluence]] for the setup and the limits.

## Notifications from Other Packages

Another package can put a notification among those of shipit with `shipit-notifications-push`. The notification then shows in the notifications buffer and in the count of the mode line.

```elisp
(require 'shipit-notifications-external)
(shipit-notifications-push
 :source "mail.example"                 ; shows where the repository shows
 :title "New mail"
 :body "From the kitchen"               ; shows when you expand the notification
 :open (lambda () (my-show-the-mail)))  ; or :url, an address for a browser
```

`:source` and `:title` are required. `RET` opens the notification and marks it as read. `TAB` shows its `:body`. `M-;` offers "Open" and "Mark as read".

With `:reason "mention"`, the notification counts as a mention. It then counts at the `@` of the mode line and shows in the view of the mentions only. Without `:reason`, the reason is `new`.

No server holds such a notification. So shipit keeps the newest ones that you read, for the session. In the scope `all`, the buffer shows them. `shipit-external-read-limit` sets how many shipit keeps (50 by default). A package can call `shipit-notifications-forget` to remove one of them.

## Other Sources

Two more parts of shipit can give notifications:

- With `shipit-explore-notify`, one notification says how many entries of the Explore feed are new.
- Each repository in `shipit-branches-watched-repos` gives a notification for a new branch whose last commit someone else made.
