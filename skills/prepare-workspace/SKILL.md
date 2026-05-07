---
name: prepare-workspace
description: Scaffold .izmailov/ inside the current project with placeholder analysis files, run a brief project survey, then invoke prepare-overview, prepare-user-testing, and prepare-challenges. Use when starting to work on a new project.
disable-model-invocation: true
allowed-tools:
  - Bash(mkdir *)
  - Bash(ls *)
  - Bash(test *)
  - Read
  - Glob
  - Write
  - Skill(izmailov:prepare-overview)
  - Skill(izmailov:prepare-user-testing)
  - Skill(izmailov:prepare-challenges)
---

# Prepare workspace

Set up a `.izmailov/` folder inside the current project, survey the project briefly, and dispatch the three sibling preparation skills.

## Hard rules (MUST)

- You MUST NOT overwrite existing files in `.izmailov/`. If a placeholder already exists, leave it alone.
- You MUST create the folder structure even when some placeholder files already exist.
- You MUST run the project survey and print the summary before dispatching siblings.
- You MUST dispatch all three siblings in order, even when the placeholder files already exist.
- You MUST NOT write or edit anything outside `.izmailov/` during scaffolding.
- You MUST use the current working directory as the project root. Do not guess at paths.

## Steps

### 1. Scaffold `.izmailov/`

Run:

```
mkdir -p .izmailov/knowledgebase
```

For each of the four files below, check with `test -f <path>` first. If the file does not exist, write the placeholder body. If it exists, skip it and record "already existed" for the final report.

| File | Placeholder body |
| :--- | :--------------- |
| `.izmailov/PROJECT_OVERVIEW.md` | `# Project overview`<br><br>`<!-- placeholder. Fill this in by running /izmailov:prepare-overview -->` |
| `.izmailov/PROJECT_USER_TESTING.md` | `# Project user testing`<br><br>`<!-- placeholder. Fill this in by running /izmailov:prepare-user-testing -->` |
| `.izmailov/PROJECT_GOAL.md` | `# Project goal`<br><br>`<!-- placeholder. Fill this in by hand. -->` |
| `.izmailov/PROJECT_CHALLENGES.md` | `# Project challenges`<br><br>`<!-- placeholder. Fill this in by running /izmailov:prepare-challenges -->` |

### 2. Brief project survey

Read whichever signals exist, in order. Stop once you can describe the project in one breath:

1. `README.md` / `README*` — find with `Glob("README*")`, read the first match.
2. First manifest that exists: `package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`, `Gemfile`, `composer.json`.
3. Top-level listing: `ls -la`.

Print a 3 to 5 line summary covering:

- What the project is (name and one-line description).
- Stack (language and framework).
- Rough shape (monorepo, single app, library, CLI, plugin, etc.).

Keep it tight. No speculation. If a signal is missing, say so.

### 3. Dispatch siblings in order

Invoke these three skills in sequence:

1. `/izmailov:prepare-overview`
2. `/izmailov:prepare-user-testing`
3. `/izmailov:prepare-challenges`

They are placeholders today and will return "not implemented yet" messages. That is expected.

### 4. Final report

Print one short summary with:

- Which of the four placeholders were created vs already existed.
- That the three siblings were dispatched.

Example:

```
Created: PROJECT_OVERVIEW.md, PROJECT_CHALLENGES.md
Already existed: PROJECT_USER_TESTING.md, PROJECT_GOAL.md
Dispatched: prepare-overview, prepare-user-testing, prepare-challenges
```
