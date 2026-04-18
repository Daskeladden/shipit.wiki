# Linked Tracker Issues on PR Buffers

Each PR buffer now shows an **Issue** section linking it to the tracker issue (Jira or GitHub) the PR implements. Auto-detects the key from the branch name; lets you search-and-link manually when detection fails or is wrong.

## Auto-detection

The branch name is scanned through the active issue backend's reference patterns. For Jira this means any `PROJ-NUMBER` prefix:

- `ZIVID-12624-fix-crash` → `ZIVID-12624`
- `feature/ZIVID-999-ui-refactor` → `ZIVID-999`
- `main`, `wip/no-ticket` → no match

For GitHub issue backends the same logic matches bare `#N` references in the branch name.

## Display

```
🔗 Issue:     ZIVID-12624 — Fix crash when reopening the client  [In Progress]
```

Expand with `TAB` to reveal details:

```
   Type:        🐞 Bug
   Priority:    ⬆ High
   Status:      In Progress
   Reporter:    Jane Doe
   Assignee:    John Smith
   Created:     2026-04-14 09:21
   Updated:     2026-04-18 16:05
   URL:         https://myorg.atlassian.net/browse/ZIVID-12624
   Description …   (collapsed sub-section)
```

Issue-type and priority render with SVG icons and bold colours (Bug red, Story green, Epic orange, etc.). The description is its own collapsible sub-section so long bodies don't bloat the PR buffer.

## Actions menu

`RET` / `SPC` / `M-;` anywhere inside the section opens a transient:

| Key | Action |
|-----|--------|
| `l` | Link to issue… — dynamic completion over the backend's search API, pre-seeded with your open assigned issues |
| `c` | Clear manual override |
| `o` | Open the issue buffer inside shipit |
| `b` | Browse the issue externally |
| `y` | Copy URL |
| `t` | Transition status… — runs the backend workflow picker |
| `n` | New issue & link — opens the rich creation buffer scoped to this repo; auto-links the new key to this PR on submit |
| `g` | Refresh details |

`RET` directly on the `Status:` line short-circuits to the transition picker — handy for "mark as done" in one keystroke.

## Manual overrides

When auto-detection is wrong (reverted branch rename, typo, or no key in the branch), press `l` and pick the correct issue. The choice persists in `~/.emacs.d/shipit-pr-linked-issues.el`, keyed by (repo, pr-number), and beats auto-detection on every subsequent open.

`c Clear manual override` removes the entry and falls back to auto-detection.

## Integration with issue creation

`n New issue & link` opens the same rich creation buffer as `M-x shipit-create-issue` — Jira backends get issue type, components, labels, and assignee fields populated from the project. The buffer's repo is taken from the PR (not `shipit--get-repo-from-remote`), so the correct backend resolves even when the PR buffer's `default-directory` points elsewhere.

On successful submit, the created issue's key is automatically stored as the PR's manual override. The `shipit-issue-created-hook` fires the handler that does this — other modules can hook in the same way.

## Customisation

- `shipit-pr-linked-issue-file` — override path (default `~/.emacs.d/shipit-pr-linked-issues.el`).
- `shipit-pr-linked-issue-initial-search-args` — args passed to the backend's `:search` when opening the link picker (default: your open assigned issues).
