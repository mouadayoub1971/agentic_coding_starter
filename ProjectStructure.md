# Project Structure

> Update this file every time you add, move, or remove a file.
> Entry format: `path/file.ext - US-XXX, US-YYY - lowercase description (4-10 words)`

```
{{PROJECT_SLUG}}/
├── CLAUDE.md                                  - workflow rules, stack, conventions
├── AGENTS.md                                  - OpenCode/Codex mirror of CLAUDE.md
├── ProjectStructure.md                        - this file
├── README.md                                  - starter kit usage guide
├── .mcp.json                                  - MCP servers config
├── .gitignore
├── .claude/
│   ├── settings.local.json                    - Claude Code permissions
│   ├── commands/                              - slash command definitions
│   └── skills/                                - skill definitions (SKILL.md)
├── .agents/
│   └── skills/                                - mirror of .claude/skills/ for OpenCode/Codex
├── .codex/
│   └── config.toml                            - Codex config (model, MCP)
├── product_spec/
│   ├── TEMPLATE-US-XXX.md                     - story template
│   ├── planned/                               - backlog stories
│   ├── in_progress/                           - active stories
│   └── done/                                  - completed stories
└── docs/                                      - research & reference docs
```

<!-- Add your project's source tree below. Keep entries annotated with the story that created them. -->

```
{{PROJECT_SLUG}}/
└── <source code tree — annotate each file: path/file.ext - US-XXX - lowercase description>
```
