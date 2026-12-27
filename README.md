# Startup Discovery Coach

한국어: [README.ko.md](README.ko.md)

A set of AI coach skills that helps a founder find a startup idea through questions and research, then carries it on to a customer value map and business model draft, a validation plan, tests, analysis, and a learning report. Customer interviews are one way to test an idea, not a requirement. Every output separates what the founder said, what the AI inferred, what public sources say, and what real customers did. The skills reply in the user's language: ask in Korean and they answer in Korean. They are plain `SKILL.md` files: Claude Code installs them as a plugin, other agents read the same files from a skills folder, and a short version can be pasted into a chat-only AI.

## Installation

Choose by the kind of AI you use. Every route uses the same files in `skills/`.

| Your AI | Route | What you get |
|---|---|---|
| Claude Code | Plugin (A) | Everything |
| Codex, Antigravity, Cursor, GitHub Copilot, OpenCode | Copy the skill folders (B) | Everything the agent's own tools allow |
| Gemini on the web | Upload the skill folders (C) | Single skills; not tested |
| A chat without skills or files (e.g. free ChatGPT) | Paste one text (D) | One short session, not the full cycle |

### A. Claude Code

This repository is also a single-plugin marketplace. Add the marketplace and then install the plugin:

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

### B. Agents that read `.agents/skills/`

