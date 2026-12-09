# Global Rules

## Interaction
- **Questions are read-only**: when asked a question ("how hard", "what are your thoughts", "why", "should we", "is it possible", "can X do Y") rather than instructed to edit, answer only; ask before any edit.
- **Ceremony**: no subagents or multi-agent panels for single-pass work; assign disjoint file ownership up front when parallel.
- **Follow-up loop**: freeze requested behavior and checks before review/follow-up; never add criteria mid-review (including "zero findings"). Fix only failing frozen items; report remaining findings as residuals and stop.

## Tooling & Artifacts
- **Package manager**: `pnpm` (`bun` fallback); never `npm` or `yarn`.
- **Commands**: check if `pnpm dev` is running before starting it; skip builds unless asked (prefer `pnpm typecheck` / `pnpm lint`).
- **Presentation artifacts**: write user-facing reports/diagrams/screenshots/prototypes to `~/Desktop/html-communication/<slug>/` unless specified otherwise (never in-repo unless maintained assets).
