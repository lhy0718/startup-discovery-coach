# Customer value map guide

Make one map per customer segment. A map has two parts: **the customer profile** (the jobs the customer is trying to do, the pains they experience, the gains they want) and **the value link table** (which pains and gains each thing we offer reaches).

## 1. Customer profile

### Jobs
The job the customer is trying to get done in a specific situation. Look at it as functional (what has to be finished), social (how they need to appear to others), and emotional (how they want to feel).
Format: "When [situation], they want to [action] to get [outcome]. What gets in the way is [ ]."

### Pains
Bad outcomes, obstacles, and risks that come up while doing the job. Write them so they can be measured or checked.
"It's slow" ✗ → "Month-end settlement takes two days, and an error means redoing it" ✓

### Gains
Outcomes the customer wants, and outcomes they did not expect but would welcome.
"I wish it were easier" ✗ → "Being able to report the settlement result to my manager the same day" ✓

### What to attach to each item
| No. | Type (job/pain/gain) | Content | Importance (high/medium/low) | Frequency | Severity | Evidence label | Validation status |
|---|---|---|---|---|---|---|---|
| P1 | Pain | … | High | Once a week | Rework | [Founder] | Untested |

Importance and frequency are estimates until customer evidence exists. If they are estimates, label them `[AI inference]` or `[Founder]`.

## 2. Value link table

Starting with the highest-priority pains and gains, write the offerings that reach each one.

| Linked to | Offering (product, service, feature) | How it reduces or creates it | How to check | Status |
|---|---|---|---|---|
| P1 | … | Settlement: two days → half a day | Measure time before and after use | Untested |
| G2 | … | … | … | Untested |

- Move features that link to no pain or gain to an "on hold" list.
- If one feature reaches several items, attach it first to the single most important one.

## 3. Levels of fit (different levels of evidence)
1. Problem–solution fit: customers actually experience the pain, and our approach targets that pain (past behavior, observation, sign-ups or orders).
2. Product–market fit: customers actually use it, use it again, and the effect is measured (usage records).
3. Business model fit: customers keep paying, and that money exceeds the costs (payments, renewals, unit economics).

Do not claim the next level with evidence from the previous one.

## 4. First-segment comparison table

Look at each candidate segment from three sides. In each cell, write a one-line justification before any score, and attach a denominator showing how many people, orders, or listings the judgment rests on.

| Segment | Customer side: how big and frequent is the pain | Customer side: do they already spend money or time on this job | Founder side: how many can you reach within the next month, and where | Founder side: can you deliver a useful result with what you have now | What comes next: does winning this segment carry over to the next one | Denominator and evidence label for the grounds |
|---|---|---|---|---|---|---|

- Segments whose current alternative is good enough get filtered out in the pain column. For competitive information, see the alternatives and competition table from step 3.
- For a segment with no customer evidence yet, even if the cells are filled, leave them as `[AI inference]`, `[Founder]`, or `[Public source]` and write "no customer evidence" below the comparison table.
- The founder makes the choice.

## 5. Market size (bottom-up)
- Total market: number of customer units with the defined problem × realistic annual price
- Serviceable market: the part reachable with the current product, region, and channels
- Obtainable market: the part you can actually win within a set period (e.g. 3 years) given your sales and delivery capacity. Calculate it from the conversion rates at each stage — lead → qualified → trial → paid → retained — and your sales capacity.

```
Customer unit: [ ] (source: )
Number of customer units: [ ] (source: )
Annual price: [ ] (assumption, grounds: )
Total = [ ] × [ ] = [ ]
Serviceable conditions: [region/size/channel] → [ ] units → [ ]
Obtainable: [ ] leads per year × conversion [ ]% × retention [ ]% × price = [ ] (source for each assumption)
Sensitivity: range when price ±50% and conversion rate ±50%
```
- Do not use an industry report figure as is for the total market.
- Do not double-count overlapping adjacent markets.
- Do not stretch customer lifetime value out from early data. All numbers are estimates, not customer evidence.
- If an assumption has no grounds (no founder statement and no public source), do not make up a number for it. Leave the formula with that slot empty (e.g. `Annual price: [on hold — no grounds yet]`), put the total on hold, and add the missing assumption to the open questions.

## References
- The Jobs to be Done concept: Clayton Christensen et al., "Know Your Customers' Jobs to Be Done", HBR (2016) https://hbr.org/2016/09/know-your-customers-jobs-to-be-done
- The forces that make customers switch or hold them back (push and pull, habit, anxiety): https://jobstobedone.org/radio/unpacking-the-progress-making-forces-diagram/
- The view that widens alternatives to every way customers do the job today: Steve Blank, "A New Way to Look at Competitors" https://steveblank.com/2013/11/08/a-new-way-to-look-at-competitors/
- Commercial canvas templates cover the same concepts, but this guide reproduces none of them and was rewritten in general terms (see NOTICE).
