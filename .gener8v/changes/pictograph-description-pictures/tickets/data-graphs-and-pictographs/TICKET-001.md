# TICKET-001: Name the pictures and the total in a pictograph's text alternative

**Change:** pictograph-description-pictures
**Capability Area:** Data Graphs & Pictographs (data-graphs-and-pictographs)
**Specification:** specifications/data-graphs-and-pictographs.md

**Summary:** In the pictograph's `describe`, name the image as a picture in the key sentence and state, for every category, the pictures drawn (from `imageCount`, as the drawing counts them) and the value they stand for. Join the entries with semicolons, since each holds a comma.
**Priority:** Must
**Value:** A reader who only hears the text, a screen-reader user or a model checking an answer key, cannot take a picture count for the total.

**Requirements Covered:**
- DGP-REQ-004 (amended 2026-12-02): a pictograph's alternative names the pictures drawn and the value they stand for

**Prior Art:**
- Read: `src/core/definitions/pictograph.ts` — `describe`, `imageCount` (whole pictures and the remainder the drawing crops), `unitLabelOf`
- Read: `src/core/format.ts` — `stateMeasurement`, `isUnitShaped`, `formatList`, `formatDerived`
- Read: `tests/core/data-graph-text-alternative.test.ts` — the DGP-NFR-003 property restates the sentence format on purpose and must learn the new one

**Acceptance Criteria:**
- [ ] The issue's Team A/B description reads "A pictograph titled “Stars Earned”. Each star picture stands for 2 stars. “Team A”: 3 star pictures, standing for 6 stars; and “Team B”: 7 star pictures, standing for 14 stars."
- [ ] A half picture reads "“Ana”: 2 and a half apple pictures, standing for 5 apples"
- [ ] Halves, thirds and quarters are said in words, after a count ("3 and a third") and alone ("half a", "two thirds of a"); any other remainder is "part of another" or "part of a"; one picture is singular; zero reads "0 star pictures"
- [ ] Every image reads "*image* picture"
- [ ] A long or quoted unit label is still stated once, quoted, in the key sentence, and the totals stand bare
- [ ] The DGP-NFR-003 property passes over 500 generated pictographs with the new format
- [ ] Each new test fails with the fix broken (mutation check)
- [ ] README, docs and snapshot files checked for the old wording

**Output:**
- `src/core/definitions/pictograph.ts` — `statePictures`, `formatClauses`; `describe` uses them
- `tests/core/pictograph.test.ts`, `tests/core/data-graph-text-alternative.test.ts`, `tests/layout/pictograph.test.ts`
- `.changeset/pictograph-description-pictures.md` — patch, `Fixed:`

**Constraints:** none beyond the specification

**Known Hazards:**
- `imageCount`'s remainder carries decimal noise (10 ÷ 3 − 3 is 0.33333333333333304): compare a remainder to a named fraction within a tolerance
- An existing test already draws a non-half remainder: 4.5 with 2 per picture is 2¼ pictures

**Depends On:** None
**Blocks:** None

**Size:** Small

**Notes:** Delivered outside the pipeline on 2026-12-02 with Thomas Eaves's OK (2026-12-03); see the delivery record.
