---
name: triage-issue
description: Triage a GitHub issue by analyzing it, finding related code, checking for duplicates, and producing a structured assessment. Demonstrates fan-out/fan-in pattern with LLM-as-judge validation.
---

# Triage Issue

## Overview

Fan-out workflow: three agents work in parallel to analyze different aspects of a GitHub issue. An LLM-as-judge step validates the combined triage is consistent and complete. The orchestrator synthesizes everything into a single triage report.

## Inputs

- Ask for the GitHub issue number or URL.
- If missing, always ask.

## Safety

- Read-only workflow. No code changes, no issue mutations until user confirms.
- Agents should not comment on the issue or close it without explicit approval.

## Execution Contract

### Step 1: Fetch issue context

```sh
gh issue view {ISSUE} --json title,body,labels,assignees,comments,createdAt,author
```

Store the issue body for all agents to reference.

### Step 2: Fan-out — spawn three analysis agents

**Agent 1: Duplicate Finder**

```
sessions_spawn:
  task: |
    Search for duplicate or related GitHub issues for issue #{ISSUE}.
    Issue title: "{TITLE}"
    Issue body summary: "{BODY_SUMMARY}"

    1. Search existing issues: gh issue list --state all --search "{KEY_TERMS}" --json number,title,state,labels --limit 20
    2. For each candidate, check similarity of problem description
    3. Report: list of potential duplicates with confidence (high/medium/low) and reasoning
  label: "triage-duplicates-{ISSUE}"
  cleanup: delete
```

**Agent 2: Code Investigator**

```
sessions_spawn:
  task: |
    Find the code areas most likely related to issue #{ISSUE}.
    Issue title: "{TITLE}"
    Issue body summary: "{BODY_SUMMARY}"

    1. Search the codebase for keywords from the issue (file names, function names, error messages)
    2. Identify the top 3-5 most relevant files/functions
    3. Assess complexity: is this a one-file fix, cross-cutting change, or architectural issue?
    4. Report: relevant files with line numbers, complexity assessment, suggested approach
  label: "triage-code-{ISSUE}"
  cleanup: delete
```

**Agent 3: Impact Assessor**

```
sessions_spawn:
  task: |
    Assess the impact and priority of issue #{ISSUE}.
    Issue title: "{TITLE}"
    Issue body summary: "{BODY_SUMMARY}"

    1. Check if this affects a critical path (auth, data integrity, security)
    2. Check how many users might be affected (look at related issue comments, usage patterns)
    3. Check if there's a workaround mentioned
    4. Suggest priority: P0 (critical), P1 (high), P2 (medium), P3 (low)
    5. Suggest labels based on analysis
    6. Report: priority, impact area, affected users estimate, workaround availability, suggested labels
  label: "triage-impact-{ISSUE}"
  cleanup: delete
```

### Step 3: Collect and validate with LLM-as-judge

After all three agents announce their results, use `llm-task` to validate consistency:

```
llm-task:
  prompt: |
    You are validating a triage assessment for GitHub issue #{ISSUE}.
    Three agents produced these analyses:

    DUPLICATE ANALYSIS: {AGENT_1_RESULT}
    CODE ANALYSIS: {AGENT_2_RESULT}
    IMPACT ANALYSIS: {AGENT_3_RESULT}

    Validate:
    1. Are the analyses consistent with each other?
    2. Does the priority match the identified impact?
    3. Are there gaps (e.g., code analysis found security issue but impact didn't flag P0)?
    4. Is there enough information to act on this issue?

    Return your assessment.
  schema:
    type: object
    properties:
      consistent:
        type: boolean
      gaps:
        type: array
        items:
          type: string
      adjusted_priority:
        type: string
        enum: [P0, P1, P2, P3]
      ready_to_act:
        type: boolean
      notes:
        type: string
    required: [consistent, gaps, adjusted_priority, ready_to_act]
```

### Step 4: Produce triage report

Combine all results into a structured report:

```json
{
  "issue": {ISSUE},
  "title": "{TITLE}",
  "priority": "P2",
  "duplicates": [
    {"issue": 45, "confidence": "high", "reason": "Same error in same component"}
  ],
  "relevant_code": [
    {"file": "src/auth/login.ts", "lines": "45-67", "reason": "Error handling path"}
  ],
  "complexity": "single-file",
  "impact": "medium — affects login flow, workaround exists",
  "suggested_labels": ["bug", "auth", "P2"],
  "suggested_assignee": null,
  "validation": {
    "consistent": true,
    "gaps": [],
    "ready_to_act": true
  }
}
```

### Step 5: Apply (with user confirmation)

Present the triage report and ask user to confirm before applying:

```sh
# Only after user confirms:
gh issue edit {ISSUE} --add-label "P2,bug,auth"
gh issue comment {ISSUE} --body "Triaged: {SUMMARY}"
```

## Customization

- Replace `gh issue` with `jira issue` commands for Jira-based workflows
- Add a Slack notification agent for critical (P0) issues
- Add an auto-assignment agent that checks team availability
