---
name: deal-qualification-scorecard
description: "Qualifies a sales opportunity with BANT, MEDDIC, MEDDICC or MEDDPICC: marks each element confirmed, assumed or unknown with who said it and when, finds the weakest point, and turns the gaps into next questions and a go, fix or drop call. Use when someone asks \"is this deal qualified\", \"MEDDICC this opportunity\", \"BANT check\", \"sales qualification framework\", \"should I keep chasing this lead\", \"qualify my pipeline\", or pastes call notes and wants to know how real a deal is."
license: MIT
---

# Deal Qualification Scorecard (BANT and MEDDICC)

Qualification is deciding where to spend limited selling time. A seller who qualifies well loses fewer deals late, because they find the problems early or walk away. This skill takes what is known about one opportunity, scores it element by element with evidence, and says what to find out next.

## Pick the framework

Use the framework the user's team already uses. If they have none, offer two and let them choose:

- **BANT**: Budget, Authority, Need, Timeline. Quick, suits smaller and faster deals.
- **MEDDICC**: Metrics, Economic buyer, Decision criteria, Decision process, Identify pain, Champion, Competition. Suits larger deals with several people involved. MEDDIC is the older form without Competition. Some teams add Paper process (contracts, legal, procurement steps) and call it MEDDPICC.

Do not mix them in one score. A framework is a checklist of what must be true, not a script to read to the buyer.

## Evidence rules

Each element gets one of three states:

- **Confirmed**: the buyer said or showed it, and the seller can point to when. "CFO said on 3 March the budget is approved for this year."
- **Assumed**: the seller believes it but has no direct evidence. "They're a big company so they must have budget."
- **Unknown**: not discussed.

Most deals look better than they are because assumptions are counted as facts. Be strict. If the user cannot say who said it and when, it is assumed.

## Scoring BANT

| Element | Confirmed looks like | Common false positive |
| --- | --- | --- |
| Budget | Money is set aside or the buyer named a source and a range | "Price isn't an issue" said early in a call |
| Authority | You know who signs and how they will decide, and have met them or have a meeting booked | The keen user says they "can make the call" |
| Need | A specific problem with a cost the buyer stated | General interest, "always looking to improve" |
| Timeline | A date tied to an event (contract end, launch, audit) | "Hopefully this quarter" |

## Scoring MEDDICC

| Element | Question to answer with evidence |
| --- | --- |
| Metrics | What measurable result does the buyer expect, in their numbers? |
| Economic buyer | Who can say yes to the money, and have we spoken with them? |
| Decision criteria | What will they judge options on, technical and commercial? Who wrote those criteria? |
| Decision process | What steps, people and dates sit between now and a signed order? |
| Identify pain | What problem, with what cost, is serious enough to act on? |
| Champion | Who inside wants this, has influence, and is selling it when the seller is not in the room? Have they acted on that, for example by arranging a meeting? |
| Competition | What else are they considering, including building it themselves or doing nothing? |

A champion is tested by actions, not friendliness. Someone who likes the product but will not introduce the seller to the economic buyer is a coach at best.

## Process

1. Gather notes: call summaries, emails, CRM fields. Ask the user for anything missing rather than inventing it.
2. Fill the table, one row per element, with state and evidence.
3. Find the weakest critical element. For most deals, an unknown economic buyer or no stated pain is more serious than a fuzzy timeline.
4. Write the next two or three questions that would move an unknown to confirmed, and who to ask.
5. Decide: **Go** (most elements confirmed, gaps have a plan), **Fix** (worth pursuing if named gaps close by a date), or **Drop** (no pain, no access to the buyer, or no reason to act). Recommend, and let the user decide.

## Traps

- Scoring by gut, then finding evidence to fit.
- Counting "doing nothing" as no competition. Status quo is the most common rival.
- Treating a long, friendly call as qualification.
- Keeping a deal open because the pipeline looks thin without it. That makes the forecast wrong and hides the real gap.
- Asking all the framework questions at once on a call. Spread them across the conversation and phrase them naturally.

## Output

```text
Deal: <company, product, rough value, stage>
Framework: <BANT or MEDDICC>
| Element | State | Evidence (who, when) |
Weakest point: <element and why it matters>
Next questions: <2-3, with who to ask>
Recommendation: Go / Fix by <date> / Drop, with one sentence of reasoning
```

If the user asks to update the CRM with the score, show the exact field changes and wait for their OK before writing anything.
