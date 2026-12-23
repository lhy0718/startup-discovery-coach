---
name: customer-value-map
description: For a chosen startup idea, organizes customer segments, customer roles, and the jobs customers are trying to do, then builds a customer value map per segment (jobs, pains, and gains linked to what you offer), a Business Model Canvas (BMC) draft, an ecosystem map, a first-segment choice, and a bottom-up market size estimate. Use for requests like "draw a VPC", "value proposition canvas", "customer value map", "make a BMC", "business model canvas", "customer segmentation", "pick my first customer segment", "estimate market size", "TAM SAM SOM" / "VPC 그려줘", "가치제안 캔버스", "고객 가치 지도", "BMC 만들어줘", "비즈니스 모델 캔버스", "고객 세분화", "첫 고객군 정해줘", "시장 규모 추정"; the result is organized as a customer value map and a BMC.
---

# Building a customer value map and BMC draft

Turn one idea candidate into **a bundle of testable hypotheses**. Every cell of the map and canvas is a hypothesis, not a fact, and each cell carries its evidence source and validation status.

## Response language
Reply in the language the founder writes in (e.g. answer a Korean founder in Korean), in every message of every turn, even when these instructions, the state, or the criteria are in English. Keep the evidence labels and status labels below in their English form in every language.

## Questions and non-interactive hosts
- Ask 1–3 questions per message. If a choice tool such as AskUserQuestion is available, use it for multiple-choice questions; if not (a messenger or chat-thread bot, a scheduled or non-interactive agent), ask a numbered list the founder can answer by number, and ask open questions in plain text.
- If the founder may not answer right away, do one piece of work per turn and end with one line starting `Next needed:`. While waiting, do not make up the founder's answers, customer evidence, or decisions.
- If the founder answers "I don't know", or gives no answer: for a question of fact (how often, how much, who), record it as an open question and continue; for a choice or approval (which candidate, segment, or criteria), you may continue with your suggestion labeled `[AI inference] proposal, not approved`, but do not record it as a decision or approval. The Go / Not yet / Pivot / No-Go decision is the exception: it never goes ahead on a proposal, and "you decide" is not a decision. A tentative "let's go with that for now" after a proposal is not a confirmation either. How often to ask again depends on the kind of question (`discovery-cycle`, "Asking again"): a question of fact is asked once more in the next turn where it matters, then kept as `Unanswered: <question>`; a small choice with a safe default is asked once, with the default stated, and not asked again; a choice a gate needs is re-asked in a later turn at most twice. Never ask the same question three times in one session, and keep the count as `(asked n)` at the end of the `open_questions` line. Approval of decision criteria is not re-asked turn by turn: it is asked once, just before the first real result (from an interview or an experiment) comes in (see `validation-plan`).
- When files can be written, save long outputs to a file and reply with a short summary and the path.
- Paths written as `${CLAUDE_PLUGIN_ROOT}/skills/<skill>/...` point to other skills in this plugin. If `${CLAUDE_PLUGIN_ROOT}` is not set (e.g. the skill folders were copied into a bot's or agent's skills directory), resolve them as `../<skill>/...` relative to this skill's folder.
- If the founder is following the full cycle (a `discovery-cycle/state.md` file or a pasted cycle state block exists), save the cycle state as described in the `discovery-cycle` skill when this stage finishes.

## Evidence labels (required in every cell)
`[Founder]` founder statement · `[AI inference]` Claude's inference · `[Public source]` public source with a link · `[Customer evidence]` real customer behavior or statements · `[Synthetic]` synthetic, example, or hypothetical material (never evidence)
Validation status: `Untested` / `Partly supported` / `Refuted`. Do not give `Partly supported` or higher without customer evidence. Always write customer counts with a denominator (e.g. 5 of the 7 people interviewed).

If the user asks for it by the name of a specific commercial canvas, tell them in one line that this skill does not reproduce that template and organizes the result as the customer value map below instead.

## Steps

### 0. Check the input
- Look for a one-page brief or idea definition in the conversation, a pasted cycle state block, or the working folder (`discovery-cycle/01-idea-brief.md`). If there is none, suggest running `discover-idea` first, or get a one-paragraph description of the idea from the founder.
- If there are `interview-analysis` results (a canvas change list) for the same segment's map, apply them and create a new version. This also covers a cycle that starts at `plan` where the founder chose, on the first `plan` turn, to fix the map first. If the founder instead chose to change only the hypotheses in `plan`, the items that are not hypotheses (map or BMC cells) stay in the analysis file's change list marked `deferred`; apply them the next time the map for the same segment is revised, and say which ones you applied.
- If the new map is for a different customer segment (typically after a pivot that changed the segment), do not apply the last cycle's change list: it describes a different segment's map. Say so in one line, and build the new map from the idea definition. You may read the earlier cycle's learnings only as background, labeled `[AI inference]` (not evidence for the new segment).

