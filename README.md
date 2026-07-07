# agentic_coding_starter

A reusable project template that bakes in a full agentic coding workflow — **TDD**, user-story
tracking, git worktree branching, branch/commit/PR conventions, code-review criteria, and a
skill system (Claude Code + OpenCode/Codex).

Copy this folder into a new project, fill in the `{{PLACEHOLDER}}` values, and you're set up.

## What's inside

```
claude_template_workflow/
├── CLAUDE.md                  # Main workflow file (Claude Code reads this). Edit placeholders.
├── AGENTS.md                  # OpenCode/Codex mirror — rule 8 = NO git writes by default
├── ProjectStructure.md        # File-tree + per-file annotation registry (update on every file add)
├── README.md                  # This file
├── .mcp.json                  # MCP servers (Playwright, shadcn — extend as needed)
├── .gitignore
├── .claude/
│   ├── settings.local.json    # Claude Code permissions
│   ├── commands/              # Slash commands (one .md per skill, no frontmatter)
│   └── skills/                # Skill definitions (SKILL.md with YAML frontmatter)
│       ├── architect/                # /architect — full-stack architecture guide for a new feature
│       ├── implement-feature/        # /implement-feature — TDD red→green→refactor workflow
│       ├── study-concept/            # /study-concept — understand a concept from docs/ before coding
│       ├── trace-workflow/           # /trace-workflow — trace an end-to-end flow through the codebase
│       ├── review-against-docs/      # /review-against-docs — diff impl vs docs/
│       ├── write-tests/              # /write-tests — generate a test list / tests for a component
│       └── simplify/                 # /simplify — clean & simplify code without changing behavior
├── .agents/
│   └── skills/                # Mirror of .claude/skills/ for OpenCode/Codex
├── .codex/
│   └── config.toml            # Codex config (model, reasoning effort, MCP servers)
├── product_spec/              # User stories — the single source of truth (rule 12)
│   ├── planned/               #   backlog
│   ├── in_progress/           #   active
│   ├── done/                  #   completed
│   └── TEMPLATE-US-XXX.md     # Story template — copy to start a new story
└── docs/                      # Research & reference docs (architecture, concept deep-dives)
```

## How to bootstrap a new project

### 1. Copy the template

```bash
cp -R /Users/mouadayoub1971/Nafas/claude_template_workflow /path/to/new-project
cd /path/to/new-project
```

### 2. Fill in placeholders

Search for `{{` and replace every placeholder. The big ones:

| Placeholder | Where | Example |
|---|---|---|
| `{{PROJECT_NAME}}` | `CLAUDE.md`, `AGENTS.md` context | `MyApp` |
| `{{ONE_LINE_DESCRIPTION}}` | context | `a REST API for invoicing` |
| `{{PROJECT_SLUG}}` | rule 13, worktree dirs | `myapp` |
| `{{REPO_ROOT}}` | rule 8, rule 13 | `~/code/myapp` |
| `{{INTEGRATION_BRANCH}}` | rules 8/13, git flow, checklists | `develop` |
| `{{ALIAS}}` | branch naming | `ma` (for MyApp) |
| `{{GITHUB_ORG}}/{{REPO_NAME}}` | code review | `me/myapp` |
| `{{PROJECT_MAIN_IDEA}}` | clarifications + main idea | 1-2 paragraphs |
| Stack block | languages/frameworks/pkg managers/libs | your real stack |
| Build & Run block | commands | your real commands |

```bash
# Quick way to find them all:
grep -rn '{{' CLAUDE.md AGENTS.md ProjectStructure.md
```

### 3. Optional sections — keep or delete

- **Frontend** ("Frontend Design Direction" section in CLAUDE.md/AGENTS.md): delete that section
  if the project is backend-only.
- **Environment setup** (rule 10): set to your venv/node activation command, or delete the rule.

### 4. Pick your agent runtime

- **Claude Code** → uses `CLAUDE.md` + `.claude/skills/` + `.claude/commands/`. Rule 8 lets
  Claude commit inside a worktree but never push without confirmation.
- **OpenCode / Codex** → uses `AGENTS.md` + `.agents/skills/` + `.codex/config.toml`. Rule 8
  is stricter: NO git writes at all unless the user explicitly asks and confirms.

You can keep both files in the same repo (they coexist); each agent reads its own.

### 5. Configure MCP servers

The kit ships with 6 MCP servers configured in both `.mcp.json` (Claude Code) and
`.codex/config.toml` (Codex/OpenCode). See [`mcp-servers.md`](./mcp-servers.md) for
what each does and where to get API keys.

| Server | Purpose | Key needed |
|---|---|---|
| `chrome-devtools` | Drive + inspect live Chrome (Google DevTools) | none |
| `playwright` | Browser automation / E2E | none |
| `shadcn` | Add shadcn/ui components | none |
| `context7` | Up-to-date library docs (rule 1) | optional |
| `tavily` | Real-time web search (rule 15) | **`TAVILY_API_KEY`** |
| `vercel` | Manage Vercel projects/deployments | OAuth (browser) |

Before first use: set your `TAVILY_API_KEY` (get one at tavily.com) in `.mcp.json` and
`.codex/config.toml`. Comment out any server you don't want, then restart the agent.

### 6. Initialise git and start your first story

```bash
git init && git checkout -b main
# create your integration branch:
git checkout -b develop
```

Start a user story (see rule 12):
```bash
cp product_spec/TEMPLATE-US-XXX.md product_spec/planned/US-001-<slug>.md
# fill it in, then move to in_progress:
mv product_spec/planned/US-001-<slug>.md product_spec/in_progress/
```

Create a worktree for it (rule 13):
```bash
git worktree add ../{{PROJECT_SLUG}}-<slug> -b <branch-name> develop
```

## Workflow at a glance

```
new story
  → copy TEMPLATE-US-XXX.md into product_spec/planned/  (fill ACs)
  → move to product_spec/in_progress/
  → create git worktree from integration branch
  → /architect <feature>            (full-stack design)
  → /study-concept <concept>        (understand it from docs/ first)
  → /implement-feature <component>  (TDD: propose test list → red → green → refactor)
  → /write-tests <component>        (if you need more coverage)
  → /trace-workflow <flow>          (verify the end-to-end path)
  → /review-against-docs            (sanity-check impl vs docs)
  → /simplify <code>                (clean up before PR)
  → verify in browser via chrome-devtools/playwright MCP  (rule 17)
  → update ProjectStructure.md      (every new file)
  → move spec to product_spec/done/, tick ACs
  → provide push command + PR title — user confirms push
```

## Rules summary (full text in CLAUDE.md / AGENTS.md)

1. Docs before code (Context7 → Tavily → WebSearch)        9. No comments in code
2. Architect-level communication                           10. Environment setup
3. Track file origins in ProjectStructure.md               11. Use skills proactively
4. Pragmatic solutions (boring tech, fewer deps)           12. Product spec = source of truth
5. Respect the stack                                       13. Worktree setup procedure
6. TDD workflow (test list first)                          14. No amend/force-push once PR open
7. Clean code & SOLID                                      15. When stuck, pull docs — don't guess
8. Git worktree workflow                                   16. Keep the stack on supported versions
17. Verify features in browser via MCP (chrome-devtools/playwright)
