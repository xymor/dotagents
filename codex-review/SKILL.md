---
name: codex-review
description: Ask Codex CLI (gpt-5.5) for an independent review of a branch diff, commit, or specific implementation. Use when the model-selection rubric calls for a gpt-5.5 review perspective, or when Codex should audit a diff, find bugs or regressions, or compare Claude's implementation against requirements. For a review by Claude itself, use the normal review process instead.
---

# Codex Review

Use Codex as an independent reviewer when the user wants a second-pass review or when a change is broad enough that another agent's perspective is useful.

Prefer Claude's normal review process for small local checks. Do not delegate review just to delegate.

## Workflow

1. Identify the review target: uncommitted changes, base branch, commit SHA, PR checkout, or specific files.
2. Create a temporary artifact directory for the Codex report.
3. Write a focused review prompt.
4. Run `codex review` non-interactively.
5. Read the report before responding to the user.
6. Verify whether reported findings are real before presenting them as confirmed issues.

Use one of these command shapes:

```bash
ARTIFACT_DIR="$(mktemp -d "${TMPDIR:-/tmp}/codex-review.XXXXXX")"
REPORT="$ARTIFACT_DIR/report.md"
PROMPT="$ARTIFACT_DIR/prompt.md"

# Review staged, unstaged, and untracked changes.
codex -C "$PWD" review --uncommitted -- < "$PROMPT" > "$REPORT"

# Review current branch against a base branch.
codex -C "$PWD" review --base main -- < "$PROMPT" > "$REPORT"

# Review a single commit.
codex -C "$PWD" review --commit <sha> -- < "$PROMPT" > "$REPORT"
```

## Review Prompt

Use a prompt shaped like this:

```text
Review these changes for bugs, regressions, missing tests, security issues, and requirement mismatches.

Prioritize findings over summary. For each finding include:
- severity
- file and line reference
- concrete failure mode
- suggested fix direction

Do not edit files. If there are no substantive findings, say so and name any residual test gaps.
```

Add task-specific context when useful: requirements, risky areas, expected behavior, relevant tests, or files Claude is unsure about.

## Reporting Back

- Always inspect Codex's report before telling the user the result.
- Verify whether each finding is real.
- In the user-facing response, separate confirmed issues from Codex suggestions you did not verify.
- If Codex finds nothing, say that clearly and mention what review target it inspected.
- If `codex` is not installed or the command fails, report the error and offer to review the changes directly instead.
