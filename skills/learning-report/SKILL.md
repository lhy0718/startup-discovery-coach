---
name: learning-report
description: Gathers the history of hypotheses, tests (interviews or any other method), and their judgments into a learning report for one cycle. Organizes it in the order initial hypothesis → experiment (target, sample, method) → observation → model change → next hypothesis, separates pivots from small improvements and staying the course, and writes the grounds for a Go / Not yet / Pivot / No-Go decision split into technology risk and market risk. Use for requests like "write a learning report", "summarize lessons learned", "Go/No-Go decision", "should we pivot", "summarize our validation results so far", "prepare a mid-term presentation" / "학습 보고서 써줘", "Lessons Learned 정리", "Go/No-Go 판단", "피벗할까", "지금까지 검증 결과 정리", "중간 발표 자료 정리".
---

# Learning report

Bind the tests and analyses of a cycle into a story of **what we believed, what we tried, and what changed**. Do not reach the conclusion on the founder's behalf; organize the grounds so the founder can choose Go, Not yet, Pivot, or No-Go.

## Response language
Reply in the language the founder writes in (e.g. answer a Korean founder in Korean), in every message of every turn, even when these instructions, the state, or the criteria are in English. Keep the evidence labels below in their English form in every language.

## Questions and non-interactive hosts
- Ask 1–3 questions per message. If a choice tool such as AskUserQuestion is available, use it for multiple-choice questions; if not (a messenger or chat-thread bot, a scheduled or non-interactive agent), ask a numbered list the founder can answer by number, and ask open questions in plain text.
- If the founder may not answer right away, do one piece of work per turn and end with one line starting `Next needed:`. While waiting, do not make up the founder's answers, customer evidence, or decisions.
- If the founder answers "I don't know", or gives no answer: record a question of fact as open and continue; for a choice or approval, you may continue with your suggestion labeled `[AI inference] proposal, not approved`, but do not record it as a decision or approval. The Go / Not yet / Pivot / No-Go decision never goes ahead on a proposal. "You decide" and a tentative "let's go with that for now" are not confirmations. Re-asking (`discovery-cycle`, "Asking again"): a question of fact once more, in the next turn where it matters; a small choice with a safe default never (state the default); a choice a gate needs at most twice, in later turns. Never ask the same question three times in one session, and keep the count as `(asked n)` at the end of its `open_questions` line. Approval of decision criteria is asked once, just before the first real result of any test comes in (see `validation-plan`).
- When files can be written, save long outputs to a file and reply with a short summary and the path.
- Files of the other skills in this set are given as `../<skill>/...`, relative to this skill's own folder (the folder this `SKILL.md` is in, not the working folder); the skill folders sit side by side. In a plugin install the same files are also at `${CLAUDE_PLUGIN_ROOT}/skills/<skill>/...`; use whichever your host can read. If neither can be read, say so in one line and go on with what this file says.
- If the founder is following the full cycle (a `discovery-cycle/state.md` file or a pasted cycle state block exists), save the cycle state as described in the `discovery-cycle` skill when this stage finishes.

## Principles
1. **Evidence labels**: `[Founder]` `[AI inference]` `[Public source]` `[Customer evidence]` `[Synthetic]`. Attach them to every claim in the report.
2. **Do not mix internal evidence with external customer evidence**: group internal demos, simulations, benchmarks, and in-team use separately as `internal evidence`. AI mock interviews and synthetic or example notes are labeled `[Synthetic]` and are not evidence of anything. A report built only from `[Synthetic]` notes is a dry run: say so at the top, and do not treat it as a cycle's learning report. These may be evidence that the technology works, but they are not evidence that customers want it or will pay for it.
3. **Always write the denominator, and what was judged**: "n of N people", "n orders of N visitors", "n of N listings". A hypothesis judged on public data is a claim about the market: say so beside the judgment (`market claim, public data`) everywhere it appears, and never use it as evidence of demand for the founder's product. Real sign-ups, orders, and payments are `[Customer evidence]`.
4. **Keep negative results**: do not delete refuted hypotheses, failed experiments, abandoned customer segments, or dropped hypotheses (with their reason); keep them in the report. They are most of the learning. A cycle without interviews is a complete cycle: report the tests that were run and what each can and cannot show, and do not list the absence of interviews as a gap, a limitation, or a next step.
5. **Do not retroactively change decision criteria**: carry over each experiment's result exactly as judged by the criteria set before that experiment, including any rescaled thresholds the analysis wrote when fewer people were eligible than planned (e.g. `scaled support threshold: 4 of 5 (rounded up from 3.33)`), and the way unclear cases were counted: by the card's pre-set rule for unclear cases, named, or, when the card had none, left out of the denominator and listed separately with the reason and a note that the card had no rule. Do not re-count unclear cases in the report. A judgment that is Inconclusive because it differs depending on whether an uncertain person is in the segment stays Inconclusive everywhere in the report, including the summary and the grounds for each option: show both counts, the person's ID, and what would settle it, and never present either count alone as the result. If the founder asks to change a criterion after seeing the results, answer in the fixed order from `discovery-cycle` ("Answering a request to change criteria"): decline, explain why, propose the changed criterion as a new hypothesis ID for the next cycle, and restate the original judgment unchanged.
6. **Labels and quotation marks carry over.** An interpretation taken from the analysis keeps its `[AI inference]` label in every report sentence and table: the flow-by-cycle table, the canvas change list, the revision table of a later report version (including its kind-of-change cell), and a sentence that mixes an interpretation with a count (e.g. `[AI inference] the two users who switched tools (2/5) care more about speed than price`). A line that states how a date or period was interpreted, including a current practice read as inside the period, carries the label too. Moving or shortening the text does not remove the label. Quotation marks hold only a customer's exact words copied from a note; criteria, hypothesis conditions, and question wording restated in the report, including a screening question named inside a next-step sentence, go without quotation marks (plain text, or backticks if a marker is needed).
7. **Separate technology risk from market risk**: whether the technology works and whether customers buy are different questions. Do not claim one with evidence for the other.

