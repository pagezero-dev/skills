---
name: pr-create
description: >-
  Create GitHub pull requests following conventional naming patterns, creating a
  branch if needed. Use when the user asks to create or open a PR, submit
  changes for review, or push work to GitHub.
---

# Create PR

## Workflow

1. **Keep the current feature branch** if HEAD is already a non-default branch
   with a usable name. Detect the default (`git rev-parse --abbrev-ref
   origin/HEAD`); do not assume `main` only. Create a new branch only when on
   `main`/`master`/the default:

```bash
git checkout -b <type>/<short-description>
```

2. **Commit existing changes** (follow repo commit conventions). Do not
   empty-commit. If there is nothing to commit, open the PR from commits already
   on this branch.

3. **Push and create the PR:**

```bash
git push -u origin HEAD
gh pr create --title "<type>(<scope>): <description>" --body "$(cat <<'EOF'
## Summary
- <what changed and why>

## Test plan
- [ ] <how to verify>

EOF
)"
```

If `pull_request_create` is listed, call it with that title and body instead.
It pushes and links — do not `git push` then `gh pr create`.

If `unwatch_pull_request` is listed and this thread was watching the PR,
unwatch before handing back.

## Branch Naming

When creating a new branch, use:

```
<type>/<short-description>
```

- **type**: `feat`, `fix`, `chore`, `docs`, `refactor`, `test`, `ci`, `perf`, `style`, `build`
- **short-description**: lowercase, words separated by hyphens, max ~50 chars

**Examples:**

```
feat/add-user-authentication
fix/resolve-login-redirect-loop
chore/upgrade-dependencies
docs/update-api-reference
refactor/extract-payment-service
```

## PR Title

[Conventional Commits](https://www.conventionalcommits.org/) format:

```
<type>(<optional-scope>): <description>
```

- **type**: same as branch types above
- **scope** (optional): module or area affected (e.g., `auth`, `ui`, `db`, `payments`)
- **description**: imperative mood, lowercase start, no period at end

**Examples:**

```
feat(auth): add magic link login flow
fix(payments): resolve webhook signature validation
chore: upgrade React to v19
docs(api): add rate limiting documentation
refactor(db): extract query builder utilities
```

## Inferring Type

| Change | Type |
|--------|------|
| New feature or capability | `feat` |
| Bug fix | `fix` |
| Maintenance, deps, config | `chore` |
| Documentation only | `docs` |
| Code restructure, no behavior change | `refactor` |
| Adding or updating tests | `test` |
| CI/CD pipeline changes | `ci` |
| Performance improvement | `perf` |
| Formatting, whitespace, semicolons | `style` |
| Build system or tooling | `build` |
