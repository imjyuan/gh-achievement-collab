# Collaboration Note #43

## Topic: How do you configure Git to use SSH vs HTTPS with gh CLI?

You can run `gh auth setup-git` to configure Git to use `gh` as a credential helper for HTTPS, or set `gh config set git_protocol ssh` to prefer SSH URLs when cloning repositories.

- Co-authored by `imjyuan` and `zyb0618`
