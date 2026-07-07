---
name: architect
description: "Primary skill for feature implementation. Study how the codebase architects a feature across the full stack, then produce a complete implementation guide. Use this skill whenever someone wants to implement a new feature and needs architectural guidance. Trigger on: 'architect X', 'design X', 'how should I build X', 'plan the implementation of X', 'I want to add X', or any new feature that needs full-stack architecture planning."
---

# Architect Feature

Given a feature or concern, study how it should be architected across the full stack and produce a complete implementation guide.

**This is the primary skill for feature implementation.** Use it when starting any new feature.

**Feature/concern to architect:** $ARGUMENTS

## Phase 1 — Discovery

1. Read existing project code to understand current architecture, conventions, and integration points.
2. Read relevant `docs/` files that map to the feature.
3. Read the relevant `product_spec/` story (if any) to understand scope and acceptance criteria.

## Phase 2 — Architecture Blueprint

Produce a complete architecture document:

```
## Feature: [name]

### Approach
- Layer-by-layer: [classes, data structures, algorithms]
- Data flow: [request → processing → response path]
- Key files: [list of files read]

### Project Architecture
- Module placement: [where each piece goes in the project]
- Class design: [classes, their responsibilities, interfaces]
- Data structures: [key types, models, schemas]
- API contract: [endpoints, request/response schemas, messages]
- State management: [what state, where it lives, how it flows]

### Integration Points
- Depends on: [existing modules this touches]
- Affects: [modules that will need updates]
- New dependencies: [any new libraries needed — must be in stack]
```

## Phase 3 — Implementation Guide

Step-by-step implementation plan:

```
### File Changes
1. [NEW/EDIT] path/to/file
   - Purpose: ...
   - Key classes/functions: ...

### Implementation Order
1. [step] — why this first
2. [step] — depends on step 1

### Skeleton Code
[Class stubs with interfaces, type hints — ready for TDD]

### Test Strategy
- Unit tests: [what to test, edge cases]
- Integration tests: [cross-module interactions]
- E2E tests: [full workflow validation]
```

## Phase 4 — Production Considerations

- Concurrency: thread safety, async patterns, locking strategy
- Memory: object lifecycle, cleanup
- Performance: caching, lazy evaluation, batch operations
- Error resilience: recovery patterns, graceful degradation

## Rules

- Read source/docs directly — don't guess or rely on memory
- Query Context7 MCP before using any library API (rule 1)
- Keep modules loosely coupled, favor composition over inheritance
- Follow SOLID
- Output must be actionable — a developer should be able to start coding from this
