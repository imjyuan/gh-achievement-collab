# Collaboration Note #07

## Topic: What does git reflog track and how long are entries kept?

`git reflog` records updates to the tips of branches and `HEAD` in your local repository. By default, reachable entries are kept for 90 days and unreachable ones for 30 days, allowing recovery from accidental resets.

- Co-authored by `imjyuan` and `zyb0618`
