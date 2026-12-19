---
title: Onboarding and Mentoring a Teammate
summary: Welcome a new teammate, explain your codebase step by step and give feedback that builds their confidence.
date: 2026-12-20
---

## Why this matters

Sooner or later, someone new joins your team and you're asked to help them get started. Their first weeks decide how they feel about the team and how quickly they become productive. Earlier, you learned how to ask for help. Now you're the person giving it.

## The core skill

### Welcome them and make questions normal

*Onboarding* means helping a new person settle into a team. A good welcome message tells them what happens first and who to ask.

```text
Welcome to the team, Mei! This week is mostly about setup and
getting to know the codebase, so there's no pressure to ship anything
yet. I'm your onboarding buddy, so message me anytime. Let's have a
quick call at 11 to go through your first steps.
```

An *onboarding buddy* is the teammate who answers everyday questions. *Ship* means "release to users". New people often feel they must prove themselves on day one, so "no pressure" really helps.

Many new developers, especially in a second language, don't ask questions because they don't want to look slow. Tell them questions are expected, and share your own experience:

```text
There are no silly questions in your first month. Honestly, I asked
about the deploy process three times when I started. If you're stuck
for more than 30 minutes, message me. That's how we work here.
```

### Big picture first, then one step at a time

When you explain the codebase, start with the map, then zoom in.

```text
At a high level, we have three repos: the web app, the API and the
infrastructure code. You'll mostly work in the API. Inside it, each
folder under src/modules is one feature, like billing or search.
Let's start with search, because it's small and well tested.
```

You learned to describe systems in lesson 16. The new part is the order: the whole system, then their area, then one small place to start.

For setup and first tasks, use numbered steps with one action each. Add a reason when a step might look strange.

```text
1. Clone the api repo and run `make setup`.
2. Copy `.env.example` to `.env`. Don't commit this file, because it
   holds your local secrets.
3. Run `docker compose up` and wait until you see "API ready".
4. Once that's working, pick up ticket SEARCH-214. It's a small bug,
   but it touches most parts of the API.
```

On a call, use sequence words like *first, then* and *once that's done*, and let the person finish each step before you continue.

### Check understanding without testing

From lesson 14, you know to ask *"Does that make sense?"* instead of *"Do you understand?"*. With a new teammate, go one step further: ask them to *use* what you explained.

```text
Can you walk me through how you'd add a new filter to the search API?
Where would you look first if this test failed on CI?
What's still unclear? There's a lot here, so I'd expect a few things.
```

*Walk me through* means "explain it to me step by step". These questions show what the person really understood, without putting them on the spot (= forcing them to answer a difficult question). And "What's still unclear?" assumes that something is, so it's easy to admit.

### Give encouraging feedback

Be generous and specific with praise. Say what they did well, give one thing to improve, then show the next step.

```text
Nice work on your first PR! The tests are really clear, and you found
an edge case we'd missed. One thing for next time: try to keep PRs a
bit smaller, so they're easier to review. Want to pick up the next
search ticket?
```

One improvement at a time is enough. Ten comments on someone's first PR can destroy their confidence, even if every one is correct.

## Useful phrases

**Welcoming**

- **Welcome to the team!** We're really glad to have you.
- **I'm your onboarding buddy**, so message me anytime.
- **There's no pressure to** ship anything this week.

**Explaining the codebase and process**

- **You'll mostly be working in** the API repo.
- **The best place to start is** the search module.
- **The reason we do it this way is that** the database can't handle bulk writes.

**Giving steps**

- **First,** … **Once that's done,** … **After that,** …
- **Go ahead and** run the tests. (*go ahead* = start, you don't need to wait)
- **Let me know when** you're ready for the next step.

**Checking understanding**

- **Can you walk me through** your plan?
- **How would you approach** this ticket?
- **What's still unclear?**

**Encouraging questions**

- **There are no silly questions** here.
- **I had the same question when I started.**
- **If you're stuck for more than** 30 minutes, **ping me**. (*ping* = send a short message)

**Encouraging feedback**

- **Nice work on** your first PR!
- **You're on the right track.** (= you're going in the right direction)
- **One thing to try next time is** writing the test first.

## Common mistakes

**"I'll explain you how the deploy works."**
*Explain* needs *to* before the person: *"I'll explain **to you** how the deploy works."* You can also leave the person out: *"I'll explain how the deploy works."*

**"Let me to show you the dashboard."**
After *let me*, use the verb without *to*: *"**Let me show** you the dashboard."*

**"Message me if you will have any questions."**
After *if*, use the present simple, even when you talk about the future: *"Message me if you **have** any questions."*

**"You know what a feature flag is, right?"**
This is correct English, but new people often say yes so they don't look slow. Ask an open question: *"**Have you worked with feature flags before?**"*

## Formal vs. casual

- **Email before their first day:** "Hi Mei, welcome to the team! I'll be your onboarding buddy for the first few weeks. On Monday, we'll start with a short call at 10:00 to set up your accounts. If you have any questions before then, feel free to email me."
- **Team chat on their first day:** "Everyone, say hi to Mei, our new backend dev! Mei, ping me anytime. No question is too small."

## Exercise

Imagine a new developer joins your team next Monday. Write:

1. A welcome message for your team chat (3–4 sentences), including who they can ask for help.
2. Instructions for their setup or first task, in 4–5 numbered steps.
3. Two questions to check their understanding that they can't answer with just "yes".

*Hint:* follow your own steps, word by word, as if you had never seen the project. Every place where you hesitate is a step that's missing.

## Recap

- Welcome new people, tell them what to expect and who to ask.
- Explain the big picture first, then give one step at a time.
- Check understanding with open questions: *Can you walk me through…?*
- Make questions normal by sharing your own experience.
- Praise specifically, then give one thing to improve.
