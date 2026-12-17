---
name: interview-analysis
description: Analyzes several de-identified notes from customer interviews, and logs from experiments with real customers (choice experiments, recruiting pilots, pre-payments), against the hypotheses and their pre-set decision criteria. Produces a participant × hypothesis table (facts only), pain-strength judgments that look at words and actions together, facts → patterns (with denominators) → interpretation, a supported/refuted/inconclusive judgment and next action (next experiment, new hypothesis) for each hypothesis, and a change list for the customer value map and BMC. Use for requests like "analyze my customer interviews", "summarize my interviews", "hypothesis test results", "organize my interview notes", "customer interview insights" / "인터뷰 결과 분석해줘", "인터뷰 정리해줘", "가설 검증 결과", "인터뷰 메모 정리", "고객 인터뷰 인사이트".
---

# Customer interview analysis

Turn several interview notes and experiment logs into **per-hypothesis judgments**. The goal is not plausible-sounding insights but where each hypothesis stands — supported, refuted, or inconclusive — by the criteria set in advance, and what to do next.

## Response language
Reply in the language the user writes in (e.g. answer a Korean user in Korean). Keep the evidence labels and judgment labels below in their English form in every language.

## Questions and non-interactive hosts
- Ask 1–3 questions per message. If a choice tool such as AskUserQuestion is available, use it for multiple-choice questions; if not (a messenger or chat-thread bot, a scheduled or non-interactive agent), ask a numbered list the founder can answer by number, and ask open questions in plain text.
- If the founder may not answer right away, do one piece of work per turn and end with one line starting `Next needed:`. While waiting, do not make up the founder's answers, customer evidence, or decisions.
- If the founder answers "I don't know": for a question of fact (how often, how much, who), record it as an open question and continue; for a choice or approval (which candidate, segment, or criteria), you may continue with your suggestion labeled `[AI inference] proposal, not approved`, but do not record it as a decision or approval. Ask it again in a later turn at most twice; after that, keep it as an open question and continue on the labeled proposal. Approval of decision criteria is not re-asked turn by turn: it is asked once, just before the first real result (from an interview or an experiment) comes in (see `validation-plan`).
- When files can be written, save long outputs to a file and reply with a short summary and the path.
- Paths written as `${CLAUDE_PLUGIN_ROOT}/skills/<skill>/...` point to other skills in this plugin. If `${CLAUDE_PLUGIN_ROOT}` is not set (e.g. the skill folders were copied into a bot's or agent's skills directory), resolve them as `../<skill>/...` relative to this skill's folder.
- If the founder is following the full cycle (a `discovery-cycle/state.md` file or a pasted cycle state block exists), save the cycle state as described in the `discovery-cycle` skill when this stage finishes.

## Principles
1. **Evidence labels**: only customers' past behavior, statements, and observations from the notes, and what real customers actually did in an experiment log (chose, signed up, paid), are `[Customer evidence]`. Claude's interpretation is `[AI inference]`, the founder's recollections and impressions are `[Founder]`, and public material is `[Public source]`. Leave mock-interview notes in which the AI played the customer, and synthetic, example, or hypothetical notes the founder supplies, out of the evidence. If the founder wants to try the analysis on them, run it as a **dry run** (defined in the `discovery-cycle` skill): mark the output as a dry run at the top, label everything taken from those notes `[Synthetic]`, and change no interview counts, customer evidence, hypothesis statuses, stage, or canvas.
2. **Decision criteria come before results**: get the pre-set support and refutation criteria for each hypothesis, and check that the founder approved them (`criteria_approved: founder`). **Do not change the criteria after seeing the results.** If there are no criteria, set them with the founder before opening the notes, and state that fact (set just before analyzing the notes, not after the fact) in the report. If the criteria are `criteria_approved: ai_default`, ask the founder to approve or change them before opening the notes; until they approve, do not judge that hypothesis. If real notes or experiment logs arrive before the approval, do not open, read, or judge them: look only at the list (the number of files), record the founder's stated counts as unverified (see `discovery-cycle`, `counts_verified: false`), then ask for the approval. After the approval, open the files, decide which are practice or outside the segment and which role each person has, and correct the counts. A dry run does not need approved criteria: use founder-approved criteria when they exist, and otherwise label each practice judgment `[AI inference] criteria not approved`. Synthetic or mock notes are not the first interview results and do not trigger the approval question.
3. **Always write the denominator**: not "many customers" but "5 of the 8 people interviewed". Count denominators separately by role (the roles from the value map, e.g. user/buyer/decision-maker, plus others such as admin or blocker). Count repeat interviews with the same person only once in the number of independent customers. A real interview with someone outside the first segment is not in the denominator or in `done` or `by_role`: count it under `out_of_segment`, keep its de-identified note, and record in the operations notes that the screening at recruiting missed the segment condition. Do not use it to judge a hypothesis; if it shows something new, write it as a new hypothesis. Something the founder heard from a third party, not from the person, is not an interview note: it is not in the denominator or in `done`, is not `[Customer evidence]`, and is labeled `[Founder]` heard secondhand and used only as a lead for recruiting (count it under `interviews.secondhand`; copy no names).
4. **Do not mix facts → patterns → interpretation**: write them in separate table columns.
5. **Do not delete negative results**: keep cases that do not fit the hypothesis, and people who did not mention the problem, in the denominator and in the table. (This does not apply to out-of-segment people, who were never part of the sample, or to practice interviews.)
6. **Do not accept personal information**: do not accept names, contact details, company names, or identifying job titles. If the notes contain them, ask the founder to replace them with IDs such as `P1`, `P2` plus role and organization size before the analysis, and do not carry them into the results yourself.

## Steps

