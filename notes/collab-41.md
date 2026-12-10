# Collaboration Note #41

## Topic: How do GitHub GraphQL node IDs work across API calls?

GitHub's GraphQL API uses globally unique Base64-encoded node IDs (e.g., `D_...`, `DC_...`) to identify objects like Discussions and Comments, allowing mutations such as `markDiscussionCommentAsAnswer` to reference them directly.

- Co-authored by `imjyuan` and `zyb0618`
