---
title: Running a Meeting and Taking Notes
summary: Lead a meeting with a clear agenda, keep it on track, and send notes with decisions and action items.
date: 2026-12-20
---

## Why this matters

As you become more senior, you start leading meetings, not just joining them: sprint planning, design reviews, incident retros (*retro* = retrospective, a meeting about what went well and what to improve). When nobody leads, people talk for an hour and leave without knowing what happens next. In lessons 17 and 18, you learned how to take part in a discussion. This lesson is about leading one.

## The core skill

### Before: send an agenda

An agenda is the list of topics for a meeting. Send it with the invitation, or at least a day before. Start with the goal, so people know what the meeting should produce.

```text
Subject: Search API design review, Thursday 2pm

Goal: decide how we paginate search results.

Agenda
1. Recap of the problem (Lin, 5 min)
2. Option A: offset pagination, Option B: cursors (Lin, 15 min)
3. Discussion and decision (everyone, 20 min)
4. Decisions and next steps (you, 5 min)

Please read the RFC before the meeting: [link]
```

Give each item a time and an owner. If you can't write a goal, maybe a message is enough.

### During: open the meeting and keep it on track

Open with the goal and the plan. It takes 20 seconds, and it focuses everyone.

```text
Hi everyone, thanks for joining. The goal today is to decide how we
paginate search results. Lin will give a quick recap, then we'll look
at the two options and try to decide by the end. Mateo is taking notes.
```

Keep an eye on the time (*keep an eye on* = watch carefully), and tell people when it's time to move on:

```text
We've got about ten minutes left, so let's move on to the decision.
We're running a bit over on this item. Can we finish it in two minutes?
```

When the discussion goes off on a tangent, bring it back. A *tangent* is a topic that is related, but isn't what the meeting is for. Many teams keep a *parking lot*: a list of topics to discuss later.

```text
That's a good point, but it's a bit outside today's scope.
Let's put it in the parking lot and come back to it next week.
```

Invite quiet people. Some people, often non-native speakers, won't jump in on their own. Ask them by name, with an open question:

```text
Priya, you worked on the old search code. What do you think?
We haven't heard from the mobile team yet. Any concerns about cursors?
```

### Closing: decisions and action items

Leave the last five minutes to say the decisions out loud, so everyone hears the same thing. Then go through the action items. An *action item* is a task that someone agrees to do after the meeting. Every action item needs an owner, a task and a deadline.

```text
OK, let's wrap up. So, we've decided to use cursor-based pagination.
Action items: Lin will update the RFC by Friday. By Wednesday, Mateo
will check if the mobile app needs any changes. Did I miss anything?
```

*Wrap up* means "finish". The question *Did I miss anything?* gives people a last chance to correct you.

### After: write and send the notes

Send short notes the same day. In three months, they will show why the team made a decision. Notes are not a transcript. Write down the decisions and action items, not every sentence.

```text
Search API design review, Dec 17
Attendees: Lin, Mateo, Priya, Jonas
Notes by: Mateo

Decisions
- We decided to use cursor-based pagination for the search API.
- Offset pagination stays in v1 until March.

Action items
- Lin: update the RFC with the final design (by Friday)
- Mateo: check if the mobile app needs changes (by Wednesday)

Parking lot
- Should we cache search results? (Jonas will add it to next week's agenda)
```

Use the past tense for what happened in the meeting (*We decided…*) and *will* or a simple instruction for future work (*Lin: update the RFC*).

## Useful phrases

**Opening**

- **The goal of today's meeting is to** decide on the pagination approach.
- **Could someone take notes today?**

**Keeping time**

- **Let's move on to** the next item.
- **We're running short on time,** so let's focus on the decision.

**Redirecting tangents**

- **Let's park that for now.** (*park* = put aside to discuss later)
- **Can we take that offline?** (*take it offline* = discuss it later, outside the meeting)
- **To bring us back to** the agenda, …

**Including everyone**

- Priya, **what's your take on this?** (*your take* = your opinion)
- **Does anyone who hasn't spoken yet** have thoughts?

**Closing**

- **Let's wrap up.**
- **To sum up, we've agreed to** keep the old endpoint until March.
- **Who can take this one?**
- **Thanks, everyone. I'll send the notes** this afternoon.

## Common mistakes

**"I'll send the notes today evening."**
In English, we say *this* for the morning, afternoon or evening of today: *"I'll send the notes **this evening**."*

**"We are running out of the time."**
In this phrase, *time* is uncountable and general, so don't use *the*: *"We are running out of **time**."*

**"Decisions: we decide to keep the old API until March."**
Notes describe a meeting that has finished, so use the past: *"We **decided** to keep the old API until March."*

**"Action item: update the docs."**
Correct grammar, but nobody owns the task, so nobody will do it. Add an owner and a deadline: *"Action item: **Sara will** update the docs **by Friday**."*

## Formal vs. casual

The same follow-up, written for two situations:

- **Email to people from other teams:**

```text
Subject: Notes: Search API design review (Dec 17)

Hi all,

Thank you for joining today's review. We agreed to use cursor-based
pagination for the search API. The notes and action items are below.
Please let me know by Friday if anything is missing or incorrect.

Best regards,
Mateo
```

- **Slack message to your own team:** "Notes from today's search review are in Confluence: [link]. TL;DR: we're going with cursors. Lin's updating the RFC, and I'm checking with mobile. Shout if I got anything wrong!"

*Going with* means "choosing". *Shout* here is casual and means "tell me".

## Exercise

Choose a meeting you will run soon, or a recent one you joined.

1. Write an agenda: a one-sentence goal and three items, each with an owner and a time.
2. Write your opening: two or three sentences with the goal and the plan.
3. Write the notes: decisions, action items (owner, task, deadline) and a parking lot.

*Hint:* if you aren't leading a meeting this week, offer to take notes in your next one. It's a low-pressure way to practice.

## Recap

- Send an agenda with a goal, and give each item a time and an owner.
- Open with the goal, keep time, and park tangents.
- Invite quiet people by name, with an open question.
- Close by saying the decisions and action items out loud: owner, task, deadline.
- Send short notes the same day: decisions and actions, not a transcript.
