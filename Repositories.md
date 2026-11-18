# Repositories

Three views show a repository as a whole: the page of a repository, the branches of a repository and the Explore feed.

## The Page of a Repository

`H` in the main menu (`M-x shipit`) opens the page of a repository. `M-x shipit-open-repo-buffer` does the same. The prompt offers the repository of each git remote of the checkout, and the repository of `origin` is the default. You can also type another repository, for example `acme/coffee`.

The page has these sections:

- The header shows the name, the owner, the default branch, the Type line, the stars, the description and the Watching line. Under it, the Languages section shows the share of each language.
- README shows the README of the repository.
- Pull Requests shows the open and the closed pull requests.
- Issues shows the open and the closed issues.
- Discussions shows the recent discussions.

If issues or discussions are off in shipit, the page does not show their section. Languages, Pull Requests, Issues and Discussions start folded.

### The Lists

The header and the README show first. The lists of pull requests, issues and discussions load at the same time in the background, and each list shows when it arrives. Until then, its heading says `(loading…)`.

The first page of a list has 100 open items, 5 closed items or 25 discussions. The pull requests and the issues show the newest first, and `+` adds the next older ones below them. The discussions show the one with the latest activity first, as on GitHub. Each heading gives the total that the forge counts, for example:

```
🔁 Pull Requests (1234 open)
  Open (100 of 1234)
  Closed (5 of 40210)
```

If a list fails to load, its heading says why, for example `Open (failed: HTTP 502)`. A list without items has no heading. GitLab gives no total for a list of more than 10000 items, so then the heading shows only the count of the items on the page.

### The Type Line and the Stars

The Type line says that the repository is private or internal, a fork or archived. On a repository that you administer, the line also says that the repository is public. If there is nothing to say, the page has no Type line.

The Stars line shows the number of stars of the repository. If the forge gives no count of stars, the page has no Stars line.

### The README

The README shows as the forge shows it. The HTML of a README shows as paragraphs, headings, lists, quotes, centered blocks and pictures with links. An HTML table draws as a table, with its cells side by side.

shipit joins the lines of each paragraph, as a forge does. Then it fills the paragraph to `shipit-readme-fill-column`, which is 80 by default. With nil, Emacs wraps the lines at the edge of the window.

`RET` on a link opens it. A link to a pull request or an issue opens in shipit, and another link opens in the browser. `C-u RET` on a link shows a menu of actions for the link.

A video in the README gets a Play button, as in the other buffers of shipit. A video that was uploaded to GitHub gets a header instead. `RET` or `TAB` on the header hides or shows the video. To play a video in the buffer, you need the package canvas-browser. See "Moving Pictures and Videos" on [[Customization]].

### Keys

| Key | Action |
|-----|--------|
| `RET` | Open the pull request, the issue, the discussion or the link at point. On the Watching line, open the subscription menu. Elsewhere, fold or unfold the section. |
| `SPC` / `M-;` | Do the same as `RET` |
| `+` | Load the next page of the pull requests or the issues at point. With a prefix argument N, load the list again with N more items. |
| `f` | Filter the section at point: by title, or only the items that you wrote. `x` in the menu clears the filter. |
| `w` | Open the subscription menu: watching, participating or ignoring. If the forge can star, `s` there stars or unstars the repository. |
| `o` | Open the repository in the browser |
| `M-w` | On the header, copy the URL of the repository. With a region, copy the region. |
| `g` / `r` | Read the page again |
| `$` | Show the git commands that shipit ran, with their output |
| `q` | Quit |

## Branches

`B` in the main menu or `M-x shipit-branches` shows the branches of the repository that you are in. With a prefix argument, `shipit-branches` asks for the repository. Only the GitHub backend lists branches.

The branches stand in the groups of the branches page of GitHub:

- The default branch.
- Your branches. If you made the last commit of a branch, the branch is yours.
- The active branches of others.
- The stale branches. If a branch had no commit for 90 days, it is stale. This group starts folded.

Each line shows the name of the branch, the time and the author of its last commit, and its pull request with the state. The pull request is an open one, or one of the 100 that were updated last. So an older merged or closed pull request does not show.

