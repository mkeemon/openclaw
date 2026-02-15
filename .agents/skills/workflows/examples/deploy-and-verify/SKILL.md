---
name: deploy-and-verify
description: Deploy a service and spawn a verification agent to validate the deployment succeeded. Demonstrates the spawn-and-validate pattern.
---

# Deploy and Verify

## Overview

Two-agent workflow: one agent deploys, another independently verifies the deployment is healthy. The orchestrator compares both results before reporting success or failure.

This demonstrates the **spawn + validate** pattern where agents cross-check each other's work.

## Inputs

- Ask for the service name and target environment (e.g., `staging`, `production`).
- If missing, always ask.

## Safety

- Never deploy to production without explicit user confirmation.
- Verification agent has read-only access (no mutations).
- Deploy agent cannot self-validate (separation of concerns).

## Execution Contract

### Step 1: Gather context

```sh
# Get current deployment status
gh run list --repo "$REPO" --limit 5 --json status,conclusion,name,headBranch
```

Confirm with the user:
- Which branch/commit to deploy
- Target environment
- Any feature flags or config changes

### Step 2: Spawn deploy agent

```
sessions_spawn:
  task: |
    Deploy service {SERVICE} to {ENVIRONMENT}.
    1. Run: gh workflow run deploy.yml -f environment={ENVIRONMENT} -f ref={REF}
    2. Wait for the workflow to complete: gh run watch
    3. Report the deployment status, commit SHA, and any errors.
  label: "deploy-{SERVICE}-{ENVIRONMENT}"
  cleanup: delete
```

### Step 3: Spawn verification agent

```
sessions_spawn:
  task: |
    Verify that service {SERVICE} is healthy in {ENVIRONMENT}.
    Wait 30 seconds for deployment to propagate, then:
    1. Check health endpoint: curl -sf https://{SERVICE}.{ENVIRONMENT}.example.com/health
    2. Verify the deployed version matches expected SHA: curl -sf https://{SERVICE}.{ENVIRONMENT}.example.com/version
    3. Run smoke tests if available: scripts/smoke-test {ENVIRONMENT}
    4. Check error rates in monitoring (last 5 min window)
    Report: healthy/unhealthy, version match, smoke test results, error rate delta.
  label: "verify-{SERVICE}-{ENVIRONMENT}"
  cleanup: delete
```

### Step 4: Synthesize results

Both agents announce their results automatically. When both are done:

1. Compare deploy agent's reported SHA with verification agent's observed SHA
2. Check verification agent's health/smoke results
3. If mismatch or unhealthy → report failure with details
4. If healthy and SHA matches → report success

### Step 5: Report

Produce a structured deployment report:

```json
{
  "service": "{SERVICE}",
  "environment": "{ENVIRONMENT}",
  "status": "success | failure | partial",
  "deployed_sha": "abc123",
  "verified_sha": "abc123",
  "health_check": "pass | fail",
  "smoke_tests": "pass | fail | skipped",
  "error_rate_delta": "+0.1%",
  "timestamp": "2026-02-15T12:00:00Z"
}
```

## Failure Handling

- If deploy agent fails: do not spawn verification agent. Report deploy failure.
- If verification agent reports unhealthy: suggest rollback command.
- If agents disagree on SHA: flag as critical mismatch.

## Customization

Replace the deploy/verify commands with your actual infrastructure:
- Swap `gh workflow run` for your CI/CD system
- Swap health endpoint URLs for your services
- Swap smoke test scripts for your test suite
- Add Jira/Slack notifications as additional spawn steps
