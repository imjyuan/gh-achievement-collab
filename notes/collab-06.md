# Collaboration Note #06

## Topic: How can I safely undo a pushed commit without rewriting history?

Use `git revert <commit-hash>` to create a new commit that applies the inverse changes. Unlike `git reset`, `git revert` does not rewrite shared history and avoids force-pushing.

- Co-authored by `imjyuan` and `zyb0618`
