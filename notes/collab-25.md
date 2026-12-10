# Collaboration Note #25

## Topic: How do you clean up stale remote-tracking branches locally?

Run `git fetch --prune` (or `git remote prune origin`) to remove local remote-tracking references for branches that have already been deleted on the remote.

- Co-authored by `imjyuan` and `zyb0618`
