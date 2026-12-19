---
title: Writing Technical Proposals and RFCs
summary: Write a technical proposal that compares options fairly and recommends one with honest trade-offs.
date: 2026-12-20
---

## Why this matters

Before a team makes a big change, like a new database or a new deploy process, someone usually writes a proposal. Many teams call it an RFC (Request for Comments) or a design doc. A clear proposal helps people understand the problem, trust your analysis and give useful feedback.

## The core skill

### The structure of a proposal

Most proposals follow the same order, so readers can quickly find what they need.

1. **Problem:** what is wrong today, with numbers if possible.
2. **Context:** the current setup, limits and deadlines.
3. **Options:** two or three possible solutions, including "do nothing".
4. **Recommendation:** the option you choose, and why.
5. **Trade-offs and risks:** what you give up, and what could go wrong.
6. **Open questions:** what you don't know yet.

Here is the start of a short RFC:

```text
RFC: Move background jobs from cron to a job queue
Author: Ana Costa, Status: Draft, Feedback by: January 15

Problem
Our nightly cron jobs failed 6 times in November. Each time, invoices
were sent late, and someone had to rerun the jobs by hand.

Context
All jobs run on one server, with no retries and no alerts. The number
of jobs doubled this year, and we expect it to grow again in Q1.
```

Start with the problem, not the solution. If readers don't agree that there is a problem, they won't care about your solution.

### Describe the options fairly

A good proposal is persuasive, but it is also honest. Describe every option in the same way: what it is, its advantages and its disadvantages. Always include "do nothing", because it shows what happens if the team doesn't act.

```text
Option 1: Keep cron, but add retries and alerts
+ Small change, about 2 days of work.
- Still one server, so still a single point of failure.

Option 2: Use a managed queue (Amazon SQS) with workers
+ Automatic retries, and we can add workers when the load grows.
- About 3 weeks of work, and a new service for the team to learn.

Option 3: Do nothing
+ No cost now.
- Failures will likely increase as the number of jobs grows.
```

Use neutral words when you describe options. Words like *obviously*, *clearly* or *the old, messy system* make readers feel that you are hiding something. Let the facts persuade them.

- Not neutral: *Option 1 is obviously a hack.* (*a hack* = a quick solution that isn't very clean)
- Neutral: *Option 1 is quick, but it doesn't remove the single point of failure.*

### Recommend clearly and name the trade-offs

Say clearly which option you recommend. Then name its cost. Every option has one, and readers trust you more when you say it first.

```text
Recommendation
We recommend Option 2. It removes the single point of failure and
gives us retries without writing our own retry logic.

Trade-offs
The main cost is time: about three weeks of work for two developers.
```

In lesson 16 you learned *The trade-off is that…* In a proposal, you can also write *The main cost is…* or *The downside of this approach is…*

### Hedge your claims

To *hedge* means to make a claim less absolute, so that it matches what you really know. In lesson 7, you softened opinions to sound polite. In a proposal, hedging is about accuracy. Separate what you know from what you expect:

- **Facts:** *The jobs failed 6 times in November.*
- **Estimates:** *We expect this to take about three weeks.*
- **Predictions:** *This should reduce failed jobs significantly.* / *This is likely to increase our AWS bill slightly.*

Show where your numbers come from: *Based on last month's logs…* Don't hedge everything, or readers can't tell what you're sure about. State the facts directly.

## Useful phrases

**Stating the problem**

- **Currently,** all jobs run on a single server.
- **This leads to** late invoices and manual work.

**Describing options**

- **One option is to** add retries to the existing jobs.
- **Another option would be to** move to a managed queue.
- **The main drawback is that** we'd still depend on one server. (*drawback* = disadvantage)

**Recommending**

- **We recommend** Option 2 **because** it solves the root cause.
- **On balance,** Option 2 **is the better fit for** our needs. (*on balance* = after thinking about all the advantages and disadvantages)
- **We considered** Option 1, **but** it only reduces the symptoms.

**Hedging**

- **We expect** this **to take** about three weeks.
- **This should** reduce failures, **but we haven't tested it at scale yet.**

**Open questions and feedback**

- **We haven't decided yet** whether to keep the cron server as a backup.
- **Open question:** which team will be on call for the workers?
- **Please add your comments by** January 15.

## Common mistakes

**"I suggest to use a managed queue."**
After *suggest*, use the *-ing* form or *that* + subject + verb: *"I suggest **using** a managed queue."* or *"I suggest **that we use** a managed queue."*

**"Option 1 is more quicker to build."**
Short adjectives take *-er* without *more*: *"Option 1 is **quicker** to build."*

**"This will definitely fix all our performance problems."**
Correct grammar, but it promises too much. Hedge it to match the evidence: *"This **should fix most of** our performance problems."*

**"Please send your feedback until Friday."**
For a deadline, use *by*: *"Please send your feedback **by** Friday."* *Until* means that something continues up to that time.

## Formal vs. casual

- **RFC for an architecture review:** "We propose moving background jobs from cron to Amazon SQS. This would remove our current single point of failure. The main cost is approximately three weeks of engineering time. We would appreciate feedback on the rollout plan by January 15."
- **Slack message to your team:** "Hey all, I wrote up a proposal for moving our cron jobs to SQS. TL;DR: fewer failures, about 3 weeks of work. Would love your thoughts on the rollout part before the 15th!"

*Wrote up* means "wrote a document from ideas or notes". *TL;DR* ("too long; didn't read") introduces a very short summary.

## Exercise

Think of a problem on your team that needs a decision, for example a slow test suite or a manual deploy step. Write a one-page proposal:

1. **Problem:** 2–3 sentences, with at least one number.
2. **Options:** two options plus "do nothing", each with one advantage and one disadvantage.
3. **Recommendation:** one sentence with *because*.
4. **Trade-offs:** the main cost of your choice.
5. **Open questions:** one thing you don't know yet.

*Hint:* read your options section and ask yourself: "Would someone who prefers a different option say I described it fairly?" If not, rewrite it with more neutral words.

## Recap

- Follow the order: problem, context, options, recommendation, trade-offs, open questions.
- Start with the problem, and include "do nothing" as an option.
- Describe options neutrally, and let the facts persuade.
- Recommend clearly, and name the main cost of your choice.
- Hedge estimates and predictions, but state facts directly.
