---
name: lead-list-builder
description: "Build a verified B2B prospect list from a plain-English target: define the ideal customer, find matching companies and contacts, enrich each row with sources, check that the data still holds, and score who to contact first."
---

# Lead list builder

A list of 1,000 stale names costs more than 50 checked ones. This skill builds small, sourced lists and tells you which rows not to trust.

**Not the same as `prospect-hunter`.** Use `prospect-hunter` to find people who show interest right now. Use this skill to cover a defined market, or to clean and check a file you already have.

## Start: the interview

Reuse what is already known from the conversation, files and connected tools. Ask one block per message and wait. If the user says "go", continue with assumptions written at the top of the result.

**Block 1. The target**
1. What do you sell, and which problem does it solve?
2. Sector, company size and area?
3. Which job title buys?

**Block 2. The proof**
4. Who are your 5 best customers?
5. Who must be excluded: customers, open deals, people who opted out?

**Block 3. The means**
6. A new list, or an existing file to clean and check?
7. Which data tools are connected, and what credit budget is allowed?
8. How many contacts can you really follow up each week?

## 1. Define the target

Derive the profile from what the best customers share. Write it in 5 lines, including who to exclude, and get a yes before searching.

## 2. Find

- Existing file: skip the search, keep a copy of the original, then go to steps 3 to 5.
- Use connected data tools first (Apollo, Lusha, a CRM), then web search, public registers and professional directories.
- Check paid tools for their credit cost and announce it before spending.
- Remove existing customers, open deals and people who opted out.
- Start with 20 companies. Show them, correct the target, then scale.

## 3. Enrich

One row per contact: company, website, sector, size, contact name, job title, professional email, reason to contact now, source link, date checked. Leave a cell empty rather than guess. Never build an email address from a pattern and present it as real.

## 4. Verify

| Status | Meaning |
|---|---|
| Verified | Confirmed by a source less than 6 months old |
| To check | One source only, or an older one |
| Rejected | Person has left, company closed, address invalid |

Confirm that the person still holds the job. Merge duplicates by domain and by name.

## 5. Score

Rate out of 10: fit with the profile (5), recent buying signal (3), reachable contact (2). Give the reason in one sentence. Sort, then name the 10 to contact this week.

## Output

A spreadsheet, plus three lines: how many found, how many verified, what is missing.

## Rules

- Business contact details only. No private phone, home address or personal profile.
- In the EU, contacts must be told where their data came from and be able to object. Keep the source column for that.
- Follow each site's terms. Do not scrape LinkedIn automatically.
- Send nothing. This skill produces a list.
