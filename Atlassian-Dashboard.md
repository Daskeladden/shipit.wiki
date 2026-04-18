# Atlassian Dashboard

A dedicated buffer for Jira projects, opened with `M-x shipit-atlassian-dashboard` from any repo that maps to a Jira-configured backend (see [[Backend Configuration]]).

Shows five collapsible sections in one place:

- **What's Next** — issues assigned to you in "To Do" on the active sprint (Scrum boards only).
- **My Open Issues** — every open issue assigned to you, grouped by project.
- **Issues** — filterable, paginated list of every issue in the configured projects.
- **Board** — Kanban board columns with issue counts.
- **Frequently Visited** — recently opened issues from any shipit session.

All four Jira fetches run concurrently via the async API; the buffer appears immediately with a `Loading data from Jira...` banner and fills in when all sections report back.

The dashboard refuses to open for repos whose resolved issue backend isn't Jira — if you see the "requires a Jira-configured repo" error, add a matching entry to `shipit-issue-repo-backends` as shown in [[Backend Configuration]].

## Keybindings

| Key | Action |
|-----|--------|
| `TAB` | Expand/collapse section |
| `RET` | Open issue at point (or configure board ID) |
| `M-;` | Actions menu |
| `f` | Filter transient (Issues section only) |
| `l` | Load more (Issues section only) |
| `o` | Open issue/project in browser |
| `g` | Refresh |
| `q` | Quit |

## Actions menu (`M-;`)

Open on any section:

| Key | Action |
|-----|--------|
| `b` | Set board ID for What's Next + Board sections |
| `o` | Open the board in the browser |
| `n` | Create new issue (opens the rich creation buffer, scoped to this repo's Jira project) |
| `g` | Refresh |
| `q` | Quit |

## Filter transient (`f` on the Issues section)

```
Filters            Timeline            Sort
 a Assignee         u Updated since     S Sort order
 r Reporter         U Updated before
 y Type             n Created since    Actions
 s Status           N Created before    RET Apply
 p Priority                             C   Clear
 R Resolution                           q   Quit
 m Component
 t Text search
 c Comment contains
 h Has any comment
```

Assignee / reporter / status / component use dynamic completion against the Jira backend:

- **Assignee / reporter**: completes over `@me`, `@unassigned`, and your team's assignable users.
- **Status**: completes over the project's actual workflow statuses.
- **Component**: completes over the project's configured components.

Free text is accepted for all fields — type an absolute date (`2026-01-01`), a JQL function (`startOfMonth()`), or any custom clause the backend won't auto-complete.

### Date format for Timeline filters

JQL relative offsets accept `h` (hours), `m` (minutes), `d` (days), `w` (weeks). Shipit also accepts `M` (months) and `y` (years) in the UI and rewrites them to day-equivalents at JQL-build time (`-1M` → `-30d`, `-1y` → `-365d`). You can also type JQL functions directly:

- `startOfDay()`, `startOfWeek()`, `startOfMonth()`, `endOfMonth()`
- `startOfMonth(-1)` — start of last month
- Absolute dates: `2026-01-15`

Customise the preset list via `shipit-atlassian-dashboard-date-presets`.

## Load more (`l` on Issues section)

| Key | Action |
|-----|--------|
| `RET` | Load next page |
| `a` | Load all remaining |
| `n` | Load N (prompt) |

## Backend configuration

The dashboard looks up `shipit-issue-repo-backends` to find a Jira backend whose `:base-url` matches the repo. See [[Backend Configuration]] for the full setup; the minimum is:

```elisp
(setq shipit-issue-repo-backends
      '(("myorg/.*"
         :backend jira
         :base-url "https://myorg.atlassian.net"
         :project-keys ("MYORG"))))

(setq shipit-atlassian-board-id 91)  ;; optional — for What's Next + Board
```
