---
name: read-their-code
description: Read another project's source or Git history. Use when asked how a project implements something, how two implementations differ, or when an upstream change landed. A project name is enough.
---

Use the checkout or revision the user named. Otherwise look in `~/.explore/repos/` for an existing clone.

Clone missing repos into `~/.explore/repos/<owner>__<repo>`. Keep the full Git history on both clones and fetches.

For current upstream code, run `git pull --ff-only` on a clean default branch. On another branch or with local changes, use `git fetch` and read the remote branch without touching the working tree. If you have to rely on an older checkout, say so.

Point to the file and symbol that answer the question. Link to GitHub files with a permalink pinned to the full commit SHA. Include line anchors where useful. For a change over time, cite the commit.
