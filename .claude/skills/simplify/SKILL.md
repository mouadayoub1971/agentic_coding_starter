---
name: simplify
description: Simplify and clean up code without changing its behavior. Use this skill whenever someone wants to refactor, clean, or simplify existing code. Trigger on "simplify X", "clean up X", "refactor X", "this code is messy", "reduce complexity in X".
---

# Simplify Code

Simplify and clean up code without changing its behavior.

**Code to simplify:** $ARGUMENTS

## Phase 1 — Understand

1. Read the target code and its tests.
2. Identify the code's responsibility, public interface, and behavior.
3. Run the existing tests to establish a green baseline.

## Phase 2 — Identify Simplifications

Look for:
- **Dead code** — unused functions, unreachable branches, leftover debug code
- **Duplication** — DRY violations that can be extracted
- **Complexity** — deeply nested conditionals, long functions, god classes
- **Magic numbers** — inline literals that should be named constants
- **Poor naming** — names that don't reveal intent
- **Tight coupling** — modules that know too much about each other
- **Missing abstractions** — logic that deserves its own small focused function
- **Comments explaining *what*** — a sign the code isn't self-documenting (rule 9)

## Phase 3 — Simplify (behavior-preserving)

1. Make one small change at a time, in an order that keeps tests green:
   - Remove dead code
   - Extract duplicated logic into a single function
   - Break long functions into small focused ones
   - Replace magic numbers with named constants
   - Rename for clarity
   - Extract abstractions where composition helps
   - Remove `what`-comments (keep only legal headers / tracked TODO/FIXME)
2. Run tests after each change — they must stay green
3. Run the linter

## Phase 4 — Verify

1. Full test suite passes
2. Linter passes
3. Behavior is unchanged (no new features, no removed features)
4. Update `ProjectStructure.md` if files were added/removed

## Rules

- Behavior-preserving only — this is a refactor, not a feature change
- Follow SOLID, DRY, KISS (rule 7)
- No comments in code (rule 9)
- Small focused functions, meaningful names (rule 7)
- If a simplification would change behavior, STOP and surface it — don't sneak it in
