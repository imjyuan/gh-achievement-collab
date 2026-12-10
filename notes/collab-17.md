# Collaboration Note #17

## Topic: How does GitHub prevent secondary rate limits on API mutations?

GitHub recommends spacing out mutating requests (like creating PRs, issues, or comments), avoiding concurrent bursts, and respecting `Retry-After` headers or backing off on HTTP 403/429 responses.

- Co-authored by `imjyuan` and `zyb0618`
