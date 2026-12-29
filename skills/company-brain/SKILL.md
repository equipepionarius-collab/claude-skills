---
name: company-brain
description: "Build a company's brain as skills (one entry skill plus one skill per line of work) from old conversations, documents and memory. Use it for \"I want an assistant that knows everything about my company\" or \"turn our conversations into skills\"."
---

# Build a company's brain as skills

Use this when someone wants "one conversation that knows everything" about their company, or wants to merge several old conversations into one assistant.

## 0. Tell the truth about how it works

- A conversation that keeps being fed does not last: its context overflows, it gets summarised, it loses details, and it only exists where it is opened.
- **Account skills** are available in new sessions, which makes them the solid base. Check in the current documentation which surfaces load them (web, desktop, mobile, browser extension, Claude Code) before promising anything.
- A Claude project with knowledge files works well in the Claude app, but check that it can be reached from the surface the person uses before recommending it.
- If the literal request will not hold up, say so plainly, then offer what works.

## 1. Collect

1. List the sources: old conversations, projects and their files, documents, memory, website, CRM.
2. Check that they still exist (a deleted conversation cannot be read) and archive anything at risk before any deletion.
3. Read everything in full. Keep only what lasts: identity, offer, prices, customers (and whether they may be named), tone rules, prohibitions, dated decisions, tools, methods that worked, the person's preferences.
4. Date every fact. Find contradictions between sources and put them to the person, one question at a time.

## 2. Split

- **One entry skill** (`<company>-brain`): who, offer, prices, customers, goals, truth and prohibitions, brand, tools, and a "choose the mode" section that routes to the specialised skills. Under 10 KB.
- **One skill per line of work** that comes back often (website, sales, social media, tenders and so on). Each one starts with "also load `<company>-brain`" so facts are not duplicated.
- Facts that change every week (pipeline, audience figures) stay out of the skills, or are marked "check in <source>".
- Before creating: list existing skills and propose **improvements** rather than duplicates. Correct any existing skill that contradicts a more recent decision.

## 3. Write each skill

- A one-sentence description that says WHEN to use it, in the words the person uses.
- Absolute rules first (sending, deleting, approvals).
- Tables for prices and channels. No filler.
- No password, key or sensitive personal data in a skill.
- If a skill will be public, remove prices, customer names and internal rules first.

## 4. Deliver

- Propose the skills in small batches, entry skill first, and let the person approve each one.
- Give the person a starting sentence, for example "Sales mode for [company]: prepare my follow-up for X".
- Plan updates: when a decision changes, edit the skill concerned rather than mention it in a conversation.
