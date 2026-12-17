---
name: pr-merge
description: >-
  Squash-merge the open pull request for the current branch and clean up the
  branch, only when that PR exists and the checks that ran succeeded. Use when
  the user asks to merge a PR, finish a PR, land a PR, or complete a pull
  request from the branch they are on. Never ask for a PR number; the skill
  applies only to the PR tied to the checked-out branch.
---

# Merge PR

Work **only** with the pull request for the **current branch**. Do not ask for a
PR number and do not pass one to `gh` — `gh pr view`, `gh pr checks`, and
`gh pr merge` resolve the PR from the branch with no arguments.

If host PR tools are listed (`pull_request_read`, `pull_request_merge`,
`watch_pull_request`, `unwatch_pull_request`), use those instead of the matching
`gh` commands. Omit `number` unless you just read it from that PR.

Squash-merge only. Do not merge if there is no open PR, or if checks failed.

## Prerequisites

### 1. Open PR for the current branch

```bash
gh pr view --json number,state,url,title
```

Or `pull_request_read` with no `number`, if that tool is listed.

If this errors or the PR is not open, do not merge.

### 2. Checks that ran succeeded

```bash
gh pr checks
```

Or `pull_request_read` with `include: ["checks"]`, if that tool is listed.

Do **not** use `gh pr checks --required`. Merge only when the checks that
**actually ran** succeeded (quality, unit, e2e, migrate, deploy, smoke, review
bots, etc.) — not GitHub's required subset. Jobs that gate CI may not be marked
required.

- **Passing**: you may merge.
- **Pending**: wait until they finish, then re-verify. Do not treat pending as a
  failed merge. Default: `gh pr checks --watch`. If `watch_pull_request` is
  listed, call it with `until: "merged"`, end the turn, and squash-merge when
  woken if checks succeeded — no `--watch`, sleep, or poll loops.
- **Failed**: do not merge; point at the PR URL.

## Workflow

After prerequisites pass:

1. **Merge** (current-branch PR):

```bash
gh pr merge --squash --delete-branch
```

Or `pull_request_merge` with `method: "squash"` and `expectedHeadSha` from
`pull_request_read` (`headSha`), if those tools are listed. Do not set
`auto: true` (it keys off required checks).

`--delete-branch` removes the remote head. If local delete errors after a
successful GitHub merge, confirm the PR is merged and continue.

2. **Refresh the default branch** where it is already checked out. Detect it
   (`git rev-parse --abbrev-ref origin/HEAD`); do not assume `main` only.

```bash
git rev-parse --abbrev-ref origin/HEAD
git worktree list --porcelain
```

- Another worktree already has the default branch: `git -C <that-path> pull --ff-only`
  (or `git fetch origin <default>`). Do not checkout the default here.
- Checkout fails because another worktree holds it (`fatal: '<branch>' is
  already used by worktree at '...'`): same as above. Do not require switching
  this worktree to the default branch.
- Linked worktree (`.git` is a file) and no worktree has the default:
  `git fetch origin <default>` and stay on this branch.
- Otherwise: `git checkout <default> && git pull`.

Leave this worktree in place.

If `unwatch_pull_request` is listed and this thread was watching the PR,
unwatch before handing back.
