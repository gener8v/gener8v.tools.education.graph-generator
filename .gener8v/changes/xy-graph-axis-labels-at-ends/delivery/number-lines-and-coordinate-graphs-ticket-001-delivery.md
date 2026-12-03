# TICKET-001: Label a crossing grid's axes at their positive ends — Delivery Record

## Ticket Reference

**Ticket:** xy-graph-axis-labels-at-ends/number-lines-and-coordinate-graphs/TICKET-001
**Change:** `.gener8v/changes/xy-graph-axis-labels-at-ends/change.md` — written after delivery; Thomas Eaves agreed to delivery outside the pipeline on 2026-12-03
**Specification:** `.gener8v/specifications/number-lines-and-coordinate-graphs.md`
**Requirements Covered:**
- NLC-REQ-031 (amended 2026-12-02): where the axis labels go; a given tick spacing never changes

**Delivered outside the pipeline:** the fix was planned, built and verified in one session on 2026-12-02, from GitHub issue #14 (Asana task 1221094072337568), with no pipeline skill run. Thomas Eaves agreed on 2026-12-03 to delivery outside the pipeline, provided the work is recorded here so the pipeline can pick it up. The change brief, ticket and this record were written afterwards from the session's record.

## Pre-Flight Reconciliation

**Verdict:** Go

| Assumption | Expected | Found in repo | Status |
|------------|----------|---------------|--------|
| The labels are placed in one place | `xyGraphLayout` | `src/layout/xy-graph.ts`: `drawLeftAxisLabel` on the left and `drawBottomAxisLabel` below, for every plane | ✅ |
| The plot's room is computed once | `plotRoom` | `plotRoom` reserves the y label's depth on the left; the x label below takes no width | ✅ |
| `describe` states a default spacing from the plot's size | `planeLengths` mirrors `plotRoom` | `planeLengths` reserves two lines of y label; its constants are pinned to the layout's by the CR-003 test | ✅ — must learn the new room |
| An independent restatement of the layout exists | `xyReference` | `tests/fixtures/nlc-reference.ts`, compared within 0.5 by `nlc-accuracy.property.test.ts` | ✅ — must learn the new rule |
| The docs describe where the labels go | maybe | README and `docs/` do not; the vocabulary says only "A label for the x-axis" | ✅ — no doc change |

**Blocking findings:** None.

## Implementation Plan

**Repository:** `.`
**Plan approved by:** Engineer — Deep Coomer, 2026-12-02
**Implemented by:** opus · Claude Code session, outside the pipeline

### Planned Files

- `src/layout/xy-graph.ts`: where either axis runs through the inside (`quadrants > 1`), the x label wraps to 64 and starts a gap past what the x-axis's right end carries, centred on the axis; the y label sits a gap above what the y-axis's top end carries, centred on the axis and held inside the drawing. `plotRoom` takes the x label's width from the room across and moves the y label's room from the left to above. One quadrant: unchanged.
- `src/core/definitions/xy-graph.ts`: `planeLengths` reserves a gap and the whole 64-unit wrap length for an x label at the ends, and no left room for the y label there.
- `tests/fixtures/nlc-reference.ts`: `xyReference` follows the same rule, in its own words.
- `tests/layout/xy-graph.test.ts`: placement tests, the given-spacing test, the label property, the mirror constant.
- `.gener8v/specifications/number-lines-and-coordinate-graphs.md`: NLC-REQ-031 amended.
- `.changeset/xy-graph-axis-labels-at-ends.md`: patch, `Fixed:`.

### How Acceptance Criteria Will Be Met

- The issue's grid, the half-planes and x −10..−2: placement tests in `tests/layout/xy-graph.test.ts`
- First quadrant unchanged: a placement test
- Long labels: the two-line test, both placements
- A given spacing never changes: a fixed case and a property over 300 generated planes
- Labels inside the drawing and clear of the tick labels: a property over generated planes
- `planeLengths` a lower bound, `xyReference` within 0.5: the existing properties, with x labels added to the generated planes
- Mutation check: the fix broken four ways
- Spacing changes measured: a seeded sample of the suite's generators against a clean `main` checkout

