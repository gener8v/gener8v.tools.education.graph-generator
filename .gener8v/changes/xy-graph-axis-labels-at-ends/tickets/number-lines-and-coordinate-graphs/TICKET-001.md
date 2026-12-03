# TICKET-001: Label a crossing grid's axes at their positive ends

**Change:** xy-graph-axis-labels-at-ends
**Capability Area:** Number Lines & Coordinate Graphs (number-lines-and-coordinate-graphs)
**Specification:** specifications/number-lines-and-coordinate-graphs.md

**Summary:** When either axis of an x,y graph runs through the inside of the plot, draw the x-axis label just past the x-axis's right end, level with it, and the y-axis label just above the y-axis's top end, centred on it. Keep today's placement when both axes run along the edges. Mirror the new room in `planeLengths`, so the default tick spacing `describe` states is the one drawn.
**Priority:** Must
**Value:** On a four-quadrant grid each label sits at the end of its own axis, so neither reads as naming the other.

**Requirements Covered:**
- NLC-REQ-031 (amended 2026-12-02): where the axis labels go; a given tick spacing never changes

**Prior Art:**
- Read: `src/layout/xy-graph.ts` — `plotRoom` sizes the plot from the room beside it; `xyGraphLayout` draws the labels with `drawLeftAxisLabel` and `drawBottomAxisLabel`
- Read: `src/core/definitions/xy-graph.ts` — `planeLengths` mirrors `plotRoom`'s numbers so `planeRooms` can choose the default spacing (NLC TICKET-009)
- Read: `tests/fixtures/nlc-reference.ts` — `xyReference`, the independent restatement the accuracy property test compares against
- Read: `tests/layout/xy-graph.test.ts` — the generated `planes` and the CR-003 mirror test

**Acceptance Criteria:**
- [ ] On the issue's description (x and y −5..5, labels "x" and "y"), "x" starts past the x-axis's right end, centred on its height, and "y" ends above the y-axis's top, centred on it; neither label is rotated
- [ ] Both labels move when only one axis runs through the inside: x −5..5 / y 0..10, x 0..10 / y −5..5, and x −10..−2 / y −5..5 (where "x" clears the y tick labels on the right edge)
- [ ] A first-quadrant graph keeps the y-axis label upward on the left, centred on the plot, and the x-axis label centred below the tick labels
- [ ] Long labels are cut to two lines wherever they go, and stay inside the drawing
- [ ] A tick spacing given in the description is stated and drawn unchanged, with or without labels: the issue's grid every 1, and 300 generated planes at their range's own spacing
- [ ] A property over generated planes: where the axes cross inside, every label line lies inside the drawing, clear of every tick label and of the other label, "x" level with the x-axis and "y" centred on the y-axis unless held inside the drawing
- [ ] `planeLengths` stays a lower bound on the plot drawn, and `xyReference` matches the drawing within 0.5
- [ ] Each new test fails with the fix broken (mutation check)
- [ ] The number of the suite's generated graphs whose default spacing changes is measured against `main` and reported
- [ ] *(added after the PR #19 review, 2026-12-03)* "Number of students", "Distance walked (km)" and "Temperature in degrees" on a four-quadrant grid are drawn whole: every word, no "…", no word split
- [ ] *(added after the PR #19 review, 2026-12-03)* A property: an x label never keeps fewer whole words than at the widest room it had below the plot before; one at the axis's end is always whole

**Output:**
- `src/layout/xy-graph.ts` — `axisLabelsOf`, `drawEndAxisLabels`, `drawBelowEndAxisLabel`; `plotRoom` room for the labels at the ends
- `src/core/definitions/xy-graph.ts` — `PLANE_X_END_LABEL_LENGTH`; `planeLengths` mirrors the new room
- `tests/layout/xy-graph.test.ts`, `tests/fixtures/nlc-reference.ts`
- `.changeset/xy-graph-axis-labels-at-ends.md` — patch, `Fixed:`

**Constraints:** none beyond the specification

**Known Hazards:**
- `planeLengths` must never exceed the plot drawn, or a default spacing's labels can crowd (NLC TICKET-009)
- The x-axis can lie on the top edge with its tick labels below (y range ending at 0), so room for an x label must come from where the axis lies, not from its tick-label side

**Depends On:** None
**Blocks:** None

**Size:** Small

**Notes:** Delivered outside the pipeline on 2026-12-02 with Thomas Eaves's OK (2026-12-03); see the delivery record.
