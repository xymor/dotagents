---
name: codex-computer-use
description: Ask Codex CLI (gpt-5.5) to run local app verification that needs computer use, browser automation, simulators, screenshots, app launching, or independent runtime inspection. Use when Claude should have Codex or gpt-5.5 test a flow, verify UI behavior, inspect a running app, capture screenshots, or report confirmation and feedback about implemented behavior.
---

# Codex Computer Use

Use Codex as a separate local verification agent when the task needs real UI interaction, screenshots, simulator/browser/device state, or an independent runtime check outside Claude's current context.

Run it without asking when the verification is local and non-destructive. Ask first only if the run could disrupt the user's environment beyond normal local testing, such as closing apps, changing system settings, or acting on real accounts/data.

## Workflow

1. Create a temporary artifact directory.
2. Give Codex a self-contained prompt with:
   - repo path
   - exact flow to test
   - constraints
   - artifact directory
   - report format
3. Run `codex exec` non-interactively.
4. Inspect the returned report, screenshots, and logs.
5. Summarize pass/fail/blocked status and actionable findings for the user.

Use `-s danger-full-access` for GUI automation, iOS simulators, desktop app launching, screenshots, or access outside the repo.

For non-GUI checks that only need the repo and artifact directory, prefer `-s workspace-write`.

Add `--skip-git-repo-check` when the working directory is not a git repository.

## Prompt Requirements

Tell Codex:

- The exact behavior to verify.
- The platform and app type, such as iOS, web, Electron, CLI, or desktop.
- Known launch commands, test credentials, seed data, deep links, or fixtures.
- Whether source edits are allowed. Default to no edits.
- Where screenshots, logs, and the final report should be saved.
- To return:
  - pass, fail, or blocked
  - steps performed
  - observed behavior
  - screenshot paths
  - actionable feedback

Keep the prompt specific enough that Codex does not need the surrounding Claude conversation.

## Command Shape

```bash
ARTIFACT_DIR="$(mktemp -d "${TMPDIR:-/tmp}/codex-computer-use.XXXXXX")"
REPORT="$ARTIFACT_DIR/report.md"
PROMPT="$ARTIFACT_DIR/prompt.md"

codex exec \
  -C "$PWD" \
  --add-dir "$ARTIFACT_DIR" \
  -s danger-full-access \
  -o "$REPORT" \
  "$(cat "$PROMPT")"
```

## Example Prompt

```text
You are a local verification agent for Claude.

Repository: /absolute/path/to/repo
Artifact directory: /tmp/codex-computer-use.xxxxxx

Task:
- Launch the app and verify that the command palette opens with Cmd+K.
- Confirm ArrowUp/ArrowDown move the highlighted item.
- Confirm Enter selects the highlighted item.
- Capture screenshots showing the initial palette and the highlighted item after navigation.

Constraints:
- Do not edit source files.
- Do not commit, push, deploy, or change global config.
- If launch fails, collect logs and report the blocker.

Report:
- pass/fail/blocked
- commands run
- steps performed
- observed behavior
- screenshot paths
- actionable feedback
```

## Reporting Back

- Do not just forward Codex's report blindly.
- Check whether the report contains enough evidence: commands, steps, screenshots/logs, and clear pass/fail/blocked status.
- If Codex found a problem, distinguish between verified behavior and Codex's suggested fix.
- If `codex` is not installed or the command fails, report the error and continue with whatever local verification is possible.
