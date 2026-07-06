---
name: codex-implementation
description: Ask Codex CLI (gpt-5.5) to implement a bounded change in a repository, then have Claude inspect the resulting diff and verification. Use when the user asks for Codex or delegation, or when a bounded task would benefit from another coding agent producing a patch.
---

# Codex Implementation

Use this when the user asks for Codex or delegation, or when a bounded task would benefit from a parallel implementation agent producing a patch.

Claude remains responsible for scoping the task, reviewing the diff, running or checking verification, and explaining the final result.

Do not let Codex commit, push, deploy, or edit global config unless the user explicitly asked for that.

## Workflow

1. Pin the current state with `git status --short` and note any user changes already present.
2. Define the implementation scope:
   - files or behavior to change
   - files to avoid
   - constraints
   - verification commands
3. Create a temporary artifact directory for Codex's report.
4. Write a self-contained prompt to `$PROMPT`.
5. Run `codex exec` with repository write access.
6. After Codex exits, inspect `git status` and `git diff`.
7. Run the cheapest reliable verification yourself when practical.
8. Report what Codex changed, what Claude verified, and any remaining risks.

Use this command shape:

```bash
ARTIFACT_DIR="$(mktemp -d "${TMPDIR:-/tmp}/codex-implementation.XXXXXX")"
REPORT="$ARTIFACT_DIR/report.md"
PROMPT="$ARTIFACT_DIR/prompt.md"

# Write a self-contained prompt to $PROMPT, then run:
codex exec \
  -C "$PWD" \
  --add-dir "$ARTIFACT_DIR" \
  -s workspace-write \
  -o "$REPORT" \
  "$(cat "$PROMPT")"
```

Use `-s workspace-write` by default. Use `-s danger-full-access` only when the implementation genuinely needs network, global state, or other machine-level operations.

## Prompt Requirements

Tell Codex:

- The exact implementation goal and acceptance criteria.
- The repo path and current branch/context, if relevant.
- The files or areas to edit, and files or areas to avoid.
- That it must preserve unrelated user changes.
- That it must not commit, push, deploy, or edit global config.
- Which verification commands to run, or to explain why they were skipped.
- To write a concise final report with:
  - files changed
  - behavioral summary
  - verification run and result
  - unresolved questions or risks

If the requested task is too broad, split it into separate Codex runs or ask the user to choose the first scope.

## Example Prompt

```text
You are implementing a scoped change for Claude.

Repository: /absolute/path/to/repo
Artifact directory: /tmp/codex-implementation.xxxxxx

Goal:
- Add keyboard navigation to the command palette.

Acceptance criteria:
- ArrowUp and ArrowDown move the highlighted item.
- Enter selects the highlighted item.
- Escape closes the palette.
- Existing mouse behavior keeps working.

Constraints:
- Preserve unrelated user changes.
- Do not commit, push, deploy, or edit global config.
- Follow existing component and test patterns.

Verification:
- Run the focused component tests if available.
- Otherwise run the nearest relevant typecheck or test command and explain the choice.

Report:
- Files changed
- Behavioral summary
- Verification run and result
- Anything blocked or uncertain
```

## Review After Codex

- Always inspect Codex's diff before telling the user the work is done.
- Do not overwrite or revert user changes unless you are sure they are Codex-created mistakes.
- If Codex leaves the repo in a worse state or changes unrelated files, stop and report the issue with the diff summary.
- If `codex` is not installed or the command fails, report the error and offer to implement the change directly instead.
