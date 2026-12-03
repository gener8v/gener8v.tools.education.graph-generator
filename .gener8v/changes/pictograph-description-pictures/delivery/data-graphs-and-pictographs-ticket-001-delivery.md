# TICKET-001: Name the pictures and the total in a pictograph's text alternative — Delivery Record

## Ticket Reference

**Ticket:** pictograph-description-pictures/data-graphs-and-pictographs/TICKET-001
**Change:** `.gener8v/changes/pictograph-description-pictures/change.md` — written after delivery; Thomas Eaves agreed to delivery outside the pipeline on 2026-12-03
**Specification:** `.gener8v/specifications/data-graphs-and-pictographs.md`
**Requirements Covered:**
- DGP-REQ-004 (amended 2026-12-02): a pictograph's alternative names the pictures drawn and the value they stand for

**Delivered outside the pipeline:** the fix was planned, built and verified in one session on 2026-12-02, from GitHub issue #15 (Asana task 1221094072138051), with no pipeline skill run. Thomas Eaves agreed on 2026-12-03 to delivery outside the pipeline, provided the work is recorded here so the pipeline can pick it up. The change brief, ticket and this record were written afterwards from the session's record.

## Pre-Flight Reconciliation

**Verdict:** Go

| Assumption | Expected | Found in repo | Status |
|------------|----------|---------------|--------|
| One function builds the wording | pictograph `describe` | `src/core/definitions/pictograph.ts`: `describe` states each category's value with `stateMeasurement` | ✅ |
| The picture count can come from the drawing's own count | `imageCount` | `imageCount(value, unitValue)` gives whole pictures and the cropped remainder; the layout draws from it | ✅ |
| Remainders are only halves | maybe | any remainder is cropped; an existing test has 2¼ pictures | ⚠️ — settled by OQ-001 |
| The wording is part of the public contract | maybe | `CONTRIBUTING.md` and `docs/versioning.md` list the description, vocabulary, issue codes, tool definition and component inputs, not the text alternative; README and `docs/` quote no pictograph wording; no snapshot files | ✅ — patch |
| Tests restate the format | yes | `tests/core/data-graph-text-alternative.test.ts` (DGP-NFR-003) restates it on purpose; `tests/core/pictograph.test.ts` and `tests/layout/pictograph.test.ts` pin sentences | ✅ — to update |

**Blocking findings:** None.

## Implementation Plan

**Repository:** `.`
**Plan approved by:** Engineer — Deep Coomer, 2026-12-02
**Implemented by:** opus · Claude Code session, outside the pipeline

### Planned Files

- `src/core/definitions/pictograph.ts`: `statePictures(imageCount, image)` says the pictures; `describe` writes "Each *image* picture stands for …" and "*name*: *pictures*, standing for *value*"; entries joined by `formatClauses` ("; " and "; and ").
- `tests/core/pictograph.test.ts`: the issue's two cases, every remainder shape, every image; the existing sentences updated.
- `tests/core/data-graph-text-alternative.test.ts`: the restated format and joins.
- `tests/layout/pictograph.test.ts`: the example's sentence.
- `.gener8v/specifications/data-graphs-and-pictographs.md`: DGP-REQ-004 amended.
- `.changeset/pictograph-description-pictures.md`: patch, `Fixed:`.

### How Acceptance Criteria Will Be Met

- The issue's whole and half cases: two tests with the issue's exact descriptions
- Remainders, singular, zero: a `statePictures` test
- Every image: a test over `getImageNames()`
- Long or quoted labels: the existing QR-003 and SEC-001 tests, updated
- DGP-NFR-003: the property, updated
- Mutation check: the fix broken three ways
- Contract: README, `docs/`, snapshots searched

## Progress

- [x] `src/core/definitions/pictograph.ts`
- [x] `tests/core/pictograph.test.ts`
- [x] `tests/core/data-graph-text-alternative.test.ts`
- [x] `tests/layout/pictograph.test.ts`
- [x] `.gener8v/specifications/data-graphs-and-pictographs.md`
- [x] `.changeset/pictograph-description-pictures.md`

## Delivery Summary

**Status:** Delivered
**Verification:** passed
**Reviews Deferred:** none
**Files Produced:**
- `src/core/definitions/pictograph.ts`: `statePictures` (exported), `NAMED_FRACTIONS` with a 1e-9 tolerance, `formatClauses`; `describe` names the picture in the key sentence and states each category's pictures and total. `formatList` is no longer imported there.
- `tests/core/pictograph.test.ts`: four new tests (the issue's whole pictures, the issue's half picture, every remainder shape, every image); five sentences updated.
- `tests/core/data-graph-text-alternative.test.ts`: each pictograph entry restated with its pictures; a sentence's joins can be "; " and "; and ".
- `tests/layout/pictograph.test.ts`: the example's sentence.
- `.gener8v/specifications/data-graphs-and-pictographs.md`: DGP-REQ-004 amended; its `@spec Coverage` row names `statePictures`.
- `.changeset/pictograph-description-pictures.md`: patch changeset, `Fixed:`.

