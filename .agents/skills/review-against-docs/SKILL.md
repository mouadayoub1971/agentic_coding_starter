---
name: review-against-docs
description: Review the project's implementation against its own documentation in docs/ to find drift, missing features, and doc/code mismatches. Use this skill during code review or when docs and code seem out of sync. Trigger on "review against docs", "does the code match the docs", "check docs vs implementation", "is our X documented".
---

# Review Implementation Against Docs

Compare the project's implementation against its own documentation in `docs/` to find drift, missing features, and mismatches.

**Area to review:** $ARGUMENTS

## Instructions

1. **Find relevant docs** — Scan `docs/` for files covering the requested area. Read them to understand the intended design, behavior, and constraints.

2. **Read the corresponding code** — Read the implementation that the docs describe.

3. **Check for**:
   - **Drift** — code has evolved but docs haven't (or vice versa)
   - **Missing features** — docs describe behavior the code doesn't implement
   - **Undocumented behavior** — code does things the docs don't mention
   - **Contract violations** — code breaks a documented guarantee / interface
   - **Edge cases** — docs call out edge cases the code doesn't handle

4. **Produce a review report**:
   ```
   ## Docs vs Code: [area]

   ### In sync
   - [what matches]

   ### Drift / mismatches
   - docs say X (docs/file.md:12), code does Y (file.ts:40) — impact: ...

   ### Doc gaps (code has, docs don't)
   - [behavior worth documenting]

   ### Code gaps (docs have, code doesn't)
   - [documented behavior missing from code — file an issue or implement]
   ```

5. **Recommend action** — for each finding, say whether to fix the code, fix the docs, or file an issue.

## Rules

- Read docs and code directly — don't guess
- Cite exact locations on both sides
- Keep docs as the source of truth for intent; code as the source of truth for reality
