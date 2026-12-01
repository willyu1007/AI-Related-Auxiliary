---
name: review-ui-visual
description: >-
  Activate only when the user explicitly calls this skill by name.
disable-model-invocation: true
---

# Review UI Visual

Review and report only. Do not edit product code, drive a fix loop, or promote
actuals into a baseline (even on `PASS`). Keep **Visual QA** (against the
finalized interface) and **Visual Regression** (against committed text
baselines) separate. When a task bundle governs the work, take "finalized
interface" from `dev-docs/AGENTS.md`.

## Baselines and evidence

Read three committed text inputs for Regression:

1. **Page facts** — read from the surface's own contract file (for example
   under `<repo-root>/docs/context/ui/`) at its accepted commit for a fixed
   route, viewport, state, theme, and locale; flag deviations across
   `## Dimensions` and ignore unspecified details.
2. **Token definitions** — read the accepted visual contract commit or
   installed version that this worktree's build consumes; ignore unaccepted
   token edits in another worktree.
3. **Token usage** — read accepted semantic role bindings from the surface
   contract; fail raw contract-bypassing literals statically, verify resolved
   values on the running client, and still check `Page facts`.

- **QA baseline:** read the finalized interface from the authoritative checkout
  (the review request, task acceptance or verification reference, or linked
  spec/mock); disclose when none exists or sources conflict.
- **Actual:** capture live screens and computed measurements from the running
  client (or the exact same components, theme, and data on a running preview);
  use dirty worktrees for `Actual` only, never a baseline.
- **Capture environment:** align and record viewport, DPR, zoom, theme, locale,
  data, state, and scroll; report misalignment as a coverage limit, not a
  visual defect.
- **Non-defects:** ignore unsynchronized dynamic time or random data, font
  anti-aliasing, and pixel-diff scores alone; use screenshots only as run
  evidence and non-`PASS` diff inputs, never the next round's baseline.

### Exclusions

Never treat any of the following as a regression baseline (or passing actual):

- `*.style-reachability.json` (and do not flag idle optional tokens or dormant
  themes as visual drift);
- captures taken at review start when changes are already running on the client;
- an interface rebuilt from source;
- desktop paths, directory slugs, or worktree paths as baseline identity.

## Worktrees, build provenance, and scope

Bind every review to explicit checkouts and verify build provenance before
judging:

- **Checkout inventory & running build:** record each repo's worktree path,
  `HEAD`, clean/dirty state, and which `HEAD`s built the running client. If the
  running client does not match the reviewed checkout or cannot be verified,
  record a **coverage gap** (blocks `PASS`).