## Progress

- [x] `src/layout/xy-graph.ts`
- [x] `src/core/definitions/xy-graph.ts`
- [x] `tests/fixtures/nlc-reference.ts`
- [x] `tests/layout/xy-graph.test.ts`
- [x] `.gener8v/specifications/number-lines-and-coordinate-graphs.md`
- [x] `.changeset/xy-graph-axis-labels-at-ends.md`

## Delivery Summary

**Status:** Delivered
**Verification:** passed
**Reviews Deferred:** none
**Files Produced:**
- `src/layout/xy-graph.ts`: `X_END_LABEL_LENGTH` (64); `axisLabelsOf` decides the placement and wraps the labels; `drawEndAxisLabels` draws them at the axes' ends; `plotRoom` reserves the x label's width on the right, the room for an x label that rises above or drops below the plot, and the y label's depth above whatever tops the y-axis.
- `src/core/definitions/xy-graph.ts`: `PLANE_X_END_LABEL_LENGTH` (64); `planeLengths` reserves it, with a gap, for an x label where the axes cross inside, and no y label room on the left there.
- `tests/fixtures/nlc-reference.ts`: `xyReference` follows the new rule.
- `tests/layout/xy-graph.test.ts`: the generated planes draw x labels too; new tests for the issue's grid, the example, the half-planes and x −10..−2, the first quadrant, long labels both ways, a given spacing (fixed and generated), and a label property; the CR-003 test pins `PLANE_X_END_LABEL_LENGTH` to `X_END_LABEL_LENGTH`.
- `.gener8v/specifications/number-lines-and-coordinate-graphs.md`: NLC-REQ-031 amended; its `@spec Coverage` row names the new functions.
- `.changeset/xy-graph-axis-labels-at-ends.md`: patch changeset, `Fixed:`.

## Verification Run

| Command | Exit | Evidence |
|---------|------|----------|
| `pnpm vitest run tests/layout tests/core` (first run) | 1 | 4 failed of 1906: the three tests that pinned the old placement on crossing planes, and the accuracy property, whose `xyReference` did not yet know the rule |
| `pnpm vitest run tests/layout/xy-graph.test.ts` (label property, first version) | 1 | counterexample x −0.1..0.9, y −1..0, x label "Time (hours)": the x-axis lies on the top edge with its tick labels below, so a two-line x label rose above the plot with no room reserved; room now comes from where the axis lies (DEL-002) |
| `pnpm vitest run tests/layout/xy-graph.test.ts` (label property) | 1 | counterexample with a two-line y label held inside the drawing: the test judged each line's centre alone; it now judges the label's block |
| `pnpm vitest run tests/layout/xy-graph.test.ts tests/layout/nlc-accuracy.property.test.ts`, five times | 0 | 52 passed each time, fresh fast-check seeds |
| `pnpm lint` | 0 | — |
| `pnpm typecheck` | 0 | — |
| `pnpm test` | 0 | 94 files, 2607 passed |
| `pnpm check:changesets` | 0 | 1 changeset checked |
| Mutation M1: `atEnds = false` in the layout | 1 | 8 failed, among them the three placement tests, the label property, the long-label test and the accuracy property |
| Mutation M2: `planeLengths` reserves no x label room | 1 | 2 failed: the lower-bound property and the tick-label crowding property |
| Mutation M3: no room for an x label rising above the plot | 1 | 2 failed: the label property and the accuracy property |
| Mutation M4: a given x spacing dropped when there is an x label | 1 | 2 failed: the given-spacing test and the accuracy property |
| Spacing measurement (scratch script, not committed) | 0 | 5,000 seeded samples of each generator, described on a clean `main` worktree and on this branch: see Notes |

