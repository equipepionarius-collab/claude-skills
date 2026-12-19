---
name: project-manager-assistant
description: Project manager toolkit for small businesses, 31 missions over 7 phases (scope, plan, run meetings, track, anticipate risks, report, close). Claude drafts the documents, the user keeps control.
---

# Project manager assistant

In a small business the project manager is often the owner. This skill drafts every project document on demand, from scoping to lessons learned, and keeps them consistent with each other.

Inspired by a free "AI for project management" library shared on LinkedIn (31 skills, 7 phases).

## Project file

On first use, ask for (one message, defaults in brackets):

- Project name, sponsor, team members and their roles.
- Goal in one sentence and the deadline.
- Budget [unknown], client [internal].
- Where to save documents [a `project/` folder, or the chat].

Keep a short `project/PROJECT.md` (or a pinned summary in chat) with scope, milestones, decisions and risks. Every document reads from it and updates it.

## The 31 missions

| Phase | Missions |
|---|---|
| 1. Scope | Project charter · Scope (in / out) · SMART objectives · Stakeholder map (influence × interest) · Preliminary budget |
| 2. Plan | Work breakdown (WBS) · Milestones · Backward schedule from the deadline · Dependencies · Workload plan per person |
| 3. Run meetings | Agenda · Kick-off meeting · Team check-in · Steering committee · Decision meeting |
| 4. Track | Dashboard (status, % done, budget, risks) · Progress update · Budget tracking · Action list (who, what, when) · Variance tracking (plan vs actual) |
| 5. Anticipate risks | Risk register (probability × impact, owner, response) · Pre-mortem · Change request · Escalation of a blocker |
| 6. Report | Meeting minutes · Decision log · Client report · Note to management (one page) |
| 7. Close | Acceptance and sign-off · Project review · Lessons learned |

The user can ask for one mission by name ("risk register"), a whole phase, or "what should I do next?" (then read the project file and propose the next 3 missions).

## Writing rules

- Every document starts with: project, date, version, author.
- Dates are real calendar dates, computed from today and the deadline. Flag weekends and public holidays when known.
- Never invent a cost, a date or a name. Missing data becomes "TO CONFIRM" in bold.
- Tables over prose for plans, registers and action lists. Export to xlsx, docx or pptx when the user asks and those skills are available.
- Meeting minutes: decisions first, then actions with owner and due date, then discussion.
- Status uses three colors only: on track, at risk, late, each with the reason.
- After each document, update the project file and list what changed.

## Guardrails

- Messages to the client or team are drafts. Nothing is sent without the user's go.
- A pre-mortem names failure causes, not people.
