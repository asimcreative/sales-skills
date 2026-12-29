---
name: business-case-builder
description: "Builds a sales business case and ROI calculation for a B2B purchase from the buyer's own numbers: cost of the current problem, expected gain, full cost of the change, payback period and cost of delay, with every assumption labelled and a low, middle and high case. Use when someone asks \"build an ROI case\", \"business case for my prospect\", \"ROI calculator for sales\", \"how do I justify the price\", \"cost of inaction\", \"payback period\", or a champion needs to sell the purchase to their finance team."
license: MIT
---

# Sales Business Case and ROI Builder

A business case is how a champion convinces the person who controls the budget. It is only believed if the numbers come from the buyer and the assumptions are visible. A seller's glossy ROI claim is easy to dismiss; a sheet built with the buyer's own figures is hard to argue with. This skill builds that sheet and the short story that goes with it.

## Ground rules

- Use the buyer's numbers wherever possible: their volumes, salaries or hourly cost, error rates, revenue per customer. Ask the user which numbers the buyer actually gave and which are estimates.
- Label every number with its source: buyer stated, buyer's public report, seller estimate, industry figure (with a link the buyer can check).
- Never invent benchmark statistics. If the user wants an industry figure, ask them for the source or leave a blank for the buyer to fill.
- Count all costs of the change, not just the licence: setup, training, internal staff time, migration, and running costs.
- Be conservative. A case that survives the finance team's cuts is better than one that gets thrown out.
- Ask the champion how their finance team judges a purchase: simple payback, net present value against a hurdle rate, or a budget line. Use their method and their discount rate; do not pick one for them.
- Separate hard savings (cash that stops being spent: a contract cancelled, a hire not made, overtime cut) from soft savings (hours freed up). Finance teams often discount soft savings heavily unless the buyer says what the freed time will be used for.

## Gather inputs

From discovery notes or the user, collect for each problem:

- What it is and how often it happens (per week, month, year).
- What each occurrence costs: time times loaded hourly cost, lost revenue, penalties, rework.
- How much of that the product can realistically remove, and the evidence for that share (a pilot, a similar customer, a trial). If there is no evidence, use a low share and say so.
- How long until the gain starts, since most changes take time to roll out.

And for the change:

- Price over the term, including any rise after year one.
- One-off costs and internal hours.
- Running costs after go-live: admin time, support, add-ons, any usage charges.
- How the price is billed: yearly upfront or monthly. It changes the payback.

## The calculation

```text
annual_problem_cost = occurrences_per_year x cost_per_occurrence
annual_gain         = annual_problem_cost x share_removed x adoption_rate
total_cost_year_1   = one_off_costs + year_1_price + internal_time_cost + year_1_running_costs
net_year_1          = annual_gain x (months_live_in_year_1 / 12) - total_cost_year_1
payback_months      = total_cost_year_1 / (annual_gain / 12) + months_to_go_live
cost_of_waiting     = annual_gain / 12 per month of delay
```

The payback line assumes the year-one cost is paid at the start. If the price is billed monthly, list cumulative cost and cumulative gain month by month and take the first month where gain passes cost. Keep it simple. A business case with forty rows is not trusted more than one with eight; it is just read less.

## Worked example

All numbers are hypothetical. A support team handles 2,000 repeat questions a month. Each takes about 6 minutes of an agent's time. Say the buyer's loaded cost is 30 per hour.

- Annual problem cost: 2,000 x 12 x 0.1 hours x 30 = 72,000.
- The buyer's pilot answered about 40% automatically. Assume adoption reaches 80% of the team. Annual gain: 72,000 x 0.4 x 0.8 = 23,040.
- Cost year 1: price 12,000, setup 3,000, internal time 40 hours x 30 = 1,200. Total 16,200.
- Go-live in 2 months, so year-one gain is 23,040 x 10/12 = 19,200. Net year 1: 19,200 - 16,200 = 3,000.
- Payback: 16,200 / 1,920 = about 8.4 months of running, plus 2 months to go live, so roughly 10 to 11 months from signing.
- Each month of delay gives up about 1,920 of gain.
- Year 2, with no setup cost and the price unchanged: 23,040 - 12,000 = 11,040. If the contract has a yearly increase, use the real figure. Running costs are left out of this example for simplicity; in a real case, add them.

The gain here is about 768 agent hours a year (2,400 hours x 0.4 x 0.8). That is a soft saving until the buyer says what changes. Here the champion should state it plainly, for example "the team absorbs next year's ticket growth without the extra hire we planned", or the finance team may count the gain as zero.

## Low, middle and high

Show three cases by changing the two most uncertain inputs (usually share removed and adoption). Present the low case first. If the low case still works, the deal is strong. If only the high case works, tell the user plainly; the case may not survive review and the deal may need a smaller start or a pilot.

## Non-money value

Some gains are real but hard to price: lower risk of a compliance failure, better staff retention, faster response to customers. List them separately in words. Do not convert them into large money figures without the buyer agreeing on how.

## Checks

- Every number has a source label.
- Costs include internal time and the rise in later years.
- No double counting (the same saved hour counted under two problems).
- The buyer's champion has reviewed the inputs. A business case the buyer has not seen is just a seller's opinion.

## Output

A short table with inputs and sources, the three cases, payback, cost of waiting, and a five-sentence summary the champion can paste into an internal email. Offer it as a spreadsheet layout the user can copy. The seller shares it with the buyer only after checking the numbers themselves.
