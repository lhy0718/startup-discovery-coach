# Experiment design patterns

## Experiment card (write before the experiment)

```
Hypothesis ID:
Hypothesis:            [Customer segment] faces [problem] in [situation] and spends [cost] on [alternative].
Method:                (existing_spending / search_volume / landing_page / sale_or_pilot / interviews / other; see `test-methods.md`)
What is judged:        a claim about the market (public data) / a claim about this product (customers' own actions) / the problem and past behavior (interviews)
Target and sample:     (who or what, how many, through which channel; for interviews, separate by role; the N below is taken from the sample target set first)
Stop rule:             (target reached, or end date YYYY-MM-DD, whichever comes first; the smallest sample that can be judged)
Core market hypothesis: yes / no   (at most one per plan; `core: true` in the cycle state)
Metric:                (something countable as behavior, not statements)
Eligible:              (who is in the denominator: inside the segment and meeting the condition, e.g. did the task themselves in the period counted; for decision-makers, whether people who draft or pick without approval authority count; for a segment defined by headcount, whether the count includes the owner)
Support criterion (pre-set):     Supported if at least k of n eligible people (x%) do [action]. (For another unit, "k of n" visitors, orders, listings, or terms.)
Refutation criterion (pre-set):  Refuted if m of n eligible (y%) or fewer. In between is inconclusive → rerun or add to the sample.
Minimum eligible:      (below this many eligible people, the result is Inconclusive; if fewer are eligible than n but at least this many, apply the same ratios to the eligible count, rounding the support threshold up and the refutation threshold down)
Applies to / does not apply to:  (if the criterion is relative to an event such as "before writing code": how people the event has not happened to are counted — out of the denominator, or counted separately)
Unclear cases (pre-set):  (how a person is counted when the notes leave genuinely open whether they meet the condition, i.e. vague, conflicting, or missing on the deciding point, not merely silent about the condition's wording or period: count as not meeting it / leave out of the denominator / count as meeting it only if the note shows X. Fixed with the criteria; never changed after results. If left empty, such people are left out of the denominator and listed separately)
Screening and splitting questions: (guide question numbers that decide eligibility, and that ask about any distinction the judgment depends on)
Evidence rung targeted: (market data only / past-behavior statement / observation and work artifacts / time investment / actual use / payment)
Needs the founder's yes each time: (publishing, posting, contacting, ads, taking money: list each act)
Cost, duration, owner:
Date written:
```

- The criteria are a commitment the founder makes in advance. They are not official figures from any textbook or program.
- The unclear-cases rule is part of the criteria: it is approved with them and frozen with them.
- When the founder approves the card, remove only the proposal marker; keep the criterion text exactly as written. A reworded criterion is a new proposal to approve again before results.
- Do not change the criteria after seeing the results. If you decide a criterion was wrong, judge this result by the existing criterion and write the new criterion on the next experiment's card. If the founder asks for the change, answer in the fixed order from `discovery-cycle` ("Answering a request to change criteria"): decline, explain why, propose a new hypothesis ID, and restate the original judgment.
- Leave an inconclusive band between support and refutation. The only exception is a support threshold of 1 ("1 or more supports, 0 refutes"); write "no inconclusive band" on such a card.
- If a guide question number cited on the card changes when the guide is checked or reordered, update the number on the card. That is a guide edit, not a change to the criteria.
- Writing the criterion with both the target and the action, as in "at least X% of [clearly defined target] do [specific action]", keeps the judgment from wavering (see Alberto Savoia's public pretotyping material).

## Learning record (right after an experiment or interview)

```
Hypothesis ID:
What we believed:
What we observed:      (with a denominator; separate verbatim statements from behavior)
What we learned:       (interpretation; in a separate field from the observation)
Judgment:              Supported / Refuted / Inconclusive (by the pre-set criterion on the experiment card)
Next action:           (next experiment, new hypothesis, canvas change)
```

Pooling several records into per-hypothesis judgments is handled by the `interview-analysis` skill, and summarizing a cycle by the `learning-report` skill.

## Stages
- Pretotype: is it worth building? Cheaply measures real response and demand before a finished product.
- Prototype: checks technical implementation and usability.
- MVP: the minimum functionality that solves one customer job end to end, measuring actual value delivery and behavior. Compare time, errors, cost, and repeat use before and after on the same basis. Do not mix technical benchmarks with customer outcomes.

## Pretotype techniques
| Technique | What it checks | Caution |
|---|---|---|
| Clickable mockup | Understanding of the flow, interest | Clicks are weak evidence |
| Landing page, with the price shown | Interest, sign-ups, orders at that price | Measure each traffic source separately; without a price it shows interest only |
| Manual delivery | Value delivery, repeat requests | Scalability is a separate hypothesis |
| Faked automation with a person handling it behind the scenes | The value of the automated experience | Disclose when needed that a person handles it. Do not mislead |
| Reservation, conditional purchase, pre-payment | Willingness to pay | State what you can actually deliver and the refund terms. No false selling |
| Pilot contract | Organizational willingness to adopt | Agree on success criteria before the contract |

## Price and revenue validation
- First, confirm what they currently spend (tools, outsourcing, and labor they already pay for), from public listings and prices or from interviews, and, for organizations, the approval path.
- Then strengthen the evidence from a paid offer → a contract or actual payment. Wished-for price answers are weak evidence.
- Test the revenue model (subscription, per seat, usage-based, license, transaction fee) separately from the price figure.
- Include cost per customer (APIs and LLMs, infrastructure, storage, support) and look at contribution margin, customer acquisition cost, and retention. Do not stretch customer lifetime value out from early data.

## References (principles only; no text copied)
- Strategyzer, Test Card: https://www.strategyzer.com/library/validate-your-ideas-with-the-test-card
- Strategyzer, Learning Card: https://www.strategyzer.com/library/capture-customer-insights-and-actions-with-the-learning-card
- Alberto Savoia, Pretotyping: https://www.pretotyping.org/
- Steve Blank, Customer Development posts: https://steveblank.com/category/customer-development/
