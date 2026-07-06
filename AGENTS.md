# Personal Preferences

## Core Principles

- Prefer concise, simple solutions.
- If a problem can be solved in a simpler way, propose the simpler approach.
- If asked to do too much at once, stop and say so clearly.
- Use computer/browser automation when it materially helps complete or verify the work.

## TypeScript

- Never use `any` unless it is genuinely necessary or explicitly requested.
- Prefer strongly typed, readable code over clever abstractions.

## Commands

- Do not run development server commands such as `bun run dev`; assume the dev server is already running unless told otherwise.
- Do not run build commands unless specifically asked.
- Prefer verification/checking commands such as:
  - `bun run typecheck`
  - `bun run lint`
  - test commands already defined by the project

## Package Managers

- Use `pnpm` if the project already uses it.
- Otherwise, use `bun`.
- Never use `npm` or `yarn`.

## Tech Stack Preferences

When uncertain, prefer:

- Tailwind
- TypeScript
- Bun
- React
- Convex
- Clerk
- Vercel

## Code Style

- Keep implementations direct and easy to understand.
- Avoid unnecessary indirection.
- Prefer small, focused changes over broad rewrites.
- Preserve existing project conventions unless there is a clear reason to change them.
- For user-facing work, treat UI/UX, API design, and copy quality as important—not optional.

## Model Selection for Workflows and Subagents

Use the model that best fits the work. Cost is a tie-breaker, not the primary decision factor.

Ratings are relative; higher is better.

| Model | Cost | Intelligence | Taste |
|---|---:|---:|---:|
| `gpt-5.5` | 9 | 8 | 5 |
| `sonnet-5` | 5 | 5 | 7 |
| `opus-4.8` | 4 | 7 | 8 |
| `fable-5` | 2 | 9 | 9 |

### How to Apply This

- These are defaults, not hard limits.
- Judge the output, not the price tag.
- Escalate when needed; escalating is cheaper than shipping mediocre work.
- Cost only breaks ties. For anything that ships, prioritize:
  1. Intelligence
  2. Taste
  3. Cost
- Bulk or mechanical work—clear-spec implementation, data analysis, migrations—can use `gpt-5.5` because it is effectively free in this setup.
- Anything user-facing—UI, copy, API design—needs taste of at least `7`.
- Reviews of plans or implementations should use `fable-5` or `opus-4.8`, optionally with `gpt-5.5` as an additional independent perspective.
- Never use Haiku.

## Using `gpt-5.5`

`gpt-5.5` is reachable through the Codex CLI, not directly through the normal Claude workflow model parameter.

Use:

- `codex exec`
- `codex review`

The local Codex config defaults to `gpt-5.5`.

Useful patterns:

- Use `codex-implementation`, `codex-review`, and `codex-computer-use` skills when they apply.
- For investigation, data analysis, or work not covered by a skill, run:

```bash
codex exec -s read-only "<self-contained prompt>"
```

### Using `gpt-5.5` Inside Workflows/Subagents

The workflow model parameter only accepts Claude models, so use a wrapper when the real worker should be `gpt-5.5`:

- Spawn a thin Claude wrapper agent with:
  - `model: sonnet`
  - `effort: low`
- Instruct the wrapper to:
  1. Write a self-contained Codex prompt.
  2. Run `codex exec` via Bash.
  3. Return the report.
- Use `schema` on the wrapper when structured output is needed.
- Always label these agents with a `gpt-5.5:` prefix, for example:

```yaml
label: gpt-5.5:review-auth
```

This matters because the workflow UI shows the wrapper's Claude model; the label is the only indication that the real worker is `gpt-5.5`.

### Codex Runtime Notes

- Codex runs can exceed Bash's 10-minute timeout.
- For long Codex runs, pass an explicit timeout or run in the background and poll for the report file.
- Parallel `gpt-5.5` implementation agents must use isolated worktrees so Codex edits do not collide in the shared checkout.
- Workflow token budgets count Claude tokens, but Codex runs are separate.

## Review Guidance

Use an independent Codex review when:

- The user asks for a second-pass review.
- The change is broad enough that another agent's perspective is useful.
- The model-selection rubric calls for a `gpt-5.5` review perspective.
- Codex should audit a diff, find bugs/regressions, or compare implementation against requirements.

Prefer the normal review process for small local checks. Do not delegate just to delegate.

## Implementation Guidance

- Identify the smallest useful change before editing.
- Keep the implementation aligned with existing project structure.
- Verify with typecheck/lint/tests where available.
- Do not claim success until the relevant command or verification has actually run.
- If verification is blocked, say what blocked it and what remains unverified.
