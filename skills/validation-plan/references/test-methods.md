# Test methods

Every hypothesis to test names one method. Interviews are one option among five, not the default. Choose with the founder: the cheapest test whose result could prove the riskiest claim wrong. If the founder has ruled interviews out (`no_interviews: true`), choose among the other methods and do not mention interviews as missing, better, or a later step.

| `method` | What it can judge | Unit, and the denominator | What misleads |
|---|---|---|---|
| `existing_spending` | A claim about **the market**: people already pay for this job | Listings, orders, products, or tenders in a fixed scope; k of n items looked at, or a total from at least m sellers among the n items looked at | Reviews are not sales; self-reported revenue is not verified; different jobs counted as one (see `discover-idea`, `references/search-guide.md`) |
| `search_volume` | A claim about **the market**: people look for this | Search terms listed in advance; k of n terms at or above x searches a month | Terms with several meanings; students and job seekers; a search is interest, not payment; if the numbers sit behind a sign-in, the founder reads them out |
| `landing_page` | A claim about **this product**: strangers act when they see the offer and its price | Visitors from a named source; k sign-ups or orders of n visitors | Friends, own visits, and bots; clicks without a price; mixing traffic sources |
| `sale_or_pilot` | A claim about **this product**: customers pay, or use it and come back | Orders, offers made, or pilots; k paid of n offers or views | Orders from acquaintances; a discount that hides the real price; no orders because nobody saw the offer |
| `interviews` | The problem, past behavior, current spending, and the approval path | Eligible people, by role | Opinions and intentions; friendly interviewees (see `interview-guide.md`) |

Another real test (observation, a recruiting pilot, a choice experiment) is allowed as `other`, with its unit named.

## Market claims and product claims
- `existing_spending` and `search_volume` use public data (`[Public source]`). They can support or refute only a claim about the market. Write such a hypothesis as one ("small shops already pay for X"), and write the judgment with its scope: `Supported (market claim, public data)`. They are never evidence that anyone wants the founder's product.
- Sign-ups, orders, payments, and use by real customers are `[Customer evidence]`: a sign-up shows interest, a payment shows willingness to pay.
- What a discovery search already showed is a finding, not a judged hypothesis. To judge a market claim, set the criteria first and count items not looked at before (another source, period, or part of the scope).

## Setting up the card
Use the experiment card in `experiment-patterns.md` with these fitted to the unit:
- **Who or what counts, and what is taken out**: e.g. visitors from one ad; not the founder's own visits, acquaintances, test orders, or orders refunded by a named date; listings for the same job, by the definition on the card.
- **Support and refutation criteria** with the denominator, an inconclusive band between them, and the smallest sample that can be judged. For a page or a listing, that includes enough visitors or views: with too few, zero orders means "not seen", which is Inconclusive.
- **Stop rule**: the target sample or the end date, whichever comes first. Later results are not counted.
- **Unclear cases**: how an item is counted when the record leaves open whether it meets the condition.
- **Cost, time, and what the founder must do.**

The founder approves the criteria before the first result: for public data, before the first item is opened; for a page, a sale, or a pilot, before it goes live. From that first result on, they are frozen. Keep the target in `tests` in the cycle state (`{id, hypotheses, method, unit, target, minimum, done, result, window}`).

## Before anything goes out
Publishing a page, posting, contacting people, running ads, and taking money each need the founder's explicit yes **every time**. Name the exact act, where it will appear, what it says, and the cost. Approval of the plan or the criteria is not that yes, and neither is silence or an earlier yes for something else. Remind the founder to check the rules where they and their customers are on advertising messages, personal data, and pre-sales; do not present one country's law as general.
- Offer only what can be delivered. Say on the page or in the offer if the product is not ready, when it will be, and how refunds work.
- Collect the least personal data needed, and keep it out of the state, the logs, and the reports: use IDs (`O1`, `V1`) and counts.

## Judging the result
Record what happened in `discovery-cycle/05-test-log.md`: date, source, what was counted, the count, the denominator, what was excluded and why. Judge it in `interview-analysis` ("Tests other than interviews").
- Judge only what the test measured. No orders under these conditions is "did not sell here, at this price, to these visitors", not "no demand".
- An intention ("I would buy") is not an order, in any method.
