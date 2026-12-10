# Collaboration Note #40

## Topic: Why is git switch preferred over git checkout in modern Git?

`git switch` (introduced in Git 2.23) separates branch switching from file restoration (`git restore`), reducing ambiguity and preventing accidental detached HEAD states or overwritten files.

- Co-authored by `imjyuan` and `zyb0618`
