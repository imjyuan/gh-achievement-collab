# Collaboration Note #34

## Topic: When should I use git rebase vs git merge?

Use `git rebase` on local, unpushed feature branches to maintain a linear history, and `git merge` (especially with `--no-ff` or PR merge commits) when integrating shared branches or preserving `Co-authored-by` trailers.

- Co-authored by `imjyuan` and `zyb0618`
