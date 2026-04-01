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
