# Project Governance

`.ai/project/` is the cross-task semantic hub linking task work to Milestones and Features without overriding task bundles or repository reality.

## Authority & Projection Interface
- **Task bundles** own task identity, goal, progress, decisions, design, verification, and lifecycle (`dev-docs/AGENTS.md`).
- **`.ai/project/registry.json`** owns Milestones, Features, task mappings, and deferred `ideas`. A Feature's `title` and `description` are its semantic authority.
- **Task projections** consume `.ai-task.json` (`T-###`, `slug`, optional `keywords`), `01-status.md` (`State`, goal, phase, next step, blocker, `Done when`), `00-roadmap.md` (`pending | ready`), and archive location (`archived`). Projections never override bundles; `done` remains a bundle claim requiring kickoff `ready` and completion evidence.
- **Derived views**: `dashboard.md` and `feature-map.md` `AUTO-GENERATED` sections are replaceable projections — never hand-edit.

## Project Graph & Exact Schemas
- **IDs**: unique, stable, monotonically allocated, never reused. `M-###` (`M-000` = Inbox/Triage), `F-###` (`F-000` = Untriaged under `M-000`, only for explicitly deferred triage).
- **Statuses**: Milestone `planned | in-progress | blocked | done`; Feature `planned | in-progress | blocked | done | cut`. Statuses are explicit project claims, never auto-rolled up from task counts (a real Milestone is `done` only when its outcome is accepted and all in-scope Features are `done` or `cut`).
- **Exact record shapes** (no extra extension fields):
  - Milestone: `{ id, title, status, description }`
  - Feature: `{ id, title, status, description, milestone_id }` (existing Milestone)
  - Task projection: `{ id, slug, status, updated, dev_docs_path, feature_id }` (existing Feature; Milestone derived via Feature only)
  - Idea: `{ idea }` (no ID, status, dashboard projection, or separate doc; selecting an Idea grants no authorization — apply the normal task-creation gate, and delete the Idea after direct implementation succeeds or a task bundle takes over).

## Multi-Worktree Consistency & Fail-Closed Rules
- Only immediate children of top-level `dev-docs/{active,archive}/` are task bundles; allocation and write-mode mapping use Git's common-dir governance lock.
- **Command-wide vs row-level failures**: enumeration failures (missing registered worktree directory, unreadable Git worktree/branch history) stop the governance command fail-closed rather than degrading to a partial view. Row-level divergence (`conflict: true` with `conflicts` reason/values/evidence) or schema/slug errors (`invalid: true` with `metadata_errors`) stop use of that row while preserving diagnostics.
- **Linear lag vs divergence**: for task bundles (judged on full bundle + projection) and per-row Milestone/Feature entries, linear-history lag across worktrees resolves to the newest occurrence and lists older copies in `stale_worktrees`. Unresolved same-ID divergence (not proven stale copies), `conflict: true`, `invalid: true`, confirmed duplicate goals under distinct task IDs, and lock failures are stop conditions — report and reconcile before acting.
- **Stale worktree**: sync records local reality only; never copy the newest occurrence into a stale bundle (work in the newest copy or Git-sync first).
- **Remapping & pruning**: changing a task-to-Feature mapping fails closed while multiple checked-out copies exist (resolve to one writable copy or coordinate together); mappings accept existing IDs only. Remove projections whose bundles no longer exist in any linked worktree or local branch tip ONLY via `sync --prune` (verified by task ID, never hand-deleted).

## Change Control
Keep the upstream resource template, installer, control script, templates, and task workflows aligned whenever changing governance semantics. Replacing an installed fixed asset requires an explicit resource refresh.
