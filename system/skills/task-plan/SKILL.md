---
name: task-plan
description: >-
  Use when the user wants to plan or replan a tracked task, including when they
  choose to continue after task creation.
---

Converge one task bundle into a coherent current plan without creating a second planning authority.

## Workflow

1. **Locate the task and recover its context.** Resolve the Git top-level and run the rest of this
   workflow there. Read `dev-docs/AGENTS.md`. Prefer the task ID already established by the
   current request or preceding task creation; otherwise query by request terms:

   ```bash
   node .ai/scripts/ctl-project-governance.mjs query --id T-### --json
   node .ai/scripts/ctl-project-governance.mjs query --text "<request terms>" --json
   ```

   Continue only after the query identifies exactly one valid matching task. A result with
   `conflict: true` is a stop condition: show its occurrences and differing facts instead of
   choosing a source. `invalid: true` also stops planning until the reported task metadata is
   repaired. Show multiple plausible candidates and ask the user which one to plan; if none
   matches, report that and stop. Continue in another worktree only when the environment can
   target it safely and the request clearly identifies it; otherwise report its path and stop.

   After selecting the task, pass its exact ID to context recovery rather than relying on an
   implicit fallback:

   ```bash
   node .ai/scripts/ctl-project-governance.mjs resume --task T-###
   ```

   Use the packet as a starting index, then inspect `01-status.md`, `00-roadmap.md`,
   `02-architecture.md`, `requirement.md` when present, `verification.md`, linked commits,
   relevant worktree changes, and repository evidence. Read `pitfalls.md` or other supporting
   material when its stated purpose can affect the route.

2. **Converge on the planning direction.** Work from the user's direction, the task bundle, and
   repository evidence.

   - If the user has proposed a solution, use it as the current direction. Otherwise, form a proposal from the user's goal, constraints, preferences, and the available evidence.
   - Identify only top-level decisions that can materially change the solution or its overall route. Where the direction is not already clear, lead with a recommendation for the user to confirm or revise; resolve ordinary implementation details directly.
   - Incorporate confirmed decisions and user corrections back into the proposal until it forms one coherent direction. Do not reopen settled choices unless new evidence invalidates them.
   - If evidence invalidates a settled decision, assumption, or dependent route, apply the kickoff and `Authorized boundary` rules in `dev-docs/AGENTS.md`, then revise the affected decisions and phases.

3. **Reconcile the task bundle into the current plan.** Use the current direction, top-level
   decisions, user feedback, and repository evidence to decide what must be added, revised,
   retained, or removed so the bundle expresses one coherent current plan. Apply each fact
   according to the document responsibilities in `dev-docs/AGENTS.md`; preserve required
   structure, not stale content.

   - Keep the task outcome, boundaries, and acceptance references aligned with the current direction. Leave unresolved material changes as decisions rather than recording them as settled facts.
   - Add, revise, or remove decisions, assumptions, relationships, risks, settled design, verification, and supporting context according to their current relevance.
   - Build or revise phases at the level supported by current evidence. They should collectively reach the task outcome and completion contract, express coherent results rather than technical layers, make the first unfinished phase executable, and apply the provisional-phase rule in `dev-docs/AGENTS.md` to later phases. Keep work in this task only while it serves the same outcome and lifecycle; represent independent outcomes as related tasks.
   - Record each check a phase must pass, including the regressions the change affects, as an Outstanding verification item and schedule it under `dev-docs/AGENTS.md`. Before recording a check a related task also needs, read that task's `verification.md`; if it holds the check, record a depends-on relationship instead.
   - Record the deployment changes the route introduces, with each target environment and its confirmation item. When the task deploys other tasks' work, read their `verification.md` files in their own repositories and take over the items `dev-docs/AGENTS.md` assigns to a deploying task.
   - When the task changes a user path, schedule in the earliest feasible phase one walk of that path on a client build with the shipping configuration, checking its build configuration, server switches, role permissions, and the business state the path needs.
   - When the task implements or changes a user interface against a finalized interface, schedule in the earliest phase that produces it one Outstanding verification item for the match `dev-docs/AGENTS.md` requires, and name that authoritative interface artifact on the item. When a change enters implementation on a surface, shared component, or token that already has an accepted UI baseline, also schedule its visual regression item (naming the authoritative surface baseline and affected consumer pages, including cross-worktree consumers). The user-path walk does not satisfy either item.
   - After each material reconciliation, re-evaluate decision status, progress, the kickoff gate, and its `Authorized boundary` under the lifecycle model in `dev-docs/AGENTS.md`, and the next action. If the route exposes a missing top-level decision or contradiction, return to Step 2.

   Do not copy the conversation transcript into the bundle. Repeat Steps 2 and 3 as feedback or
   evidence materially changes the direction.

