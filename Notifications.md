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
- Type icon (PR/issue/discussion) with draft/merged/closed state
- Repo, number, title, reason, timestamp

Expand a notification (`TAB`) to see:
- PR details (author, status, branch, labels, description)
- Activity section with recent events that triggered the notification (PRs and issues)

Issue notifications now show timeline activity (comments, label changes, state changes) just like PR notifications. The activity fetch jumps to the last timeline page via the Link header for fast loading on busy issues.

## Activity navigation

Pressing `RET` on a specific activity line within an expanded PR notification opens the PR buffer and jumps directly to that event — the inline comment, review entry, commit, or cross-reference. The landing line pulses briefly (via `pulsar` if installed, else Emacs's built-in `pulse.el`) as visual confirmation.

Navigation waits for the PR buffer to finish its async section fetches before moving point, so you don't land mid-render and have the position drift as sections load in. A 10-second safety timeout keeps the flow snappy if a section never reports back.

## Thread Subscriptions

Press `w` on a notification to open the subscription transient. Press `t` to subscribe or unsubscribe from the specific PR, issue, or discussion thread. This uses the GitHub GraphQL Subscribable interface.

Watch a repo at "Participating" level and selectively subscribe to threads you care about, instead of getting notifications for all activity.

Thread subscriptions only apply to GitHub-tracked issues (integer IDs). Jira-tracked issues (string keys like `ZIVID-12624`) elide the thread row — the repo-level subscription controls are still available.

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
