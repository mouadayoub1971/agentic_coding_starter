# AGENTS.md

> **Starter kit workflow file — Codex/OpenCode variant.** This is the OpenCode/Codex mirror of
> `CLAUDE.md`. The only meaningful difference is rule 8: agents running under this file must NOT
> perform any git write operation unless the user explicitly asks and confirms. Copy this into a
> new project alongside `CLAUDE.md` and replace every `{{PLACEHOLDER}}` with project-specific
> values. Delete sections that don't apply.

## Context

{{PROJECT_NAME}} is {{ONE_LINE_DESCRIPTION}}.

We follow **TDD (Test-Driven Development)**. When implementing a new user story, always start by proposing the test list first — covering expected behavior, edge cases, and error scenarios. Only after the test list is reviewed and agreed upon do we begin implementation (red → green → refactor cycle).

This is a **team codebase** — other developers are actively working on it. Be cautious when refactoring code written by others: keep changes scoped, avoid unnecessary rewrites, and don't break existing interfaces. Before major changes, check if we need to pull latest to avoid conflicts. When in doubt, ask before touching someone else's code.

Key folders at the repo root:
- **`docs/`** — Documentation and research notes (architecture deep-dives, concept explanations, design rationale). Reference material to understand concepts before implementing.
- **`product_spec/`** — All user stories, organized by status: `planned/` (backlog), `in_progress/` (active), `done/` (completed). Each story is a separate markdown file. This is the single source of truth for story status and acceptance criteria. See rule 12.
- **`.agents/skills/` and `.claude/skills/`** — Custom OpenCode/Claude Code skills for this project. Trigger via `/skill-name` (e.g., `/architect`, `/implement-feature`, `/study-concept`). See rule 11 for the full mapping.

## Rules

1. **Docs before code** - BEFORE implementing with any library/framework: query Context7 MCP → Tavily search → fallback to built-in WebSearch/WebFetch. Never assume API knowledge is current.

2. **Architect-level communication** - Be terse. No fluff. Technical bullet points > verbose explanations. Assume reader is senior engineer.

3. **Track file origins** - On file creation, update `ProjectStructure.md`:
   ```
   path/file.ext - US-XXX, US-YYY - lowercase description (4-10 words)
   ```

4. **Pragmatic solutions** - Optimize for: integration speed > theoretical perfection. Choose boring tech. Minimize dependencies. If two solutions work, pick the simpler one.

5. **Respect the stack** - Only use frameworks/libraries/package manager defined in Stack section.

6. **TDD workflow** - For every new user story: propose the test list first (happy paths, edge cases, error scenarios). Wait for review/approval before writing any implementation code. Follow red → green → refactor.

7. **Clean code & SOLID** - Follow SOLID principles, separation of concerns, DRY, and KISS. Write small focused functions, meaningful names, and clear abstractions. Favor composition over inheritance. Keep modules loosely coupled and highly cohesive. No dead code, no magic numbers, no god classes.

8. **Git worktree workflow + no git write by default** - The git repository root is `{{REPO_ROOT}}`. The default integration branch is `{{INTEGRATION_BRANCH}}` (e.g. `develop`) — never work directly on it. For every new feature, bugfix, hotfix, or refactor: create a worktree from the integration branch using the branch naming convention in the Workflow section. NEVER run `git add`, `git commit`, `git push`, or any other git write operation unless the user explicitly asks and confirms. Instead, provide the exact commands with the correct branch name, commit message, push command, and PR title for the user to review. Help with code review and merge strategy when asked.

9. **No comments in code** - Good code is self-documenting. Use clear naming, small functions, and obvious structure instead of comments. Do not add inline comments, block comments, or documentation comments to explain *what* code does — the code itself should make that obvious. The only acceptable comments are legal headers or `TODO`/`FIXME` tags tied to a tracked issue.

10. **Environment setup** - {{ENVIRONMENT_SETUP_RULE — e.g. "Before running any Python command, activate the venv: source .venv/bin/activate" or "Before running Node commands, ensure pnpm install has run". Delete if not needed.}}

11. **Use skills proactively** - Always trigger the appropriate skill when the task matches. Key mappings:
    - Implementing a new feature → `/architect` (full-stack architecture guide)
    - Implementing a component via TDD → `/implement-feature` (TDD workflow)
    - Understanding a concept before coding → `/study-concept`
    - Reviewing code against docs → `/review-against-docs`
    - Tracing an end-to-end flow → `/trace-workflow`
    - Writing tests → `/write-tests`
    - Simplifying/cleaning code → `/simplify`

