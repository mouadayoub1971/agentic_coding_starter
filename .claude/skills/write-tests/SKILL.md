---
name: write-tests
description: Propose a test list and write tests for a component following the TDD workflow. Use this skill whenever someone wants to write or design tests for a feature. Trigger on "write tests for X", "test X", "what should I test for X", "add test coverage for X", or when starting TDD on a new component.
---

# Write Tests

Propose a test list and write tests for a component following the TDD workflow.

**Component to test:** $ARGUMENTS

## Phase 1 — Understand the Component

1. Read the component's source code and any related `docs/`.
2. Read the relevant `product_spec/` story for acceptance criteria.
3. Identify the component's public interface, inputs, outputs, and side effects.

## Phase 2 — Propose Test List

Before writing any test code, propose a comprehensive test list:

- **Happy paths** — the main success scenarios
- **Edge cases** — empty inputs, single element, boundary conditions, max/min
- **Error scenarios** — invalid input, missing deps, failure propagation, timeouts
- **Integration** — interactions with adjacent components
- **Concurrency** — race conditions, idempotency (if applicable)
- **Regression** — tests for any known past bug in this area

Present the list for review. **STOP and wait for approval before writing test code.**

## Phase 3 — Write Tests

After approval:

1. Follow the project's existing test conventions (framework, layout, naming)
2. Write failing tests first (Red)
3. Each test should assert one behavior — keep tests small and focused
4. Use descriptive test names that explain the scenario and expected outcome
5. Avoid test interdependence — each test sets up and tears down its own state

## Phase 4 — Verify

1. Run the new tests — confirm they fail for the right reason (Red) or pass (Green) depending on whether the implementation exists
2. Run the full suite to ensure no regressions
3. Update `ProjectStructure.md` with new test files

## Rules

- Query Context7 MCP for the test framework's API if unsure (rule 1)
- No comments in test code (rule 9) — test names carry the documentation
- Tests cover happy paths, edge cases, AND error scenarios (code-review criterion)
