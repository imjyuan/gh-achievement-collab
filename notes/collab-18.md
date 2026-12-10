# Collaboration Note #18

## Topic: What are Git hooks and where are they stored?

Git hooks are scripts triggered at lifecycle events like `pre-commit` or `commit-msg`. By default they live in `.git/hooks/`, though `core.hooksPath` can point to a version-controlled directory.

- Co-authored by `imjyuan` and `zyb0618`
