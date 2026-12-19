---
title: Common Grammar Mistakes Developers Make
summary: Find and fix the grammar mistakes developers make most often in messages, PRs, docs and interviews.
date: 2026-12-20
---

## Why this matters

Your colleagues will understand you even with a few small mistakes. But some mistakes repeat in every message you write, and in a resume, a PR description or a proposal they can make you look less careful than you really are. The good news: developers tend to make the same small set of mistakes, so fixing a few patterns makes a big difference.

## The core skill

The mistakes below are grouped by pattern. Learn the pattern, not just the sentence, and you'll fix many sentences at once.

### Group 1: Uncountable nouns

Some nouns are **uncountable**: they have no plural and don't take *a* or *an*. Many of them are words developers use every day: *information, code, software, hardware, documentation, advice, knowledge, research, progress, traffic, equipment*. You already saw *feedback* in lesson 13. It works the same way.

- Not: *Can you send me more informations about the outage?*
- Say: *Can you send me more **information** about the outage?*

- Not: *I wrote some codes to parse the CSV file.*
- Say: *I wrote some **code** to parse the CSV file.*

- Not: *We need a new software for monitoring.*
- Say: *We need **new software** for monitoring.*

To count these things, add a countable word: *a piece of advice, a line of code, a bit of research, two pieces of feedback.*

One exception: *codes* is correct for separate codes, like *HTTP status codes*. *Code* as in "the program you write" has no plural.

### Group 2: Articles

Articles (*a, an, the*) are hard if your language doesn't have them. A few rules cover most developer sentences.

**A singular countable noun needs a word before it**, such as *a*, *the*, *my* or *this*.

- Not: *I found bug in the payment service.*
- Say: *I found **a** bug in the payment service.*

**Don't use *the* for things in general.** Use no article with uncountable and plural nouns when you mean "all of it" or "in general".

- Not: *Our team cares a lot about the security.*
- Say: *Our team cares a lot about **security**.*

**Don't use *the* with most product, tool and language names.**

- Not: *We moved the backend to the PostgreSQL last year.*
- Say: *We moved the backend to **PostgreSQL** last year.*

But when the name describes another noun, *the* belongs to that noun: *the AWS console, the React docs, the Kafka cluster.*

Finally, choose *a* or *an* by the **sound**, not the letter. Remember lesson 22: *an API* (starts with an "ay" sound), *an HTTP request* ("aitch"), but *a user* and *a URL* (both start with a "you" sound).

- Not: *Every request needs an user ID.*
- Say: *Every request needs **a** user ID.*

### Group 3: Verb patterns

Some verbs take a preposition and some don't, and many languages use a different pattern. These mistakes are very common.

- Not: *Let's discuss about the API design.*
- Say: *Let's **discuss the** API design.* (But *talk about* and *a discussion about* are correct.)

- Not: *Can you explain me the retry logic?*
- Say: *Can you **explain the retry logic to me**?* (You explain something **to** someone.)

- Not: *Please contact with the DevOps team.*
- Say: *Please **contact the** DevOps team.*

- Not: *She suggested me to use a feature flag.*
- Say: *She **suggested using** a feature flag.* Or: *She **suggested that I use** a feature flag.*

And a quick reminder from lesson 16: things depend **on** something, never *of*.

### Group 4: Verb forms after if, when and did

**After *if* and *when*, use the present simple for the future.** Use *will* in the other half of the sentence.

- Not: *If the deploy will fail, we'll roll back.*
- Say: *If the deploy **fails**, we'll roll back.* (*Roll back* means "go back to the previous version".)

- Not: *I'll ping you when the build will finish.*
- Say: *I'll ping you when the build **finishes**.*

**After *did*, *didn't*, *does* and *doesn't*, use the base verb.** The past tense or the *-s* is already in *did* or *does*.

- Not: *I didn't pushed the fix.*
- Say: *I didn't **push** the fix.*

**Plural subjects take *don't*, not *doesn't*.**

- Not: *The tests doesn't pass on CI.*
- Say: *The tests **don't** pass on CI.*

And one from lessons 1 and 2: use *since* with a starting point and *for* with a length of time: *since March, for six months.*

## Useful phrases

**Counting uncountable nouns**

- **A piece of** advice / feedback / information
- **A line of** code, **a few lines of** code
- **Some** documentation, **a lot of** traffic

**Asking for help with your English**

- **Feel free to correct my English.** I'm always happy to learn.
- **Is it** *a* **or** *an* **before** *SQL*?
- **Does this sentence sound natural?**

## Common mistakes

These four mix-ups don't fit the groups above, but you'll see them in PRs every day. Spell-checkers usually miss them, because every word in them is a real word.

**"The function returns it's result."**
Correct: *"The function returns **its** result."*
*It's* always means *it is* or *it has*. *Its* means "belonging to it".

**"The new query is faster then the old one."**
Correct: *"The new query is faster **than** the old one."*
Use *than* for comparisons. *Then* is about time: *first build, then deploy.*

**"We loose the session after a refresh."**
Correct: *"We **lose** the session after a refresh."*
*Lose* (one *o*) means "stop having something". *Loose* means "not tight".

**"I did a mistake in the migration."**
Correct: *"I **made** a mistake in the migration."*
In English, you *make* a mistake. You *do* a task, a review or a deploy.

## Formal vs. casual

Not every short sentence is a mistake. In chat, people often drop words, and that's fine:

- **In chat:** "Pushed the fix. Tests green now."
- **In an email or PR description:** "I've pushed the fix, and the tests are passing now."

Dropping words is a style choice. Using the wrong form, like *informations* or *discuss about*, is a mistake in any style.

## Exercise

Find out which mistakes are *yours*.

1. Open your last 20 chat messages, PR comments or emails in English.
2. Search them for the patterns in this lesson: *informations, codes, discuss about, explain me, if ... will, didn't* + past form.
3. Write down your top three mistakes, with a correct example sentence for each.
4. For one week, check your messages against the list before you send them.

*Hint:* use the search box in your chat tool. In Slack, for example, a search like *from:me discuss about* shows only your own messages.

## Recap

- Uncountable nouns like *information, code* and *software* have no plural and no *a*.
- Use *a/an* with singular nouns, no *the* for general ideas and tool names, and choose *a* or *an* by sound.
- Learn verb patterns: *discuss* the plan, *explain* it *to* me, *contact* the team, *depend on*.
- After *if* and *when*, use the present for the future. After *did*, use the base verb.
- Watch the mix-ups spell-checkers miss: *its/it's, than/then, lose/loose, make/do*.
