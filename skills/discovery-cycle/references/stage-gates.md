# Stage gates

Each stage has an entry gate (what must be true to start it) and an exit gate (what must be true to call it done). Check the entry gate whenever the founder asks to jump to a stage. If a gate fails, say in one or two lines what is missing and offer the smallest step that would pass it.

| Stage | Entry gate | Exit gate | If the entry gate fails |
|---|---|---|---|
| `discover` | None | One-page brief written; founder picked a candidate (`[Founder]`) | — |
| `value-map` | An idea definition: a one-page brief or a one-paragraph description from the founder | Value map for one segment; 3–5 key hypotheses listed | Ask for a one-paragraph idea description, or go to `discover` |
| `plan` | A hypothesis list (from the map, the brief, or written now with the founder) | Each hypothesis to test has support and refutation criteria with denominators, `criteria_set_on`, `criteria_approved` (`founder`, or `ai_default` with the approval line in `open_questions`; see "Approved criteria"), and an interview target | Write 5–10 hypotheses with the founder first |
| `question-check` | A draft question guide | Guide checked, or founder chose to skip (may pass on an AI proposal, marked unconfirmed; see below) | Offer the guide from validation-plan, or skip |
| `interviewing` | `plan` exit gate passed | Founder says interviews are done or asks for an interim analysis, de-identified notes or experiment logs exist, and the founder has approved the criteria of every hypothesis to judge | Finish the criteria in `plan` first |
| `analysis` | Criteria set and approved by the founder for every hypothesis to judge (not `dropped` or `superseded`; `criteria_set_on` not null, `criteria_approved: founder`) and at least one de-identified note from a real interview or one real experiment log | A judgment for every tested hypothesis; canvas change list | No criteria → back to `plan`, or set them now before opening notes and say so in the report. `ai_default` criteria → ask the founder to approve or change them before opening notes (add `criteria_approval` to `waiting_on_founder`); notes that already arrived stay unread until then. No real notes or logs → update progress only, or run a dry run if the founder asks (a dry run does not need approved criteria; see "Dry runs") |
| `report` | At least one analysis in this cycle | Learning report written | Run `analysis` first, or write the report with the gap stated in its limitations section |
| `decide` | Learning report exists (not a dry run) | Founder explicitly chooses Go, Not yet, pivot, or No-Go | Write the report first |

## Allowed jumps
- The founder may start at any stage whose entry gate passes (e.g. they already have a brief → start at `value-map`; they already have notes and criteria → start at `analysis`). Mark skipped stages as `skipped` in the log, not as done.
- `question-check` is optional; it can be run any time before or during `interviewing`.
- Interim analysis during `interviewing` is allowed once notes exist. Say up front that with fewer than 3 notes most judgments will be `Inconclusive`, and return to `interviewing` afterwards.
- Going back to an earlier stage within the same cycle is allowed for maps and plans, but hypotheses that already have results keep their criteria (see below).
- After the `plan` exit gate has passed, a change that only improves the interview question guide (e.g. the result of `question-check`) updates the guide section of the plan file and raises that file's version and date. It does not reopen the `plan` gate, change `stage` or `completed_stages`, or touch criteria. A change to a hypothesis, a criterion, the interview target, or the roles is not a guide edit: go back to `plan` for it (criteria and the target can change only before the first real result; see "Approved criteria" and "Frozen criteria").

## Approved criteria
Criteria are fixed only when the founder approves them (`criteria_approved: founder`). The `plan` stage may end with AI-proposed criteria (`criteria_approved: ai_default`, labeled `[AI inference] proposal, not approved`, never recorded as a decision); when it does, add `Founder approval of decision criteria needed: <hypothesis IDs>` to `open_questions` before leaving `plan`. Ask for the approval once, just before the first real result comes in, whether it comes from an interview or from an experiment (a choice experiment, a recruiting pilot, a pre-payment offer, or any other test with real customers): when the founder reports a real interview done, says real notes or an experiment log are ready, or is about to launch an experiment that will produce real results. Ask before moving from `interviewing` to `analysis` (an interim analysis included) and before any note or log is opened; do not ask every turn in between. In the same question, also ask the founder to confirm the interview target (`target`, `target_by_role`) when `plan` is in `unconfirmed_gates`, so it is one question, not two. If the founder changes the target there, rescale the criteria numbers in the same ratio (they were written with the proposed target as the denominator; see `validation-plan`) and update `criteria_set_on`; this is allowed only because no real result has been seen yet. AI mock interviews, synthetic or example notes, and dry runs are not real results and do not trigger the question. Do not re-ask it every turn between `plan` and that point, and do not count it against the re-ask limit for other choices. Until the founder approves, judge no hypothesis by `ai_default` criteria for real; when you ask, add `criteria_approval` to `waiting_on_founder` (before that, the `open_questions` line tracks it). If the founder approves earlier, record it then. **Do not open result files before the approval.** If real notes or experiment logs arrive before it, look only at the list (the number of files) and do not open, read, or judge them. Record only the numbers the founder states: put them in `interviews.done` and `by_role` (under `unclassified` when roles are not known yet), set `interviews.counts_verified: false`, and add a log line. Then ask for the approval. Whether a note is a practice interview, whether the person is outside the segment, and which role they have are decided after the approval, when the files are opened; correct the numbers then and set `counts_verified: true`. When resuming a session, check this gate before opening any file in an input folder. The founder may also change the criteria at that point, since no real result has been seen yet: update them and `criteria_set_on`.