## Verification Run

| Command | Exit | Evidence |
|---------|------|----------|
| `pnpm vitest run` (first run, before the tests were updated) | 1 | 8 failed of 2602: the sentences that pinned the old wording, and the DGP-NFR-003 property |
| `pnpm vitest run tests/core/pictograph.test.ts tests/layout/pictograph.test.ts tests/core/data-graph-text-alternative.test.ts` | 0 | 78 passed |
| `pnpm lint` | 0 | — |
| `pnpm typecheck` | 0 | — |
| `pnpm test` | 0 | 94 files, 2606 passed |
| `pnpm check:changesets` | 0 | 1 changeset checked |
| Mutation M1: each entry back to the total alone | 1 | 8 failed in `tests/core/pictograph.test.ts`, among them the issue's two cases and the every-image test |
| Mutation M2: halves no longer named | 1 | 8 failed, among them the half-picture case and the remainder test |
| Mutation M3: key sentence back to "Each star stands for" | 1 | 8 failed, among them the issue's two cases |
| `pnpm install --frozen-lockfile`, then `pnpm lint`, `pnpm typecheck`, `pnpm test`, `pnpm check:changesets` | 0 | rerun on the lockfile's versions after an unrelated local `pnpm` run had raised devDependency ranges (restored from HEAD, not committed): 94 files, 2606 passed; 1 changeset checked |

Every mutant was reverted before the full runs above.

## Acceptance Criteria Verification

- [x] The issue's Team A/B sentence — "names the whole pictures and the total they stand for (issue #15)"
- [x] The half picture — "names a half picture in words, with the total (issue #15)"
- [x] Remainders in words, "part of", singular, zero — "names halves, thirds and quarters in words and any other remainder as part of a picture (issue #15)"
- [x] Every image — "says every image as "<image> picture" (issue #15)"
- [x] Long or quoted labels stated once — the QR-003 and SEC-001 tests, updated, pass
- [x] DGP-NFR-003 over 500 generated pictographs — passes
- [x] Mutation check — M1..M3 above
- [x] Contract checked — the text alternative is not in the public contract; no README, docs or snapshot quotes the wording

## Decisions Made

### DEL-001: "*image* picture" for every image

**Context:** `unitImage` and `valueUnitLabel` often name the same thing ("star", "stars"), which is part of the ambiguity (OQ-002).
**Decision:** The picture is always "*image* picture(s)": "person pictures", "fish pictures".
**Rationale:** One pattern, no irregular plurals (people, fish), short with remainders ("2 and a half person pictures"). "Pictures of a person" grows long ("half a picture of a person") and "3 pictures of a person" can read as one person three times.
**Ticket Impact:** None.

### DEL-002: Entries joined by semicolons

**Context:** Each entry now holds a comma ("3 star pictures, standing for 6 stars"), so ", " between entries runs them together.
**Decision:** "; " between entries and "; and " before the last, for any number of entries. The issue's own example used ", and" for two.
**Rationale:** Clear boundaries for three or more entries; one rule for every count.
**Ticket Impact:** None.

### DEL-003: The picture count comes from `imageCount`

**Context:** The drawing's whole pictures and cropped remainder come from `imageCount`.
**Decision:** `statePictures` takes `imageCount`'s result, so the text and the drawing cannot disagree.
**Rationale:** One count for both.
**Ticket Impact:** None.

## Deviations from Plan

- None.

## @spec Annotations

| Requirement | Code Location | Annotation |
|-------------|---------------|------------|
| DGP-REQ-004 | `src/core/definitions/pictograph.ts`:statePictures | `@spec DGP-REQ-004` |
| DGP-REQ-004 | `src/core/definitions/pictograph.ts`:describe | existing `@spec DGP-REQ-004, DGP-REQ-027` |

## Notes

- The key drawn in the figure still reads "each apple = 2 students" (DGP-REQ-027); only the text alternative changed.
- The engine's own pictograph wording for its answer check (dream.ai-tutor.engine, `src/generation/figures.py`, `words_for_the_answer_check`, engine PR #704) should be re-checked once a release carries this fix.
- The code, quality and security reviews have not been run, so the ticket is not done (CONVENTIONS §6); the pipeline can run them. The pull request is reviewed on GitHub meanwhile.
