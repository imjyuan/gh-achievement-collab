# Collaboration Note #33

## Topic: How does git merge --no-ff differ from fast-forward merge?

Using `git merge --no-ff` always creates a merge commit even when the branch could be fast-forwarded. This preserves the feature branch topology and makes it easier to revert an entire feature as a single commit.

- Co-authored by `imjyuan` and `zyb0618`
