# Interview analysis templates

## Input note format (recommended)

```
ID: P3                 (no names, contact details, or company names)
Date:                  (with the year; if an event date has no year, ask once)
Heard from:            the person directly | secondhand (a third party told the founder; not an interview, a lead only)
Segment / role:        e.g. 5–50-person manufacturer / hands-on user
Organization size:
Most recent real case:
Frequency:
Result (time, money, mistakes):
Current solution and its cost:
Decision and approval path:
Verbatim quotes (in quotation marks):
What was observed (screens, documents, behavior):
Interviewer notes (interpretation):   ← kept separate from facts
```

## Participant × hypothesis table (facts only)

| ID | Role | Facts related to H1 | Facts related to H2 | Facts related to H3 |
|---|---|---|---|---|
| P1 | User | "Two days every month-end" / wrote their own spreadsheet macro | No information | Needs team lead approval |
| P2 | Buyer | Did not mention the problem | Spends ○○ per month on outsourcing | … |

Fact cells hold only what the note says: summaries without quotation marks, or the note's exact words in quotation marks (one continuous stretch, checked against the note before writing). Your classification of a fact ("for management use") or remarks on the interview ("not asked") go in the pattern table's interpretation column or labeled `[AI inference]`, not here.

| Wrong (in a fact cell) | Right |
|---|---|
| Said they would buy it (intent only, not counted) | Said they would buy it |
| Outside the segment (seems to be a private organisation) | Fact cell: the organisation facts the note gives; interpretation column: `[AI inference]` reads as a private organisation |
| Budget: unknown | No information |
| Unknown (a buyer's cell under a hypothesis about users only) | Not applicable |
| Matches "did the task in the last 30 days" | Did the task on 2026-11-20 |

An interpretation moved out of a fact cell keeps `[AI inference]` wherever it is written again, including the canvas change list and the learning report. Conditions, criteria, and question wording restated anywhere (column headers, judgment lines, next actions, screening questions named inside a sentence) go without quotation marks: plain text, or backticks if they need a marker.

Distinguish `No information` from `Did not mention the problem`. The first means it was not asked or not recorded; the second means it was asked and the fact was not there. Write `Not applicable` in a cell under a hypothesis that is not about that person's role, and for a person inside the segment who does not meet a hypothesis's eligibility condition (e.g. did not do the task in the period counted): the latter stay in `done` and `by_role` but are left out of that hypothesis's denominator only. Note "drafter" after the role of a decision-maker who drafts or picks a purchase without approval authority.

## Pain strength criteria (words + actions)

Use this table only for hypotheses about a pain or problem. Behavior, operations, and choice hypotheses (sign-ups, selections, payments, recruiting counts) are judged only by their pre-set numeric criterion.

| Strength | Words | Actions | Evidence rung |
|---|---|---|---|
| Strong pain | Describes the pain as a specific event | Has already spent money (tools, outsourcing, staff), built a workaround they keep using, or repeatedly does more than the job requires to deal with it | Past behavior |
| Moderate pain | Describes the pain as a specific event | Did something about it short of spending to solve it: e.g. looked for other ways, or did a required duty as it is despite the pain | Statement of past behavior |
| Weak pain | Describes the pain as a specific event | Took no action to solve it (only lost time or money because of it) | Statement of past behavior |
| Weak pain | Says it is inconvenient (in general terms) | Took no action to solve it | Opinion |
| No pain | Says it is not a problem when asked / never mentions it | — | Counterexample |

**Required work is not action.** `Strong pain` needs one of: spent money, built a workaround they keep using, or repeated an extra action beyond what the job requires. Doing a duty that comes around every period (a yearly report, a monthly close, a form everyone in the role fills in) is not by itself `Strong pain`; doing it as it is can be at most `Moderate pain`, even when they looked for no other way. Looking for other ways is one example of `Moderate pain`, not a requirement. If the criterion for a hypothesis does not mention pain strength, do not use this table for its judgment.

**Loss is not action.** Keep two kinds of cost apart:
- *Loss caused by the problem*: what the problem cost them (e.g. a re-run experiment and its reagents, a lost half day, a late report). It shows severity; record it under "Result" in the note. On its own it does not raise the strength above `Weak pain`.
- *Spending to solve it*: money or time they chose to put into dealing with the problem (buying or subscribing to a tool, outsourcing, assigning staff, building a spreadsheet or script, a substitute method they keep using). This is the action that makes `Strong pain`; looking for options without spending makes `Moderate pain`.

Rate the strength for one participant on one hypothesis, and at the pattern stage count the number of people at each strength, with a denominator.

## Pattern table

| Hypothesis | Pattern (repeated facts) | Denominator by role | Counterexamples | Interpretation `[AI inference]` | Alternative interpretation |
|---|---|---|---|---|---|
| H1 | Strong pain | Users 4/6, buyers 0/2 | 2 users are satisfied with their current method | Strong for users, but buyers do not feel it | The buyer sample is small |

## Recorded only (no judgment)

For hypotheses with `record_only: true` (no criteria, not judged).

| Hypothesis | What the notes say (facts) | Denominator | Note |
|---|---|---|---|
| H10 | 3 of 10 mentioned X | 3/10 | No verdict; criteria would have to be set before results to judge it |

## Experiment logs (choice experiments, recruiting pilots, pre-payments)

One row = one independent person or session. Record what they did, not what they said they would do.

| ID | Role | Experiment | What they did (choice, sign-up, payment) | Applies to the criterion? |
|---|---|---|---|---|
| P4 | User | Choice experiment | Picked option A, did not pick the paid option | Yes |

Judge them in the same per-hypothesis table below. Actual behavior is `[Customer evidence]`; an intention written in the log is not.

## Other tests (public data, search volume, landing page, sale or pilot)

One row = one test and source.

| Test | Hypothesis | Method and source | Dates | Counted (unit) | Excluded and why | Result | Evidence label | What is judged |
|---|---|---|---|---|---|---|---|---|
| T1 | H1 | `existing_spending`, two marketplaces | 2026-12-02 to 12-03 | 30 listings | 4, a different job | 21/30 with 5 or more completed orders | [Public source] | A market claim: people already pay for this job |
| T2 | H2 | `landing_page`, one search ad | 2026-12-05 to 12-15 | 200 visitors | 6, own visits | 3 orders /200 | [Customer evidence] | This offer, at this price, to these visitors |

## Per-hypothesis judgment

| Hypothesis | Pre-set support criterion | Pre-set refutation criterion | Eligible (not applicable; unclear) | Result (eligible denominator) | Judgment | Next action |
|---|---|---|---|---|---|---|
| H1 | At least 4 of 6 eligible users (67%) with strong pain | 1 of 6 eligible (17%) or fewer | 6 (0; 0) | 4/6 | Supported | Check willingness to pay with a pre-payment experiment |
| H2 | At least 2 of 3 eligible buyers (67%) with confirmed current spending; minimum 2 eligible | 0 of 3 | 2 (1; 0) | 1/2 (scaled support threshold: 2 of 2, rounded up from 1.33; scaled refutation threshold: 0 of 2) | Inconclusive | Add 2 more buyers |
| H3 | At least 4 of 6 eligible users (67%) did the task themselves last month; unclear cases: no rule on the card | 2 of 6 or fewer | 5 (0; 1) | 3/5 (scaled support threshold: 4 of 5, rounded up from 3.33; scaled refutation threshold: 1 of 5, rounded down from 1.67) | Inconclusive | Add 1 user; ask in screening who does the task |
| H4 | At least 4 of 6 eligible users (67%) asked a colleague for help last month | 2 of 6 or fewer | 6 with P3, 5 without P3 (0; 0) | With P3: 4/6, Supported. Without P3: 3/5, Inconclusive (scaled support threshold: 4 of 5, rounded up from 3.33; scaled refutation threshold: 1 of 5, rounded down from 1.67) | Inconclusive (the two counts differ) | Confirm whether P3 is in the segment |

Unclear whether the condition is met (listed separately, never dropped silently):

| Hypothesis | ID | The point left open, and what the note says about it | Card's rule for unclear cases | Counted as |
|---|---|---|---|---|
| H3 | P4 | Who did the task: the note says P4 or an assistant, depending on the week | None on the card | Out of the denominator (default when the card has no rule) |

Uncertain whether the person belongs to the segment (count each judgment with and without them; if the two judgments differ, the official one is Inconclusive):

| Hypothesis | ID | The point left open, and what the note says about it | Judgment with them | Judgment without them | Official judgment | What would settle it |
|---|---|---|---|---|---|---|
| H4 | P3 | `[AI inference]` Whether the lab is public: the note does not say | 4/6, Supported | 3/5, Inconclusive | Inconclusive | Confirming whether P3's lab is public |

When the criteria were set: (e.g. 2026-11-02, experiment card v1). Not changed after seeing the results.

If fewer people are eligible than planned, apply the card's ratios to the eligible count and round conservatively: the support threshold is rounded up and the refutation threshold is rounded down (e.g. planned 6, support at 4 or more, refute at 2 or fewer, 5 eligible: support 4 × 5/6 = 3.33 → 4 of 5; refutation 2 × 5/6 = 1.67 → 1 of 5; so 3/5 is Inconclusive). Write the rescaled thresholds with their unrounded values next to the judgment, e.g. `scaled support threshold: 4 of 5 (rounded up from 3.33)`. Below the card's minimum, the judgment is Inconclusive.

List a person here only when the note leaves the condition genuinely open (vague, conflicting, or missing on the deciding point). A note that reports the relevant facts without repeating the condition's wording or period is not unclear: count that person normally, and do not list them. A line that states how a date or period was interpreted, including a current practice read as inside the period, carries `[AI inference]`. A person who described an event but whose note does not give the outcome or cause the criterion asks about is unclear: list them here, not as not meeting the condition. Count a genuinely unclear person by the card's pre-set rule for unclear cases and name the rule next to the judgment. If the card has none, leave them out of that hypothesis's denominator, list them in the table above with the reason, and say the card had no rule; the rescaled thresholds then apply to the smaller eligible count.

If the criterion is counted relative to an event (e.g. "before writing code"), count people the event has not happened to as the experiment card says. If the card is silent, the official result uses everyone in the sample; show the version without them on a separate line as a sensitivity check.

## Newly learned facts → new hypotheses

| New fact (denominator) | New hypothesis | New decision criterion (for the next experiment) |
|---|---|---|

## Canvas change list

| Target (map/BMC) | Cell | Before → after | Grounds (denominator) | Evidence label | Status |
|---|---|---|---|---|---|
| Map | P1 pain | Untested → Partly supported | Strong pain in 4/6 users | [Customer evidence] | Partly supported |
| BMC | Customer segments | Buyer = team lead → buyer undetermined | 0/2 buyers feel it | [Customer evidence] | Refuted |

If you redraw and output the BMC, put `Business Model Canvas: Strategyzer.com (CC BY-SA)` directly below the canvas.

## Report format (order to show everything at once)
1. Input summary: N notes and N test logs, N independent customers (by role; interviews only), notes or items excluded and why (mock interviews, personal information not removed, etc.), and the number of out-of-segment interviews with an operations note that recruiting screening missed the segment condition. A cycle without interviews leaves out items 2 and 3 and every interview count, and starts with the test table
2. Participant × hypothesis table
3. Pattern table
4. Per-hypothesis judgment
5. New hypotheses
6. Canvas change list
7. Limitations: sample size, sample bias (share of acquaintances and friendly participants), question problems (e.g. a missing screening question), classifications labeled `[AI inference]`, people counted by a rule for unclear cases (or left out because the card had none), people whose place in the segment is uncertain (with both counts), and sensitivity lines (a different role classification or date reading; a count that includes stated intentions, never shown next to the judgment)

## References (principles only; no text copied)
- Strategyzer, Learning Card: https://www.strategyzer.com/library/capture-customer-insights-and-actions-with-the-learning-card
- Teresa Torres, story-based interviews: https://www.producttalk.org/story-based-customer-interviews/
- Jobs to be Done, the forces that make customers switch: https://jobstobedone.org/radio/unpacking-the-progress-making-forces-diagram/
