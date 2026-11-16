# Stacked Pull Requests

A stack is a row of pull requests in which each one is based on the one below it. Each pull request stays small, and the reviewers can read the work one layer at a time. The stacked preview turns the commits of one branch into such a stack.

GitHub groups the pull requests of a stack, and it shows the stack on each of them. On GitLab, the merge requests are based on one another, but GitLab does not group them.

## Open the preview

Check out the branch that holds the work, and run `M-x shipit-stacked-preview`. In the preview of a pull request (`p` in the main menu), `S` opens it too.

The preview fetches from `origin` at the start, and again on `g`. With a prefix argument, `shipit-stacked-preview` asks for the base at the start. Without it, shipit finds the base by itself: the nearest commit below `HEAD` that is the head of a branch with an open pull request, or else the default branch.

## What the preview shows

The first line says how many commits are over which base. Below it are these lines:

| Line | What it says |
|------|--------------|
| `Head:` | Your branch and the subject of its last commit |
| `Upstream:` | The branch that yours tracks, and how far it is ahead or behind |
| `Base:` | The branch under the stack, and its pull request if it has one |
| `Next:` | The next step to make the stack |

Below the lines are the layers, the newest at the top and the base at the bottom. Each layer is one future pull request. A layer row shows the branch of the layer and how far the layer got:

| State | Meaning |
|-------|---------|
| `no branch yet` | The layer has no branch |
| `not pushed` | The branch is not on the remote |
| `pushed` | The branch is on the remote, without a pull request |
| `PR #N` | The pull request of the layer, with its checks and its review decision |
| `merged into main` | The layer is in the base |

If the remote copy of a layer differs from yours, the row says so: "rebased on the remote" or "new commits on the remote".

## Make a stack

As an example, the branch `coffee-order` has four commits:

```
order: print a receipt
order: take an order
menu: add prices
menu: add the coffee list
```

The preview proposes two layers, because commits that share a subject prefix go into one layer. The lower layer holds the two `menu:` commits, and the upper layer holds the two `order:` commits. Nothing is rebased, so you can change the divisions at no cost.

1. Look at the base and the divisions. `s` on a commit divides the layer after that commit. `s` on the last commit of a layer joins it with the layer above.
2. Press `b c` to put a branch on each layer. To give a layer another name, press `b m` on it.
3. Press `P`, and then `P` again, to push every layer. The push is atomic, so a refused push leaves the remote as it was.
4. Press `RET` on the lowest layer. The preview of its pull request opens. Write the description and submit it. You come back to the stacked preview.
5. Press `RET` on the next layer, and do the same.

The `Next:` line follows these steps and says which one is next. When each layer has a pull request, the line goes away.

If the base is a local branch that the remote does not have, `RET` on a layer offers to push the base first. If the base is a tag or a single commit, shipit stops and says why.

## Change your mind

`C-/` takes back the last `s` or the last change of the base. `C-?` does it again. undo-tree and vundo work in the preview too.

`RET` on the base, on the `Base:` line or on the base row, picks another base. The preview then divides the commits again, as it does at the start. A base that leaves no commits is refused.

## Split a layer that has a pull request

A reviewer can ask you to make a layer smaller. Press `s` on a commit inside the layer. The new lower layer gets a name from its commit subjects. If a branch elsewhere has that name, shipit adds `-2` to it. The `Next:` line then names the steps of the split.

Nothing changes on GitHub until you submit the new layer. Then shipit does three things:

1. It takes the pull requests out of the stack on GitHub. GitHub does not change the base of a pull request in a stack, and it adds pull requests to a stack only on top.
2. It makes the new branch the base of the pull request above.
3. It makes the stack again, in the order of the layers. The stack gets a new number.

If GitHub refuses the new base, shipit makes the old stack again, and the `Next:` line says to press `R`. `R` builds the stack again from the pull requests of the layers.

## Rebase the stack

`r` opens the rebase menu. shipit works out each rebase, and magit runs it with `--update-refs`, so the branch of each layer moves with its commits. The menu shows its plan first: which layers move onto the base, and which ones it leaves out as merged.

| Key | Action |
|-----|--------|
| `b` | Rebase onto the newest base, without the merged layers |
| `o` | Follow the copies on the remote, after a bot rebased them |
| `f` | Fold fixup commits into their layers |
| `-A` | Autostash, on by default |
| `-i` | Interactive rebase |

The menu shows only the actions that apply. If a rebase stops on a conflict, solve the conflict in magit as usual. The menu then offers `r` to continue, `s` to skip and `a` to abort. After an abort, the preview shows its old layers again.

If GitHub or GitLab says that the pull request of a layer merged, the layer counts as merged. This also works after a squash merge. Without an answer of the forge, git decides. To git, a layer is merged when a merge of it into the base changes nothing.

A typical case: the pull request of the lowest layer was squash-merged into `main`. Press `g`, then `r b`. The remaining layers move onto the new `main`, and the merged layer is left out. Then press `P` to push the moved layers.

## Merge the stack

Merge from the pull request buffer with `M-m`. On GitHub, shipit merges through the asynchronous merge API of GitHub. For a pull request in a stack, the question names the open pull requests below it, because GitHub merges them too. GitHub merges no draft, so the question also names the drafts below it. If you answer yes, shipit marks them ready for review first. Then shipit says whether the merge went through, went into the merge queue, or failed, with the reason that GitHub gives. After a merge, GitHub rebases the layers above.

## The stack in a pull request buffer

A pull request buffer shows the stack that the pull request belongs to, with the state, checks and review decision of each pull request. `RET` on a row opens that pull request. `TAB` on a row shows its branch, its author and its description. `M-w` on the heading copies the address of the stack, and on a row the address of its pull request.

## Other keys

| Key | Action |
|-----|--------|
| `v` | Draw the stack on a canvas (Emacs 32, see the README section Canvas views) |
| `$` | Show the git commands that shipit ran, with their output |
| `g` | Fetch, read the stack again and draw it |
| `q` | Quit |

If the width of its window changes, the preview draws again. It asks GitHub for the checks and reviews once, and again on `g`.
