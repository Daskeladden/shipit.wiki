# Atlassian Dashboard

A dedicated buffer for Jira projects, opened with `M-x shipit-atlassian-dashboard` from any repo that maps to a Jira-configured backend (see [[Backend Configuration]]).

When a Jira backend is configured, the main menu (`M-x shipit`) also opens the dashboard with `A`.

Shows five collapsible sections in one place:

- **What's Next** — issues assigned to you in "To Do" on the active sprint (Scrum boards only).
- **My Open Issues** — every open issue assigned to you, grouped by project.
- **Issues** — filterable, paginated list of every issue in the configured projects.
- **Boards**: one section for each configured board. Each board shows its columns, and each column shows its issue count.
- **Frequently Visited** — recently opened issues from any shipit session.

All four Jira fetches run concurrently via the async API; the buffer appears immediately with a `Loading data from Jira...` banner and fills in when all sections report back.

The dashboard refuses to open for repos whose resolved issue backend isn't Jira — if you see the "requires a Jira-configured repo" error, add a matching entry to `shipit-issue-repo-backends` as shown in [[Backend Configuration]].

## Keybindings

| Key | Action |
|-----|--------|
| `TAB` | Expand/collapse section |
| `RET` | Open the issue at point. On a board heading, draw the board on a canvas (Emacs 32). Without a canvas, fold the board. On the hint line, set the board IDs. |
| `K` | Draw a board on a canvas (Emacs 32). It is the board at point, or a board that you choose. |
| `C-x C-q` | Turn edit mode on or off |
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
| `b` | Set the board IDs for What's Next and Boards, for this session |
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

## Several boards

`shipit-atlassian-board-ids` holds the IDs of the boards that the dashboard shows. Each board gets its own section under Boards. What's Next collects the issues from the active sprint of each board. An issue that is on two boards shows one time.

`M-;` then `b` asks for board IDs or board URLs, separated by commas. The IDs hold until Emacs quits. To keep them, set `shipit-atlassian-board-ids` with `M-x customize-variable`.

## Edit mode: move issues across columns

Edit mode moves an issue on a board to another column. Nothing goes to Jira until you send the moves.

1. Press `C-x C-q` to turn on edit mode. The header line shows the keys, and the mode line shows `:Edit`.
2. Put point on an issue in a column of the Boards section.
3. Press `M-n` to stage a move to the next column, or `M-p` to stage a move to the previous column. Press the key again to move one more column.
4. Press `C-c C-c` to send the staged moves to Jira. Press `C-c C-k` to discard them.

A staged issue shows in its new column, in a different face. The mode line counts the staged moves, for example `:Edit/2`.

Jira often allows a move to the next column only. So shipit sends one transition at a time, until the issue is in its new column. If Jira refuses a move, the move stays staged. You can then send it again or discard it.

If you turn off edit mode while moves are staged, shipit asks first. If you say yes, it discards the staged moves.

## Board on a canvas (Emacs 32)

On Emacs 32, a board can draw as cards on a canvas. Press `RET` on a board heading, or press `K` anywhere in the dashboard. `M-x shipit-atlassian-kanban` opens a board from any buffer of the repository. If you configured several boards, it asks which one.

The keyboard is on one card, and a ring marks it. The keys that move point move the keyboard: left and right go to another column, and up and down go to another card.

A card shows the key and the summary of its issue. An icon before the key and the colour of the outline tell the type of the issue. A pill at the right of the first line tells the priority. A `●` after the key marks an issue that is assigned to you.

| Key | Action |
|-----|--------|
| `M-<right>` | Stage a move of the card to the next column |
| `M-<left>` | Stage a move of the card to the previous column |
| `C-c C-c` | Send the staged moves to Jira |
| `C-c C-k` | Discard the staged moves |
| `C-<return>` | Open the issue of the card in shipit |
| `TAB` | Collapse the column, or open it again |
| `C-<home>` / `C-<end>` | Go to the top or the bottom of the column |
| `g` | Read the board again |
| `q` | Go back to now, or close the board |

A staged card draws in dark orange, and the mode line shows `staged:N`.

### Step back in time

`M-p` shows the board as it was one step earlier, and `M-n` shows it one step later. shipit reads the history of each issue from Jira the first time. The mode line shows `TIMELINE`. You cannot stage moves on the board of an earlier time.

| Key | Action |
|-----|--------|
| `M-p` | One step earlier |
| `M-n` | One step later |
| `T` | Change the size of a step: an hour, a day or a week. The first step is a day. |
| `d` | List the moves since the time that the board shows |
| `D` | Show the board of now next to the board of then |
| `H` | Hide the cards that did not move, or show them again |
| `A` | Turn off the arrows to where each moved card went, or turn them on |
| `q` | Go back to now |

A card that moved since the time shown draws in orchid. A card that did not exist at that time has the mark `new` after its key.

In the list of moves from `d`, each move is a section. `TAB` opens the description and the activity of the issue. `RET` opens the issue in shipit, and `SPC` shows its card on the board.

### What a canvas view needs

Three views of shipit draw on a canvas image: this board, the job timeline of an Actions run (see [[GitHub Actions]]) and the stack canvas of a stacked preview. Canvas images come with Emacs 32. Emacs 32 is not released, so you must build it from the master branch, with canvas images and modules. The views also need these packages:

- [canvas-diagram](https://github.com/Daskeladden/canvas-diagram) draws the board and the run timeline. Its module `canvas-cairo` does the drawing for all three views. You must compile the module against cairo and pango.
- [canvas-graph](https://github.com/Daskeladden/canvas-graph) lays out the stack canvas.
- [canvas-keys](https://github.com/Daskeladden/canvas-keys) holds the keys of canvas buffers. canvas-diagram requires it.

These packages are optional. Without them, the dashboard shows each board as text, and `K` tells what is missing.

The colours and the marks of the cards are user options. See [[Customization]].

## Backend configuration

The dashboard looks up `shipit-issue-repo-backends` to find a Jira backend whose `:base-url` matches the repo. See [[Backend Configuration]] for the full setup; the minimum is:

```elisp
(setq shipit-issue-repo-backends
      '(("myorg/.*"
         :backend jira
         :base-url "https://myorg.atlassian.net"
         :project-keys ("MYORG"))))

(setq shipit-atlassian-board-ids '(91 92))  ; optional, for What's Next and Boards
```
