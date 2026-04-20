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

Forward magit\'s `>` / `v` fold indicator preference to shipit sections:

```elisp
;; Default: no indicators (matches shipit's previous look)
(setq shipit-section-visibility-indicators nil)

;; Use magit's default (shows > / v in the left fringe)
(setq shipit-section-visibility-indicators \'inherit)

;; Explicit pair
(setq shipit-section-visibility-indicators \'((t . magit-fringe-bitmap>)))
```

See `magit-section-visibility-indicators` for the full list of valid forms.

## Code References

See [[Code Refs]] for the full feature walkthrough.  Common options:

```elisp
;; Global mode — auto-enables in these major modes
(setq shipit-code-refs-global-modes
      \'(prog-mode text-mode conf-mode yaml-ts-mode yaml-mode))

;; Insert format — symbol or format string
(setq shipit-code-refs-insert-format "TODO(%k): %t")

;; Disable auto-picker on PRJ-
(setq shipit-code-refs-auto-picker nil)

;; Broaden matching to any uppercase-prefix key
(setq shipit-code-refs-restrict-to-project-keys nil)
```