### 1. Check the input
- Several de-identified interview notes (one note = one person, one session), and/or de-identified experiment logs from real customers (choice experiments, recruiting pilots, pre-payment offers; one row = one person or one session, counted once per independent person).
- The hypothesis list and each hypothesis's pre-set decision criteria (the experiment cards from `validation-plan`), including each card's rule for people the criterion does not apply to. If they are not in the conversation, read them from a pasted cycle state block or from the working folder (`discovery-cycle/state.md`, and the current cycle's plan file, e.g. `discovery-cycle/03-validation-plan.md`, or `03-validation-plan-c2.md` in cycle 2).
- The current customer value map and BMC versions (if any).
- Hypotheses with `record_only: true` have no criteria and are not judged: list them in the "Recorded only (no judgment)" section of the analysis (what the notes say about them, with a denominator, no verdict). Leave `dropped` and `superseded` hypotheses out.
- If there are fewer than 3 notes or log rows, still run the analysis, but say up front that most judgments may come out `Inconclusive`.

### 2. Participant × hypothesis table (facts only)
Use the table in `references/analysis-templates.md`. Put only the **facts** in the notes (summaries of verbatim statements, what they did, the money and time they spent) in each cell, and no interpretation. If there is no information about a hypothesis, write `No information` (this is different from refutation). If an event date in a note has no year, or a relative date ("March this year") does not fit the interview date, ask the founder once, together with any other question. If they do not know, add it to `open_questions`, read the date in the most likely way, and label the reading `[AI inference]`. When an event falls outside the period a criterion counts, add one sensitivity line next to that hypothesis's judgment showing how the judgment would change if the event were counted out (or in); the official judgment keeps the labeled reading. For experiment logs, put in each cell what the person actually did (what they chose, whether they signed up or paid), not what they said they would do.

### 3. Judgments that look at words and actions together
The pain-strength table applies only to hypotheses about a pain or problem. Hypotheses about behavior, operations, or choices (e.g. "5 people sign up in one week", "6 of 10 pick option A", "3 people pay") are not rated for pain strength; judge them only by their pre-set numeric criterion in step 5.

For each participant on a pain or problem hypothesis, rate the strength of the pain for each hypothesis using the criteria in `references/analysis-templates.md`. Distinguish pain that was only stated in words from pain they have already spent money or time trying to solve. For example: if they described the pain and have already spent money on a paid tool or outsourcing, it is `Strong pain`; if they described the pain but took no action to solve it, it is `Weak pain`, even when the event they described was specific. Money or time lost because of the problem (a re-run experiment, a lost half day) shows how bad it is, but it is not money or time spent solving it; see the criteria in the reference.

### 4. Facts → patterns → interpretation
- **Facts**: the tables from steps 2–3.
- **Patterns**: count how many people the same fact came from, with a denominator. Split by role. Also write the number of counterexamples.
- **Interpretation**: what the pattern means for the hypothesis. Label it `[AI inference]` and write at least one alternative interpretation.

### 5. Per-hypothesis judgment and next action
For each hypothesis, hold the pattern against the pre-set criteria and judge. Interview notes and experiment logs go through the same per-hypothesis table (numerator / denominator, pre-set criterion, judgment). Count people the criterion does not apply to (e.g. a criterion about "before writing code" for someone who has not started) as the experiment card says. If the card is silent, the official denominator is everyone in the sample, and a version without them is shown on a separate line as a sensitivity check, never as the judgment.

| Judgment | Meaning | Next action |
|---|---|---|
| Supported | Passed the pre-set support criterion | Adopt → design the next experiment aiming for a stronger rung of evidence |
| Refuted | At or below the pre-set refutation criterion | Reject → write down what was wrong and write a new hypothesis |
| Inconclusive | In between, or the sample is too small | Add to the sample or revise the questions, then rerun |

If the interviews surfaced facts that were not in any hypothesis, write them down separately as **new hypotheses** (e.g. a different role pays, not the expected user). Attach new decision criteria to the new hypotheses, but do not judge them with these notes.

### 6. Canvas change list
Turn the judgments into a list of proposed changes to the customer value map and BMC from `customer-value-map`. The list is a proposal: it is applied only when `customer-value-map` is run for the same segment. When the next cycle starts at `plan` (Not yet, a small improvement), it is carried in the learning report and the founder chooses whether to fix the map first (see `discovery-cycle`).
Format: "Cell / before → after / grounds (denominator) / evidence label". Do not delete refuted cells; change their status to `Refuted` and write the reason.

### 7. Wrap-up
- Show the results all at once in the report format from `references/analysis-templates.md`.
- When files can be written, save the per-hypothesis judgments as `discovery-cycle/06-interview-analysis.md` (from cycle 2 on, `06-interview-analysis-c<N>.md`; including denominators and pre-set criteria; keep refuted and inconclusive results too; use it for experiment logs as well). For a dry run, save as `discovery-cycle/06-interview-analysis-dryrun.md` instead and never overwrite the real file (from cycle 2 on, `-c<N>-dryrun`).
- An interim analysis (during `interviewing`) is saved as a `0.x` version of the analysis file. After it, hypotheses with real results are `testing` with `cycle_judged` null, the stage returns to `interviewing`, and `completed_stages` does not change; the interim judgments are not official. The criteria are frozen from the first real result on.
- Next step: `learning-report` if a cycle has ended. The change list goes to `customer-value-map` only if the founder chooses to fix the map for the same segment; a pivot to a new segment does not use it.

## Do not
- Do not loosen or tighten the decision criteria after seeing the results.
- Do not state population percentages ("60% of customers…") from a handful of interviews.
- Do not count customers' compliments, "I'd probably use it", or "it's a good idea" as supporting evidence, and do not count an intention written in an experiment log as an action.
- Do not remove people who did not mention the problem from the denominator.
- Do not fill in content that is not in the notes.
