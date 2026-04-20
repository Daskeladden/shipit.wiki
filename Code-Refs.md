# Code References

Highlight issue-key references (`PRJ-12345`, `PRJ-42`, etc.) inside code comments and make them actionable — open in shipit, browse in the backend's web UI, copy URL, or create a new issue without leaving the buffer.

## Enabling

Either per-buffer with `shipit-code-refs-mode`, or globally in code-ish modes with `global-shipit-code-refs-mode`:

```elisp
(global-shipit-code-refs-mode 1)
```

`shipit-init` turns this on by default; set `shipit-code-refs-auto-enable` to `nil` to opt out:

```elisp
(setq shipit-code-refs-auto-enable nil)
```

## What gets highlighted

A Jira-style key pattern (`[A-Z][A-Z0-9_]+-[0-9]+`) inside a syntactic comment, matched against the repo's `:project-keys` (from `shipit-issue-backend-config` / `.dir-locals.el`). Keys whose prefix isn't a configured project key are ignored, so uppercase constants like `HTTP-200` don't show up.

Opt out of the restriction if you want broader matching:

```elisp
(setq shipit-code-refs-restrict-to-project-keys nil)
```

Which major modes auto-enable the global mode:

```elisp
(setq shipit-code-refs-global-modes
      '(prog-mode text-mode conf-mode yaml-ts-mode yaml-mode markdown-mode))
```

Add tree-sitter modes that don't derive from `prog-mode` explicitly.

## Actions on a highlighted key

With point on a ref:

| Key   | Action                                    |
|-------|-------------------------------------------|
| `RET` | Open the issue in shipit                  |
| `C-u RET` | Show the full `shipit-code-refs-menu` transient |
| `M-;` | Same transient                            |
| `mouse-1` | Open the issue in shipit              |

Transient actions:

| Key | Action                       |
|-----|------------------------------|
| `o` | Open in shipit               |
| `b` | Browse in the backend web UI |
| `u` | Copy URL to kill ring        |
| `k` | Copy the bare key            |

Embark users get the same actions under category `shipit-issue-ref`.

## Completion — type `PRJ-` and pick

When you type a configured project prefix + `-` inside a comment, a completion picker appears listing open issues from that project.

The picker uses:

- **[consult](https://github.com/minad/consult)** if installed — live server-side search as you type, with built-in throttling.
- Otherwise a vanilla `completing-read` that re-queries the backend when your typed input is 2+ characters (cached per query).

The picker always includes a `+ Create new issue` entry that hands off to `shipit-issue-create-buffer` — useful when you're writing a TODO for a bug that doesn't have a ticket yet.

Auto-open the picker after `-` (default):

```elisp
(setq shipit-code-refs-auto-picker t)   ; default t
```

Turn it off to only trigger via `M-TAB` / `completion-at-point`:

```elisp
(setq shipit-code-refs-auto-picker nil)
```

Manual invocation from any comment context:

```
M-x shipit-code-refs-insert-issue-key
```

Also inserts from point respecting the existing context.

## Insert format

`shipit-code-refs-insert-format` controls what gets dropped into the buffer on selection.

```elisp
;; Default — key + title
(setq shipit-code-refs-insert-format 'key-title)
;; => PRJ-1234: Fix crash when reopening the client

;; Just the key
(setq shipit-code-refs-insert-format 'key)
;; => PRJ-1234

;; Custom format
(setq shipit-code-refs-insert-format "%k: %t")
;; => PRJ-1234: Fix crash when reopening the client

(setq shipit-code-refs-insert-format "TODO(%k): %t")
;; => TODO(PRJ-1234): Fix crash when reopening the client

(setq shipit-code-refs-insert-format "[%k](%u) %t")
;; => [PRJ-1234](https://jira.example/browse/PRJ-1234) Fix crash...
```

Placeholders:

| Placeholder | Expansion                 |
|-------------|---------------------------|
| `%k`        | Bare key                  |
| `%t`        | Issue title (trimmed)     |
| `%u`        | Backend browse URL        |
| `%%`        | Literal `%`               |

Or set to a function taking the propertized key string and returning the insertion text.

### Electric-pair-mode

When `electric-pair-mode` is on and you type `TODO(PRJ-`, the buffer already has a closing `)`. The auto-picker detects this: it replaces `PRJ-` with the key, then if the format suffix starts with the same closing delimiter that's already there (e.g. `)` in `"TODO(%k): %t"`), it skips past the existing `)` instead of double-inserting. Result: a clean `TODO(PRJ-1234): Fix crash when reopening the client`.

## Cache

Completion candidates are cached per-project in `shipit-code-refs--capf-cache`.

```elisp
(setq shipit-code-refs-capf-cache-ttl 300)   ; default 5 min
(setq shipit-code-refs-capf-limit 100)       ; candidates per fetch
(setq shipit-code-refs-capf-state "open")    ; "open" or "all"
```

Clear the cache manually:

```
M-x shipit-code-refs-refresh-completions
```

## Diagnose

If refs aren\'t highlighting when you expect them to:

```
M-x shipit-code-refs-diagnose
```

Reports mode state, total pattern matches, how many pass the project-key restriction, how many land inside comments, and the resolved project keys.

## Example

```python
# TODO(PRJ-1234): Remove this pin once upstream ships the fix
def legacy_shim():
    ...

# PRJ-42 documents the rollout plan; revisit when we enable feature flag X.
```

Both `PRJ-1234` and `PRJ-42` underline, open the issue buffer on `RET`, and expose the action menu on `M-;`.
