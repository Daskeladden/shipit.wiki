# GitHub Actions

Shipit has three views for GitHub Actions: the Workflows List, the Actions Run buffer and, on Emacs 32, the Job Timeline.

## Workflows List

Open it with `W` in the main menu (`M-x shipit`), or with `M-x shipit-open-actions-list`.

Shows all workflow runs with:
- Status icons (success, failure, in-progress, cancelled)
- Workflow name, branch, commit, trigger event
- Elapsed time bars showing relative duration

**Keys:**
- `TAB` — expand a run to see its jobs
- `RET` on a run: show its jobs. `RET` on a job: open the run in an Actions buffer, with that job expanded.
- `f`: open the filter menu. It filters the workflows by name, or it shows only the workflows with active runs.
- `+` — fetch more (older) runs
- `v`: draw the run at point on a time axis (Emacs 32). See [Job Timeline](#job-timeline-emacs-32).
- `o`: open the item at point in the browser. The item is a workflow, a run, a job or a step.
- `M-w`: copy the URL of the item at point.
- `b` — open in browser

## Open from a Notification

`RET` on a check suite notification opens the Workflows List. The list shows only the workflow that the notification names, and you choose the run there. `RET` on a workflow run notification opens the list at that run.

## Job Timeline (Emacs 32)

On Emacs 32, `v` on a run draws its jobs on a time axis. `v` on a job of the run puts the keyboard on that job. Each job is a box on a row of its own. The box starts where the job started, and it is as wide as the time that the job ran. So you see which jobs ran side by side, and the time between them.

The keys that move point move the keyboard from row to row.

| Key | Action |
|-----|--------|
| `RET` | Open the run in an Actions buffer, with the job at point expanded |
| `g` | Fetch the jobs again and draw them |

`shipit-actions-timeline-width` sets the width of the whole run on the time axis, in pixels. The default is 900.

The timeline needs Emacs 32 and some optional packages. The section "What a canvas view needs" on [[Atlassian Dashboard]] names them. Without them, `v` tells what is missing.

## Actions Run Buffer

Shows a single workflow run with its jobs and steps. Expand a job to see step-by-step logs with full output.

**Keys:**
- `TAB` — expand/collapse job steps
- `L` — timestamps menu
- `M-;`: open the Actions menu. It saves the raw log, opens the timestamps menu and jumps between gaps. `N` there opens the navigation menu.
- `S` — save raw log to file
- `o`: open the item at point in the browser. The item is the run, a job or a step.
- `M-w`: copy the URL of the item at point.
- `b` — open in browser
- `W` — back to workflows list

## Viewing Logs

Expand a job with `TAB` to see its steps. Each step shows:
- Status icon, step name, duration
- Full log output (lazy-loaded on first expand)

Log lines include timestamps when enabled via `L`.

## Timestamps Menu (`L`)

| Key | Action |
|-----|--------|
| `L` | Toggle log line timestamps |
| `l` | Cycle step time format (relative/absolute) |
| `c` | Toggle gap coloring |
| `N` | Open navigation menu |

## Gap Coloring

When timestamps and gap coloring are both enabled, log lines are colored based on the time gap from the previous line. This highlights slow operations:

- Mild (yellow) — >= 5 seconds
- Moderate (orange) — >= 30 seconds
- High (red) — >= 5 minutes
- Extreme (dark red) — >= 30 minutes

Enable with `L` then `c`.

## Navigation Menu

Jump between slow spots in the logs. In the Actions buffer, open the menu with `N` in the `M-;` menu or in the timestamps menu.

| Key | Action |
|-----|--------|
| `n` / `p` | Jump to next/previous gap |
| `1`-`4` | Set minimum gap threshold |
| `C-n` / `C-p` | Move line by line |
| `C-l` | Recenter |
| `L` | Open timestamps menu |

The threshold selector filters which gaps are navigable:
1. Any gap (>= 5s)
2. Moderate (>= 30s)
3. High (>= 5min)
4. Extreme (>= 30min)

## Checks Section in PR Buffer

The PR buffer's Checks section reuses the same log viewing and navigation. Expand a check, then:
- `L` — timestamps menu with gap coloring
- `M-;` — navigation menu for jumping between slow spots
