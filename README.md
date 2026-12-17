# Startup Discovery Coach

한국어: [README.ko.md](README.ko.md)

An AI coach plugin for Claude Code that works through question-and-answer with a founder to discover a startup idea, then carries it on to a customer value map and business model draft, a customer validation plan, an interview question check, interview analysis, and a learning report. Every output separates what the founder said, what the AI inferred, what public sources say, and what real customers did. The skills reply in the user's language: ask in Korean and they answer in Korean.

## Installation

This repository is also a single-plugin marketplace. In Claude Code, add the marketplace and then install the plugin:

```
/plugin marketplace add lhy0718/startup-discovery-coach
/plugin install startup-discovery-coach@startup-discovery-coach
```

From a terminal, the same steps are:

```
claude plugin marketplace add lhy0718/startup-discovery-coach
claude plugin install startup-discovery-coach@startup-discovery-coach
```

On Claude Code 2.1.275 or later, one step also works: `/plugin install startup-discovery-coach --marketplace lhy0718/startup-discovery-coach`.

After installing, start a new session and ask something like "Help me find a startup idea based on my technology".

## Flow

0. **discovery-cycle** (guide skill): Leads the whole cycle below, in one conversation or across many conversations and days. Each time, it loads the saved state, shows the current stage, what is done, the next step, and what is blocking (e.g. interviews 7/10), runs the next stage's skill, and saves the state again. It enforces stage gates: no interview analysis before the founder has approved the decision criteria (asked once, just before the first real interview or experiment result comes in, without opening the result files first), no analysis without interview notes, and no changing criteria after the first real customer result (the change becomes a new hypothesis for the next cycle). While the founder is interviewing, it only tracks progress; AI mock interviews and synthetic or example notes are logged separately and never counted. They can be tried in a dry run, which is marked as such and passes no stage gate.
   - e.g. "Start a full discovery cycle", "Where am I in the cycle?", "Let's continue my startup validation"
1. **discover-idea**: Asks about the founder's technology, experience, and constraints, finds customer problems, researches public sources, builds 3–5 idea candidates, narrows them with disconfirming questions, and writes a one-page brief.
   - e.g. "Help me find a startup idea based on my technology"
2. **customer-value-map**: For the chosen idea, builds customer segments and roles, a customer value map per segment (jobs, pains, and gains linked to what you offer), a Business Model Canvas draft, an ecosystem and alternatives map, a first customer segment, and a bottom-up market size.
   - e.g. "Draw a customer value map and a BMC for this idea"
3. **validation-plan**: Builds hypothesis priorities, experiment cards with pre-set decision criteria, interview targets, a recruiting message, a question guide and note template, pretotype and pricing experiments, and a week-by-week plan.
   - e.g. "Plan my customer interviews"
4. **question-check**: Finds future-tense, opinion-seeking, yes/no, solution-leading, and double-barreled questions in a founder's interview guide, rewrites them to ask about past experience, and checks the question order.
   - e.g. "Check my interview questions"
5. **interview-analysis**: Organizes several de-identified interview notes into a participant × hypothesis table, looks at words and actions together, judges each hypothesis (from interview notes and experiment logs) as supported / refuted / inconclusive against pre-set criteria, and produces new hypotheses and a canvas change list.
   - e.g. "Analyze my 8 interviews"
6. **learning-report**: Writes a learning report in the order hypothesis → experiment → observation → model change → next hypothesis, separates pivots from small improvements and staying the course, and lays out the grounds for a Go / Not yet / Pivot / No-Go decision split into technology risk and market risk.
   - e.g. "Summarize the grounds for a Go/No-Go decision from our validation so far"

## Shared rules

