# Git cheat sheet

## The four places
Working folder > staging (`git add`) > local repo (`git commit`) > GitHub (`git push`)

## Daily loop
| Command | What it does |
|---|---|
| `git switch main` then `git pull` | Start from the latest main |
| `git switch -c docs/thing` | Make a new branch and move onto it |
| `git status` | What's changed and what's staged |
| `git add file.md` | Stage one file |
| `git commit -m "docs: ..."` | Save a snapshot with a message |
| `git push -u origin docs/thing` | Send the branch to GitHub (first time) |
| `gh pr create --web` | Open a PR in the browser |
| `gh pr merge --squash --delete-branch` | Squash merge and tidy up |

## Looking around
| Command | What it does |
|---|---|
| `git log --oneline -5` | Last 5 commits, one line each |
| `git diff` | Changes not staged yet |
| `git branch` | List my branches |

## Undo
| Command | What it does |
|---|---|
| `git restore file.md` | Throw away unsaved edits to a file |
| `git revert <id>` | Undo a merged commit safely with a new commit |

## Messages I hit
| Message | Meaning |
|---|---|
| nothing to commit, working tree clean | Already committed, or the file was never saved |
| pathspec did not match any files | Wrong folder or wrong file name |