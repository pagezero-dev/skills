---
name: pr-merge
description: >-
  Squash-merge the open pull request for the current branch and clean up the
  branch, only when that PR exists and the checks that ran succeeded. Use when
  the user asks to merge a PR, finish a PR, land a PR, or complete a pull
  request from the branch they are on. Never ask for a PR number; the skill
  applies only to the PR tied to the checked-out branch. In T3 Code, use host
  PR tools and worktree-safe default-branch refresh; `gh` is fallback only.
---

# Merge PR

Work **only** with the pull request for the **current branch**. Never ask for a
PR number and never invent one.

Prefer host PR tools when they are listed: `pull_request_read`,
`pull_request_merge`, `watch_pull_request`, `unwatch_pull_request`. Do not
`gh pr view` / `gh pr checks` / `gh pr merge` when those tools exist. Use `gh`
only when they are absent (plain Cursor/CLI).

Squash-merge only. Do not merge if there is no open PR, or if checks failed.

## Prerequisites

### 1. Open PR for the current branch

Host: `pull_request_read` with no `number` (the branch's PR).

Fallback: `gh pr view --json number,state,url,title` (no number argument).

If this errors or the PR is not open, do not merge.

### 2. Checks that ran succeeded

Host: `pull_request_read` with `include: ["checks"]`.

Fallback: `gh pr checks` (no number). Do **not** use `gh pr checks --required`.

Merge only when the checks that **actually ran** succeeded (for example
quality, unit, e2e, migrate, deploy, smoke, Bugbot)—not GitHub's required
subset. Jobs that gate CI may not be marked required.

- **Failed**: do not merge; point at the PR URL.
- **Pending**, and you will merge this PR yourself: `watch_pull_request` with
  `until: "merged"`, then **end the turn**. No `--watch`, sleep, or poll loops.
  When woken, re-read checks and squash-merge if they succeeded. A wake is not
  a merge decision. Do not bounce pending CI back to the user as a failed merge.
- **Pending** without host watch (plain CLI): `gh pr checks --watch`, then
  re-verify.

Do not use GitHub auto-merge (`auto: true`): it keys off required checks.

## Workflow

After prerequisites pass:

1. **Squash-merge** (current-branch PR only).

Host: `pull_request_merge` with `method: "squash"` and `expectedHeadSha` from
`pull_request_read` (`headSha`). Omit `number` unless you just read it from
that same PR.

Fallback: `gh pr merge --squash --delete-branch` (no number).
`--delete-branch` removes the remote head. If local delete errors after a
successful GitHub merge, confirm the PR is merged and continue.

2. **Refresh the default branch** where it is already checked out. Detect it
   (`git rev-parse --abbrev-ref origin/HEAD`); do not assume `main` only.

```bash
git rev-parse --abbrev-ref origin/HEAD
git worktree list --porcelain
```

- Another worktree already has the default branch: `git -C <that-path> pull --ff-only`
  (or `git fetch origin <default>`). Do not `git checkout` the default here.
- Checkout of the default fails because another worktree holds it
  (`fatal: '<branch>' is already used by worktree at '...'`): same as above.
  Do not require switching this feature worktree to the default branch.
- This is a linked worktree (`.git` is a file) and no worktree has the
  default: `git fetch origin <default>` and stay on this branch.
- Otherwise: `git checkout <default> && git pull`.

Leave this worktree in place.

3. **Unwatch** (`unwatch_pull_request`) before handing back if this thread was
   watching the PR.
