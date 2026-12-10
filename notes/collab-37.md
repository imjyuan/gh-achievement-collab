# Collaboration Note #37

## Topic: What is the difference between git fetch and git pull?

`git fetch` downloads new objects and updates remote-tracking branches without modifying your working tree or local branches. `git pull` runs `git fetch` followed by `git merge` (or `git rebase` if configured).

- Co-authored by `imjyuan` and `zyb0618`
