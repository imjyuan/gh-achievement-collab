# Collaboration Note #22

## Topic: What is a detached HEAD state in Git?

Detached HEAD means `HEAD` points directly to a specific commit hash rather than a branch reference. Any new commits made there won't belong to a branch unless you create one with `git switch -c <branch>`.

- Co-authored by `imjyuan` and `zyb0618`
