---
name: validation-plan
description: Prioritizes the key hypotheses behind a startup idea and builds a customer validation plan, including customer interview target selection, a recruiting message, a non-leading interview question guide, an interview note template, experiment cards with pre-set decision criteria, and pretotype, MVP, and pricing experiment designs. Use for requests like "write customer interview questions", "validation plan", "test my hypotheses", "prepare for customer discovery", "interview guide", "Test Card", "pretotype", "MVP experiment", "pricing validation" / "고객 인터뷰 질문 만들어줘", "검증 계획", "가설 검증", "customer discovery 준비", "인터뷰 가이드", "프리토타입", "MVP 실험", "가격 검증". Analyzing results is handled by interview-analysis, and the learning report by learning-report.
---

# Building a customer validation plan

Turn the idea's hypotheses into **experiments that real customers can disconfirm**. This skill only goes as far as the plan. The founder conducts the actual interviews.

## Response language
Reply in the language the user writes in (e.g. answer a Korean user in Korean). Keep the evidence labels below in their English form in every language.

## Questions and non-interactive hosts
- Ask 1–3 questions per message. If a choice tool such as AskUserQuestion is available, use it for multiple-choice questions; if not (a messenger or chat-thread bot, a scheduled or non-interactive agent), ask a numbered list the founder can answer by number, and ask open questions in plain text.
- If the founder may not answer right away, do one piece of work per turn and end with one line starting `Next needed:`. While waiting, do not make up the founder's answers, customer evidence, or decisions.
- If the founder answers "I don't know": for a question of fact (how often, how much, who), record it as an open question and continue; for a choice or approval (which candidate, segment, or criteria), you may continue with your suggestion labeled `[AI inference] proposal, not approved`, but do not record it as a decision or approval. Ask it again in a later turn at most twice; after that, keep it as an open question and continue on the labeled proposal. Approval of decision criteria is not re-asked turn by turn: it is asked once, just before the first real result (from an interview or an experiment) comes in (see "Experiment cards" below).
- When files can be written, save long outputs to a file and reply with a short summary and the path.
- Paths written as `${CLAUDE_PLUGIN_ROOT}/skills/<skill>/...` point to other skills in this plugin. If `${CLAUDE_PLUGIN_ROOT}` is not set (e.g. the skill folders were copied into a bot's or agent's skills directory), resolve them as `../<skill>/...` relative to this skill's folder.
- If the founder is following the full cycle (a `discovery-cycle/state.md` file or a pasted cycle state block exists), save the cycle state as described in the `discovery-cycle` skill when this stage finishes.

## Core principles
- Customer discovery is about disconfirming hypotheses and understanding the customer's work, not selling.
- Evidence labels: `[Founder]` `[AI inference]` `[Public source]` `[Customer evidence]` `[Synthetic]` (synthetic, example, or hypothetical material, including AI mock interviews; never evidence). Use AI for finding targets, checking questions, mock practice, and structuring notes, but **never count AI output as evidence of customer demand or willingness to pay.**
- Evidence-strength ladder (weak → strong): internal estimates and AI simulation → customers' statements about past behavior → observation and work artifacts → time investment and pilot agreement → actual use and repeat use → payment and renewal. Note which rung of evidence each experiment in the plan is aiming for.
- Separate activity volume (number of interviews) from validation results (cases, behavior, paid conversion).

## Steps

### 1. Gather the hypothesis list
If this cycle starts at `plan` and the learning report or analysis carries a canvas change list, show it on the first turn and ask one question with two options: (1) fix the map first for the same segment (run `customer-value-map`, optional here) or (2) leave the map as it is and change only the hypotheses here. Follow the founder's choice; do not apply the list before they choose.
Collect hypotheses from the conversation, the one-page brief, the canvas, a pasted cycle state block, or files in the working folder (`discovery-cycle/02-value-map.md`). If there are none, write 5–10 with the founder. Hypothesis format: "[Customer segment] faces [problem] in [situation] at [frequency], and currently spends [cost] on [alternative]."

### 2. Prioritize
Sort each hypothesis by risk type (customer problem / market and purchasing / technical implementation / profitability and operating cost / regulation and adoption), and rank by **business criticality × lack of evidence**. Test the top three first.

### 3. Interview target and roles (before the criteria)
Decide who and how many first, because every criterion's denominator comes from this.
- Ask the founder for the total number of interviews and the split by role (the roles from the value map, e.g. `user`, `buyer`, `decision_maker`, plus any others such as `admin` or `blocker`). If the founder does not know who holds a role, propose a split and label it `[AI inference]`.
- A new cycle starts with the target empty (`target: null`, `target_by_role: {}`); it is set here, not at the cycle start. If the founder gives only part of it (e.g. only the decision-makers), write down only what was given as a number, leave the rest empty, and ask once for the missing part (`waiting_on_founder: [answer]`; keep a range such as "two or three" in the question until they name a number). If they say to decide for them, follow the next bullet.
- A number the founder did not give is an AI proposal: label it `[AI inference] proposal, not approved`, add `plan` to `unconfirmed_gates`, and use that proposed number as the denominator in the criteria below. In the full cycle these go into `interviews.target` and `interviews.target_by_role`.
- If the target changes before the first real result (the founder confirms a different number, usually at the approval question), rescale the criteria in the same ratio and update `criteria_set_on` (e.g. "at least 6 of 10" becomes "at least 3 of 5"; round to a whole person and show the resulting percentage when the ratio is not exact). After the first real result, do not rescale: the criteria are frozen as written.

