# Collaboration Note #04

## Topic: How does git bisect help locate regressions?

`git bisect` performs a binary search across commit history between a known good commit and a known bad commit, reducing the search from O(N) to O(log N) steps. You can also automate it with `git bisect run <test-script>`.

- Co-authored by `imjyuan` and `zyb0618`
