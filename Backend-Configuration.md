# Backend Configuration

GitHub is the primary backend. GitLab and Jira are experimental.

git-bug is an issue backend for the bugs that the repository itself keeps. Confluence gives notifications and a page search, and has no issues.

## GitHub

Works out of the box with auth-source credentials:

```
# ~/.authinfo.gpg
machine api.github.com login your-username password ghp_...
```

For GitHub Enterprise:

```elisp
(setq shipit-api-url "https://github.example.com/api/v3")
```

## GitLab

```
# ~/.authinfo.gpg
machine gitlab.com login your-username password glpat-...
```

GitLab PRs (merge requests) are detected automatically when the git remote points to a GitLab instance.

## Issue Backends

If `shipit-issues-enabled` is non-nil, `shipit-init` loads the issue backends. The default is nil. `shipit-init` also loads each backend that an entry of `shipit-issue-repo-backends` names. So set both before `shipit-init` runs:

```elisp
(setq shipit-issues-enabled t)
(setq shipit-issue-repo-backends
      '(("acme/coffee" :backend jira
         :base-url "https://example.atlassian.net"
         :project-keys ("PRJ"))))
(shipit-init)
```

For a repository, shipit uses the first issue backend that it finds in this order:

1. The first entry of `shipit-issue-repo-backends` whose pattern matches the name of the repository
2. A backend that finds in the checkout that the repository uses it, as git-bug does
3. `shipit-issue-backend` with `shipit-issue-backend-config`, the default for all repositories

## Jira

Add credentials to auth-source:

```
# ~/.authinfo.gpg
machine your-instance.atlassian.net login your@email.com password your-api-token
```

Configure per-repo mapping in your init file:

```elisp
(setq shipit-issue-repo-backends
      '(("your-org/.*"
         :backend jira
         :base-url "https://your-instance.atlassian.net"
         :project-keys ("PROJ"))))
```

This maps all repos matching `your-org/.*` to the Jira backend. The `:project-keys` list determines which Jira projects are searched for issues.

### Jira Features

- Issue viewing with metadata, description, comments (including emoji reactions on Jira DC/Server — Cloud is placeholder-only, tracked by JRACLOUD-78153)
- Status transitions via `M-;` on the status line
- Assignee management via `M-;` on the assignee line
- Title and label edits via `M-;` on the title line and the labels line
- Issue creation with assignee, labels, components
- Activity changelog
- Linked and child work items (epics)
- Images in the text, an Attachments section, and pictures pasted with `C-y` (see [[Issues]])
- **PR ↔ issue linking** — see [[Linked Issues]]
- **Atlassian dashboard** — see [[Atlassian Dashboard]]

### Backend capability keys

The Jira backend exposes these optional plist keys consumed by higher-level UI:

- `:fetch-reactions` / `:add-reaction` / `:remove-reaction` — description reactions
- `:fetch-comment-reactions-batch` — batch comment reactions (Jira DC/Server)
- `:fetch-project-statuses` — workflow statuses for the Jira status filter
- `:fetch-project-components` — project components for the component filter
- `:fetch-assignable-users` — assignee/reporter completion
- `:issue-type-color` / `:priority-color` — colour metadata for PR linked-issue badges
- `:update-title`, `:update-labels` and `:update-assignee` change the title, the labels and the assignee from the issue buffer.
- `:upload-attachment` attaches a pasted picture to the issue.

### Dashboard guard

`M-x shipit-atlassian-dashboard` refuses to open for repos whose resolved backend isn't Jira. If you see

> Atlassian dashboard requires a Jira-configured repo; owner/name resolves to the GitHub backend.

add a matching entry to `shipit-issue-repo-backends` for that repo.

## Defaults for New Issues

An entry can hold `:create-defaults`, the values that a new issue starts with. It is an alist of field names and values. The field names are `title`, `body`, `issue-type`, `labels`, `assignees` and `components`.

```elisp
(setq shipit-issue-repo-backends
      '(("acme/coffee"
         :backend jira
         :base-url "https://example.atlassian.net"
         :project-keys ("PRJ")
         :create-defaults ((issue-type . "Bug")
                           (labels . ("coffee"))
                           (components . ("Kitchen"))))))
```

`issue-type` is the name of a Jira issue type. `labels`, `assignees` and `components` are lists of names.

A default fills only an empty field. A value from a saved draft stays as it is. `shipit-issue-backend-config` can hold `:create-defaults` too, for the repositories without an entry.

## git-bug

git-bug keeps the bugs of a repository in the repository itself, under `refs/bugs`. If the checkout of the buffer has such bugs, shipit uses the git-bug backend for that repository. You need no setting for this.

shipit runs the program `git-bug`. `shipit-issue-gitbug-executable` can name another program.

An entry in `shipit-issue-repo-backends` comes before this detection. Use an entry to name git-bug for a checkout in another directory:

```elisp
(setq shipit-issue-repo-backends
      '(("acme/coffee" :backend git-bug :dir "~/src/coffee")))
```

`:dir` is the checkout that git-bug runs in. Without `:dir`, git-bug runs in the repository of the buffer.

See [[Issues]] for what the git-bug backend can do.

## Confluence

To get notifications from a site of Confluence Cloud, add an entry with `:backend confluence` and `:base-url`:

```elisp
(add-to-list 'shipit-issue-repo-backends
             '("confluence" :backend confluence
               :base-url "https://example.atlassian.net"))
```

A repository name always holds a `/`, so the pattern `"confluence"` matches no repository. The entry does not change the issue backend of a repository.

The login is the auth-source entry for the host of `:base-url`, the same entry as for Jira on that site. See [[Confluence]].
