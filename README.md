# Sales Skills: 18 agent skills for b2b sellers who want sharper discovery calls, honest deal qualification, focused demos, calm objection handling and follow-up emails that get a reply

**Sales Skills is a free, open-source collection of 18 agent skills for B2B sales: prospect research, cold email, discovery call questions, BANT and MEDDICC deal qualification, product demos, objection handling, sales proposals, price negotiation, pipeline reviews and follow-up emails. Each skill is a SKILL.md file that teaches an AI agent the order of work, the traps and the checks for one real sales task. They use the open Agent Skills format, so they work in Claude Code, Codex, Cursor and other agents.**

[![CI](https://github.com/asimcreative/sales-skills/actions/workflows/ci.yml/badge.svg)](https://github.com/asimcreative/sales-skills/actions/workflows/ci.yml) [![Skills: 18](https://img.shields.io/badge/skills-18-0c6b4e.svg)](#all-18-skills) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**[Browse and search the skills on the website](https://asimcreative.github.io/sales-skills/)**

If these skills save you time, a ⭐ star on GitHub helps other people find them.

## Install

Choose skills from a list, for any supported agent (needs Node.js 22 or newer):

```bash
npx skills add asimcreative/sales-skills
```

Install one skill by name:

```bash
npx skills add asimcreative/sales-skills --skill discovery-call-plan
```

In Claude Code, add the marketplace once, then install the plugin:

```text
/plugin marketplace add asimcreative/sales-skills
/plugin install sales-skills@sales-skills
```

To install by hand, copy a folder from `skills/` into your agent's skills folder, for example `.claude/skills/`.

## All 18 skills

| Skill | What it does |
| --- | --- |
| [business-case-builder](skills/business-case-builder/SKILL.md) | Builds a sales business case and ROI calculation for a B2B purchase from the buyer's own numbers: cost of the current problem, expected gain, full cost of the change, payback period and cost of delay, with every assumption labelled and a low, middle and high case. |
| [buying-committee-map](skills/buying-committee-map/SKILL.md) | Builds a stakeholder map for a B2B deal: who is on the buying committee, each person's role (economic buyer, champion, users, IT, procurement, legal, blocker), their stance, how much access the seller has, and a plan to reach the gaps through the champion. |
| [cold-outreach-sequence](skills/cold-outreach-sequence/SKILL.md) | Writes a short, lawful cold email and outreach sequence (email, call and professional network messages) for a named business contact, with a real reason to write, one small ask, an opt-out, sensible spacing and sending checks. |
| [competitive-deal-positioning](skills/competitive-deal-positioning/SKILL.md) | Plans how to win a competitive B2B deal when the buyer is also looking at a rival product, an in-house build or doing nothing: ranks what the buyer values, compares the options honestly, picks the differences that matter, and writes fair questions and a battlecard without attacking the rival. |
| [deal-qualification-scorecard](skills/deal-qualification-scorecard/SKILL.md) | Qualifies a sales opportunity with BANT, MEDDIC, MEDDICC or MEDDPICC: marks each element confirmed, assumed or unknown with who said it and when, finds the weakest point, and turns the gaps into next questions and a go, fix or drop call. |
| [discovery-call-plan](skills/discovery-call-plan/SKILL.md) | Plans a sales discovery call with a prospect: a short agenda, five to eight tailored discovery questions that run from the trigger and current state to the cost of the problem and the decision process, the facts that must leave the call, and a dated next step. |
| [meeting-follow-up-email](skills/meeting-follow-up-email/SKILL.md) | Turns notes or a transcript from a sales meeting into a short follow-up email that recaps what the buyer said in their words, confirms the next step with a date and owners, lists open items, and can be forwarded by the champion. |
| [mutual-action-plan](skills/mutual-action-plan/SKILL.md) | Builds a mutual action plan (close plan or mutual success plan) with the buyer: every step from today to go-live, worked back from the buyer's own deadline, with an owner on each side, dates, and the security review, legal, procurement and purchase order steps that usually get forgotten. |
| [objection-handling](skills/objection-handling/SKILL.md) | Helps a seller handle a sales objection (too expensive, not now, we already use someone, send me information, I need to think about it, I need to ask my boss, it might not work for us) by finding the real concern, answering with evidence the buyer can check, and agreeing what happens next, without pressure tactics. |
| [pilot-success-plan](skills/pilot-success-plan/SKILL.md) | Sets up a free trial, paid pilot or proof of concept (POC) so it ends in a buying decision: success criteria agreed with the buyer, a baseline for each, a fixed end date, named users, data and security steps, weekly check-ins, and what happens on pass or fail. |
| [pipeline-review](skills/pipeline-review/SKILL.md) | Reviews a sales pipeline export deal by deal against stage exit criteria, flags stale, inflated or wrongly staged deals, works out pipeline coverage against the gap to target using the team's own win rate, and produces a forecast split into commit, best case and pipeline plus this week's actions. |
| [pricing-negotiation-prep](skills/pricing-negotiation-prep/SKILL.md) | Prepares a seller for a sales price or contract negotiation: target, opening and walk-away positions, the cost of a discount over the full term, a list of things to trade, what to ask for in return for each concession, calm answers to procurement tactics, and the internal approvals needed. |
| [prospect-account-research](skills/prospect-account-research/SKILL.md) | Researches a target company and contact before cold outreach or a first sales meeting, using public business sources only, and turns the findings into a one-page pre-call brief with dated signals, likely problems, a reason to talk now and two or three openers. |
| [sales-call-review](skills/sales-call-review/SKILL.md) | Reviews a sales call transcript and gives specific coaching tied to quotes and timestamps: talk-to-listen balance, question quality, follow-up depth, how objections and next steps were handled, missed buying signals, and the two or three things to change on the next call. |
| [sales-demo-script](skills/sales-demo-script/SKILL.md) | Plans a tailored product demo around the buyer's own problems: confirms goals at the start, shows the result before the clicks, covers only the two or three workflows that matter to the people in the room, checks after each one, leaves time for questions, and ends with a dated next step. |
| [sales-proposal-writer](skills/sales-proposal-writer/SKILL.md) | Writes a short sales proposal that restates the buyer's problem in their words and sets out the recommended solution, scope and exclusions, timeline, two or three price options, assumptions and terms, ending with a clear way to accept. |
| [stalled-deal-revival](skills/stalled-deal-revival/SKILL.md) | Diagnoses why an active deal has gone quiet (no reply, meetings cancelled, dates slipping) and plans a respectful way to restart it or close it out: the likely cause, three or four follow-up messages that each give a reason to reply, and a final close-the-file email. |
| [win-loss-review](skills/win-loss-review/SKILL.md) | Runs a win-loss analysis on closed deals: compares the seller's view with the buyer's, plans short interviews with buyers who chose or rejected the seller, writes neutral questions, codes the reasons, and separates real patterns from one-off stories so the team changes the right things. |

## Good skills to try first

| Your problem | Skill |
| --- | --- |
| I have a discovery call tomorrow and don't know what to ask. | [discovery-call-plan](skills/discovery-call-plan/SKILL.md) |
| Is this deal real, or am I just hoping? | [deal-qualification-scorecard](skills/deal-qualification-scorecard/SKILL.md) |
| The prospect says we're too expensive. What do I say? | [objection-handling](skills/objection-handling/SKILL.md) |
| I need a cold email that doesn't sound like spam. | [cold-outreach-sequence](skills/cold-outreach-sequence/SKILL.md) |
| The buyer ghosted me after I sent the proposal. | [stalled-deal-revival](skills/stalled-deal-revival/SKILL.md) |
| Procurement wants 20% off before they sign. | [pricing-negotiation-prep](skills/pricing-negotiation-prep/SKILL.md) |

## Who it is for

For account executives, founders who sell, freelancers and agencies pitching clients, and new sellers learning the job. You get skills that plan a discovery call, score a deal on evidence rather than hope, build a business case from the buyer's own numbers, run a demo around the buyer's problems, answer objections without pressure, write proposals and recap emails, prepare for a price negotiation, and review pipelines and lost deals honestly. The agent drafts and checks; it never sends messages, contacts buyers or changes CRM records without your OK.

## How a skill works

1. The agent sees only the name and description of each installed skill.
2. When your request matches a description, the agent loads the full instructions.
3. The agent follows the steps, checks the result, and tells you what it did and what it could not check.

You can also name a skill yourself: "Use the discovery-call-plan skill."

## What is in each skill

- **A clear trigger:** the situations and the words people use when they need it.
- **The order of work:** what to find out first and what to do next.
- **Known traps:** the mistakes that cause real problems.
- **Proof:** how to check that the result is right.
- **Limits:** what needs your decision or approval, and what the agent must not guess.

## Quality checks

`npm test` runs on every change. It checks the format of every skill, every relative link, the syntax of code samples, filler wording and promises that cannot be kept, and how much text any two skills share. It cannot prove that advice fits your situation, so review what your agent does.

## FAQ

### What questions should I ask on a discovery call?

Ask why they are looking now, how the work is done today, where it breaks with a recent example, what that costs, what they tried before, who else decides, and what date matters. Five to eight good questions with follow-ups beat a long list read in order.

### What is the difference between BANT and MEDDICC?

BANT checks Budget, Authority, Need and Timeline and suits smaller, faster deals. MEDDICC checks Metrics, Economic buyer, Decision criteria, Decision process, Identify pain, Champion and Competition, and suits larger deals with several people involved; MEDDPICC adds the Paper process.

### How do I handle a price objection in sales?

First find out what the price is being compared with: a rival quote, the available budget, or the value the buyer expects. Then answer that specific concern with the buyer's own numbers or a different scope, and trade any concession for something in return rather than discounting straight away.

### How many times should I follow up with a prospect who does not reply?

A few useful touches over two to four weeks, each with a real reason to reply, then a polite message saying you will stop. Always honour a request to stop at once, and check the outreach rules in the buyer's country.

### What is a good sales pipeline coverage ratio?

There is no single right ratio. Coverage is open pipeline closing in the period divided by the target still to close, and the coverage you need is roughly 1 divided by your own win rate by value, so a team that wins 25% of its pipeline value needs about 4 times coverage.

### Is cold email legal?

It depends on where you and the recipient are and how you got the address. Some countries allow business email with an opt-out and accurate sender details, while others need prior consent, so check the official regulator's guidance and your company's policy before sending.

### What are agent skills?

An agent skill is a folder with a SKILL.md file: a short description that says when it applies, and instructions for doing one kind of task well. The agent reads the full instructions only when your request matches the description.

### Which tools can use these skills?

Any agent that supports the open Agent Skills format, including Claude Code, Codex, Cursor and GitHub Copilot. The files are plain Markdown, so you can also paste one into any chat assistant.

### Are these skills free for commercial work?

Yes. The MIT license covers personal, client and commercial use.

### Can I suggest or fix a skill?

Yes. Open an issue or a pull request at https://github.com/asimcreative/sales-skills. Corrections with a source are the most welcome.

## See also

- [web-dev-skills](https://github.com/asimcreative/web-dev-skills): 410 agent skills for web developers
- [More open-source projects by the author](https://github.com/asimcreative)

If a skill saved you time, a star helps other people find it.

## License and author

[MIT](LICENSE). Made by [Muhammad Asim Saleem](https://www.asimsaleem.dev), a full-stack developer from Karachi, Pakistan.
