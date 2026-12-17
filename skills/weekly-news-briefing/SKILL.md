---
name: weekly-news-briefing
description: Build a sourced weekly news briefing on any topic as a short slide deck (title, one slide per theme, trends, sources), ready to run as a scheduled task every Monday.
---

# Weekly news briefing

Turns a week of news on one topic into a clean deck that someone can read in 5 minutes. Built to run unattended as a scheduled task, and just as well on demand.

Inspired by a scheduled-task prompt shared on TikTok for a weekly PowerPoint news watch.

## Inputs

- **Topic** (required), for example "AI regulation in Europe" or "our 5 competitors".
- Audience and language [the user's language].
- Period [the last 7 days, ending today].
- Sources to favour or avoid [none].
- Format [pptx, 6 to 10 slides]. Alternatives: docx, a chat summary, an email draft.

When run as a scheduled task, never stop to ask: use the defaults and say which ones you used on the last slide.

## Method

1. Run several live web searches (news, official sites, trade press, company blogs). Collect only items **published within the period**, and check the date on the page itself.
2. Check each item against a second source when it is a claim, a number or a rumour. If you cannot, mark it "single source".
3. Drop duplicates, press releases with no news, and anything older than the period.
4. Group what is left into 3 to 6 themes.

## Deck structure

1. Title slide: topic, period with dates, date generated.
2. One slide per theme: a clear headline that states the news, 2 to 4 key points, each with its source and date.
3. "What it means": 3 trends or consequences for the audience.
4. "To watch next week": dated upcoming events.
5. Sources: every link used, with its date.

If a pptx skill is available, read its SKILL.md first and follow its layout rules.

## Delivery

Send the file with one sentence that sums up the week. If nothing important happened, say so plainly instead of padding the deck.

## Rules

- Nothing from memory: every item has a link and a date.
- No invented quotes or figures. "Not confirmed" beats a confident guess.
