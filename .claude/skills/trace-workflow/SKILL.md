---
name: trace-workflow
description: Trace a complete end-to-end workflow through the codebase, showing the full request → processing → response path. Use this skill whenever someone wants to trace a flow, debug a path, or understand how a request travels through the system. Trigger on "trace X", "how does X flow", "follow the X path", "debug the X workflow".
---

# Trace End-to-End Workflow

Trace a complete workflow through the codebase, showing the full request → processing → response path.

## Instructions

**Workflow to trace:** $ARGUMENTS

### Step 1 — Identify the Workflow

Determine which end-to-end flow the user is asking about (e.g. a user action, an API request, a background job, a data transformation).

### Step 2 — Read Documentation

Read the relevant `docs/` files for the workflow. Identify:
- Entry points
- Layers/components involved
- Documented sequence of operations

### Step 3 — Read Project Code

Read the actual implementation to trace how the workflow currently flows through the codebase. Follow the code path across every layer it touches.

### Step 4 — Present the Trace

Show the workflow as a numbered sequence:

```
1. [TRIGGER] User action / external event / scheduled job
2. [ENTRY] Endpoint / handler / worker receives it → validates input
3. [SERVICE] Orchestrates business logic
4. [DOMAIN] Core logic / state mutation / computation
   - sub-steps as needed
5. [PERSISTENCE] Read/write to storage (DB, cache, queue)
6. [RESPONSE] Result returned / event emitted
7. [ERROR PATH] What happens when any step fails
```

For each step, cite the exact file and function (`path/to/file.ts:42`).

### Step 5 — Gap Analysis

Compare the documented / intended workflow against the current implementation:
- Which steps are implemented?
- Which steps are missing or incomplete?
- Where does the flow differ from the documented patterns?
- Where are the failure-mode / error-handling gaps?
