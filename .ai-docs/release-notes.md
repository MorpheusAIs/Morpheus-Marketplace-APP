# Release Notes

This document describes how the curated release notes body is maintained in promote and Release pull requests. This repository does not publish GitHub Releases, tags, or release jobs. The curated PR body is the change record for each promotion into `main`.

## Who writes the curated body and where

The curated release notes body is written into the pull request body of promote PRs (title starts with `promote:`) and Release PRs (title starts with `Release`). These PRs target `main` from `dev`. The body is written by the maintainer who opens the PR and describes the changes being promoted into `main`.

## Merge setting that must stay

The repository merge-commit settings are `merge_commit_title=PR_TITLE` and `merge_commit_message=PR_BODY`. Squash is disabled; merge commits are on. This setting must stay as it is. Changing it would drop the curated body from the merge commit.

## Where the record lives

The curated release notes body lives in the promote PR body on GitHub and in the merge commit on `main`. To view the merge commit body: `git log -1 --pretty=format:%B <merge commit>`. The merge commit into `main` carries the PR title, a blank line, then the PR body. Nothing publishes it elsewhere.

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