Every mutant was reverted before the full runs above.

## Acceptance Criteria Verification

- [x] The issue's grid: "x" past the right end, level with the axis; "y" above the top, centred on it; neither rotated — "puts the labels at the axes' positive ends on the issue's four-quadrant grid"
- [x] One axis through the inside, three shapes — "puts the labels at the axes' positive ends when only one axis runs through the inside"
- [x] First quadrant unchanged — "keeps the y-axis label upward on the left and the x-axis label below when both axes run along the edges"
- [x] Long labels cut to two lines, inside the drawing — "cuts long axis labels to two lines and the title to three, wherever the labels go"
- [x] A given spacing never changes — "never changes a tick spacing the description gives, wherever the axis labels go"
- [x] Label property — "puts each axis label inside the drawing and clear of every tick label and of the other label …"
- [x] `planeLengths` a lower bound; `xyReference` within 0.5 — the existing properties pass with x labels generated
- [x] Mutation check — M1..M4 above
- [x] Spacing changes measured and reported — Notes

## Decisions Made

### DEL-001: Move both labels whenever either axis runs through the inside

**Context:** The issue shows a four-quadrant grid. On a half-plane (x −5..5, y 0..10) the y-axis runs through the middle, so a centred x label sits under it.
**Decision:** Labels move at the ends for two and four quadrants; one quadrant keeps today's placement (OQ-001).
**Rationale:** The same defect appears whenever one axis is inside the plot.
**Ticket Impact:** None beyond the ticket.

### DEL-002: Reserve room for the x label from where the x-axis lies

**Context:** The x label is centred on the x-axis. When the axis lies on an edge, part of a label reaches past the plot. The tick-label side does not say which edge: a y range ending at 0 puts the axis on the top edge with its tick labels below.
**Decision:** `plotRoom` computes how much of the label's half depth the axis's distance from each edge does not cover, reserves it, and stacks the y label above it.
**Rationale:** Found by the label property; the first version keyed the room off the tick-label side.
**Ticket Impact:** None.

### DEL-003: `planeLengths` reserves the whole 64-unit wrap length

**Context:** `./core` cannot measure caller text (the width tables are in the layout), and `planeLengths` must stay a lower bound on the plot drawn.
**Decision:** Reserve the full wrap length for any x label at the ends, as it already reserves two lines for any y label.
**Rationale:** Keeps the lower bound without moving text measurement into core. The cost: a short label such as "x" leaves the default spacing chosen for a slightly shorter axis than drawn, which can make it coarser.
**Ticket Impact:** Default spacings can change for labelled crossing graphs (OQ-002); see Notes.

## Deviations from Plan

- The label property and DEL-002 came from the property's first counterexample; the plan did not foresee a top-edge x-axis with tick labels below.

## @spec Annotations

| Requirement | Code Location | Annotation |
|-------------|---------------|------------|
| NLC-REQ-031 | `src/layout/xy-graph.ts`:axisLabelsOf | `@spec NLC-REQ-031` |
| NLC-REQ-031 | `src/layout/xy-graph.ts`:drawEndAxisLabels | `@spec NLC-REQ-031` |
| NLC-REQ-031 | `src/layout/xy-graph.ts`:plotRoom, xyGraphLayout | existing `@spec NLC-REQ-007, NLC-REQ-031, NLC-REQ-032` and `@spec … NLC-REQ-031` |
| NLC-REQ-032 | `src/core/definitions/xy-graph.ts`:planeLengths | existing `@spec NLC-REQ-005, NLC-REQ-032` |

## Notes

