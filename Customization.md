# Customization

## Icons

SVG icons via [svg-lib](https://github.com/rougier/svg-lib) (optional):

```elisp
(setq shipit-use-svglib-icons t)
```

Falls back to emoji when svg-lib is not available.

## Avatars

Show user avatars inline:

```elisp
(setq shipit-show-avatars t)
(setq shipit-round-avatars t)  ; round instead of square
```

## Timestamps

Toggle between absolute and relative timestamps with `L` in any shipit buffer.

Set the default format:

```elisp
(setq shipit-timestamp-format 'relative)  ; or 'absolute
```

## Markdown Rendering

Render markdown in descriptions and comments:

```elisp
(setq shipit-render-markdown t)
```

Requires [markdown-mode](https://jblevins.org/projects/markdown-mode/) for syntax highlighting.

## Inline Comment Backgrounds

Inline comments in the Files Changed section have rounded background highlights. Configure the color:

```elisp
(setq shipit-rounded-section-bg-color "#1e3550")  ; default
```

## Inline Comment Context

An inline comment shows the code that it is about, in a "Code Context" block. `shipit-render-diff-hunk-context-lines` sets how many lines of the diff hunk the block shows, at most. To show the full hunk, set a large number.

```elisp
(setq shipit-render-diff-hunk-context-lines 5)  ; default
```

## Closed PRs

Show closed/merged PRs in search results:

```elisp
(setq shipit-magit-show-closed-prs t)
```

## CI Gap Coloring

In the Actions buffer, timestamp gap coloring highlights slow steps. Configure thresholds:

```elisp
(setq shipit-actions-timestamp-gap-thresholds
      '((5 . shipit-actions-gap-mild)       ; >= 5s
        (30 . shipit-actions-gap-moderate)   ; >= 30s
        (300 . shipit-actions-gap-high)      ; >= 5min
        (1800 . shipit-actions-gap-extreme))); >= 30min
```

Toggle via `L` then `c` in the Actions buffer or Checks section.


## Diff Hunk Rendering

Turn on language syntax inside unified diff hunks (per-language tree-sitter / font-lock):

```elisp
(setq shipit-pr-fontify-hunks t)   ; default t
(setq shipit-pr-refine-hunks t)    ; ediff-style intra-line refine; default t
```

Runtime toggles inside a PR buffer:

| Key   | Action                         |
|-------|--------------------------------|
| `T f` | Toggle hunk fontification      |
| `T r` | Toggle intra-line refinement   |

The toggles re-lay the existing buffer in place — no API refetch.

## Section Visibility Indicators

By default, an ellipsis (`…`) ends the heading of a closed section that has more to show. An open section has no mark.

Forward magit\'s `>` / `v` fold indicator preference to shipit sections:

```elisp
;; Default: an ellipsis after the heading of a closed section
(setq shipit-section-visibility-indicators '(("…" . t) ("…" . t)))

;; No indicators
(setq shipit-section-visibility-indicators nil)

;; Use magit's default (shows > / v in the left fringe)
(setq shipit-section-visibility-indicators 'inherit)

;; Explicit pair
(setq shipit-section-visibility-indicators '((t . magit-fringe-bitmap>)))
```

See `magit-section-visibility-indicators` for the full list of valid forms.

## Code References

See [[Code Refs]] for the full feature walkthrough.  Common options:

```elisp
;; Global mode — auto-enables in these major modes
(setq shipit-code-refs-global-modes
      '(prog-mode text-mode conf-mode yaml-ts-mode yaml-mode))

;; Insert format — symbol or format string
(setq shipit-code-refs-insert-format "TODO(%k): %t")

;; Disable auto-picker on PRJ-
(setq shipit-code-refs-auto-picker nil)

;; Broaden matching to any uppercase-prefix key
(setq shipit-code-refs-restrict-to-project-keys nil)
```

## Order of Comments and Activity

`O` in a pull request buffer or an issue buffer changes the order of the section at point. It works on the activity, on the comments of an issue and on the general comments of a pull request. Two options set the order that a session starts with:

```elisp
(setq shipit-comments-order 'chronological)                  ; default: oldest first
(setq shipit-activity-timeline-order 'reverse-chronological) ; default: newest first
```

The other value of each option is `reverse-chronological` (newest first) or `chronological` (oldest first). In a pull request buffer, `shipit-comments-order` sorts the threads. The replies under a comment stay in the order of time.

## Page Views

A pull request buffer and an issue buffer have views. `v` shows the next view, and `V` asks for a view by its name. A view applies to each open page and to each page that opens later, until Emacs quits.

`shipit-page-views` names the views and the parts of a page that each view shows. The default has two views:

```elisp
(setq shipit-page-views
      '((normal)
        (overview :pr (summary waiting checks) :issue (assignee linked-prs))))
```

Each entry is `(NAME :pr PARTS :issue PARTS)`. If a view names no parts for a kind of page, it shows that page in full. So `normal` shows each page in full.

A pull request page has these parts:

```
summary waiting title description author created refs linked-issue state
subscription url approval assignees labels worktree commits files comments
activity checks
```

An issue page has these parts:

```
assignee metadata description attachments child-items linked-items
similar-items linked-prs activity comments
```

Each view shows the title line of an issue.

The parts `summary`, `waiting` and `assignee` show only in a view that names them. `summary` is the title, the state and the review status of a pull request. `waiting` is the reviews that ask for changes, and the threads and comments that wait for your answer.

This example adds a view that shows only the title, the files and the checks of a pull request:

```elisp
(add-to-list 'shipit-page-views '(review :pr (title files checks)) t)
```

`shipit-page-view` sets the view that a session starts with. The default is `normal`.

## Pull Request Preview under the Mouse

When the mouse rests on a link to a pull request, the preview of the pull request opens next to the link. The keyboard stays where it is. Only the GitHub backend has this preview.

```elisp
(setq shipit-pr-mouse-preview-delay 0.5)      ; default, in seconds
(setq shipit-pr-mouse-preview-auto-enable t)  ; default
```

If `shipit-pr-mouse-preview-auto-enable` is non-nil, `shipit-init` turns on `shipit-pr-mouse-preview-mode`. To keep the preview off, set the option to nil before `shipit-init` runs.

## Moving Pictures and Videos

A GIF moves only while it is in view. `shipit-image-max-frame-rate` sets how many times a second a GIF draws, at most. A GIF with more frames a second leaves frames out and keeps its speed. With nil, shipit draws each frame.

```elisp
(setq shipit-image-max-frame-rate 10)  ; default, frames a second
```

Each frame draws the window again. On a remote display, each frame also goes over the network. So a low rate helps there.

A video in a description, a comment or a README gets a Play button. A video that was uploaded to GitHub gets a header instead. `RET` or `TAB` on the header hides or shows the video, as on GitHub. With the package [canvas-browser](https://github.com/Daskeladden/canvas-browser), the video plays in the buffer, under its button.

```elisp
(setq shipit-video-inline-function 'canvas-browser-embed)  ; default
(setq shipit-video-inline-show t)                          ; default
(setq shipit-video-inline-width 640)                       ; default, in pixels
```

- `shipit-video-inline-function` names the function that plays a video in the buffer. With nil, or without canvas-browser, a video plays outside the buffer, in a video player or in the browser.
- If `shipit-video-inline-show` is non-nil, each video shows under its button as soon as the buffer is ready. It stays on its first frame until you click it. With nil, a video shows and plays only after you press its button.
- `shipit-video-inline-width` is the largest width of a video in the buffer. A narrower window gets a narrower video.

## README Width

The page of a repository fills the paragraphs of its README to `shipit-readme-fill-column`. With nil, shipit does not fill the lines, and Emacs wraps them at the edge of the window. See [[Repositories]].

```elisp
(setq shipit-readme-fill-column 80)  ; default
```

## Review Drafts and Review Mode

```elisp
(setq shipit-review-queue-draft-bg-color "#4a3a1f")  ; default
(setq shipit-review-show-revision-preview nil)       ; default
```

- `shipit-review-queue-draft-bg-color` is the background of a draft comment in the review queue. It is not the background of a posted comment, so you can tell the two apart.
- If `shipit-review-show-revision-preview` is non-nil, `n` and `p` in the review menu show the file at each commit in a preview window. With nil, `v` in the review menu opens that preview.

## Stacked Pull Requests

A GitHub ruleset can refuse a push that updates too many branches. `shipit-push-max-refs` sets how many branches one push to `origin` updates.

```elisp
(setq shipit-push-max-refs nil)  ; default: the limit is not known
```

If you know the limit, set it. shipit then pushes a deep stack from the bottom up, in atomic parts of that size. With nil, shipit learns the limit from the first refusal that names it. Then it pushes again in parts.

Two options set the looks of the stack canvas of a stacked preview:

```elisp
(setq shipit-stack-canvas-row-width 50)        ; default, in characters
(setq shipit-stack-canvas-fill-strength 0.35)  ; default, from 0 to 1
```

- `shipit-stack-canvas-row-width` is the number of characters of a commit subject that the box of a layer shows. A longer subject ends in an ellipsis.
- `shipit-stack-canvas-fill-strength` sets how strong the colour of a box is. At 0, a box has the colour of the background. At 1, it has the full colour of its kind.

## Canvas Views

These options set the looks of the views that draw on a canvas (Emacs 32). See [[Atlassian Dashboard]] and [[GitHub Actions]].

| Option | Default | What it sets |
|--------|---------|--------------|
| `shipit-actions-timeline-width` | `900` | The width of a whole run on the job timeline, in pixels |
| `shipit-atlassian-kanban-card-width` | `240` | The width of a card on a Jira board, in pixels |
| `shipit-atlassian-kanban-type-colors` | see below | The outline colour of each issue type |
| `shipit-atlassian-kanban-staged-color` | `"dark orange"` | The colour of a card with a staged move |
| `shipit-atlassian-kanban-timeline-color` | `"orchid"` | The colour of a card that moved since the time that the timeline shows |
| `shipit-atlassian-kanban-mine-mark` | `"●"` | The mark after the key of an issue that is assigned to you |
| `shipit-atlassian-kanban-new-mark` | `"new"` | The mark after the key of an issue that did not exist at the time that the timeline shows |

```elisp
(setq shipit-atlassian-kanban-type-colors  ; default
      '(("Bug" . "red") ("Story" . "sea green") ("Task" . "steel blue")
        ("Sub-task" . "slate gray") ("Epic" . "medium purple")
        ("Improvement" . "dark cyan") ("Spike" . "gold")))
```

An issue type that is not in the list gets the colour of the edges.

## Worktrees

```elisp
(setq shipit-worktree-skip-lfs t)            ; default
(setq shipit-worktree-show-lfs-indicator t)  ; default
(setq shipit-magit-worktrees-enabled t)      ; default
(setq shipit-magit-worktrees-show-size t)    ; default
```

- If `shipit-worktree-skip-lfs` is non-nil, a new worktree of a pull request keeps its LFS files as pointer files. So shipit creates the worktree much faster. To get the content of all LFS files in each new worktree, set it to nil.
- If `shipit-worktree-show-lfs-indicator` is non-nil, the Worktree section shows `LFS: X/Y`. X is the number of LFS files with their content, and Y is the number of all LFS files. On a very large repository, set it to nil to make each render faster.
- If `shipit-magit-worktrees-enabled` is non-nil, the worktree section of magit status shows the state of the pull request of each worktree.
- If `shipit-magit-worktrees-show-size` is non-nil, shipit measures the size of each worktree on disk. If the margin details of magit are on, the size shows in the margin.

## Notifications

See [[Notifications]] for the notifications buffer.

| Option | Default | What it does |
|--------|---------|--------------|
| `shipit-notifications-mark-undo-window-seconds` | `30` | Seconds before a mark as read goes to the server. Until then, undo takes the mark back. |
| `shipit-notifications-mute-non-authored-pr-noise` | `nil` | If non-nil, shipit marks as read the notifications of pull requests that you did not write, with the reason subscribed or commented. Mentions and review requests stay. |
| `shipit-notifications-auto-mute-own-activity` | `t` | If non-nil, shipit marks as read the notifications that your own actions caused. |
| `shipit-notifications-activity-line-width` | `nil` | The largest width of an activity row of an expanded notification. With nil, the rows use the width of the window. |
| `shipit-notifications-unread-max-pages` | `30` | The number of pages of unread notifications that a poll fetches. A page holds 50 notifications. |
| `shipit-external-read-limit` | `50` | The number of read notifications from other packages that shipit keeps for the session |

`w` in the notifications buffer turns the mute of `shipit-notifications-mute-non-authored-pr-noise` on or off for one repository or for one thread.

## Jira

| Option | Default | What it does |
|--------|---------|--------------|
| `shipit-atlassian-board-ids` | `nil` | The Jira boards of the dashboard. See [[Atlassian Dashboard]]. |
| `shipit-issue-jira-set-resolution-on-done` | `t` | If non-nil, a move to a closed status sends the default resolution. shipit sends it only with a move that takes that resolution. |
| `shipit-issue-jira-default-resolution` | `"Done"` | The name of the default resolution |

Many Jira boards hide a done card some days after its resolution date. A move without a resolution gets no resolution date, so the card leaves such a board at once.

## Explore and Branches

See [[Repositories]] for these views.

| Option | Default | What it does |
|--------|---------|--------------|
| `shipit-explore-notify` | `nil` | If non-nil, one notification tells how many entries of the Explore feed are new. |
| `shipit-explore-kinds` | `("star" "fork" "create" "release" "public")` | The kinds of entries that Explore shows |
| `shipit-explore-about` | `all` | Whose repositories the entries are about: `all`, `mine` or `others` |
| `shipit-branches-watched-repos` | `nil` | The repositories whose new branches give a notification |