## Frozen criteria
Once the first real customer result for a hypothesis has been seen (an interim analysis of real interview notes or experiment logs, or the founder describing what real interviewees said or did, or what real customers did in an experiment), its `support_criterion` and `refute_criterion` are frozen.
- Results that are not customer evidence (AI mock interviews, synthetic or example notes, dry runs) do not freeze the criteria. But if the criteria are changed after seeing such a result, do not edit them in place: record the changed version as a new hypothesis (`H1` → `H1b`) with its own `criteria_set_on` and `criteria_approved`, and set the original's `status: superseded` and `superseded_by: H1b`. Because no real result exists yet, `H1b` can be tested in this cycle.
- If the founder asks to change them: explain that changing criteria after seeing results makes the judgment meaningless, keep the original criteria and judgment, and add the new version as a separate hypothesis (`H2b`) with its own criteria for the next cycle.
- If the founder insists on judging this cycle's results by new criteria, report both, clearly labeled, with the pre-set criteria's judgment as the official one.

## Dry runs
A dry run (a stage run on synthetic, example, or hypothetical notes or logs, or on AI mock interviews; see `state-format.md`) satisfies no entry or exit gate. It does not complete `analysis` or `report`, does not open `decide`, and does not change `stage` or `completed_stages`. It does not need approved criteria: it uses founder-approved criteria when they exist, and otherwise labels each practice judgment `[AI inference] criteria not approved`. If the founder approves the criteria during a dry run, record the approval as usual.

## Gates that need the founder's confirmation
These gates never pass on an AI proposal or on "I don't know"; the stage stays open (or waits, with the item in `waiting_on_founder`) until the founder gives it:
- `discover` exit: the founder picks the candidate.
- `value-map` exit: the founder picks the first segment.
- `interviewing` exit: the founder says the interviews are done or asks for an interim analysis.
- `analysis` entry: the founder approves the criteria of every hypothesis to judge (`criteria_approved: founder`).
- `decide` exit: the founder chooses Go, Not yet, pivot, or No-Go.

## Gates that may pass on an AI proposal
These may pass on the AI's suggestion when the founder answers "I don't know", but are recorded as `AI proposal, founder not confirmed` (listed in `unconfirmed_gates` and in the log line) until the founder confirms them:
- `question-check`: whether to run the check, or to check versus skip.
- `plan` exit: `ai_default` criteria (with the approval line in `open_questions`) and AI-proposed interview targets (`target`, `target_by_role`). The criteria still need the founder's approval at the `analysis` entry gate; the targets are confirmed in the same question as that approval.

When the founder confirms an unconfirmed gate, remove it from `unconfirmed_gates` (`plan` leaves the list once the founder has approved the criteria and confirmed the targets). If they choose differently, follow their choice from that point; outputs made on the proposal stay, marked as such.

## Waiting on the founder at `decide`
If the learning report exists but the founder has not explicitly chosen, keep `stage: decide` with `stage_status: waiting_on_founder` and `decision` in `waiting_on_founder`. Record no choice and do not start the next cycle. You may restate the options and their grounds; do not pick one. Ask again within the re-ask limit in `SKILL.md` ("Asking again"); after that, keep waiting and restate the choice only when the founder returns to it.

## Between cycles
| Founder's choice at `decide` | Next |
|---|---|
| Go | Cycle N+1 starts at `plan` with the next riskiest hypotheses (aim for a stronger rung of evidence) |
| Not yet | Cycle N+1 starts at `plan` with the conditions for deciding again written as hypotheses |
| Pivot | If the customer segment changed, cycle N+1 starts at `value-map` (at `discover` if there is no one-page brief for the new direction); if the segment is the same and only the solution changed, it starts at `plan` |
| No-Go | Set `stage: closed`; keep the whole record. Suggest technology transfer, licensing, or follow-up research as options for lab technology |

Carry over all hypotheses and their judgments into the next cycle's state; do not reset them. The one exception is a hypothesis the next cycle will not test (typically after a pivot that changed the segment or the solution): set its `status: dropped` with `dropped_reason` and `dropped_in_cycle`, remove its ID from the criteria-approval line in `open_questions`, and keep it in the state. Dropping needs the founder's word or a clear consequence of the pivot; label a proposal `[AI inference]`. Whether a change is a pivot or a small improvement is the founder's call; a suggested classification from the coach is labeled `[AI inference]`.

Before cycle N+1 starts, append one `history` entry for the cycle that just ended (interviews `done`, `practice_only`, `out_of_segment`; each hypothesis's judgment with its denominator; the decision), then start `interviews` fresh for the new cycle: counts at 0, new `target` and `target_by_role`, `counts_verified: true`. Move the paths of the closed cycle's own outputs into that `history` entry's `artifacts`, and name the new cycle's files with `-c<N>` (see `state-format.md`). Interview counts are not carried over; the totals live in `history` and in the earlier cycle's files.
