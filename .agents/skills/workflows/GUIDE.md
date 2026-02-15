# Agentic Workflows Guide

How to create multi-agent workflows in OpenClaw where agents collaborate, validate each other's work, and integrate with external tools like GitHub, Jira, and other APIs.

## Core Concepts

OpenClaw has four building blocks for agentic workflows:

| Building Block | What It Does | When to Use |
|---|---|---|
| **`sessions_spawn`** | Spawn a subagent with a task | Parallel work, delegation, validation |
| **`llm-task`** | Run a JSON-only LLM call with schema validation | Structured data extraction, classification |
| **`lobster`** | Execute typed pipelines with approval checkpoints | Deterministic multi-step automations |
| **Skills (SKILL.md)** | Reusable agent instructions with execution contracts | Repeatable team processes |

## Architecture

```
┌─────────────────────────────────────────────────┐
│  Main Agent (orchestrator)                      │
│  - Receives user request                        │
│  - Spawns subagents for parallel work           │
│  - Receives results via auto-announce (push)    │
│  - Synthesizes and validates                    │
├─────────────────────────────────────────────────┤
│         ┌──────────┐  ┌──────────┐              │
│         │ Subagent  │  │ Subagent  │             │
│         │ "doer"    │  │ "checker" │             │
│         └──────────┘  └──────────┘              │
│              │              │                    │
│         Uses tools:    Uses tools:               │
│         - gh cli       - gh cli                  │
│         - bash         - llm-task                │
│         - lobster      - bash                    │
└─────────────────────────────────────────────────┘
```

**Key principle**: Results flow back automatically via push-based announce. Subagents do NOT poll. The orchestrator waits for announcements.

## Pattern 1: Spawn + Validate (Two-Agent Check)

The simplest multi-agent pattern. One agent does work, another validates it.

```
Orchestrator spawns:
  1. "doer" agent   → performs the task
  2. "checker" agent → validates the doer's output

Both announce results back to orchestrator.
Orchestrator compares and decides.
```

This is defined as a skill. See `workflows/examples/deploy-and-verify/SKILL.md`.

## Pattern 2: Fan-Out / Fan-In

Spawn N agents in parallel, collect all results, synthesize.

```
Orchestrator spawns:
  1. Agent A → reviews component X
  2. Agent B → reviews component Y
  3. Agent C → reviews component Z

All three announce back.
Orchestrator synthesizes into unified report.
```

## Pattern 3: Pipeline (Sequential Handoff)

Each step produces artifacts consumed by the next step. This is the PR workflow pattern.

```
Step 1: review-pr    → writes .local/review.json
Step 2: prepare-pr   → reads .local/review.json, writes .local/prep.env
Step 3: merge-pr     → reads both, merges
```

Human checkpoints between steps provide judgment.

## Pattern 4: LLM-as-Judge Validation

Use `llm-task` to have a separate LLM call validate structured output against a schema.

```
Agent does work → produces JSON artifact
llm-task validates:
  - prompt: "Does this output satisfy the acceptance criteria?"
  - schema: { "type": "object", "properties": { "passed": { "type": "boolean" }, "issues": { ... } } }
```

## How to Create a Workflow

### Step 1: Define the workflow as a SKILL.md

Create `.agents/skills/<workflow-name>/SKILL.md`:

```yaml
---
name: my-workflow
description: One-line description of what this workflow does.
---
```

Then write the execution contract in markdown. See the examples in `workflows/examples/`.

### Step 2: Define steps with clear inputs/outputs

Each step should declare:
- **Inputs**: What it needs (files, environment, tool access)
- **Actions**: What it does (shell commands, API calls, subagent spawns)
- **Outputs**: What it produces (files, structured JSON, environment vars)
- **Validation**: How to verify the step succeeded

### Step 3: Use off-the-shelf CLI tools

OpenClaw agents have bash access. Use standard tools directly:

| Tool | Usage |
|---|---|
| `gh` | GitHub CLI - PRs, issues, releases, actions |
| `jira` | Jira CLI (go-jira or atlassian-cli) |
| `curl` | Any REST API |
| `git` | Version control operations |
| `docker` | Container operations |
| `kubectl` | Kubernetes operations |
| `aws`/`gcloud`/`az` | Cloud provider CLIs |

Example in a skill step:
```sh
# Create a Jira ticket from structured findings
gh issue create --title "$TITLE" --body "$BODY" --label "from-workflow"
```

### Step 4: Add validation steps

Every workflow should have at least one validation step. Options:

1. **Schema validation** via `llm-task` with a JSON Schema
2. **Script-based gates** (e.g., `pnpm test`, `pnpm build`)
3. **Subagent cross-check** (spawn a checker agent)
4. **Artifact validation** (verify expected files exist and have correct structure)

## Configuration

### Subagent limits (config.json5)

```json5
{
  "agents": {
    "defaults": {
      "subagents": {
        "maxSpawnDepth": 2,          // Allow sub-sub-agents (orchestrator → doer → helper)
        "maxChildrenPerAgent": 5,    // Max concurrent children per session
        "archiveAfterMinutes": 60    // Auto-cleanup delay
      }
    }
  }
}
```

### Tool access control

```json5
{
  "agents": {
    "defaults": {
      "tools": {
        "allow": ["bash", "exec", "gh", "lobster", "llm-task", "sessions_spawn"]
      }
    }
  }
}
```

## Writing Your First Workflow

1. Copy `workflows/examples/deploy-and-verify/SKILL.md` as a starting point
2. Modify the steps to match your process
3. Test by invoking the skill name in chat
4. Iterate on the execution contract

The goal is that **anyone on your team can read the SKILL.md and understand the entire workflow** without needing to write code. The agent follows the contract.
