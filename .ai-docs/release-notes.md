# Release Notes

This document describes how the curated release notes body is maintained in promote and Release pull requests. This repository does **not** currently publish GitHub releases: there is no release workflow, no tags, and no releases exist. The curated PR body is the change record for each promotion into `main`.

## Who writes the curated body and where

The curated release notes body is written into the pull request body of promote PRs (title starts with `promote:`) and Release PRs (title starts with `Release`). These PRs target `main` from `dev`. The body is written by the maintainer who opens the PR and describes the changes being promoted into `main`.

## Merge commit

When a promote or Release PR is merged into `main`, it must be merged with a merge commit (not squash or rebase). The merge dialog title and body should be left as offered. The PR body is the curated summary written by the maintainer opening the promote PR.

## Where the summary lives

The curated release notes body lives in the promote PR body on GitHub. Currently no workflow publishes it elsewhere. The PR body is the authoritative record of what was shipped in that promotion.

## How changes flow

1. Feature and fix PRs are merged into `dev`.
2. A maintainer opens a promote PR (titled `promote: ...` or `Release ...`) from `dev` into `main`.
3. The promote PR body contains the curated release notes summary.
4. The PR is merged with a merge commit.
5. Both `dev` and `main` deploy through AWS Amplify. No test branch is used.

## Checklist for the promote / Release PR author

Before merging a promote or Release PR:

- [ ] PR title starts with `promote:` or `Release`.
- [ ] PR body contains the curated release notes for this promotion.
- [ ] Merge method is set to **Create a merge commit** (not squash or rebase).
- [ ] Merge dialog title and body are left unedited.
- [ ] Never merge `main` back into `dev`.
