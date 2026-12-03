# xy-graph axis labels at the axes' ends

**Status:** In Delivery
**Approved by:** Product Owner — Thomas Eaves, 2026-12-03 (agreed to delivery outside the pipeline, to be recorded here; this brief was written after delivery)
**Opened:** 2026-12-02
**Slug:** xy-graph-axis-labels-at-ends

## Why
On an x,y graph whose axes cross inside the drawing, the x-axis label was centred below the drawing, right under the bottom end of the vertical axis. The y-axis label was centred on the left edge, at the left end of the horizontal axis. Each label read as naming the axis it sat next to, so "x" looked like it labelled the vertical axis and "y" the horizontal one. The placement is right for a first-quadrant graph, where the axes run along the bottom and left edges, and misleading once they cross inside. It will matter once four-quadrant grids (Grade 6) are in scope.

- **GitHub:** https://github.com/gener8v/gener8v.tools.education.graph-generator/issues/14
- **Asana:** https://app.asana.com/1/310525259588465/project/1218794881977269/task/1221094072337568

## Outcome
- When either axis runs through the inside of the plot (two or four quadrants), the x-axis label sits just past the x-axis's right end and the y-axis label just above the y-axis's top end
- A first-quadrant graph, whose axes run along the edges, keeps its labels beside and below the plot
- A tick spacing given in the description never changes; a default spacing may change for a labelled graph whose axes cross, because the plot's width changes, and the text alternative states the spacing drawn

## Affected Capability Areas

| Area | Kind | Requirements |
|------|------|--------------|
| Number Lines & Coordinate Graphs | modifies | Adds —; Modifies NLC-REQ-031; Withdraws — |

## Priority Cut
- **Must:** both labels at the axes' positive ends for two- and four-quadrant graphs; first-quadrant placement unchanged; a given tick spacing never changes
- **Should:** none stated
- **Could / later:** none stated

## Out of Scope
- The x,y,z graph's axis labels
- Moving labels on a one-quadrant graph whose axes run along the right or top edge (negative-only ranges)
- Point and segment labels, which already avoid the axes

## Open Questions
- [x] **OQ-001**: Move both labels for a two-quadrant graph too, or only for four quadrants? — Answered 2026-12-02 (Deep Coomer): both, whenever either axis runs through the inside; an x −5..5 / y 0..10 graph has the same defect
- [x] **OQ-002**: May the default tick spacing change for labelled graphs whose axes cross? — Answered 2026-12-02 (Deep Coomer): yes, provided a given spacing never changes (pinned by a test) and the number of generated graphs whose spacing changes is reported for the release decision

## Change Log
- 2026-12-02 — opened; NLC-REQ-031 amended (where the axis labels go; a given tick spacing never changes)
- 2026-12-02 — TICKET-001 delivered outside the pipeline
- 2026-12-03 — Thomas Eaves agreed to delivery outside the pipeline with this record; reviews not yet run
