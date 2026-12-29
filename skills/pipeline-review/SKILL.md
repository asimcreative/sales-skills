---
name: pipeline-review
description: "Reviews a sales pipeline export deal by deal against stage exit criteria, flags stale, inflated or wrongly staged deals, works out pipeline coverage against the gap to target using the team's own win rate, and produces a forecast split into commit, best case and pipeline plus this week's actions. Use when someone says \"review my pipeline\", \"pipeline hygiene\", \"sales forecast\", \"pipeline coverage ratio\", \"is my pipeline enough to hit quota\", \"clean up my CRM deals\", or pastes a list of open opportunities."
license: MIT
---

# Sales Pipeline Review, Coverage and Forecast

A pipeline is only useful if each deal is in the stage it has really reached, with a close date the buyer would recognise. Most pipelines are too optimistic: deals sit in late stages with no activity, close dates roll forward every month, and amounts are list price on deals that will be discounted. This skill reviews the list honestly and says what to do this week.

## Get the data

Ask the user for an export with at least: deal name, company, amount, stage, close date, date created, date of last activity, next step, and owner. A CSV or a pasted table is fine. Also ask for:

- The stage definitions their team uses, ideally with exit criteria. If there are none, propose a simple set (below) and let them adjust it.
- The target for the period and what has already closed.
- Their usual sales cycle length and, if known, their historical win rate by stage. Do not assume a win rate; if they have none, use the review to start measuring one.

Treat the export as confidential business data. Do not share it anywhere.

## Stage exit criteria

A deal moves stage when a buyer action happens, not when the seller feels good. A sample set:

```text
1 Qualified      problem confirmed, buyer agreed to explore
2 Discovery done pain, impact, decision process and people known
3 Solution fit   demo or trial done, buyer confirms it solves the problem
4 Proposal       proposal reviewed with the buyer, economic buyer engaged
5 Commit         verbal yes, terms agreed in principle, paperwork steps dated
```

For each deal, check the evidence for the stage it is in. If the evidence is missing, the deal moves back.

## Deal-by-deal checks

Flag each deal that has one of these:

- **Stale:** no two-way activity for longer than about a third of the usual sales cycle. Ask the user what threshold fits.
- **Close date in the past** or pushed more than once.
- **No next step,** or a next step with no date.
- **Stage too high** for the evidence (proposal stage with no economic buyer contact).
- **Amount not real:** list price where a discount is likely, or an amount the buyer has never seen.
- **Created long ago** with little movement. Old deals rarely close.
- **Single-threaded** large deals: one contact only.

For each flag write one action: get a dated next step, move stage back, change close date with a reason, lower amount, or close as lost. Closing dead deals is healthy; it shows the real gap early.

## Coverage and forecast

```text
gap               = target - closed_so_far
open_pipeline     = sum of amounts of open deals closing in the period
coverage          = open_pipeline / gap
```

Compute coverage after cleaning, not before. There is no universal right ratio. Needed coverage is roughly 1 / win rate, where the win rate is measured by value (won amount divided by the amount of deals that reached a decision) for deals at similar stages over recent periods. A win rate counted by number of deals can mislead if large deals win less often. If the user has no history, say the coverage target is a guess and start tracking the rate now.

Split the forecast into:

- **Commit:** the seller would bet on it. Stage 5, paperwork dated, no open blockers.
- **Best case:** could close this period if named things go right. Say what.
- **Pipeline:** everything else, not counted.

Do not add best case to commit as if it were certain. Report them separately and let the manager decide what to call.

Worked example with hypothetical numbers: target 100,000, closed 30,000, so the gap is 70,000. Open deals closing this period total 180,000 before cleaning. After moving two stale deals out (40,000) and lowering one amount by 10,000, pipeline is 130,000 and coverage is 130,000 / 70,000 = about 1.9. If the team's win rate on these stages is around 40%, they would need about 2.5 times coverage, so roughly 45,000 more qualified pipeline or a higher win rate on what is there.

## Output

```text
Summary: target, closed, gap, coverage before and after cleaning
Forecast: commit / best case / pipeline with amounts and the deals in each
Flags: table of deal, issue, action, by when
Top 5 actions this week
Pipeline to create: amount and by when, if coverage is short
```

The agent proposes changes only. It does not edit, close or move any deal in the CRM. If the user wants updates made, show the exact list of changes and wait for a clear yes for that list.
