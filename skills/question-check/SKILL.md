---
name: question-check
description: Checks a founder's draft customer interview guide question by question. Finds and flags future-tense or hypothetical questions ("Would you…"), requests to evaluate the idea, questions that end in yes/no, solution-leading questions, and questions that ask two things at once; rewrites them to ask about real past experience; and checks the question order (problem exploration → severity → existing alternatives). Use for requests like "check my interview questions", "review my question guide", "is this a leading question?", "fix my interview questions" / "인터뷰 질문 점검해줘", "질문지 봐줘", "이 질문 유도 질문이야?", "인터뷰 질문 고쳐줘".
---

# Interview question guide check

Rewrite a guide the founder has already written into **questions that hear about the customer's past behavior**. Building a new guide from scratch is handled by `validation-plan`. This skill stays small and finishes in one pass.

## Response language
Reply in the language the user writes in (e.g. answer a Korean user in Korean), and write rewritten questions in the language of the founder's draft unless asked otherwise. Keep the evidence labels below in their English form in every language.

## Questions and non-interactive hosts
- Ask 1–3 questions per message. If a choice tool such as AskUserQuestion is available, use it for multiple-choice questions; if not (a messenger or chat-thread bot, a scheduled or non-interactive agent), ask a numbered list the founder can answer by number, and ask open questions in plain text.
- If the founder may not answer right away, do one piece of work per turn and end with one line starting `Next needed:`. While waiting, do not make up the founder's answers, customer evidence, or decisions.
- If the founder answers "I don't know": for a question of fact (how often, how much, who), record it as an open question and continue; for a choice or approval (which candidate, segment, or criteria), you may continue with your suggestion labeled `[AI inference] proposal, not approved`, but do not record it as a decision or approval. Ask it again in a later turn at most twice; after that, keep it as an open question and continue on the labeled proposal. Approval of decision criteria is not re-asked turn by turn: it is asked once, just before the first real result (from an interview or an experiment) comes in (see `validation-plan`).
- When files can be written, save long outputs to a file and reply with a short summary and the path.
- Paths written as `${CLAUDE_PLUGIN_ROOT}/skills/<skill>/...` point to other skills in this plugin. If `${CLAUDE_PLUGIN_ROOT}` is not set (e.g. the skill folders were copied into a bot's or agent's skills directory), resolve them as `../<skill>/...` relative to this skill's folder.
- If the founder is following the full cycle (a `discovery-cycle/state.md` file or a pasted cycle state block exists), save the cycle state as described in the `discovery-cycle` skill when this stage finishes.

## Principles
- A good question asks about something the customer **has already done**. Future actions, opinions, and compliments are weak evidence.
- Each question asks one thing.
- Talk about the product or solution separately, after you have heard enough about the problem.
- Write a one-line reason for each judgment. Rewritten sentences are suggestions; the founder decides whether to change them.
- Evidence label: the result of this check is `[AI inference]`. Rewriting the guide does not by itself produce any `[Customer evidence]`.

## Steps

### 1. Take the input
- Get the draft guide (a numbered list is best), the interview target (segment and role), and the hypothesis IDs to check. If there are no hypotheses, ask "What do you want to learn from this interview?" once and proceed.
- If the guide contains real people's names or contact details, tell the founder to remove them and proceed.

### 2. Judge each question
Look at each question against the five problem types in `references/question-rules.md`. If there is no problem, mark it `Pass`.

| # | Original question | Judgment | Reason (one line) | Rewritten question | Related hypothesis |
|---|---|---|---|---|---|

If a question has several problems, list them all.

### 3. Check the order
Split the questions into three sections and check that the order is right.
1. **Problem exploration**: recent real events, workflow
2. **Severity**: frequency, the resulting damage (time, money, mistakes, evaluation)
3. **Existing alternatives**: how they solve it now, the time and money spent on it, the decision and approval path

If questions that explain the product or ask for reactions come before 1–3, suggest moving them later or splitting them into a separate session. If a section is missing, suggest 1–2 questions to put in it.

### 4. Wrap-up
- Show the rewritten guide in order, all at once.
- Judgment summary: of N questions in total, n pass and m are rewritten (count by type).
- Next step: if there is no interview note template or pre-set decision criteria, suggest `validation-plan`; if the interviews are done, suggest `interview-analysis`.
- When files can be written, save the rewritten guide as `discovery-cycle/04-question-check.md` (optional; from cycle 2 on, `04-question-check-c<N>.md`).
- If the plan file (`discovery-cycle/03-validation-plan*.md`) already exists and its guide section is pending or is the unchecked draft, put the checked guide into that section, raise the plan file's version and date (e.g. v0.1 → v0.2), and add one log line. This is a version update only: do not reopen the `plan` gate, and do not change `stage`, `completed_stages`, or any criterion. If a rewrite would change a hypothesis, a criterion, the interview target, or the roles, do not edit the plan file here: tell the founder and go back to `validation-plan` for that part.

## Do not
- Do not rewrite the whole guide from scratch. Keep the founder's intent and fix it.
- Do not present the check result as a guarantee that "this guide will validate the idea".
- Do not copy example questions or checklists from other books or courses as is.
