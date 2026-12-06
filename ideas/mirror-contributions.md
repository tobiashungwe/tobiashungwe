# Idea: mirror contributions from Gitea and work

**Status:** parked (not in v1)

## Problem

Most of my commits live on a self-hosted Gitea and on work repos, so the GitHub
contribution graph undersells how much I actually ship.

## Idea

Replicate the *activity* (dates and counts), never the content or company details.

1. Collect commit timestamps where I am the author:
   `git log --author="<my email>" --format=%aI` per local repo.
2. Replay them as empty commits in a private repo (e.g. `contributions-mirror`):
   `git commit --allow-empty -m "contribution" --date=<timestamp>`
   with `GIT_COMMITTER_DATE` set to the same timestamp.
3. Turn on *Settings → Public profile → Include private contributions*
   so they show up as anonymous green squares.

## Rules

- Commit message is a fixed string: no repo names, no branch names, no client names.
- Repo stays private.
- Only count commits I authored.

## Prior art to check first

- `miromannino/contributions-importer-for-github` does exactly this (anonymised mirror).

## Later

- Run it on a schedule (cron on the NAS) so the graph stays in sync.
