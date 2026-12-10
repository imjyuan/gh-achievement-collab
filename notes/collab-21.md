# Collaboration Note #21

## Topic: How do you squash local commits before opening a pull request?

Run `git rebase -i HEAD~N` and mark commits after the first as `squash` or `fixup`. Remember to preserve any `Co-authored-by` trailers in the final commit message.

- Co-authored by `imjyuan` and `zyb0618`