## Steps

### 1. Gather the history
- Hypothesis list (by version), experiment cards, `interview-analysis` results, version history of the customer value map and BMC.
- If they are not in the conversation, read the hypotheses, results, decisions, and earlier cycles' `history` from a pasted cycle state block or from the working folder (`discovery-cycle/state.md` and the stage files next to it). In a chat-only host, earlier cycles' methods and counts come from `history` (`methods`, `by_role`, and the judgment strings); write what is not there as missing in the limitations, not from memory.
- Read the method log (`discovery-cycle`, `references/method-log.md`) and add any finished search or test that has no row yet. Include this cycle's rows in the report.
- Note missing history (experiments run without criteria, results without denominators) in the report's limitations section. Do not make up numbers to fill gaps.

### 2. Lay out the flow by cycle
Using the table in `references/report-template.md`, keep this order for each cycle (or experiment).
**Initial hypothesis → experiment (target, sample, method, pre-set criterion) → observation (denominator) → judgment → model change → next hypothesis**

### 3. Classify the kind of change
Classify each model change as one of three. The founder decides which kind a change is; write your classification as a suggestion labeled `[AI inference]`, and where the kind depends on the founder's choice (e.g. a channel-only change could be a pivot or a small improvement), write both with the condition.
- **Pivot**: changed one or more key hypotheses about the customer segment, core problem, approach, channel, or revenue model.
- **Small improvement**: kept the direction and fixed questions, features, messaging, price figures, etc.
- **Stay the course**: the evidence supports the direction, so continue as is.
Attach the judgment (hypothesis ID, denominator) that grounds each classification.

### 4. Separate the risks
| Category | Question | Current evidence | Evidence rung | Remaining uncertainty |
|---|---|---|---|---|
| Technology risk | Can it be built with the desired performance, cost, and stability? (including maturity, IP, regulation and certification) | | Internal evidence / external field trial | |
| Market risk | Do customers have the problem, abandon their current alternative, and pay? | | Market data only / past-behavior statement / observation / sign-up / use / payment | |

### 5. Grounds for Go / Not yet / Pivot / No-Go
The core market hypothesis is the one the plan marked `core: true`. If no hypothesis is marked, do not use the term: name the hypotheses the grounds rest on instead.
- **Go**: the core market hypothesis (when none is marked, the hypotheses the decision rests on) passed its pre-set criteria, and the technology risk is at a level the next stage of investment can bear. If the supported hypotheses are all claims about the market, write in the grounds against Go that demand for this product has not been tested yet.
- **Not yet**: the judgment is inconclusive, or only one side of the risk (usually technology or market) has been confirmed. Write the conditions under which you would decide again.
- **Pivot**: a key hypothesis about the segment, problem, approach, channel, or revenue model was refuted, but an adjacent hypothesis is worth testing. Say whether the change would alter the customer segment, because that sets where the next cycle starts.
- **No-Go**: the hypotheses the decision rests on (the core market hypothesis, when one is marked) were refuted by their pre-set criteria, and there is no adjacent hypothesis that could rescue the idea, or it exceeds the resources.

Write the grounds for and against each of the four options side by side. **The founder makes the decision.** When adding the AI's opinion, label it `[AI inference]` and leave it as one opinion among others. If the founder asks the AI to decide, that is not a decision: give at most one line of `[AI inference]` opinion and show the options and their grounds again (see `discovery-cycle`, "The founder decides"). For lab technology, also list technology transfer or licensing and follow-up research as options alongside starting a company.

### 6. Wrap-up
- Build the report in the `references/report-template.md` format. If it is for a presentation, add a slide outline in the same order.
- If the founder explicitly chooses Go, Not yet, Pivot, or No-Go, record only that choice as a decision (in the cycle state's `decisions` when the full cycle is followed). In a chat-only host the report cannot be edited after it is sent: restate the founder's choice and reason in the message after the decision; that stands in for the report's "Founder's choice" line. When files can be written, save the report as `discovery-cycle/07-learning-report.md` (from cycle 2 on, `07-learning-report-c<N>.md`). For a dry run, save as `discovery-cycle/07-learning-report-dryrun.md` instead and never overwrite the real file (from cycle 2 on, `-c<N>-dryrun`).
- Put the analysis's canvas change list in "Next cycle plan" as a proposal. Next step: if Go or Not yet, the next cycle starts with `validation-plan` (its first turn offers the choice of fixing the map first with `customer-value-map` or changing only the hypotheses); if pivoting to a new segment, build a new map with `customer-value-map`.

## Do not
- Do not use internal demo, simulation, or AI mock interview results as evidence of customer demand.
- Do not present the number of interviews or visitors (activity volume) as if it were a validation result. Results are judgments and behavioral evidence.
- Do not leave failed experiments or refuted hypotheses out of the report.
- Do not present a specific support program's reporting template or evaluation criteria as general rules. If the report is for a submission, have the founder check that program's latest template.
