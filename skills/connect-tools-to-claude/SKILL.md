---
name: connect-tools-to-claude
description: "Choose the safest way to connect a piece of software to Claude or another agent (official connector, API, database, automation platform, export, screen control), then install, test and document it. Use when someone says \"our software cannot be connected to AI\"."
---

# Connect tools to Claude

"It cannot be connected" is often untrue. There are six routes, from the most reliable to the least.

## Start: the interview

Ask one block per message and wait. If the user says "go", continue with assumptions written at the top.

**Block 1. The need**
1. Which software, which plan or version, hosted or installed?
2. What should Claude read? What should it change?

**Block 2. The access**
3. Who is the administrator? Are there company rules on connected apps?
4. Which data is personal, confidential or regulated?

## 1. Choose the route

Check them in this order and stop at the first that covers the whole need, reading and changing. A connector may read without being able to write: check its list of actions, not only that it exists.

| Route | When | Watch out for |
|---|---|---|
| 1. Official connector | The publisher or Claude's directory offers one | Scope of the permissions |
| 2. API, through a small MCP server | There is a documented API | Key storage, maintenance |
| 3. Database, read-only | Internal software, no API | A restricted view, never the full base |
| 4. Automation platform | The app exists on Zapier, Make or n8n | Cost per run, data passing through a third party |
| 5. Scheduled export | Only CSV or Excel is available | Data not up to date |
| 6. Screen control | Nothing else exists | Slow and fragile: supervise it |

Look up the publisher's current documentation. Do not rely on memory: connectors appear and disappear.

## 2. Check before installing

- Who publishes it, when was it last updated, which license?
- Which permissions does it ask for, and are they all needed?
- Reference examples are not production tools. Several well-known MCP reference servers (GitHub, Slack, PostgreSQL) have been archived: use the version maintained by the publisher.
- Run a security review of any third-party skill, plugin or server first.

## 3. A sensible first set

Suggest only what the work needs. For an office team: mail, calendar, documents, CRM. For a developer: code hosting, up-to-date documentation, browser tests, code and security review. More than 5 at the start is rarely useful.

## 4. Install and test

1. Choose the account. For a shared tool (CRM, database, website): a dedicated account with the fewest rights possible. For one's own mail or calendar: one's own account, because the connector takes on the rights of the person connected.
2. Connect in read-only mode. If the connector does not offer it, block the write actions or require approval each time in its settings.
3. Test 3 questions whose answer is already known.
4. Test one forbidden action, on a dummy record created for it: it must fail. Never on a real record, in case it succeeds.
5. Allow writing on one test record, then widen.

The user types passwords and keys themselves. Never ask for them in the conversation.

## Deliver

One sheet per connection: route, owner, permissions, data touched, test results, how to cut it off.

## Rules

- Company rules and administrator blocks are not to be worked around.
- If a route is refused by the publisher's terms, say so and take the next one.