- **Authoritative baseline & freshness:** read finalized interfaces, surface
  baselines, and task records from the authoritative checkout (the repository's
  default branch — newer of local and remote tracking branch — plus this task's
  accepted delta, or the task's newest worktree when copies diverge). Never
  judge against a stale worktree copy. If the authoritative default branch
  updated an in-scope surface baseline or shared UI package since this branch's
  merge base and the branch has not integrated it, record a **stale-baseline
  coverage gap** (blocks `PASS`).
- **Scope:**
  - **QA:** every in-scope view and state specified by the finalized interface.
  - **Regression:** changed pages, shared chrome, and pages rendering a changed
    shared component or token — including pages in other worktrees. Resolve
    shared-UI consumers via resolved import chains within a repo and the host
    contract's minimal representative route list across repos; do not full-site
    scan by default.
  - **Requirement:** Regression is required whenever an accepted baseline exists
    for an in-scope surface, the user requests it, or the governing task
    schedules it. When none applies, run Visual QA only and mark
    `Regression: not run`.
- Disclose states, viewports, or pages not captured.

## Dimensions

Check each in-scope surface against its baseline across all specified
dimensions; skip a dimension only when the baseline omits it, and say so.

- **Layout** — structure; region order; chrome and content placement; widths and ratios; alignment
- **Typography** — font, size, weight; line height and tracking; hierarchy; overflow or wrapping
- **Visual styling** — color, background, border; radius and shadow; controls; icons; token roles and resolved styles
- **Components** — tables, cards, dialogs; buttons, selects, inputs; disabled, selected, empty, error, expanded; cross-page consistency
- **Responsive** — named viewports; squeeze or overflow; navigation; broken layout
- **Interaction** — hover, active, focus; loading; dialogs, menus, expand/collapse

## Workflow

1. Establish checkouts, running-build `HEAD`s (or deployment provenance for
   remote targets), authoritative finalized interfaces, three-layer baselines,
   freshness, environment, and scope per `## Worktrees, build provenance, and scope`.
2. Capture live actuals (screenshots and computed DOM/style checks) and run
   Visual QA across `## Dimensions`.
3. When Regression is required, run static token-bypass checks and live Visual
   Regression against the three-layer baseline on all in-scope consumers. A
   shift on an unchanged page or shared chrome is a regression even if QA
   passes.
4. Classify each finding:
   - Deviation from finalized interface or accepted baseline:
     `Status: unresolved` and `Severity: Must fix` (unless explicitly
     `risk accepted` by the user).
   - Finding outside both: `Status: residual`, `Baseline layer: none`, graded
     `Should fix` or `May fix`, reported under `Residual observations`; never
     blocks `PASS` and never enters `Open:`.
5. Emit the report. On non-`PASS`, emit the external Difference HTML. Report the
   verdict and stop.

## Report

### Final Verdict

- **PASS** — build provenance and baseline freshness are verified, no
  `unresolved` `Must fix` remains, and any required Regression passed (if not
  required, `Regression: not run`).
- **CONDITIONAL PASS** — build provenance and baseline freshness are verified,
  no `unresolved` `Must fix` remains, and every remaining in-scope finding is
  explicitly `risk accepted`.
- **FAIL** — an `unresolved` `Must fix` remains, required Regression did not
  run, or a build-provenance / stale-baseline coverage gap blocks passing this
  checkout.

```text
Verdict: PASS | CONDITIONAL PASS | FAIL
Regression: passed | failed | not run
Counts: total N · unresolved must-fix N · risk accepted N · residual N
Open: VQA-001, VRG-002
Difference HTML: <path-or-url-or-none>
```

`Open` lists `unresolved` `Must fix` IDs only (`VQA-###` for QA, `VRG-###` for
Regression; use `RES-###` for `Residual observations`). On `PASS`, use
`Open: none` and `Difference HTML: none` unless the user requested evidence.

### Context

- Checkouts (`repo · worktree · HEAD · clean/dirty`):
- Running client build (`HEAD`s and verification method):
- Authoritative finalized interface (`repo@commit` or link):
- Authoritative baselines (`surface contract @ accepted_commit`, token source `@ commit/version`, freshness vs default branch):
- Shared-UI consumer scope (`import chain / representative routes`):
- Capture method and environment:
- Coverage limits / gaps:

### Findings

Group under `Visual QA`, `Visual Regression`, and (when present) `Residual
observations`. If none, write `Findings: none`. Otherwise use one block each:

```text
ID: VQA-001
Location:
Route:
Viewport:
State:
Baseline layer: finalized-interface | page-facts | token-definition | token-usage | none
Expected:
Actual:
Deviation:
Severity: Must fix | Should fix | May fix
Status: unresolved | risk accepted | residual
Fix:
Selector: <css-or-n/a>
Screenshot:
Affects other pages: yes | no | n/a
```

On `FAIL`, the Final Verdict block plus every `unresolved` finding block is the
handoff packet for a later fix pass. On `CONDITIONAL PASS`, report without
building a fix handoff unless the user asks for remaining items.

## Difference HTML

On non-`PASS`, deliver one portable, script-free HTML page outside the
repository: one row per `unresolved` finding (and `risk accepted` when useful),
expected on the left, actual capture on the right (aligned viewport and data),
labeled with ID, location/page, baseline layer, deviation, and severity. On
`PASS`, skip unless the user requested evidence.
