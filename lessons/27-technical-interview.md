---
title: Talking Through Code in a Technical Interview
summary: Explain your thinking out loud while you solve a coding problem, from the first question to the final test.
date: 2026-12-20
---

## Why this matters

In a live coding interview, the interviewer is judging how you think, not only whether your code runs. If you code in silence for ten minutes, they can't see your thinking, and they can't help you when you get stuck. Many good developers fail these interviews because they don't know what to say while they type, especially in a second language.

## The core skill

### Before you code: restate and check

In lesson 19, you learned to ask clarifying questions and to paraphrase. Use the same tools at the start of every coding problem: say the problem back in your own words, then ask about the input and the edge cases. (*Edge cases* are unusual inputs, like an empty list or a very large number.)

```text
Interviewer: Write a function that returns the first duplicate
in a list of numbers.

You: OK, so I get a list of integers, and I return the first number
that appears twice. What should I return if there are no duplicates?
Null?

Interviewer: Yes, null is fine.

You: Great. Can the list be empty? And can I assume it fits in memory?
```

*Can I assume...?* is the most useful question in a coding interview. It shows that you're thinking about limits, and it lets the interviewer correct you early.

### Explain your plan before you type

Describe your approach in two or three sentences, and say how fast it is. Interviewers often expect you to mention a simple solution first and then improve it.

```text
My first idea is to compare every number with every other number.
That works, but it's O of n squared, so it would be slow for a big list.
A better approach is to go through the list once and keep a set of
the numbers I've already seen. That's linear time.
Does that sound OK before I start coding?
```

The last question is important. It lets the interviewer agree or point you in another direction before you waste time.

Here's how to say common complexities out loud:

- **O(1):** "O of one", or "constant time"
- **O(log n):** "O of log n"
- **O(n):** "O of n", or "linear time"
- **O(n²):** "O of n squared", or "quadratic time"

### Narrate while you code

You don't need to read every character aloud. Describe each step in plain language, using the present continuous for what you're doing right now, just like in a demo:

```text
I'm creating an empty set called seen.
Now I'm looping through the numbers. If a number is already
in the set, I return it straight away. If it isn't, I add it.
If the loop finishes, there's no duplicate, so I return null.
```

*Straight away* means "immediately".

When you get stuck, keep talking. Silence makes the interviewer worry, but saying what you're unsure about makes them want to help: *"Hmm, I'm not sure how to handle negative numbers here. Let me think out loud for a second."*

If the interviewer gives you a hint, accept it and build on it: *"Oh, that's a good point. If the list is sorted, I only need to compare neighbors."*

### Test it and wrap up

When the code is written, don't just say *"Done."* Walk through a small example, check the edge cases, and finish with the complexity. (*Wrap up* means "finish".)

```text
Let me walk through an example: 3, 1, 4, 1, 5.
The set gets 3, then 1, then 4. Then I see 1 again. It's already in
the set, so I return 1. That's correct.
An empty list skips the loop and returns null.
So it's O of n time and O of n space.
```

## Useful phrases

**Understanding the problem**

- **So, the input is** … **and the output is** …
- **Can I assume** the input is always valid?
- **What should happen if** the string is empty?

**Planning**

- **My first idea is** a brute-force solution. (= the simple solution that tries every option)
- **The trade-off is** speed versus memory.

**While coding**

- **I'll start with** the main loop **and handle** the edge cases afterward.
- **I'm going to use** a hash map **here, because** lookups are constant time.

**When you're stuck**

- **Let me think out loud for a second.**
- **I'm not sure about** this part, **but my guess is** …
- **Could I get a small hint?**

**Testing and finishing**

- **Let me walk through** an example.
- **If I had more time, I'd** add input validation.

## Common mistakes

**"Can I suppose the array is sorted?"**
Correct: *"Can I **assume** the array is sorted?"*
*Assume* is the normal word for accepting something as true without checking it. *Suppose* sounds unnatural here.

**"Now I'll add a for to go through the list."**
Correct: *"Now I'll add a **for loop** to go through the list."*
*For* on its own is just the keyword. The thing you write is a *for loop* (or a *while loop*).

**"The time complexity is O(n) because I loop the array once."**
Correct: *"The time complexity is O(n) because I **loop through** the array once."*
*Loop* needs *through* or *over* before the thing you're looping over.

**"I don't know." (then silence)**
Correct: *"**I'm not sure yet, but let me think out loud.** Maybe I could use two pointers…"*
A partial idea is always better than silence. The interviewer can't help with a problem they can't see.

## Formal vs. casual

Some technical interviews feel like an exam, and others feel like pair programming. Here's the same moment, asking for a hint, in both styles.

- **Formal interview at a large company:** "I think I'm missing something about the ordering. Would you mind giving me a small hint?"
- **Relaxed pair-programming interview:** "Hmm, I'm a bit stuck on the ordering. Any ideas?"

Both are completely fine. Asking for a hint is not a failure. Staying silent for five minutes is much worse.

## Exercise

Choose an easy coding problem, for example *"check if two strings are anagrams"* or *"find the most frequent word in a sentence"*. Set a timer for 15 minutes and solve it while talking out loud. Record yourself.

1. Restate the problem and ask yourself two *"Can I assume...?"* questions.
2. Explain your plan and its complexity before you type.
3. Narrate as you code, then walk through one example.

Listen to the recording and note every silence longer than ten seconds.

*Hint:* talking and typing at the same time is hard for everyone at first. Practice saying one short sentence before each block of code, like *"Now I'm handling the empty case."*

## Recap

- Restate the problem and ask *"Can I assume...?"* before you code.
- Explain your plan and its complexity, then ask if it sounds OK.
- Narrate each step in plain language, and keep talking when you're stuck.
- Test with a small example and the edge cases before you say you're done.
