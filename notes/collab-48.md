# Collaboration Note #48

## Topic: What is the difference between git reset --soft, --mixed, and --hard?

`--soft` moves `HEAD` only, keeping staged and working tree changes; `--mixed` (default) resets the index/staging area while keeping working tree changes; `--hard` resets `HEAD`, index, and working tree.

- Co-authored by `imjyuan` and `zyb0618`