| Key | Action |
|-----|--------|
| `RET` | Open the branch in shipit (see below). On a group heading, fold or unfold the group. |
| `f` | Filter the branches as you type. If the name or the author of a branch holds each word that you type, the branch stays. |
| `w` | Watch the repository, or stop watching it |
| `o` | Show the page of the branch in the browser |
| `M-w` | Copy the name of the branch |
| `L` | Switch the times between a date and how long ago |
| `g` | Read the branches again |
| `SPC` | Open a menu of these actions. The menu also compares the branch in the browser (`c`) and copies its URL (`u`). `SPC` closes the menu. |
| `q` | Quit |

With meow, the buffer starts in the insert state, because meow takes `SPC` in its motion state.

### Open a Branch

`RET` on a branch opens it in shipit:

- A branch with a pull request opens the pull request.
- The default branch opens the page of the repository.
- Any other branch shows how it differs from the default branch, as the compare page of GitHub does. The view shows the commits, the changed files with their diffs, the checks and the comments on the commits.

In the view of a branch, `o` shows the commit at point in the browser. Elsewhere in the view, `o` shows the compare page in the browser.

If the backend has no comments on commits, `RET` shows the compare page in the browser.

With the package `embark`, the line of a branch has these actions:

| Key | Action |
|-----|--------|
| `o` | Open the branch in shipit |
| `b` | Show the branch in the browser |
| `c` | Compare the branch in the browser |
| `w` | Copy the name of the branch |
| `u` | Copy the URL of the branch |

### Watch for New Branches

`w` watches the repository, and `w` again stops. Each time shipit polls for notifications, it then asks for the branches of each watched repository. A new branch whose last commit someone else made gives a notification. `RET` on the notification shows how the branch differs from the default branch.

These branches give no notification:

- The branches that the buffer showed before you pressed `w`.
- A branch whose last commit you made.
- A branch with an open pull request, also a draft. The pull request gives a notification of its own.

If a branch gets an open pull request after its notification came, the notification goes away at the next poll.

`w` saves the list of watched repositories with Customize. You can also set the list in your init file:

```elisp
(setq shipit-branches-watched-repos '("acme/coffee"))
```

The first poll of a repository that you add to the list only learns its branches. `shipit-branches-watch-file` keeps the branches that shipit saw, and each notification of a new branch until you read it. So a restart gives no notification for old branches, and it loses no unread notification.

## Explore

`e` in the main menu or `M-x shipit-explore` shows what the people that you follow and the repositories that you watch do on GitHub. Only the GitHub backend has this feed. An entry is one of these events:

- Someone starred a repository.
- Someone forked a repository.
- Someone created a repository.
- A release came out.
- A repository became public.

Each entry has a line, the newest first. The columns are the same as in the notifications buffer: the repository, who did what, the kind and the time. The lines that you did not see before stand out.

| Key | Action |
|-----|--------|
| `RET` | Open the page of the repository in shipit. For a release, open the releases of the repository at its tag. |
| `SPC` / `f` | Open the menu of what Explore shows |
| `g` | Read the feed again |
| `L` | Switch the times between a date and how long ago |
| `q` | Quit |

The menu has a switch for each kind of entry: `s` for stars, `f` for forks, `c` for new repositories, `r` for releases and `p` for repositories made public. `a` chooses whose repositories the entries are about: all repositories, only yours, or only those of others. With only yours, you see who starred or forked your repositories. `SPC` closes the menu.

A switch of the menu stays until Emacs quits. `shipit-explore-kinds` and `shipit-explore-about` hold the same choices for your init file.

With meow, Explore starts in the insert state, because meow takes `SPC` in its motion state.

### A Notification of New Entries

An entry of the feed is not a notification of its own. But shipit can tell you of new entries with one notification:

```elisp
(setq shipit-explore-notify t)
```

shipit then reads the feed each time it polls for notifications. The notification says how many entries are new, and `RET` on it opens Explore. You can mark it as read like any other notification. Only a newer entry brings it back.
