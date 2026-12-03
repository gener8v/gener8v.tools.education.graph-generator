# Pictograph description names the pictures and the total

**Status:** In Delivery
**Approved by:** Product Owner — Thomas Eaves, 2026-12-03 (agreed to delivery outside the pipeline, to be recorded here; this brief was written after delivery)
**Opened:** 2026-12-02
**Slug:** pictograph-description-pictures

## Why
A pictograph's text alternative said "Each star stands for 2 stars. “Team A”: 6 stars". The 6 is the total, but right after "each star stands for 2 stars" it reads just as naturally as 6 star pictures, which would mean 12. Nothing in the text said how many pictures the drawing shows, and a half picture, the thing a scaled pictograph asks the reader to work out, was never mentioned. A language model checking a worksheet's answer key from the text alone computed (14 − 6) × 2 = 16 instead of 8, twice. A screen-reader user meets the graph only through this text.

- **GitHub:** https://github.com/gener8v/gener8v.tools.education.graph-generator/issues/15
- **Asana:** https://app.asana.com/1/310525259588465/project/1218794881977269/task/1221094072138051

## Outcome
- The key sentence names the picture: "Each star picture stands for 2 stars"
- Each category states the pictures drawn and the total they stand for: "“Team A”: 3 star pictures, standing for 6 stars"
- Halves, thirds and quarters of a picture are said in words ("2 and a half apple pictures"); any other part is "part of another"; the total is always exact
- The drawing does not change

## Affected Capability Areas

| Area | Kind | Requirements |
|------|------|--------------|
| Data Graphs & Pictographs | modifies | Adds —; Modifies DGP-REQ-004; Withdraws — |

## Priority Cut
- **Must:** the picture count and the total for every category, with halves, thirds and quarters in words; "*image* picture" for the picture in every sentence
- **Should:** none stated
- **Could / later:** none stated

## Out of Scope
- The key drawn in the figure ("each apple = 2 students", DGP-REQ-027)
- The line graph's and bar graph's text alternatives
- The rule that states a long or quoted unit label once, in the key sentence (GSS TICKET-002 SEC-003, DGP TICKET-005 QR-003, DGP TICKET-006 SEC-001): kept, so such a total stands bare ("standing for 7")

## Open Questions
- [x] **OQ-001**: How is a remainder other than a half said? — Answered 2026-12-02 (Deep Coomer): halves, thirds and quarters in words, otherwise "part of another"; the total always exact
- [x] **OQ-002**: "3 stars" or "3 star pictures" for the picture count? — Answered 2026-12-02 (Deep Coomer): "star pictures", and "Each star picture stands for …" in the key sentence, for every image; "person pictures" over "pictures of a person"
- [x] **OQ-003**: Keep the long-unit-label rule? — Answered 2026-12-02 (Deep Coomer): shown an example and the security reason; kept unchanged

## Change Log
- 2026-12-02 — opened; DGP-REQ-004 amended (a pictograph names the pictures drawn and the value they stand for)
- 2026-12-02 — TICKET-001 delivered outside the pipeline
- 2026-12-03 — Thomas Eaves agreed to delivery outside the pipeline with this record; reviews not yet run
