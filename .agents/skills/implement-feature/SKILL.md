---
name: implement-feature
description: Implement a component following documented patterns and the TDD workflow. Use this skill whenever someone wants to build or implement a feature component. Trigger when someone says "implement X", "build the X component", "start working on X", or references a user story that involves implementation work.
---

# Implement Feature (TDD)

Implement a component following documented patterns and the TDD workflow.

**Component to implement:** $ARGUMENTS

## Phase 1 — Research

1. Read the relevant `docs/` files for the requested component.
2. Read existing project code to understand current state and interfaces.
3. Read the relevant `product_spec/` story to understand scope and acceptance criteria.

## Phase 2 — TDD Test List

Before writing ANY implementation code:

1. Propose a comprehensive test list covering:
   - Happy path scenarios
   - Edge cases (empty inputs, single element, boundary conditions)
   - Error scenarios (invalid input, missing deps, failure propagation)
   - Integration with adjacent components
2. Present the test list for review. **STOP and wait for approval before proceeding.**

## Phase 3 — Red → Green → Refactor

After test list approval:

1. **Red** — Write failing tests first
2. **Green** — Implement minimum code to pass each test
3. **Refactor** — Clean up while keeping tests green
4. Follow SOLID principles, keep modules loosely coupled
5. Update `ProjectStructure.md` with new files

## Phase 4 — Completion

1. Run the full test suite + linter (see Build & Run in CLAUDE.md)
2. If the feature has a UI, verify it in the browser via `chrome-devtools` / `playwright` MCP (rule 17) — screenshots, console + network, end-to-end flow
3. Move the story spec from `product_spec/in_progress/` to `product_spec/done/` and tick all ACs

## Rules

- Query Context7 MCP or search docs before using any library API (rule 1)
- Only use the stack defined in CLAUDE.md (rule 5)
- No comments in code (rule 9)
- Keep new modules loosely coupled and highly cohesive
