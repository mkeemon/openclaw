---
name: release-checklist
description: Run a full release checklist with parallel validation agents. Demonstrates sequential pipeline with fan-out validation gates.
---

# Release Checklist

## Overview

Pipeline workflow with parallel validation gates. Each phase must pass before advancing. Validation is done by independent subagents that cannot see each other's results, preventing confirmation bias.

## Inputs

- Ask for the version to release (e.g., `2.3.0`).
- Ask for the release branch or tag.
- If missing, always ask.

## Safety

- No publishing until all gates pass and user explicitly approves.
- Rollback instructions are generated before any publish step.

## Execution Contract

### Phase 1: Pre-flight checks

Run sequentially — these are fast and must all pass:

```sh
# Verify branch is clean
git status --porcelain

# Verify on correct branch
git branch --show-current

# Verify version in package.json matches
node -e "console.log(require('./package.json').version)"

# Verify changelog has entry for this version
grep -c "## {VERSION}" CHANGELOG.md
```

If any check fails, stop and report. Do not proceed.

### Phase 2: Build and test gate (fan-out)

Spawn parallel validation agents:

**Agent 1: Build Validator**

```
sessions_spawn:
  task: |
    Run a full build for release {VERSION} and report results.
    1. pnpm install --frozen-lockfile
    2. pnpm build
    3. Report: success/failure, any warnings, output artifact sizes
  label: "release-build-{VERSION}"
  cleanup: delete
```

**Agent 2: Test Suite Runner**

```
sessions_spawn:
  task: |
    Run the full test suite for release {VERSION} and report results.
    1. pnpm test
    2. Report: pass/fail count, any failures with file:line, coverage summary
  label: "release-tests-{VERSION}"
  cleanup: delete
```

**Agent 3: Lint and Type Checker**

```
sessions_spawn:
  task: |
    Run lint and type checking for release {VERSION} and report results.
    1. pnpm check (or pnpm lint && pnpm typecheck)
    2. Report: error count, warning count, any new errors compared to main
  label: "release-lint-{VERSION}"
  cleanup: delete
```

Wait for all three. If ANY fails, stop and report which gate failed.

### Phase 3: Changelog and docs validation

Use `llm-task` to validate the changelog entry:

```
llm-task:
  prompt: |
    Validate this changelog entry for version {VERSION}:

    {CHANGELOG_ENTRY}

    Check:
    1. Does it have a date?
    2. Are entries categorized (Added, Changed, Fixed, Removed)?
    3. Are breaking changes called out?
    4. Do PR references link correctly?
    Return validation result.
  schema:
    type: object
    properties:
      valid:
        type: boolean
      issues:
        type: array
        items:
          type: string
      has_breaking_changes:
        type: boolean
    required: [valid, issues, has_breaking_changes]
```

### Phase 4: Generate release artifacts

```sh
# Create git tag
git tag -a "v{VERSION}" -m "Release {VERSION}"

# Generate release notes from changelog
# (extract section for this version)
```

### Phase 5: Publish (requires explicit user approval)

Present summary of all gates:

```
Release {VERSION} Summary:
  Build:     ✓ pass
  Tests:     ✓ 142/142 pass (98% coverage)
  Lint:      ✓ 0 errors, 3 warnings
  Changelog: ✓ valid, no breaking changes
  Tag:       v{VERSION} created

Proceed with publish? [user must confirm]
```

Only after confirmation:

```sh
git push origin "v{VERSION}"
gh release create "v{VERSION}" --title "v{VERSION}" --notes-file .local/release-notes.md
```

### Phase 6: Post-publish verification

Spawn a verification agent:

```
sessions_spawn:
  task: |
    Verify release {VERSION} published correctly.
    1. gh release view "v{VERSION}" --json tagName,isDraft,isPrerelease,assets
    2. Verify the tag exists on remote: git ls-remote --tags origin "v{VERSION}"
    3. If npm package: check npm info {PACKAGE}@{VERSION}
    4. Report: published/not-published, all verification results
  label: "release-verify-{VERSION}"
  cleanup: delete
```

## Failure Handling

- Phase 2 failures: Report which gate(s) failed with details. Do not proceed.
- Phase 5 publish failure: Provide rollback commands (`git tag -d v{VERSION}`, `git push --delete origin v{VERSION}`).
- Phase 6 verification failure: Alert user, suggest re-publish or manual check.
