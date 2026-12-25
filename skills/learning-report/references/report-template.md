# Learning report template

## Header
```
Idea name (working title):
Reporting period:              (e.g. 2026-10-01 to 2026-11-15, 3 cycles)
Date / version:
Tests run:                     N, by method, each with its unit and count (e.g. existing spending 30 listings; landing page 200 visitors)
Independent customers met:     (only when interviews were held) N in total (by role, e.g. users a, payers b, decision-makers c, other roles d; out-of-segment interviews listed separately, not in N)
```

## 1. One-page summary
- What we believed at first (one sentence):
- What we believe now (one sentence):
- The biggest change and its grounds (denominator):
- The riskiest thing we still don't know:

## 2. Flow by cycle

| Cycle | Initial hypothesis | Experiment (target, sample by role, method) | Pre-set criterion | Observation (eligible denominator) | Judgment | Model change | Kind of change | Next hypothesis |
|---|---|---|---|---|---|---|---|---|
| 1 | H1 … | 8 practitioners, interviews | At least 5 of 8 with strong pain | 3/8 | Refuted | Segment A → B | Pivot | H1' … |
| 2 | H1' … | One search ad, landing page with price, 200 visitors | At least 4 orders of 200; refuted at 1 or fewer | 2/200 | Inconclusive (this offer, at this price) | … | … | … |

Next to a judgment made on public data, write `market claim, public data`.

Carry over each judgment exactly as made by the criteria set before that cycle began. When fewer people were eligible than planned, carry the analysis's rescaled thresholds as written (support rounded up, refutation rounded down, e.g. `scaled support threshold: 4 of 5 (rounded up from 3.33)`). Carry the unclear cases as the analysis counted them: by the card's rule for unclear cases (name it), or, if the card had none, out of the denominator, listed with the reason and the note that the card had no rule. When a judgment differs depending on whether an uncertain person is in the segment, write `Inconclusive` in the judgment column and both counts in the observation column, with the ID and what would settle it (e.g. `with P3 4/6, Supported; without P3 3/5, Inconclusive; settled by confirming whether P3's lab is public`). Write the pre-set criterion in this table as plain text, without quotation marks; an interpretation in the model-change column keeps `[AI inference]`. "Kind of change" is the founder's call; a suggested kind from the coach is marked `[AI inference]`, and the mark stays when the row is copied into a revision table (e.g. v1.1: `| Kind of change | [AI inference] small improvement → [AI inference] pivot | founder's answer on the segment |`). Write `Not applicable` in a cell that does not apply to the row, not `unknown`.

## 3. What we dropped (negative results)
| Hypothesis, segment, or feature | When dropped | Grounds (denominator) | Conditions for revisiting |
|---|---|---|---|

## 4. Evidence breakdown

| Evidence | Kind | What it shows | What it cannot show |
|---|---|---|---|
| 8 practitioner interviews | External customer evidence `[Customer evidence]` | Problem frequency and current spending | Whether they would buy our product |
| 30 paid listings for the same job | Public data `[Public source]` | People already pay someone for this job | Whether anyone wants our product |
| 3 paid orders from 200 visitors | External customer evidence `[Customer evidence]` | These visitors bought at this price | Repeat use, other channels |
| 92% accuracy in internal demo | Internal evidence | The technology works under lab conditions | Performance in the customer's field, demand |
| AI mock interviews, synthetic or example notes | Not evidence `[Synthetic]` | Question and process practice | Not a customer fact of any kind |

## 5. Technology risk and market risk

| Category | Key question | Current evidence and rung | Remaining uncertainty | Next experiment |
|---|---|---|---|---|
| Technology | | | | |
| Market | | | | |

## 6. Grounds for Go / Not yet / Pivot / No-Go

Core market hypothesis: (the hypothesis marked `core: true` in the plan; if none is marked, write "none marked" and do not use the term below)

| Option | Grounds for | Grounds against | Conditions needed to choose this |
|---|---|---|---|
| Go | | | |
| Not yet | | | When and under what conditions to decide again |
| Pivot | | | What would change, and whether the customer segment changes |
| No-Go | | | |

Founder's choice: (written by the founder; in a chat-only host, restated in the message after the decision instead)
Reason for the choice:

## 7. Next cycle plan
- Next hypotheses and pre-set criteria:
- Target, sample, method:
- Cells to change in the canvas and map (the analysis's change list, kept as a proposal; if the next cycle starts at `plan`, the founder chooses on the first `plan` turn whether to fix the map first or change only the hypotheses):

## 8. Methods used
The method-log rows of this cycle, and how many runs each method has had so far. One run is not grounds for calling a method better.

## 9. Limitations
- Sample size and bias (share of acquaintances and friendly participants; one traffic source; what the sites looked at leave out):
- Experiments run without criteria:
- Results with no record or no denominator:
- What the methods used cannot show (e.g. public data: demand for this product):
- People or items whose place in the segment or scope is uncertain (ID, the judgments that depend on them, what would settle it):

## References (principles only; no text copied)
- Eric Ries, "Pivot, don't jump to a new vision": https://www.startuplessonslearned.com/2009/06/pivot-dont-jump-to-new-vision.html
- Steve Blank, Customer Development posts: https://steveblank.com/category/customer-development/
- Strategyzer, Learning Card: https://www.strategyzer.com/library/capture-customer-insights-and-actions-with-the-learning-card
