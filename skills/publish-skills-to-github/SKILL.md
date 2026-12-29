---
name: publish-skills-to-github
description: "Publishes one or more Claude skills on GitHub in a clean repository anyone can install: one folder per skill, a catalogue, the licence and credits, a marketplace.json for Claude Code and ZIP files for the Claude app. Use it for \"put my skills on GitHub\", \"publish this skill\", \"create a repository for my skills\"."
---

# Publish skills on GitHub

Turns personal skills into a GitHub repository that anyone can install: with one command in Claude Code, or by importing a ZIP in the Claude app.

## Non-negotiable rules

1. **Read every file before publishing it.** Publishing means distributing: nothing goes out without having been read in full.
2. **No sensitive data**: password, API key, token, personal email address, unauthorised customer name, internal price or rule, path containing a person's name. Report and remove them before publishing.
3. **Licences and credits**: a reused or adapted skill keeps its author's name and its original licence in its folder.
4. **Claude never types a password**: the user signs in to GitHub.
5. **Explicit approval** before creating a public repository, pushing to one, or changing the account's photo or bio.
6. **No permanent deletion** on the repository; a mistake is corrected by a new commit. Whatever was public may have been copied: if a secret was published, revoke it.

## Step 1: Inventory

1. List the user's skills: those created in the Claude app, `~/.claude/skills/`, and the project's `.claude/skills/`.
2. Read each `SKILL.md` and its files in full.
3. For each: origin (created or adapted), original licence, sensitive data. Present this review and get the list approved.

## Step 2: Repository structure

```
<repository>/
├── .claude-plugin/marketplace.json   # one-command install in Claude Code
├── dist/<skill>.zip                  # ZIP to import in the Claude app
├── skills/<skill>/
│   ├── SKILL.md                      # frontmatter: name + description
│   ├── README.md                     # optional documentation
│   ├── LICENSE                       # only if the original licence differs
│   ├── scripts/                      # optional
│   └── reference/                    # optional
├── LICENSE
└── README.md                         # catalogue
```

Template for `marketplace.json`:

```json
{
  "name": "<marketplace-name>",
  "owner": { "name": "<Displayed name>" },
  "metadata": { "description": "<What this repository contains>", "version": "1.0.0" },
  "plugins": [
    {
      "name": "<plugin-name>",
      "description": "<The skills included>",
      "source": "./",
      "strict": false,
      "skills": ["./skills/<skill-1>", "./skills/<skill-2>"]
    }
  ]
}
```

Check the format against the current Claude Code documentation before publishing.

## Step 3: Document each skill

A skill's README contains: a one-sentence summary; why it exists; how it works (table of steps); what the user receives; 3 sample requests; guardrails; prerequisites; files; limits; credits. It describes what SKILL.md really does, with no extra promise.

## Step 4: Catalogue and licence

- Root `README.md`: catalogue table (skill, what it is for, when it triggers), install methods, common principles, credits.
- `LICENSE`: ask which licence the user wants. MIT is a common choice that allows reuse. Without a licence, others have no clear right to reuse the work.

## Step 5: Automatic check

Write and run a short script that checks, for each skill:
- frontmatter present, `name` identical to the folder, lowercase with hyphens, 64 characters at most;
- description between 60 and 1,024 characters;
- every file mentioned in SKILL.md exists;
- no email address, key, token or personal path (search for `@`, `sk-`, `ghp_`, `API_KEY`, `C:\Users\`, `/Users/`);
- the `skills` list in `marketplace.json` matches the folders.

Then build `dist/<skill>.zip`, with the skill folder at the root of the ZIP. Fix every error before publishing. Also run `skill-security-check` on each skill.

## Step 6: Publish

In order of preference:

1. **git**: branch, commit, push, pull request. Never force a push (`--force`) without approval.
2. **GitHub CLI**: `gh repo create <account>/<repository> --public --source . --push`.
3. **Browser**: create the repository on github.com/new, then for each folder open `https://github.com/<account>/<repository>/upload/main/<path>`, drop the files and commit.

Then the repository's description and topics.

## Step 7: Verify

Open the published repository: each folder of `skills/` contains its files, the README displays correctly, `marketplace.json` is up to date. Give the user:

- the repository link;
- the install command: `/plugin marketplace add <account>/<repository>` then `/plugin install <plugin>@<marketplace>`;
- the link to the ZIP files for the Claude app;
- what was not tested.

## Updating an existing repository

Add the new skill's folder, run the check again, update the catalogue and the skill count, raise the version, and publish only the changed files.

## Optional

A Windows script that automates step 5 (PowerShell, messages in French, expects a README in every skill folder) is in [equipe-pionarius](https://github.com/equipepionarius-collab/equipe-pionarius/tree/main/skills/publier-skills-github/scripts).
