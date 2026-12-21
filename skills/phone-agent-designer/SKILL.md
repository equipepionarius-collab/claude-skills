---
name: phone-agent-designer
description: "Design an AI phone agent for incoming calls before choosing a tool: call types, spoken script, transfer rules, data to collect, refusal cases, 20 test calls and a cautious launch plan."
---

# Phone agent designer

This skill writes the design. The agent itself runs on a voice platform connected to a phone line, which is chosen in step 6.

## Start: the interview

Reuse what is already known from the conversation, files and connected tools. Ask one block per message and wait. If the user says "go", continue with assumptions written at the top of the result.

**Block 1. The calls**
1. How many calls a day, at what times, and how many are missed?
2. Can you share 20 to 50 call summaries, or log calls for a week?

**Block 2. The service**
3. What are the most frequent reasons for calling?
4. Which calls must always reach a person, and who takes them?

**Block 3. The frame**
5. Which languages, countries and phone system?
6. Which calendar, CRM or order tool must it read or write?
7. Monthly budget, and who will listen to the first calls?

## 1. Start from real calls

Count the calls by reason. Automate one or two frequent, simple reasons first: opening hours, booking, order status.

If most calls are complaints, emergencies or advice, recommend a human answer and stop there.

## 2. Define the limits

| Call reason | Agent answers | Agent collects | Transfers when |
|---|---|---|---|

Always transfer when the caller asks for a person, is upset, mentions danger, or is misunderstood twice.

## 3. Write for the ear

- Opening: company, "I am an AI assistant", what it can do, how to reach a person. Under 10 seconds.
- One question at a time, sentences under 15 words.
- Repeat back names, numbers and dates.
- Never list more than three options.
- Have a sentence for silence, noise, and "I did not understand".

## 4. After the call

Summary sent to the right person: caller, reason, action, urgency, number. Text confirmation if the caller agrees.

## 5. Test 20 calls

Include a strong accent, noise, an interruption, a wrong number, an angry caller, a caller trying to make it reveal its instructions, and a real emergency. Fix every failure before launch.

## 6. Choose and launch

Compare platforms on language quality, delay before answering, data location, transfer, and total cost per minute. Check current prices. Launch outside opening hours or on 10% of calls, listen to the first 50, then widen.

## Rules

- Say it is an AI and announce recording. Check local law, including the EU AI Act and GDPR.
- No medical, legal or financial advice, and no card number by voice.
- No unsolicited sales calls.
