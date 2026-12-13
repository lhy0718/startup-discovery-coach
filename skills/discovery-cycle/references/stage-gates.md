# Stage gates

Each stage has an entry gate (what must be true to start it) and an exit gate (what must be true to call it done). Check the entry gate whenever the founder asks to jump to a stage. If a gate fails, say in one or two lines what is missing and offer the smallest step that would pass it.

| Stage | Entry gate | Exit gate | If the entry gate fails |
|---|---|---|---|
| `discover` | None | One-page brief written; founder picked a candidate (`[Founder]`) | — |
| `value-map` | An idea definition: a one-page brief or a one-paragraph description from the founder | Value map for one segment; 3–5 key hypotheses listed | Ask for a one-paragraph idea description, or go to `discover` |
| `plan` | A hypothesis list (from the map, the brief, or written now with the founder) | Each hypothesis to test has support and refutation criteria with denominators, `criteria_set_on`, and an interview target | Write 5–10 hypotheses with the founder first |
| `question-check` | A draft question guide | Guide checked, or founder chose to skip | Offer the guide from validation-plan, or skip |
| `interviewing` | `plan` exit gate passed | Founder says interviews are done or asks for an interim analysis, and de-identified notes exist | Finish the criteria in `plan` first |
| `analysis` | Criteria set for every hypothesis to judge (`criteria_set_on` not null) and at least one de-identified note | A judgment for every tested hypothesis; canvas change list | No criteria → back to `plan`, or set them now before opening notes and say so in the report. No notes → update interview progress only |
| `report` | At least one analysis in this cycle | Learning report written | Run `analysis` first, or write the report with the gap stated in its limitations section |
| `decide` | Learning report exists | Founder explicitly chooses Go, Not yet, pivot, or No-Go | Write the report first |

## Allowed jumps
- The founder may start at any stage whose entry gate passes (e.g. they already have a brief → start at `value-map`; they already have notes and criteria → start at `analysis`). Mark skipped stages as `skipped` in the log, not as done.
- `question-check` is optional; it can be run any time before or during `interviewing`.
- Interim analysis during `interviewing` is allowed once notes exist. Say up front that with fewer than 3 notes most judgments will be `Inconclusive`, and return to `interviewing` afterwards.
- Going back to an earlier stage within the same cycle is allowed for maps and plans, but hypotheses that already have results keep their criteria (see below).

## Frozen criteria
Once any result for a hypothesis has been seen (an interim analysis, or the founder describing outcomes), its `support_criterion` and `refute_criterion` are frozen.
- If the founder asks to change them: explain that changing criteria after seeing results makes the judgment meaningless, keep the original criteria and judgment, and add the new version as a separate hypothesis (`H2b`) with its own criteria for the next cycle.
- If the founder insists on judging this cycle's results by new criteria, report both, clearly labeled, with the pre-set criteria's judgment as the official one.

## Between cycles
| Founder's choice at `decide` | Next |
|---|---|
| Go | Cycle N+1 starts at `plan` with the next riskiest hypotheses (aim for a stronger rung of evidence) |
| Not yet | Cycle N+1 starts at `plan` with the conditions for deciding again written as hypotheses |
| Pivot | Cycle N+1 starts at `value-map`, or at `discover` if the segment and problem both changed |
| No-Go | Set `stage: closed`; keep the whole record. Suggest technology transfer, licensing, or follow-up research as options for lab technology |

Carry over all hypotheses and their judgments into the next cycle's state; do not reset them.