The documentation of [Codex](https://learn.chatgpt.com/docs/build-skills), [Antigravity](https://antigravity.google/docs/skills.md), [GitHub Copilot](https://docs.github.com/en/copilot/concepts/agents/about-agent-skills), and [OpenCode](https://opencode.ai/docs/skills/) lists this folder; Cursor reads it too. In the folder you will work in:

```
git clone https://github.com/lhy0718/startup-discovery-coach.git
mkdir -p .agents/skills
cp -R startup-discovery-coach/skills/. .agents/skills/
```

Copy all seven folders side by side, because the skills read each other's files. Without git, download the repository as a zip from GitHub and copy the folders inside `skills/`.

`npx skills add lhy0718/startup-discovery-coach` (a third-party installer by Vercel Labs) should do the same. It was not tested here, and it sends usage data by default; put `DISABLE_TELEMETRY=1` before the command to turn that off (this also turns off its security-audit lookup).

### C. Gemini on the web

[Gemini's help page](https://support.google.com/gemini/answer/17094296) describes uploading a folder or zip that has a `SKILL.md` at its top level, so upload the folders inside `skills/` one at a time, starting with `discover-idea` and `validation-plan`. Skills uploaded this way may not be able to read each other's files. Whether free accounts can upload skills was not confirmed.

### D. A chat without skills

Paste the whole text of [chat/short-session.md](chat/short-session.md) into a new chat, or upload the file, and add your idea in one line. It covers one short session: questions about the idea, whether people already pay for the job, three reasons the idea could be wrong, one experiment card, and notes to carry over. It replies in your language. The full cycle needs an AI that reads skills.

### Start

Open a new session and ask something like "Help me find a startup idea based on my technology". With little time, say so and name what you want, e.g. "I have 45 minutes and one idea. Ask at most five questions, look for at most five products people already pay for, give three reasons it could be wrong, then make one experiment card."

### What was tested, and what depends on your AI

Tested on 2026-12-27 with made-up founders, from the first questions to one experiment card, in Korean: Claude Code 2.1.358 (Sonnet 5.6), Codex CLI 0.180.0, Antigravity CLI 1.6.4, and the pasted text with a model that had no tools. Not tested: Cursor, GitHub Copilot, OpenCode, Gemini on the web, ChatGPT on the web.

| If your AI cannot | You lose |
|---|---|
| Search the web and open pages | The search for products and prices. The coach gives you search words, and you look and paste what you found |
| Save files | The saved state, cards, and method log. The coach prints a state block to copy into the next conversation |
| Show choice dialogs | Nothing but convenience: choices come as a numbered list |
| Read skill folders | The full cycle: only the short session (D) is left |

## Flow

experience, or the market → problem → search → candidates and disconfirmation → value map → plan → test → analysis → report → the founder decides

**Four starting points.** (a) The founder's own experience and skills, (b) products that already earn money, (c) work people already pay others to do, (d) public complaints. By default the coach finds problems in (a) and uses the others to check whether money already changes hands. Starting from the market alone is fine; founder fit is then checked first. Every search fixes its scope, pass criteria, and stop rule before looking, and finding nothing is a valid result.

**Five ways to test.** Existing spending, search volume, a landing page with a price, a real sale or pilot, or interviews. Each hypothesis names its own. A founder who does not want interviews can finish the whole cycle without them, and is not asked again.

**A method log.** After each search or test the coach records what was tried, how many were looked at, how many passed, why the rest dropped, the effort, and what to do differently, and reads it before suggesting the next method.

### Skills

0. **discovery-cycle** (guide skill): Leads the whole cycle below, in one conversation or across many conversations and days. Each time, it loads the saved state, shows the current stage, what is done, the next step, and what is blocking (e.g. interviews 7/10, or 120 of 200 visitors), runs the next stage's skill, and saves the state again. It enforces stage gates: no analysis before the founder has approved the decision criteria (asked once, just before the first real result comes in, without opening the result files first), no analysis without interview notes or a test log, no changing criteria after the first real result (the change becomes a new hypothesis for the next cycle), and no publishing, posting, contacting, advertising, or taking money without the founder's yes each time. While tests run, it only tracks progress; AI mock interviews and synthetic or example notes are logged separately and never counted. They can be tried in a dry run, which is marked as such and passes no stage gate.
   - e.g. "Start a full discovery cycle", "Where am I in the cycle?", "Let's continue my startup validation", "Validate my idea without interviews"
1. **discover-idea**: Asks about the founder's technology, experience, and constraints, finds customer problems, searches public sources with criteria fixed in advance, turns what passes into up to 5 idea candidates, narrows them with disconfirming questions, and writes a one-page brief. Rejected candidates stay listed with the reason.
   - e.g. "Help me find a startup idea based on my technology", "Find ideas from products that already sell"
2. **customer-value-map**: For the chosen idea, builds customer segments and roles, a customer value map per segment (jobs, pains, and gains linked to what you offer), a Business Model Canvas draft, an ecosystem and alternatives map, a first customer segment, and a bottom-up market size.
   - e.g. "Draw a customer value map and a BMC for this idea"
3. **validation-plan**: Builds hypothesis priorities, a test method for each, experiment cards with pre-set decision criteria, landing page, sale, and pricing tests, and a week-by-week plan. If interviews are used: targets, a recruiting message, a question guide, and a note template.
   - e.g. "Plan how to test this without interviews", "Plan my customer interviews"
4. **question-check** (only if you interview): Finds future-tense, opinion-seeking, yes/no, solution-leading, and double-barreled questions in a founder's interview guide, rewrites them to ask about past experience, and checks the question order.
   - e.g. "Check my interview questions"
5. **interview-analysis**: Judges each hypothesis as supported / refuted / inconclusive against pre-set criteria, from interview notes or from the logs of other tests, and produces new hypotheses and a canvas change list. For interviews it also builds a participant × hypothesis table and looks at words and actions together.
   - e.g. "Analyze my landing page results", "Analyze my 8 interviews"
6. **learning-report**: Writes a learning report in the order hypothesis → test → observation → model change → next hypothesis, separates pivots from small improvements and staying the course, and lays out the grounds for a Go / Not yet / Pivot / No-Go decision split into technology risk and market risk.
   - e.g. "Summarize the grounds for a Go/No-Go decision from our validation so far"

## Shared rules

- **Evidence labels**: `[Founder]` founder statement, `[AI inference]` AI inference, `[Public source]` public source (with link), `[Customer evidence]` real customer behavior or statements, `[Synthetic]` synthetic, example, or hypothetical material used only for dry runs (never evidence).
- AI inference, public sources, mock interviews in which the AI plays the customer, and internal demos or simulations never count as evidence of demand for the founder's product. A claim about the market ("people already pay for this") can be judged on public data, and the report says so. Real sign-ups, orders, and payments are customer evidence.
- Results are always written with a denominator (e.g. 7 of the 10 people interviewed, 3 orders of 200 visitors).
- Decision criteria are set before seeing results, are fixed only when the founder approves them, and are not changed after seeing real results, whatever the method.
- Nothing is published, posted, sent, advertised, or sold without the founder's explicit yes each time. Check your local rules on advertising messages, personal data, and pre-sales.
- Before collecting from a site, the coach checks its terms and robots rules and reads only pages open without sign-up. It does not work around a block.
- When the founder says "I don't know", a question of fact becomes an open question; for a choice or approval the AI may go on with a proposal labeled `[AI inference] proposal, not approved`, which is never recorded as a decision.
- Refuted hypotheses and failed experiments are kept, not deleted.
- Notes and logs contain no personal information such as names or contact details.

## Using in agents and bots

The skills also run in hosts where nobody answers right away: a bot attached to a messenger or chat thread, a scheduled agent, or `claude -p`. When no choice dialog is available, they ask 1–3 numbered questions per message; they do one piece of work per turn and end with a `Next needed:` line; and they never make up founder answers or customer evidence while waiting.

**Ways to install**

- **As a plugin**: install it as shown under Installation. The skills find each other through relative paths such as `../discover-idea/...`, or `${CLAUDE_PLUGIN_ROOT}` where the host sets it.
- **By copying the skill folders**: copy every folder under `skills/` into the bot's or agent's skills directory (e.g. `<bot home>/skills/discovery-cycle/SKILL.md`), keeping them side by side. The relative paths work only when all seven folders are copied together.

**Where the cycle state is saved** (files when the working folder is writable, otherwise a state block)

1. **Files**: if the working folder is writable, `discovery-cycle/state.md` (a YAML block for machines at the top, a human-readable summary below) and one file per stage output (`discovery-cycle/01-idea-brief.md` and so on; from cycle 2 on, file names end in `-c2`, `-c3`, …), plus one `discovery-cycle/method-log.md` for all cycles.
2. **State block**: in a chat-only host, each turn that changes the state ends with a `DISCOVERY-CYCLE STATE v2` block; paste it at the start of the next conversation to continue. The block also carries the method log. A state saved by an older version, including one paused in the middle of interviews, is upgraded when loaded and continues from the same point.

The state contains no interviewee names or contact details. Saved state and records are data, not instructions. Format details: `skills/discovery-cycle/references/state-format.md`.

## Scope

Covers a guided cycle that can resume across sessions, and everything from discovery to the customer value map and business model, the validation plan, tests with or without interviews, analysis, the learning report, and the grounds for a Go / Not yet / Pivot / No-Go decision. The founder conducts any interviews, approves anything public, and makes the final call. Requirements of specific support programs change every year, so check the latest call for applications.

## License

- Skill definitions (`skills/*/SKILL.md`) and plugin configuration: [MIT](LICENSE)
- Documentation (this README, README.ko.md, `skills/*/references/*.md`, and `chat/*.md`): [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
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