### 4. Experiment cards (for each top hypothesis)
If you and the founder decide a hypothesis is only to be recorded, not judged, this cycle, set `record_only: true` on it, with no criteria (they stay null) and `status: untested`; it is left out of the criteria-approval question and of the `plan` exit check. Otherwise follow the format in `references/experiment-patterns.md`. **Set the support and refutation criteria, with denominators taken from step 3, before the experiment**, and state explicitly that the criteria will not be changed after seeing the first real customer result. If a criterion counts something relative to an event (e.g. "before writing code"), decide in the same step how people the event has not happened to will be counted (left out of the denominator, or counted separately), and write it on the card. `interview-analysis` later uses these criteria as is for its judgments.
- **The founder approves the criteria.** Criteria are fixed only when the founder approves them (`criteria_approved: founder`). The `plan` stage may end with AI-proposed criteria (`criteria_approved: ai_default`, labeled `[AI inference] proposal, not approved`, never recorded as a decision); when it does, add `Founder approval of decision criteria needed: <hypothesis IDs>` to `open_questions` before leaving `plan`. Ask for the approval once, just before the first real result comes in, whether it comes from an interview or from an experiment (a choice experiment, a recruiting pilot, a pre-payment offer, or any other test with real customers): when the founder reports a real interview done, says real notes or an experiment log are ready, or is about to launch an experiment that will produce real results. Ask before moving from `interviewing` to `analysis` (an interim analysis included) and before any note or log is opened; do not ask every turn in between. In the same question, also ask the founder to confirm the interview target (`target`, `target_by_role`) when `plan` is in `unconfirmed_gates`, so it is one question, not two. AI mock interviews, synthetic or example notes, and dry runs are not real results and do not trigger the question. Until the founder approves, judge no hypothesis by `ai_default` criteria for real; when you ask, add `criteria_approval` to `waiting_on_founder`. If the founder approves earlier, record it then. Do not open result files before the approval (see `discovery-cycle`). State fields are defined in the `discovery-cycle` skill.

### 5. Customer interview package
Build it following `references/interview-guide.md`.
- Target conditions and a diversification plan (to avoid bias toward acquaintances and already-friendly users), and the targets by role from step 3 (a count per role that adds up to the interview target).
- A draft recruiting message (stating that the purpose is to learn, not to sell)
- A 20–30-minute question guide (non-leading, centered on past facts, product explanation handled separately after problem exploration). If the founder has written their own draft, check it first with the `question-check` skill; until then, mark the guide section of the plan file `pending question-check` instead of leaving it blank. The checked guide is put in later as a version update of the plan file (see `question-check`).
- Consent wording for recording and use of information
- An interview note template and a per-hypothesis tally sheet
If wanted, Claude can play the customer for **mock interview practice**. State explicitly that this practice output is a `[Synthetic]` practice record and not evidence.

### 6. Pretotype, MVP, and pricing experiments (only for the hypotheses that need them)
Design these only for hypotheses that come after the problem has been somewhat confirmed. Technique selection and cautions are in `references/experiment-patterns.md`. Design them so they do not mislead or amount to false selling (for Wizard of Oz, disclose when needed that a person handles it; take payment only within what you can actually deliver).

### 7. Schedule and learning loop
- A 2–4-week plan: weekly interview targets (by role), experiments, and when to update the canvas.
- After every interview, keep a learning record (prior hypothesis → observation → interpretation → next action), and once several have accumulated, use `interview-analysis` to produce per-hypothesis judgments and a canvas change list.
- When a cycle (2–4 weeks) ends, use `learning-report` to put together a learning report and the grounds for a Go / No-Go / Not yet decision.

## Outputs
Hypothesis priority table, experiment cards, interview package (targets, recruiting, question guide, consent, note template), experiment designs, weekly plan. When files can be written, save them as files in the working folder first: the hypotheses and experiment cards, with their pre-set criteria, the date they were set, and who approved them, as `discovery-cycle/03-validation-plan.md` (from cycle 2 on, `03-validation-plan-c<N>.md`; see `discovery-cycle`), and note templates and tally sheets as Markdown tables in the same file or next to it. If the host also provides a document or spreadsheet tool, you may put a copy there too.

## Do not
- Do not put questions like "Would you use it?" or "How much would you pay?" in the question guide.
- Do not infer population percentages from a convenience sample (a handful of interviews). Write results with a denominator, as in "n of N people".
- Do not describe a specific support program's interview-count requirement as a general standard. If needed, check that program's latest call for applications.