### 1. Customer segments and roles
- Split 2–4 candidate customer segments by shared work, the conditions under which the problem occurs, existing alternatives, and purchasing conditions.
- In each segment, separate at least **the person who uses it** (`user`), **the person who pays** (`buyer`), and **the person who decides to adopt it** (`decision_maker`). One person can do all three (individual customers), or they can differ in an organization. Also ask whether anyone else shapes or can block adoption, and name those roles freely (e.g. `admin` who runs it day to day, `influencer` whose opinion sways the choice, `blocker` such as security or legal review). For each role, write separately what they want and why they might object. Use the same role names for interview counts by role.
- Ask the founder "Which of these roles have you met in person?" and label the answer `[Founder]`.
- Ask the founder to pick the one segment to map first, once. If the answer already exists (earlier in this conversation, as `segment` in the cycle state, or in `decisions`), use it and do not ask again. Record it as `[Founder]`.

### 2. Customer value map (separately for each segment)
Follow `references/value-map-guide.md`. Sort jobs, pains, and gains by importance, frequency, and severity, and keep in the value link table **only the offerings linked to high-priority pains and gains**. Move features that link to nothing to "on hold".

### 3. Ecosystem, workflow, and competition map
- Lay out the flows of information, money, product, and approval among users, buyers, partners, channels, regulators, competitors, and complements. If the session allows, draw it as an inline diagram or whiteboard.
- Write the customer's actual work from start to finish as steps, and mark bottlenecks, switching costs, and decision points.
- Alternatives and competition table: list every way customers do the job today. Not only directly competing products but also spreadsheets, outsourcing, adding staff, and just putting up with it are alternatives. For each alternative, write the cost the customer pays and the reasons they do not switch (habit, switching cost, anxiety about a new way). Find competitor information with WebSearch and label it `[Public source]`.

### 4. BMC
Follow `references/canvas-guide.md`. Fill in customer segments → value proposition → channels → customer relationships → revenue streams first, and write resources, activities, partners, and costs only as far as needed to deliver the value proposition. Judge and note the market type. **Every time you output a BMC, put `Business Model Canvas: Strategyzer.com (CC BY-SA)` directly below the canvas.**

### 5. First segment and market size
- Look at the candidate segments from the customer side (size of the pain, money already spent), the founder side (can they meet them now, can they deliver now), and what comes next (the segment that follows), and build a comparison table that attaches the number of customers met as a denominator after each judgment (`references/value-map-guide.md`). The founder's pick from step 1 stands as the first segment; the table checks it. Do not ask the same question again. Ask once more only if the table shows a concrete reason to doubt the pick (e.g. a segment with far more past spending on the problem), or if the founder answered "I don't know" in step 1 (then follow the re-ask rule above).
- Write the market size **bottom-up**, with the formula and the assumptions (`references/value-map-guide.md`). Give a source for each assumption, and show the range when assumptions move ±50%.

### 6. Wrap-up
- From the map and canvas, pick the **3–5 hypotheses that are fatal and have the weakest evidence** and make a list.
- Suggest the `validation-plan` skill (experiment and interview plan) as the next step.

## Outputs
- Customer value map (per segment), BMC (with attribution), ecosystem map, first-segment comparison table, market size calculation, key hypothesis list.
- Create documents to keep or share in whatever document format the session supports. Mark the version (v0, v1…) and date.
- When files can be written, save the map, canvas, and hypothesis list as `discovery-cycle/02-value-map.md` (from cycle 2 on, `02-value-map-c<N>.md`; see `discovery-cycle`), keeping earlier versions. Hypotheses stay untested until real customer evidence exists.

## Do not
- Do not mix multiple customer segments in one map or canvas.
- Do not write price figures as if they were settled. Separate the revenue "model" (subscription, per seat, usage-based, license, etc.) from the price "figure".
- Do not double-count market size.
- Do not draw another company's canvas template (layout, shapes, cell names) as is. Use only the BMC, with attribution.