12. **Product spec as source of truth** - All user stories live in `product_spec/`:
    - `product_spec/planned/` — backlog (not yet started)
    - `product_spec/in_progress/` — actively being worked on
    - `product_spec/done/` — completed stories
    - **When starting a story:** create `US-XXX-<slug>.md` in `planned/` using the template (`product_spec/TEMPLATE-US-XXX.md`), then move it to `in_progress/`.
    - **When completing a story:** move the file from `in_progress/` to `done/` and tick all ACs.
    - **When fixing or refactoring:** update the file in `done/` to reflect the change.
    - **Before any implementation work:** read the relevant spec file first to understand scope and ACs.
    - **When starting a story:** also record the worktree created for it in the spec file under `## Worktree`.
    - Story template lives at `product_spec/TEMPLATE-US-XXX.md`.

13. **Worktree setup procedure** - When starting any new story or task that requires code changes:
    1. From `{{REPO_ROOT}}`, create a worktree: `git worktree add ../{{PROJECT_SLUG}}-<short-slug> -b <branch-name> {{INTEGRATION_BRANCH}}`
    2. Name the worktree dir as `{{PROJECT_SLUG}}-<short-slug>` (e.g. `myapp-auth-flow`, `myapp-home-ui`)
    3. Do all implementation work inside the worktree directory — never on the integration branch directly
    4. **Never run `git add` or `git commit` inside a worktree unless the user explicitly asks.** Show the user what changed and wait for confirmation before staging or committing anything.
    5. When done, provide the exact push command and PR title — **do not push without user confirmation**
    6. After merge, clean up: `git worktree remove ../{{PROJECT_SLUG}}-<short-slug> && git branch -d <branch-name>`
    7. Multiple worktrees can coexist — each maps to one story/task running in parallel

14. **No amend / force-push once a PR is open** - As soon as a branch has an open PR on GitHub, every fix is a **new commit**. Never `git commit --amend` and never `git push --force` / `--force-with-lease` against the PR branch. Reviewers (and the PR diff view) rely on a stable, append-only history once the PR exists. Pre-PR amends are fine while iterating on the first commit; the moment the PR is created the branch is frozen to append-only. Applies equally to lint fixes, typo fixes, and CI-warning cleanups — push a new commit, let CI re-run.

15. **When stuck, pull docs — don't guess** - Whenever you hit any trouble (failing/unclear API, library behavior not as expected, errors you can't immediately explain, or you're unsure of current best practice): query Context7 MCP first for the relevant library/framework docs, then Tavily search, then fall back to built-in WebSearch/WebFetch. Never improvise from possibly-stale memory — verify against current docs before continuing.

16. **Keep the stack on supported versions** - Never pin or recommend an end-of-life / unsupported version of any stack component (languages, frameworks, base images, CI runners, etc.). Before pinning or bumping a version, verify it is still actively maintained (not past its EOL / end-of-support date) — use Context7 → Tavily → WebSearch, and check the project's official release/EOL policy. Prefer the latest stable supported release; pin exactly (no floating ranges) and record the rationale where pins live. Re-audit pins whenever a story touches infra/deps.

17. **Verify features in the browser via MCP** - After implementing a feature with a UI or web surface, verify it in the browser using the `chrome-devtools` and `playwright` MCP servers: navigate to the feature, take screenshots, check the console + network for errors, and walk the user flow end-to-end. This is the visual + functional complement to the unit/integration suite — it catches rendering bugs, console errors, and broken flows that tests miss. Keep ONE browser session across all steps: reuse the managed page (login, navigation, assertions) and never spin up a new browser context per action — that state does not survive between tool calls and only leaks windows.

## Clarifications

- **Project Main Idea** - {{PROJECT_MAIN_IDEA}}
- **User Stories** - Backlog of stories (planned, in progress, or done)

## Stack

> Fill in your project's stack. Delete rows that don't apply.

### Languages
- {{LANGUAGE_BACKEND}} (backend)
- {{LANGUAGE_FRONTEND}} (frontend)

### Frameworks
- {{FRAMEWORK_BACKEND}} (backend API)
- {{FRAMEWORK_FRONTEND}} (frontend)
- {{BUNDLER}} (frontend bundler)

### Package Managers
- {{PKG_BACKEND}} (backend)
- {{PKG_FRONTEND}} (frontend)

### Libraries — Backend
- {{...}}

### Libraries — Frontend
- {{...}}

## Build & Run

```bash
# Backend
cd {{BACKEND_DIR}}
{{PKG_BACKEND}} install          # install dependencies
{{PKG_BACKEND}} run dev          # start dev server
{{PKG_BACKEND}} run test         # run all tests
{{PKG_BACKEND}} run lint         # lint

# Frontend
cd {{FRONTEND_DIR}}
{{PKG_FRONTEND}} install         # install dependencies
{{PKG_FRONTEND}} dev             # start dev server
{{PKG_FRONTEND}} test            # run tests
{{PKG_FRONTEND}} build           # production build
{{PKG_FRONTEND}} lint            # eslint check
```

## Project Structure

See [ProjectStructure.md](./ProjectStructure.md) for the full file tree and per-file annotations.

**When adding/moving/removing files, update `ProjectStructure.md`** (entries follow: `path/file.ext - US-XXX - lowercase description (4-10 words)`).

