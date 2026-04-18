# Backend Configuration

GitHub is the primary backend. GitLab and Jira are experimental.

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
- Issue creation with assignee, labels, components
- Activity changelog
- Linked and child work items (epics)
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

### Dashboard guard

`M-x shipit-atlassian-dashboard` refuses to open for repos whose resolved backend isn't Jira. If you see

> Atlassian dashboard requires a Jira-configured repo; owner/name resolves to the GitHub backend.

add a matching entry to `shipit-issue-repo-backends` for that repo.