- **Default spacing changes** (5,000 seeded samples per generator, this branch against a clean `main` worktree; after the PR #19 review amendment):

  | Generator | Labelled graphs whose axes cross | Stated default spacing changed | Changed outside labelled crossing graphs |
  |---|---|---|---|
  | `planes` in `tests/layout/xy-graph.test.ts` as delivered (y label only) | 1,876 | 220 (4.4%), all finer | 0 |
  | `xyGraphArb` in `tests/fixtures/nlc-generators.ts` | 2,679 | 232 (4.6%): 217 coarser, 15 finer | 0 |

  At delivery, with a 64-unit end wrap, `xyGraphArb` changed 117 (2.3%). The issue's grid and `examples/xy-graph.json` keep "every 1". In a wider sample that also drew x labels, 528 of 5,000 changed (473 coarser, 55 finer), against 331 at delivery, from DEL-003: any x label at the ends is reserved the whole 96 units.
- `examples/xy-graph.json` is a four-quadrant grid, so its drawing changes: "Blocks east" sits on one line past the x-axis's end, "Blocks north" above the y-axis.
- The x,y,z graph is not changed.
- The code, quality and security reviews have not been run, so the ticket is not done (CONVENTIONS §6); the pipeline can run them. The pull request is reviewed on GitHub meanwhile.

## Post-Review Amendments

- PR #19 review (Deep Coomer, 2026-12-03), regression: at 64 units ordinary x labels on a crossing grid were cut ("Number / of…", "Distance / walked…") or split mid-word ("Tempera / ture in…"), where before they drew whole below the plot. Fixed:
  - `X_END_LABEL_LENGTH` and `PLANE_X_END_LABEL_LENGTH` widen from 64 to 96, so those labels fit whole in two lines at the end.
  - `axisLabelsOf` puts an x label at the end only when it holds the whole text there (`holdsWhole`: every word, none cut with "…", none split). Otherwise the label goes below the plot, wrapped to the drawing's width (368), wider than any room it had below before (at most 368 less a marker's reach each side), so it never keeps fewer words; `drawBelowEndAxisLabel` ends each line under the x-axis's right end, held inside the margin, rather than centred, which is what #14 fixed. A below label takes no room beside the plot; `planeLengths` still reserves the 96 units for any x label at the ends, so it stays a lower bound.
  - The fallback starts under the origin's "0" when `originLabel` writes it below-left of the origin (x tick labels hidden): found by the new property. `main`'s centred label below could meet the same "0".
  - `xyReference` places an x label at the end only when its words survive the 96-unit wrap.
  - Tests: the three labels drawn whole at the end of a four-quadrant grid; a long label below, ending under the x-axis's right end; the label property now covers the fallback, asserts a label at the end is whole, and that an x label keeps at least the whole words it kept at the widest room before; the generated planes draw "Number of students", "Temperature in degrees" and a label at the 200-character limit; the example's "Blocks east" fits on one line.
  - Files: `src/layout/xy-graph.ts`, `src/core/definitions/xy-graph.ts`, `tests/fixtures/nlc-reference.ts`, `tests/layout/xy-graph.test.ts`, `.gener8v/specifications/number-lines-and-coordinate-graphs.md` (NLC-REQ-031: the fallback), `.changeset/xy-graph-axis-labels-at-ends.md`.
  - Re-verification: `pnpm lint` 0, `pnpm typecheck` 0, `pnpm test` 0 (94 files, 2611 passed), `pnpm check:changesets` 0; `tests/layout/xy-graph.test.ts` and `tests/layout/nlc-accuracy.property.test.ts` five times with fresh seeds, 56 passed each. The label property's first run failed on x −0.1..0.9 / y 0..1 with x tick labels hidden and a long x label: the fallback overlapped the origin's "0"; fixed as above.
  - Mutation check (each reverted): N1, no fit check, every x label at the end: 3 failed (the label property, the long-label fallback test, the accuracy property). N2, end wrap back to 64: 5 failed (the three ordinary labels, the example, the accuracy property). N3, fallback wrapped to the end width: 2 failed (the label property, the fallback test). N4, fallback centred under the plot: 3 failed (the label property, the fallback test, the scene-bounds property). N5, fallback not moved under the origin's "0": 1 failed (the label property).
  - Spacing numbers re-measured: see Notes.
