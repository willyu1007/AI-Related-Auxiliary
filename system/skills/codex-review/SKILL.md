---
name: codex-review
description: >-
  Use when an implementation plan or repository change needs review or
  cross-checking, or when a deep investigation cannot be settled by reading
  the code. Do not use for a mechanical change already covered by a
  deterministic check.
---

The review must have a target: uncommitted changes, a base, a commit, or a named plan. Report findings. Do not edit files in the review.

Set `MODEL` for the situation, then pass `--model "$MODEL"` as in the command below. Every review run uses `xhigh` reasoning effort.

- Code review or cross-checking: `gpt-6.2-sol`
- A plan or architecture document that needs a full-system view: `gpt-6.3-astra`
- A deep investigation that reading the code cannot settle, within a bounded problem: `gpt-6.2-sol`
- A deep investigation that has to hold a whole-system view: `gpt-6.3-astra`

## Workflow

1. Identify the review target and the model that produced it.
2. Assign the review role:
   - For non-Codex-authored work, Codex is the primary reviewer unless the caller explicitly assigns it an additional-review role.
   - For Codex-authored work, the caller is the primary reviewer of requirements, behavior, architecture, security, and failure modes. Treat Codex's review as supplemental; deterministic verification may still be delegated to Codex through the relevant workflow.
3. Choose exactly one review input:
   - Use custom instructions (`review - < "$PROMPT"`) for **every follow-up round** (scoped to the new fixes/diff with closed/rejected items listed) and whenever strict reachability filtering is needed.
   - Use a built-in target (`--uncommitted`, `--base`, or `--commit`) only for a clean first pass when the default prompt suffices; never combine a built-in target flag with a custom prompt.
4. Create a temporary artifact directory for the Codex report.
5. Run `codex review` with the selected input and the `MODEL` chosen above.
6. Verify every cited finding against real callers and invariants before acting or presenting.

Use one of these command shapes:

```bash
ARTIFACT_DIR="$(mktemp -d "${TMPDIR:-/tmp}/codex-review.XXXXXX")"
REPORT="$ARTIFACT_DIR/report.md"
PROMPT="$ARTIFACT_DIR/prompt.md"
MODEL="gpt-6.2-sol"
SHA="<commit-sha>"

# Built-in targets (first pass only; cannot be combined with a custom prompt):
codex -C "$PWD" --model "$MODEL" -c model_reasoning_effort=xhigh review --uncommitted > "$REPORT"

codex -C "$PWD" --model "$MODEL" -c model_reasoning_effort=xhigh review --base main > "$REPORT"

codex -C "$PWD" --model "$MODEL" -c model_reasoning_effort=xhigh review --commit "$SHA" > "$REPORT"

# Custom instructions (required for follow-up rounds; identify the target in $PROMPT):
codex -C "$PWD" --model "$MODEL" -c model_reasoning_effort=xhigh review - < "$PROMPT" > "$REPORT"
```

Keep `--model` and `-c model_reasoning_effort=xhigh` before the `review` subcommand.

## Custom Review Prompt

Identify the target explicitly in `$PROMPT` (e.g. uncommitted diff, range since `<base>`, commit `<sha>`, or plan path). On follow-up rounds, scope the target to the new fixes and include a `Closed/rejected (do not re-raise):` list.

```text
Review <target> for concrete bugs, regressions, security issues, requirement mismatches, and missing coverage only when it leaves a concrete failure undetected.

Report only reachable, actionable findings under real callers and existing invariants. Omit style preferences, nits, defensive hardening for hypothetical callers, and scenarios requiring impossible inputs or violating an upstream invariant or trust boundary. Do not re-raise any item listed below as closed/rejected.

For each finding include:
- severity (P0/P1/P2/P3)
- file and line reference
- reachable trigger path and concrete failure mode
- suggested fix direction

Do not edit files. If no reachable substantive findings remain, say so and stop; name only concrete residual risks or test gaps.
```

Add task-specific context when useful: requirements, risky areas, expected behavior, relevant tests, or areas the caller is unsure about.

## Reporting Back

Before acting on or relaying a Codex finding, inspect the cited code, callers, and invariants to verify reachability and assign severity yourself (Codex's severity label is advisory, not binding). Reject unreachable, invariant-breaking, or out-of-scope defensive findings as residuals instead of patching them. In the user-facing response, separate confirmed issues from unverified Codex suggestions.

If Codex finds nothing, say that clearly and mention what review target it inspected.

If `codex` is not installed or the command fails, review the changes directly when practical. Report a blocker only when no viable review route remains.
