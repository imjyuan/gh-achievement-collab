# Collaboration Note #13

## Topic: How does git stash work with untracked files?

By default, `git stash` only saves tracked modified and staged files. Passing `-u` (`--include-untracked`) includes untracked files, while `-a` (`--all`) also includes ignored files.

- Co-authored by `imjyuan` and `zyb0618`
