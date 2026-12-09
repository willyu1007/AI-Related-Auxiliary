# Global Rules

## Interaction
- **Questions are read-only**: when asked a question ("how hard", "what are your thoughts", "why", "should we", "is it possible", "can X do Y") rather than instructed to edit, answer only; ask before any edit.
- **Ceremony**: no subagents or multi-agent panels for single-pass work; assign disjoint file ownership up front when parallel.
- **Follow-up loop**: freeze requested behavior and checks before review/follow-up; never add criteria mid-review (including "zero findings"). Fix only failing frozen items; report remaining findings as residuals and stop.

## Tooling & Artifacts
- **Package manager**: `pnpm` (`bun` fallback); never `npm` or `yarn`.
- **Commands**: check if `pnpm dev` is running before starting it; skip builds unless asked (prefer `pnpm typecheck` / `pnpm lint`).
- **Presentation artifacts**: write user-facing reports/diagrams/screenshots/prototypes to `~/Desktop/html-communication/<slug>/` unless specified otherwise (never in-repo unless maintained assets).

## Review & Convergence
- **Own severity and close**: verify every review finding against real callers and upstream invariants; re-grade severity yourself (a reviewer's P0/P1 label does not bind you). Reject impossible inputs, invariant-breaking cases, and out-of-scope defensive branches.
- **Hard stop**: fix verified reachable P0/P1 defects (security/privacy/auth, data corruption, contract breakage) and failing frozen checks. Stop once none remain and new findings are only nits or ripples of prior fixes — and **never exceed 4 review rounds** (if a verified P0/P1 still remains at round 4, stop and escalate to the user instead of looping).
- **No reflex re-review**: skip re-review when narrow fixes are proven by tests/typecheck/lint; when re-review is warranted, scope to the new diff and list closed/rejected items as off-limits.

## Calling Other Models
Only when the user asks to invoke another model (never unprompted); default effort/tier is `high` unless the user specifies otherwise:
- **GPT (`gpt-*`; `gpt-6.2-astra` for plans/whole-system, `gpt-6.2-sol` for code/bounded)** — Codex CLI, never `swarm`: `codex exec -C <repo> -m <model> -c model_reasoning_effort=<effort> -s <read-only|workspace-write> -o <out.md>` (prompt via stdin, never after `-i`; `--add-dir` for extra repos; `-i <file>` for images; use `codex review` for pure reviews). Continue with a new `codex exec`.
- **Claude & named Gemini models** — `swarm`: check `swarm` `models`/`status` for the exact model/effort variant, spawn via `swarm` `add` (`workspace: "share"` for concurrent writers), continue via `post_message` (`@<name>`) + `swarm_wait` (not `send_message`), and land edits before `kill`.
