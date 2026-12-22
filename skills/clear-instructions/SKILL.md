---
name: clear-instructions
description: "Write or repair instructions for Claude: prompts, project instructions, skills and agent files. Use when results are off target, when Claude stops early, asks too often or does too much, or after a model change."
---

# Clear instructions

Most bad results come from a missing goal, a vague limit or an old rule nobody removed. Find which one before rewriting.

## Start: the interview

Reuse what is already in the conversation and files. Ask one block per message and wait. If the user says "go", continue with assumptions written at the top.

**Block 1. The work**
1. What should exist at the end, and who will use it?
2. Which text should be repaired? Paste the prompt, instructions or skill.

**Block 2. The problem**
3. Show one bad result. What should it have looked like?
4. Which model, and at which effort level?

**Block 3. The limits**
5. What may be done alone, what needs approval, what is off limits, and why?

## 1. Diagnose

| What you see | Likely cause | Repair |
|---|---|---|
| Generic answer | No reader, no example | Add the reader, the use and one good example |
| Stops halfway | The end is not defined | State what "finished" means and ask it to carry on past ordinary errors |
| Asks permission for everything | Vague or piled-up cautions | List the steps that need no approval |
| Does more than asked | No scope | Say what must stay unchanged |
| Silent on long tasks | No update requested | Ask for a one-line update every few steps |
| Invents a fact or a figure | Nothing is planned for missing information | Give the source to use and the words to write when it is missing: "to be completed" |
| Forgets a rule | Rule buried, or contradicted elsewhere | Keep one version of the rule, next to the step it concerns |
| Starts too many subagents | Delegation is encouraged | Say when a subagent is worth its cost |
| Report hard to read | Written for itself | Ask for a report that stands alone, key point first |
| Slow on simple requests | Effort too high | Lower the effort setting: "think less" in the text is unreliable |

## 2. Rewrite

Use this order, and leave out any part that adds nothing:

1. **Goal**: the result, the reader, the use.
2. **Context**: facts, files, vocabulary.
3. **Finished when**: checks that can be answered yes or no.
4. **Freedom and limits**: alone, with approval, never.
5. **Format**: length, structure, language, one example.
6. **Verification**: how to check before answering.

For each "never" or "always", add the scope and the reason. "Ask before deleting files, because there is no backup" works better than "never delete".

## 3. Clean

List every rule that is duplicated, contradictory, or whose reason has gone. Propose the removal; do not remove it silently. Delete requests to print the model's internal reasoning: some models refuse them.

## 4. Test

Run the old and the new version on 3 real cases: easy, usual, awkward. Compare against the "finished when" list. Run each test in a new conversation with no history: in this one, Claude already knows the expected answer. If that is not possible here, give the user the 3 tests to run. Change one thing at a time. If the new version is not better, say so.

## Deliver

The new text ready to paste, a list of what changed and why, and the test results. If no test was run, say it.

## Rules

- Model advice ages. Check the publisher's current prompting guide before giving model-specific advice.
- Do not lengthen a prompt that already works.
- Keep confirmation for payments, sending, publishing and deletion.
