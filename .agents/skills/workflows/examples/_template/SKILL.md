---
name: my-workflow-name
description: One-line description of what this workflow does.
---

# Workflow Name

## Overview

Brief description of the workflow. What problem does it solve? How many agents are involved? What's the coordination pattern?

## Inputs

- List what the user needs to provide.
- If missing, always ask.

## Safety

- What should this workflow NEVER do?
- What boundaries exist?

## Execution Contract

### Step 1: Gather context

Describe what information to collect before starting.

```sh
# Example: fetch data from external service
gh issue view {ISSUE} --json title,body,labels
```

### Step 2: Do the work

Option A — Single agent:
```sh
# Direct commands
```

Option B — Spawn subagents:
```
sessions_spawn:
  task: |
    Describe exactly what this agent should do.
    Be specific about:
    1. What commands to run
    2. What to check
    3. What format to report results in
  label: "descriptive-label"
  cleanup: delete
```

### Step 3: Validate

Option A — Schema validation via llm-task:
```
llm-task:
  prompt: "Validate the output..."
  schema:
    type: object
    properties:
      passed:
        type: boolean
    required: [passed]
```

Option B — Script-based gate:
```sh
pnpm test
pnpm build
```

Option C — Cross-agent validation:
```
sessions_spawn:
  task: "Independently verify that step 2 produced correct results..."
  label: "validator"
  cleanup: delete
```

### Step 4: Report

Produce structured output:

```json
{
  "status": "success | failure",
  "details": "..."
}
```

## Failure Handling

- What happens when step X fails?
- How to recover or rollback?

## Customization

- What parts should teams modify for their use case?
- What CLI tools can be swapped out?
