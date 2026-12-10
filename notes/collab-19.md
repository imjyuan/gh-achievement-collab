# Collaboration Note #19

## Topic: How can you sign Git commits with SSH keys?

Since Git 2.34, you can set `gpg.format ssh` and `user.signingkey <path-to-pub-key>` to sign commits and tags using existing SSH keys instead of GPG.

- Co-authored by `imjyuan` and `zyb0618`
