# GitHub Actions

Shipit provides two views for GitHub Actions: the Workflows List and the Actions Run buffer.

## Workflows List

Open from the main menu: `C-c S` then `W`.

Shows all workflow runs with:
- Status icons (success, failure, in-progress, cancelled)
- Workflow name, branch, commit, trigger event
- Elapsed time bars showing relative duration

**Keys:**
- `TAB` — expand a run to see its jobs
- `RET` — open the run in a dedicated Actions buffer
- `f` — filter by workflow name, branch, or status
- `+` — fetch more (older) runs
- `b` — open in browser

## Actions Run Buffer

Shows a single workflow run with its jobs and steps. Expand a job to see step-by-step logs with full output.

**Keys:**
- `TAB` — expand/collapse job steps
- `L` — timestamps menu
- `M-;` — navigation menu
- `S` — save raw log to file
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

## Navigation Menu (`M-;`)

Jump between slow spots in the logs:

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