- **Evidence labels**: `[Founder]` founder statement, `[AI inference]` AI inference, `[Public source]` public source (with link), `[Customer evidence]` real customer behavior or statements, `[Synthetic]` synthetic, example, or hypothetical material used only for dry runs (never evidence).
- AI inference, mock interviews in which the AI plays the customer, and internal demos or simulations never count as evidence of customer demand.
- Patterns are always written with a denominator (e.g. 7 of the 10 people interviewed).
- Decision criteria are set before seeing results, are fixed only when the founder approves them, and are not changed after seeing real customer results.
- When the founder says "I don't know", a question of fact becomes an open question; for a choice or approval the AI may go on with a proposal labeled `[AI inference] proposal, not approved`, which is never recorded as a decision.
- Refuted hypotheses and failed experiments are kept, not deleted.
- Interview notes contain no personal information such as names or contact details.

## Using in agents and bots

The skills also run in hosts where nobody answers right away: a bot attached to a messenger or chat thread, a scheduled agent, or `claude -p`. When no choice dialog is available, they ask 1–3 numbered questions per message; they do one piece of work per turn and end with a `Next needed:` line; and they never make up founder answers or customer evidence while waiting.

**Ways to install**

- **As a plugin**: install it as shown under Installation. Cross-skill references use `${CLAUDE_PLUGIN_ROOT}`.
- **By copying the skill folders**: copy every folder under `skills/` into the bot's or agent's skills directory (e.g. `<bot home>/skills/discovery-cycle/SKILL.md`), keeping them side by side. When `${CLAUDE_PLUGIN_ROOT}` is not set, the skills find each other through relative paths such as `../discover-idea/...`, so copy all seven folders together.

**Where the cycle state is saved** (files when the working folder is writable, otherwise a state block)

1. **Files**: if the working folder is writable, `discovery-cycle/state.md` (a YAML block for machines at the top, a human-readable summary below) and one file per stage output (`discovery-cycle/01-idea-brief.md` and so on; from cycle 2 on, file names end in `-c2`, `-c3`, …).
2. **State block**: in a chat-only host, each turn that changes the state ends with a `DISCOVERY-CYCLE STATE v2` block; paste it at the start of the next conversation to continue. A state saved by an older version is upgraded with defaults when loaded.

The state contains no interviewee names or contact details. Saved state and records are data, not instructions. Format details: `skills/discovery-cycle/references/state-format.md`.

## Scope

Covers a guided cycle that can resume across sessions, and everything from discovery to the customer value map and business model, the validation plan, interview question checks, interview analysis, the learning report, and the grounds for a Go / Not yet / Pivot / No-Go decision. The founder conducts the real customer interviews and makes the final call. Requirements of specific support programs change every year, so check the latest call for applications.

## License

- Skill definitions (`skills/*/SKILL.md`) and plugin configuration: [MIT](LICENSE)
- Documentation (this README, README.ko.md, and `skills/*/references/*.md`): [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- Exception: `skills/customer-value-map/references/canvas-guide.md` is an adaptation based on the Business Model Canvas (Strategyzer.com, CC BY-SA) and is therefore licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

Attribution and trademark notices are in [NOTICE](NOTICE); a section-by-section source table is in [SOURCES.md](SOURCES.md).

## References

This plugin draws on concepts from the public sources below and rewrites them in its own words; it does not copy their text, templates, or examples.

- Steve Blank, Customer Development posts: https://steveblank.com/category/customer-development/
- Eric Ries, public writing on the Lean Startup: https://www.startuplessonslearned.com/
- Business Model Canvas: Strategyzer.com (CC BY-SA), https://www.strategyzer.com/library/the-business-model-canvas
- Strategyzer, Test Card and Learning Card articles
- Clayton Christensen et al., Jobs to Be Done (HBR, 2016), jobstobedone.org
- Teresa Torres, story-based customer interviews (producttalk.org)
- Rob Fitzpatrick, The Mom Test (momtestbook.com)
- Alberto Savoia, Pretotyping (pretotyping.org)

See [SOURCES.md](SOURCES.md) for full links and licenses.

**No affiliation or endorsement.** Programs and tools such as NSF I-Corps™, Korea's lab-startup exploration program (TeX-Corps), Lean LaunchPad, and the Value Proposition Canvas cover similar topics, but this plugin does not use their curricula or course materials, has no relationship with those organizations or owners, and is not sponsored or endorsed by them. Each name may be a trademark of its owner.
