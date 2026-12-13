# Stage gates

Each stage has an entry gate (what must be true to start it) and an exit gate (what must be true to call it done). Check the entry gate whenever the founder asks to jump to a stage. If a gate fails, say in one or two lines what is missing and offer the smallest step that would pass it.

| Stage | Entry gate | Exit gate | If the entry gate fails |
|---|---|---|---|
| `discover` | None | One-page brief written; founder picked a candidate (`[Founder]`) | — |
| `value-map` | An idea definition: a one-page brief or a one-paragraph description from the founder | Value map for one segment; 3–5 key hypotheses listed | Ask for a one-paragraph idea description, or go to `discover` |
| `plan` | A hypothesis list (from the map, the brief, or written now with the founder) | Each hypothesis to test has support and refutation criteria with denominators, `criteria_set_on`, `criteria_approved` (`founder`, or `ai_default` with the approval line in `open_questions`; see "Approved criteria"), and an interview target | Write 5–10 hypotheses with the founder first |
| `question-check` | A draft question guide | Guide checked, or founder chose to skip | Offer the guide from validation-plan, or skip |
| `interviewing` | `plan` exit gate passed | Founder says interviews are done or asks for an interim analysis, de-identified notes exist, and the founder has approved the criteria of every hypothesis to judge | Finish the criteria in `plan` first |
| `analysis` | Criteria set and approved by the founder for every hypothesis to judge (`criteria_set_on` not null, `criteria_approved: founder`) and at least one de-identified note from a real interview | A judgment for every tested hypothesis; canvas change list | No criteria → back to `plan`, or set them now before opening notes and say so in the report. `ai_default` criteria → ask the founder to approve or change them before opening notes (`waiting_on_founder: criteria_approval`). No real notes → update interview progress only, or run a dry run if the founder asks |
| `report` | At least one analysis in this cycle | Learning report written | Run `analysis` first, or write the report with the gap stated in its limitations section |
| `decide` | Learning report exists (not a dry run) | Founder explicitly chooses Go, Not yet, pivot, or No-Go | Write the report first |

## Allowed jumps
- The founder may start at any stage whose entry gate passes (e.g. they already have a brief → start at `value-map`; they already have notes and criteria → start at `analysis`). Mark skipped stages as `skipped` in the log, not as done.
- `question-check` is optional; it can be run any time before or during `interviewing`.
- Interim analysis during `interviewing` is allowed once notes exist. Say up front that with fewer than 3 notes most judgments will be `Inconclusive`, and return to `interviewing` afterwards.
- Going back to an earlier stage within the same cycle is allowed for maps and plans, but hypotheses that already have results keep their criteria (see below).

## Approved criteria
Criteria are fixed only when the founder approves them (`criteria_approved: founder`). The `plan` stage may end with AI-proposed criteria (`criteria_approved: ai_default`, labeled `[AI inference] proposal, not approved`, never recorded as a decision); when it does, add `Founder approval of decision criteria needed: <hypothesis IDs>` to `open_questions` before leaving `plan`. Ask for the approval when the first interview results come in, before moving from `interviewing` to `analysis` (an interim analysis included) and before any note is opened; until the founder approves, judge no hypothesis by `ai_default` criteria and set `waiting_on_founder: criteria_approval`. If the founder approves earlier, record it then. The founder may also change the criteria at that point, since no result has been seen yet: update them and `criteria_set_on`.

## Frozen criteria
Once the first real customer result for a hypothesis has been seen (an interim analysis of real interview notes, or the founder describing what real interviewees said or did), its `support_criterion` and `refute_criterion` are frozen.
- Results that are not customer evidence (AI mock interviews, synthetic or example notes, dry runs) do not freeze the criteria. But if the criteria are changed after seeing such a result, do not edit them in place: record the changed version as a new hypothesis (`H1` → `H1b`) with its own `criteria_set_on` and `criteria_approved`, and set the original's `status: superseded` and `superseded_by: H1b`. Because no real result exists yet, `H1b` can be tested in this cycle.
- If the founder asks to change them: explain that changing criteria after seeing results makes the judgment meaningless, keep the original criteria and judgment, and add the new version as a separate hypothesis (`H2b`) with its own criteria for the next cycle.
- If the founder insists on judging this cycle's results by new criteria, report both, clearly labeled, with the pre-set criteria's judgment as the official one.

## Dry runs
A dry run (a stage run on synthetic, example, or hypothetical notes, or on AI mock interviews; see `state-format.md`) satisfies no entry or exit gate. It does not complete `analysis` or `report`, does not open `decide`, and does not change `stage` or `completed_stages`.

## Waiting on the founder at `decide`
If the learning report exists but the founder has not explicitly chosen, keep `stage: decide` with `stage_status: waiting_on_founder` and `waiting_on_founder: decision`. Record no choice and do not start the next cycle. You may restate the options and their grounds; do not pick one, and ask again in the next turn.

## Between cycles
| Founder's choice at `decide` | Next |
|---|---|
| Go | Cycle N+1 starts at `plan` with the next riskiest hypotheses (aim for a stronger rung of evidence) |
| Not yet | Cycle N+1 starts at `plan` with the conditions for deciding again written as hypotheses |
| Pivot | Cycle N+1 starts at `value-map`, or at `discover` if the segment and problem both changed |
| No-Go | Set `stage: closed`; keep the whole record. Suggest technology transfer, licensing, or follow-up research as options for lab technology |

Carry over all hypotheses and their judgments into the next cycle's state; do not reset them.
