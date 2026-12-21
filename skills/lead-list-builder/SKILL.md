---
name: lead-list-builder
description: "Build a verified B2B prospect list from a plain-English target: define the ideal customer, find matching companies and contacts, enrich each row with sources, check that the data still holds, and score who to contact first."
---

# Lead list builder

A list of 1,000 stale names costs more than 50 checked ones. This skill builds small, sourced lists and tells you which rows not to trust.

## 1. Define the target

Ask once, at most 5 questions: offer, sector, company size, geography, job title of the buyer. If the user has customers already, ask for the 5 best ones and derive the profile from what they share. Write the profile in 5 lines, including who to exclude, and get a yes before searching.

## 2. Find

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