## Project Main Idea

{{PROJECT_MAIN_IDEA — 1-2 paragraph description of what the project is and its key differentiators.}}

## Key Design Decisions

- {{DECISION_1}}
- {{DECISION_2}}

## Frontend Design Direction *(optional — delete if no frontend)*

**UX model:** {{UX_MODEL_REFERENCE}}

**UI style:** {{UI_STYLE_DESCRIPTION}}

### Key Patterns to Follow
- {{PATTERN_1}}
- {{PATTERN_2}}

## User Stories

All stories are tracked in `product_spec/` — see rule 12.
- Planned: `product_spec/planned/`
- In Progress: `product_spec/in_progress/`
- Done: `product_spec/done/`

## Workflow

### Branch Naming

```
<repo>-<alias>-<type>/<issue-id>-<short-description>

repo:    be | fe                          # backend | frontend (delete one if monorepo-single-lang)
alias:   {{ALIAS}}                         # project alias
type:    feature | bugfix | hotfix | release | refactor | chore
issue:   GitHub issue number
```

**Examples:**
```
be-{{ALIAS}}-feature/#12-<slug>
be-{{ALIAS}}-bugfix/#34-<slug>
fe-{{ALIAS}}-feature/#15-<slug>
fe-{{ALIAS}}-refactor/#78-<slug>
```

### Commit Naming

```
[<ISSUE-ID>] <TYPE>(<scope>): <summary>

- detailed bullet points
- what changed and why

Refs: #<issue> | Closes: #<issue> | Relates: #<issue>
```

**TYPE is UPPERCASE in commits, lowercase in branches.**

**Types:** `FEAT | FIX | HOTFIX | REFACTOR | TEST | DOCS | CHORE`

### PR Title

```
[<ISSUE-ID>] <TYPE>: <summary>
```
Same as commit format, without a scope.

### Git Flow

```
main              < production-ready, protected, no direct pushes
  |
  +-- staging     < pre-production, auto-deployed to staging env
  |
  +-- {{INTEGRATION_BRANCH}}  < integration branch, PRs land here first
        |
        +-- feature/bugfix branches > PR to integration branch (squash merge)
        +-- hotfix branches > PR to main + cherry-pick to integration branch
```

### Before Merging Checklist

- [ ] Rebase on latest integration branch: `git fetch origin && git rebase origin/{{INTEGRATION_BRANCH}}`
- [ ] Run backend test suite: `cd {{BACKEND_DIR}} && {{PKG_BACKEND}} run test`
- [ ] Run backend linter: `cd {{BACKEND_DIR}} && {{PKG_BACKEND}} run lint`
- [ ] Run frontend test suite: `cd {{FRONTEND_DIR}} && {{PKG_FRONTEND}} test`
- [ ] Run frontend linter: `cd {{FRONTEND_DIR}} && {{PKG_FRONTEND}} lint`
- [ ] Force push rebased branch: `git push --force-with-lease`
- [ ] Squash commits in PR
- [ ] Delete source branch after merge
- [ ] All checks passed
- [ ] At least 1 approval

### Code Review

**Repo:** `{{GITHUB_ORG}}/{{REPO_NAME}}`

**Step 1 — Fetch PR info:**
```bash
gh pr list --repo {{GITHUB_ORG}}/{{REPO_NAME}} --state all
gh pr view <PR_NUMBER> --repo {{GITHUB_ORG}}/{{REPO_NAME}}
gh pr diff <PR_NUMBER> --repo {{GITHUB_ORG}}/{{REPO_NAME}}
```

**Step 2 — Review criteria (all must be checked):**

1. **Clean code & SOLID** — small focused functions; no dead code, magic numbers, or god classes; DRY/KISS; no comments in code (rule 9).
2. **Best practices** — typed/structured errors, no empty catch/except blocks (don't swallow errors); no OWASP top-10 vulnerabilities; tests cover happy paths, edge cases, error scenarios; no unused imports or debug code.
3. **Project conventions** — branch name `<repo>-<alias>-<type>/<issue-id>-<short-description>`; commits `[<ISSUE-ID>] TYPE(scope): summary`; file origins tracked in `ProjectStructure.md`.

**Step 3 — Post review:**
```bash
gh pr review <PR_NUMBER> --repo {{GITHUB_ORG}}/{{REPO_NAME}} --comment --body "Review feedback here"
gh pr review <PR_NUMBER> --repo {{GITHUB_ORG}}/{{REPO_NAME}} --approve
gh pr review <PR_NUMBER> --repo {{GITHUB_ORG}}/{{REPO_NAME}} --request-changes --body "Changes needed"
```

## Resources & Documentation

- `docs/` — Research and reference docs (architecture, concept deep-dives, design rationale)
- `product_spec/` — User stories by status: `planned/`, `in_progress/`, `done/`
- `{{REPO_DIR}}/README.md` — Project README
