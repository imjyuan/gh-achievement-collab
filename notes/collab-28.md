# Collaboration Note #28

## Topic: How do you search commit messages or code changes in Git history?

Use `git log --grep='<pattern>'` to search commit messages, or `git log -S '<string>'` (pickaxe) to find commits that added or removed occurrences of a specific string.

- Co-authored by `imjyuan` and `zyb0618`
