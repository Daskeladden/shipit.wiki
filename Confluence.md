# Confluence

shipit works with a site of Confluence Cloud in two ways:

- A change to a page that mentions you or that you watch gives a notification.
- `shipit-confluence-search` finds the pages that hold some words.

shipit does not show a page itself. It opens the page in the browser.

## Setup

Add an entry for the site to `shipit-issue-repo-backends`:

```elisp
(setq shipit-issues-enabled t)
(add-to-list 'shipit-issue-repo-backends
             '("confluence" :backend confluence
               :base-url "https://example.atlassian.net"))
```

If `shipit-issues-enabled` is non-nil and an entry names `:backend confluence`, `shipit-init` loads the Confluence code. So put both settings before `shipit-init` runs.

A repository name always holds a `/`, so the pattern `"confluence"` matches no repository. The entry does not change the issue backend of a repository.

The login is the same auth-source entry as for Jira on that site. The machine is the host of `:base-url`, the login is your email address, and the password is an API token:

```
# ~/.authinfo.gpg
machine example.atlassian.net login you@example.com password your-api-token
```

For several sites, add one entry for each site.

## Notifications

Notifications from Confluence need notification polling, as all notifications do. See [[Notifications]].

These changes give a notification:

- Someone else changes a page or a blog post that mentions you. The reason is `mention`.
- Someone else changes a page or a blog post that you watch. The reason is `subscribed`.

A page that mentions you and that you watch gives one notification, with the reason `mention`.

Each page is one row in the notifications buffer. The row shows the name of the space where other rows show the repository. `TAB` shows the message of the change and a part of the page text. `RET` opens the page in the browser and marks the row as read. `M-;` offers "Open" and "Mark as read".

Confluence keeps no read state, so shipit keeps it for the session. When the page changes again, a row that you read comes back as unread.

If `shipit-notifications-auto-mute-own-activity` is on (the default), a change that you made yourself gives no unread row.

### How shipit Finds the Changes

Each poll asks the search of Confluence for the pages that changed since the poll before. The poll looks back 5 more minutes, so it does not miss a change close to the poll before.

### Limits

- A comment on a page gives no notification. The search finds pages and blog posts only.
- A page that mentions you comes up again at each later change by another person. That change does not have to be about you.
- After a start of Emacs, the first poll looks back one hour. An older change does not show.
- The search of Confluence can leave out a page that you watch only through its space. This is a known fault of that search.
- Each poll gives at most 50 pages that mention you and 50 pages that you watch. shipit leaves out the rest.
- A search that fails gives no notifications in that poll.

## Search Confluence

`M-x shipit-confluence-search` searches the pages and blog posts of Confluence Cloud for words. The words can be in the title or in the text. If `shipit-issue-repo-backends` has a Confluence entry, `w` in the main menu (`M-x shipit`) starts the search too.

The search uses the same entry and the same login as the notifications. If the option holds several Confluence sites, the search first asks which site to search.

Each row shows the title of a page and the name of its space. Next to the row is the time of the last change of the page. The best match comes first.

### Columns with marginalia

With `marginalia-mode` on, each row shows only the title of the page. Three columns next to it show:

- the name of the space, cut at 25 characters
- the user who made the last change
- the time of that change, as `shipit-timestamp-format` says

`marginalia-cycle` (often bound to `M-A`) adds the text around the words found, before these three columns. The text is cut to the room that the widest row leaves in the window. A second `marginalia-cycle` turns the columns off. The rows then show the space again from the next search on.

shipit sets the annotators for the category `shipit-confluence-page` each time it loads. To use another order, set the entry of `marginalia-annotators` after shipit is loaded.

The row no longer holds the space. So if two pages in two spaces have the same title, the second row ends with the id of its page.

With `consult`, there is one prompt, and its rows follow your typing. Without `consult`, there are two prompts. First you type the words, then you choose one of the pages that Confluence found for them.

The words go to the search of Confluence as you typed them. So `"coffee menu"` in double quotes finds the phrase.

`RET` on a row opens the page in the browser.

The search has these limits:

- It shows the first 25 pages and blog posts.
- It finds no comments and no attachments.
