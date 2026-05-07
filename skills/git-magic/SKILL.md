---
name: git-magic
description: Sync a feature branch with latest main, resolve conflicts, commit current work, push the branch, and create a pull request with a repo-matched description.
disable-model-invocation: true
allowed-tools:
  - Bash(git *)
  - Bash(gh *)
  - Skill(izmailov:humanize)
  - AskUserQuestion
---

# Git Magic

Finish the current branch and open a pull request.

## Hard rules (MUST)

- You MUST run `/izmailov:humanize` on commit messages, PR titles, PR summaries, and every PR bullet before using or emitting them.
- You MUST sweep humanize output for em dashes (—) by hand and replace each one with a comma, period, or split sentence. Humanize output is a draft, not the final text.
- You MUST run `git fetch origin main` before comparing, merging, committing, or creating the PR.
- You MUST merge `origin/main` into the current branch before creating the PR.
- You MUST resolve merge conflicts when they are straightforward and verify the result before continuing.
- You MUST stop and ask one targeted question if a conflict cannot be resolved confidently.
- You MUST compare changes against `origin/main` after the merge.
- You MUST NOT run destructive git operations (`reset --hard`, `checkout --`, `clean -fd`, `branch -D`) unless the user explicitly confirms.
- You MUST NOT force push.
- You MUST NOT skip hooks with `--no-verify`, `--no-gpg-sign`, or equivalent unless the user explicitly asks.
- You MUST NOT commit files that likely contain secrets (`.env`, credentials, private keys, tokens). Warn the user instead.
- You MUST NOT stage unrelated dirty files. Only stage files that belong to the requested work.
- You MUST NOT open a PR from `main` or `master` unless the user explicitly confirms.

## Steps

### 1. Inspect branch state

Run:

```bash
git status --short
git branch --show-current
git remote -v
```

If the current branch is `main` or `master`, stop and ask whether to create a feature branch first.

If there are unrelated local changes, leave them untouched. If unrelated changes are mixed into files that need staging, stage only the relevant hunks when possible. If safe staging is not possible without interactive git, ask the user how to proceed.

### 2. Fetch latest main

Run:

```bash
git fetch origin main
```

Never rely on local or cached main state.

### 3. Merge latest main

Run:

```bash
git merge origin/main
```

If there are no conflicts, continue.

If Git refuses to merge because local modifications would be overwritten, stop and ask whether to commit the current work before merging. Do not stash or discard changes without explicit confirmation.

If conflicts exist:

- Run `git status --short` to list conflicted files.
- Read only the conflicted files needed to resolve the merge.
- Resolve conflicts with the smallest correct edit.
- Preserve both sides when both are intentional.
- Run the repo's relevant checks if discoverable from package scripts, Makefile, CI config, or existing docs.
- Stage resolved files with `git add <files>`.
- Continue the merge with `git commit` only when Git requires a merge commit.

If a conflict involves product intent, deleted files, migrations, generated files, lock files, or code you cannot understand confidently, stop and ask one targeted question.

### 4. Compare branch changes

After the merge is complete, run:

```bash
git log --oneline origin/main..HEAD
git diff origin/main...HEAD --stat
git diff origin/main...HEAD
git diff --stat
git diff
```

Use these outputs to understand committed branch changes and uncommitted local changes. Exclude lock files, generated files, and formatting-only diffs from PR bullets unless they are the actual change.

### 5. Stage and commit current work

Run `git status --short` again.

Before staging, check for likely secrets:

- `.env`, `.env.*`
- `*.pem`, `*.key`, `*.p12`, `*.pfx`
- credential, token, secret, or private-key files
- cloud provider credential JSON files

If any likely secret would be staged, stop and warn the user.

Stage only relevant changes:

```bash
git add <relevant-files>
```

Generate a concise commit message from the staged diff. The subject MUST be lowercase except proper nouns, imperative or descriptive in the repo's existing style, and no trailing period.

Run:

```bash
git commit -m "<humanized commit message>"
```

If there is nothing to commit, do not create an empty commit. Continue to PR creation when the branch already contains commits.

If hooks modify files, inspect `git status --short`, stage the hook changes when they belong to the commit, and create a new commit. Do not amend unless the user explicitly asks.

### 6. Push branch

Check tracking state:

```bash
git status -sb
```

If the branch has no upstream, run:

```bash
git push -u origin <branch>
```

If the branch already tracks an upstream, run:

```bash
git push
```

Never force push.

### 7. Build PR title and body

First look for a pull request template in the repo, in this order:

- `.github/PULL_REQUEST_TEMPLATE.md`
- `.github/pull_request_template.md`
- `.github/PULL_REQUEST_TEMPLATE/*.md`
- `PULL_REQUEST_TEMPLATE.md`
- `docs/PULL_REQUEST_TEMPLATE.md`

If a template exists, use its headings and checklist structure. Fill each section from the branch diff and remove placeholder instructions that do not apply.

If no template exists, inspect prior PR style:

```bash
gh pr list --state merged --limit 10 --json number,title,body
```

Match the common structure, heading style, checklist style, and title style used in recent PRs.

If there is no usable template and no consistent prior style, use this fallback body:

```markdown
<1-3 sentence summary of what changed>

### New features
- [x] <one-line change>

### Bug fixes
- [x] <one-line change>

### Improvements
- [x] <one-line change>
```

Fallback rules:

- Include only sections that apply.
- Use `- [x]` for every bullet.
- Keep every bullet one line and under 80 characters.
- Start bullets lowercase unless a proper noun leads.
- Do not end bullets with a period.
- Do not include a stats block, line counts, file counts, or complexity labels.
- Do not mention lock files, generated files, or formatting-only diffs unless they are the actual change.
- Call out breaking changes under `### Breaking changes`.

The PR title should match the repo's prior style when clear. Otherwise use:

```text
<type>(<domain>): <short description>
```

Type MUST be one of:

- `feat`: new user-visible feature
- `improv`: user-visible improvement to an existing feature
- `bug`: user-visible bug fix or regression
- `fix`: internal fix, tests, tooling, infra, build, or CI

### 8. Create the PR

Run:

```bash
gh pr create --title "<title>" --body "<body>"
```

Use a heredoc for multi-line bodies:

```bash
gh pr create --title "<title>" --body "$(cat <<'EOF'
<body>
EOF
)"
```

After creation, return the PR URL and a short note with any checks that were run or skipped.

## Conflict policy

Resolve conflicts yourself only when the correct result follows directly from code context. Examples:

- both branches added imports and both are still needed
- one side moved nearby code and the other side edited it without changing intent
- generated conflict markers wrap identical behavior with small syntax differences

Ask the user before resolving conflicts when intent is unclear. Examples:

- both branches changed business logic differently
- one branch deleted a file the other branch modified
- migrations, lock files, or generated outputs conflict
- tests imply incompatible behavior

## PR description fallback examples

### User-facing PR

```markdown
Adds document sharing and tidies the home screen.

### New features
- [x] new modal to share document
- [x] recent files shortcut on home

### Bug fixes
- [x] fix crash when opening empty folder
```

### Technical PR

```markdown
Rewrites the planner internals without changing user behavior.

### Refactors
- [x] swap branching resolver for adjacency list
- [x] drop unused legacy planner path

### Improvements
- [x] reduce planner allocations on cold cache
```