4. **Confirm the planning checkpoint with the user.** Keep planning changes uncommitted and
   present the current result in the user's preferred language and a compact, decision-oriented
   structure. Always include the outcome, current solution, top-level decisions, readiness, and
   confirmation; omit only empty optional sections rather than sending the user to the full bundle:

   ```markdown
   ### Planning checkpoint review — T-###

   **Outcome**
   - Goal:
   - In scope:
   - Out of scope:
   - Acceptance references:

   **Current solution**
   - ...

   **Top-level decisions**
   - Confirmed: ...
   - Needs confirmation: ... / None

   **Route**
   1. **Phase** — expected outcome

   **Readiness**
   - Kickoff: `ready` / `pending`
   - Reason:
   - First action:
   - Authorized boundary:

   **Material risks or relationships**
   - ...

   **Confirmation**
   - Approve this planning checkpoint or provide corrections.
   ```

   When kickoff is `ready` and no authorization on the gate or in the request covers the current
   phase, recommend an execution boundary under Readiness and list the current phases as
   cumulative stopping points, using outcomes rather than implementation detail. Mark provisional
   boundaries honestly and let the user choose how far to proceed as part of the confirmation.

   After feedback, return to Steps 2 and 3, then present only the changed direction and its effects
   on decisions, phases, and readiness unless the plan changed enough to require a new full
   checkpoint. End with one explicit request to approve the checkpoint or provide corrections.
   Proceed only after the user confirms, in advance or in reply, that no further planning changes
   are needed; record their decision answers and boundary choice under `dev-docs/AGENTS.md`.

5. **Create the planning checkpoint.** After user confirmation, synchronize and validate
   governance, then inspect the resulting task bundle, final diff, and entire worktree. Confirm
   that the checkpoint still matches the approved plan and separate this task's paths from foreign
   changes. Inspect the scoped sync preview and continue only when every planned change belongs to
   this planning checkpoint.

   ```bash
   node .ai/scripts/ctl-project-governance.mjs sync --task T-### --dry-run
   node .ai/scripts/ctl-project-governance.mjs sync --task T-### --apply
   node .ai/scripts/ctl-project-governance.mjs lint --task T-###
   ```

   If validation or the final diff reveals a material planning change, return to Steps 2–4 before
   committing. If no semantic planning change exists, do not create a checkpoint commit.
   Otherwise, stage only the task bundle and governance paths caused by this task, using explicit
   paths; never absorb an unrelated staged or dirty change. Commit the coherent checkpoint with
   the task trailer:

   ```bash
   git commit -m "docs(task): plan T-### <slug>" -m "Task: T-###"
   ```

   Put any other trailers in that same final `-m`.

   If the user or repository policy rules out a commit, leave the validated checkpoint coherent
   and uncommitted.

6. **Hand back or continue.** In the user's preferred language, report the actual result without
   repeating the confirmed planning brief. Omit immaterial fields:

   ```markdown
   ### Planning checkpoint result — T-###

   - Kickoff:
   - Checkpoint:
   - Remaining decisions or blockers:
   - Next action:
   - Material task relationships or preserved foreign changes:
   ```

   Planning approval alone does not authorize implementation. Begin or resume implementation only
   as the `Authorized boundary` rules in `dev-docs/AGENTS.md` allow and while kickoff remains
   `ready`; any selected scope remains subject to newly discovered top-level decisions and required
   external approvals. Otherwise stop after the handback.
