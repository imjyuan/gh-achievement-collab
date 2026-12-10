# Collaboration Note #12

## Topic: What is a Git shallow clone and when should it be used?

A shallow clone (`git clone --depth 1`) downloads only the latest commit snapshot without full history. It significantly speeds up CI/CD pipelines where historical commits are unnecessary.

- Co-authored by `imjyuan` and `zyb0618`
