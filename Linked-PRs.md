# Linked PRs

Each issue buffer shows a **Linked PRs** section listing pull requests that reference the issue — the reverse of the PR-buffer [[Linked Issues]] section.

## Auto-detection

When an issue buffer opens, shipit asks the PR backend for PRs whose title or body mentions the issue key, then verifies each candidate contains the key as a standalone token (case-insensitive, bounded by non-alphanumeric characters).  The initial render shows `(loading…)` while the async lookup runs.

```
🔀 Linked PRs (2)
   ⇶ zivid/zivid-sdk#915  CI: Upload compute device test results   merged
   ⇶ zivid/zivid-sdk#913  Add TODOS                                merged
```

Each entry is a collapsible magit-section. Expand with `TAB` to reveal basic PR metadata; `RET` opens the PR buffer.

## Actions

| Key | Action                                |
|-----|---------------------------------------|
| `RET` | Open the PR buffer                  |
| `TAB` | Toggle the per-PR description section |
| `M-;` | dwim action (open / browse / copy)   |

## Customisation

```elisp
;; Auto-detect when the issue buffer renders (default t)
(setq shipit-issue-linked-prs-auto-detect t)
```

Disable to skip the backend lookup entirely — the section is still present but starts empty. Manual refresh via the issue buffer refresh (`g`).

## Detection strategy

For Jira-keyed issues (e.g. `PRJ-12345`) the backend\'s `:search-raw` is called with `q=repo:OWNER/REPO+is:pr+PRJ-12345`. Results are filtered client-side to only keep PRs whose title or body contain the key as a standalone token. This eliminates false positives when a PR number happens to match a Jira issue number.

For bare GitHub issues (numeric `#N`), GitHub\'s own linking is used; this section mostly exists for cross-tracker setups (Jira issue ↔ GitHub PR).
