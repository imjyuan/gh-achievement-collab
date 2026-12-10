# Collaboration Note #47

## Topic: How do you inspect what changed in a specific file across commits?

Use `git log -p -- <path>` to view the patch diff for each commit affecting that file, or `git log --follow -p -- <path>` to track changes across file renames.

- Co-authored by `imjyuan` and `zyb0618`
