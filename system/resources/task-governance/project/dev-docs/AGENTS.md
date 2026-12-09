# Task Documentation

Only top-level `dev-docs/` is the governed task-document root.

## Bundle Shapes & Responsibilities
- **Active** (`dev-docs/active/<slug>/`) — 5 required files:
  - `.ai-task.json`: schema version, `task_id`, `slug`, `keywords` only (no progress/timestamps).
  - `00-roadmap.md`: decision table, assumptions, `Task relationships`, kickoff gate (`Authorized boundary`), phased route, phase closeout, recovery.
  - `01-status.md`: current goal, `## Progress` (`State:`), current phase, next step, blocker, `Done when` acceptance refs.
  - `02-architecture.md`: settled current design and contracts (no alternatives/history).
  - `verification.md`: latest decisive results with baselines, `Outstanding verification` items, and `Deployment changes` (build config/switches, secret refs & injection, migrations/init, contract pairing/client upgrades, rollback limits).
  - Optional examples: `implementation.md`, `pitfalls.md`, `requirement.md`, `artifacts/`; other purpose-specific entries are allowed if they do not duplicate an authority.
- **Archived** (`dev-docs/archive/<slug>/`) — exact 2 files: `.ai-task.json` and `summary.md`. Archive location sets effective state `archived`.
- Keep files as current snapshots (no chronological journals or raw log dumps). Preserve headings/fields consumed by governance tooling; strip template prompts.
- When removing or replacing live behavior/interfaces, reconcile affected active bundles and archived summaries in the same checkpoint (preserve history, mark superseded content).

## Evidence, Verification & Phases
- **Baseline**: results hold only for their recorded baseline (commit/build, config, platform, sample). Reuse on a newer baseline only after rerunning or proving changes cannot reach it; only changes confined to task records (`dev-docs/`, `.ai/project/`) are exempt — other changes (e.g. `.ai/llm/` or scripts) require rerun or non-reachability proof.
- **Outstanding verification item** (every required check lacking a current passing result):
  1. Short label (cited by phases/campaigns).
  2. Behavior to prove + required qualification (platform, build, identity).
  3. Condition to run (business-time gates, upstream task dependency, shared-env access).
  4. Single owner task (include repo if cross-repo).
  5. Expected taker (ID if opened, else work description) for later-environment checks.
- **Ownership & takeover**:
  - Shared checks have one owner; other tasks record `depends-on` in `00-roadmap.md` instead of duplicating the item.
  - Another task takes over an item by listing itself as owner (its result closes the item); it may restate the item, and for any unmet part MUST record a limitation AND keep an `Outstanding verification` item.
  - Tasks with `Deployment changes` keep one confirmation item per target environment (shared test env != target env) until a deploying task takes it over. A deploying task takes over confirmation items for its target environments and later-env checks naming its ID.
- **Phases**:
  - Each phase's Verification cites item labels (including `depends-on` items — wait on the result, never on the owner's planning).
  - Schedule each item in the earliest phase where its condition holds (later-env checks go in no phase).
  - Close a phase only when all named items pass (move checks discovered to need a later env out of the phase). Start the next phase only after the current closes.
  - Mark later phases `(provisional)` when evidence does not yet support detail; remove once current if unchanged, else replan first.
- **`Done when`**: current acceptance refs; neither `Done when` nor roadmap exit proves completion or overrides requirements, repository reality, verification evidence, or user acceptance.

## Lifecycle & Kickoff Gate
- **`State:`** (exactly one in `01-status.md` under `## Progress`):
  - `planned`: opened, no alignment/discovery/implementation checkpoint landed yet (first checkpoint sets `in-progress`).
  - `in-progress`: actively advancing.
  - `blocked`: external input/dependency blocks progress (awaiting a user decision is NOT `blocked` — list the decision as next step).
  - `done`: completion contract holds. Stays under `active/` until authorized archive.
- **Completion contract** (all 3 grounded in decisive evidence + required user acceptance):
  1. **Outcome closure**: repo reality supports the end-to-end goal; no in-scope roadmap work remains.
  2. **Implementation / artifact quality**: relevant review & checks complete; no material defect, unresolved review finding, temporary instrumentation, or residue that contradicts the accepted outcome or repository conventions. Where a finalized interface exists (latest user-accepted interface), the running client matches every specified state unless user accepted a difference. Where an accepted committed UI baseline exists for a changed/shared surface, regression holds on a client built from reviewed `HEAD`s. Code reading, stale worktree copies, or rebuilt mocks fail both UI checks.
  3. **Semantic convergence**: code, interfaces, config, docs, bundle, and project hub agree; no unintended parallel paths. An in-progress dual track is allowed only with purpose/recovery boundary in `02-architecture.md` and a factual `Outstanding verification` exit condition (never "later"), removed before `done` unless permanent or taken over.
- **Later vs shared test environments**:
  - A *later environment* is unavailable to this task (non-existent env/channel/device/dataset or a target env this task does not deploy to). Existing shared test environments and shipping-config builds this task can produce are NOT later (only their distribution channel is).
  - Run shared-test-env checks as soon as eligible: if no campaign holds it, execute via the environment runbook (close -> load candidate heads -> smoke -> check -> restore/reopen -> record baseline); if a campaign holds it, hand off and let its write-back record the result.
  - Checks runnable by this task (including existing shared-test-env checks) MUST pass before `done`; only genuinely later-environment items (including deployment confirmations and exit conditions) unblock `done` once taken over by another task.
- **Kickoff gate** (`00-roadmap.md`):
  - Starts `pending` (alignment/discovery allowed; route-dependent implementation forbidden); `ready` when every gate item is checked.
  - Decision table: `proposed` awaits confirmation/evidence; `decided` has it. User-owned decisions are decided ONLY by explicit user answers (approving a planning checkpoint decides none).
  - If evidence invalidates a premise/route, reset kickoff to `pending`, uncheck invalidated items, and pause route-dependent implementation.
  - `Authorized boundary`: `none`, phase boundary (e.g. `through phase 2`), or `complete task`. Record in the next checkpoint (an authorization alone warrants no checkpoint). Limits implementation without requesting it. Reset to `none` on material route change (phase add/remove/reorder, outcome change, new entry point/scope); keep on refinement.
  - `done` requires kickoff `ready`.

## Authorities & Reading Order
- **Authorities**: task bundle > `.ai/project/registry.json` task projections and generated views (which own Milestones/Features/mappings only). Git history proves committed work; task commits carry exactly one `Task: T-###` trailer in the final paragraph. Commit verified code before recording commit-citing evidence in a following checkpoint. Worktree proves uncommitted work. Report disagreements; never claim uncommitted/missing work as landed.
- **Reading order**: `01-status.md` -> `pitfalls.md` (if present) + Git/worktree + kickoff gate -> related tasks' records (from `Task relationships`) that changed since this task's last checkpoint (reconcile impacts) -> selective expansion for the current question. Update only documents whose responsibility changed.
