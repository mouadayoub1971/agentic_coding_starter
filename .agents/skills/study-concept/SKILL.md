---
name: study-concept
description: Study project documentation before implementing a feature. Use this skill whenever someone wants to understand a concept before writing code. Trigger when someone says "explain how X works", "how does X handle Y", "research X before implementing", "I want to understand X", or wants to understand the architecture behind any component.
---

# Study Concept from Documentation

Study the project documentation before implementing. Extract patterns, architecture decisions, and implementation guidance for the requested concept.

## Instructions

1. **Identify relevant docs** — Based on the concept "$ARGUMENTS", find and read matching files from `docs/`:
   - Scan `docs/` filenames and headers for the concept
   - Read the architecture / concept / design-rationale docs that apply

2. **Extract and present**:
   - **Core concept** — What is it and why does it matter?
   - **Architecture patterns** — Data structures, class responsibilities, composition patterns
   - **Algorithm details** — Step-by-step logic, complexity, edge cases
   - **Implementation guidance** — Concrete steps to build it, order of operations
   - **Integration points** — How it connects to other components
   - **Pitfalls & edge cases** — What's easy to miss

3. **Map to the project** — Cross-reference with the build plan / existing code to show where this concept fits and what the project already has vs what's missing.

4. **Output format** — Terse, technical bullet points. No fluff. Assume reader is a senior engineer.
