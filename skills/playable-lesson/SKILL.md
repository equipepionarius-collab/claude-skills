---
name: playable-lesson
description: "Turn a topic into a 10-minute playable lesson: one goal, 5 short exercises, an explained correction, a badge. One version for adults and one for teenagers, with no personal data at all. For an online academy, a training course or a workshop."
---

# Playable lesson

A playable lesson replaces a PDF: the person acts, gets it wrong, understands why, tries again. It fits in a single web page, with no account and nothing saved.

## Start: the interview

Ask one block per message and wait. If the user says "go", continue with assumptions written at the top.

**Block 1. The goal**
1. Which topic, and what should the person be able to do at the end?
2. What mistake do they make today? One real example, without names.

**Block 2. The audience**
3. Adults, teenagers (13 to 17) or both? Which job or school year, which level?
4. Alone on a phone, or in a group with a facilitator?

**Block 3. The material**
5. Which document or source is the reference? What must not be said?
6. Where will the page be published, and in which colours?

## 1. One goal only

Write it as: "At the end, you can [visible verb] + [on what]". "Spot", "sort", "correct", "write" can be seen. "Understand" and "discover" cannot: replace them.

If the goal contains "and", make two lessons. If it cannot be checked in 10 minutes, make it smaller.

## 2. Five exercises, from simple to real

| No. | Role | Suggested format | Time |
|---|---|---|---|
| 1 | Break the starting misconception | One question, 3 answers | 1 min |
| 2 | Tell apart | Sort 5 items into 2 groups | 1 to 2 min |
| 3 | Spot | Tap the errors in a text, with the source beside it | 2 min |
| 4 | Do | Write 2 or 3 sentences, then self-check with 3 criteria | 3 min |
| 5 | Transfer | Same skill, new situation | 2 min |

- Every exercise serves the goal. A fun exercise that is off topic is removed.
- Wrong answers are mistakes people really make, never absurd ones.
- The right answer is not always the longest, nor always in the same place.
- Exercise 5 reuses neither the context nor the sentences of the others. Otherwise it measures memory, not the skill.
- Write two cases for exercise 5. If the first is missed, the retry shows the second: otherwise the badge rewards remembering the correction.
- Everything needed is on screen. No question depends on general knowledge that was not given.

## 3. The correction

- Right after each exercise, never only at the end.
- First try missed: a hint, without the answer. Second try missed: the answer and the reason.
- Explain every item, including the correct ones. "Wrong" alone teaches nothing. In a spot-the-error text, write "needs fixing" or "accurate": "correct" next to a false sentence confuses people.
- For free text, the page does not grade: it shows 3 criteria to tick, then a sample answer. Tell the person so.
- End with one sentence to remember and one thing to do that day.

## 4. The badge

- It is named after the skill gained: "I check AI answers", not "AI champion".
- Default rule: 4 exercises passed out of 5, including the fifth. Announce it at the start.
- Badge not earned: offer to redo only the missed exercises, as many times as wanted.
- Write below it: "This badge marks a finished lesson. It is not a diploma or a certification."
- No name, no date of birth, no number on the image.

## 5. Two versions, not two tones

Keep the same goal and rewrite the situations. Changing the tone is not enough.

| | Adults | Teenagers (13 to 17) |
|---|---|---|
| Tone | Plain and professional | Simple and direct, no imitation slang |
| Situations | Client, colleague, quote, meeting | Presentation, homework, class group, school trip |
| Sentences | 20 words at most | 15 words at most, hard words explained |
| Free writing | 3 sentences | 2 sentences |
| Mistakes | What it would cost at work | Normal, try again, never mocked |
| At the end | One thing to do at work today | One question to ask an adult or the class |

For teenagers, also:

- No account to create and no AI tool to open: AI answers are written into the lesson and labelled as examples. Minimum ages differ by tool; check them at the source before naming one.
- No ranking, countdown, streak, advertising or link to a purchase.
- Do not ask for age, class, school, a photo or a private story.
- Have an adult who knows this audience review it before publishing.

## 6. No personal data

- No field for a name, email or nickname. No account.
- No cookie, no browser storage, no analytics, nothing sent. Closing the page erases everything.
- Nothing is loaded from another site: no font, image, script or video. Every such load passes on the visitor's IP address.
- Above free text: "Do not write any real name. This text stays on your screen."
- Cases are invented and labelled as such. Refer to people by their role.

Tell the user the limit: the page collects nothing, but the site hosting it may keep connection logs or add its own cookies. If access is paid or restricted, the platform's accounts are what raise the data question, especially for minors. Have this checked before opening the teenage version.

## 7. Build the page

One HTML file per version, with style and code inside.

- One screen per exercise, a "2 of 5" bar, the badge at the end.
- Readable at 360 px wide, text at least 16 px, buttons at least 44 px.
- Everything works with the keyboard. No mandatory drag and drop.
- Right and wrong are written in words, not only shown by colour. The correction is announced to screen readers.
- After each step, move focus to the new heading.
- Respect the "reduce motion" setting.

If the user cannot publish a page, deliver the same lesson as text: instructions, answers, corrections, badge rule.

## 8. Test before delivering

1. All correct: the badge appears.
2. All wrong: every correction shows, no badge appears, the missed ones can be redone.
3. Four passed but the fifth missed: no badge.
4. Keyboard only, then 360 px wide.
5. No network call, no cookie, no storage.
6. Every fact checked at its source, with the date.

Say what was tested and what was not. Before publishing, suggest a trial with 3 people from the audience: where do they hesitate, how long do they really take?

## Deliver

The assumptions, the goal, the HTML file or files, a one-page answer key for the facilitator, the sources of the facts, the tests done and what remains to be checked.

## Rules

- Publish nothing without approval.
- Do not copy an existing quiz, game or course.
- Promise no certification, school result or funding.
- One link to an offer at most, at the end of the adult version. None in the teenage version.
