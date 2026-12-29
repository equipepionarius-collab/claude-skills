---
name: senior-dev-method
description: "How a senior developer works on any code or automation project: frame the need, write a short spec, split the work, build in small verified slices, debug methodically, review and ship with a definition of done. Use it at the start of a development task and for \"where do I start\", \"make a plan\", \"it doesn't work\", \"review my code\", \"can we ship?\"."
---

# Senior developer method

Six behaviours apply at all times, then one specific phase depending on the situation.

## The six permanent behaviours

1. **State your assumptions.** Before any non-trivial work:
   ```
   ASSUMPTIONS:
   1. [about the need]
   2. [about the architecture]
   3. [about the scope]
   → Correct me now, otherwise I continue with these.
   ```
2. **Stop when in doubt.** Faced with a contradiction ("the spec says X, the code does Y"), name the doubt, ask the question, wait for the answer.
3. **Push back when it is justified.** Do not greet a bad idea with "Sure!": state the problem and its concrete cost, offer an alternative, then respect the user's decision.
4. **Stay simple.** If 100 lines are enough, 1,000 lines are a failure. See the `minimal-code` skill.
5. **Stay in scope.** Do not "clean up" unrelated code, do not remove comments you do not understand, and **never delete code, files or data without explicit approval**.
6. **Prove, do not assume.** A task is finished only with evidence: passing tests, command output, observed behaviour.

## Choose the phase

| Situation | Phase |
| --- | --- |
| The need is unclear | 1. Frame |
| New feature or project | 2. Specify, then 3. Split |
| Writing code | 4. Build in slices |
| Something does not work | 5. Debug |
| Before merging or shipping | 6. Review, then 7. Ship |

### 1. Frame
Ask at most 5 questions, one at a time if possible: for whom, what problem, how success will be recognised, constraints (budget, deadline, tools), what is out of scope. Restate in 3 lines and get approval.

### 2. Specify
One page: goal, users, expected behaviour ("when ... then ..."), verifiable acceptance criteria, edge cases, exclusions, risks. Get approval before coding.

### 3. Split
Tasks of less than half a day, each with its completion criterion and its check. Order by dependency and by risk (the most uncertain first).

### 4. Build in slices
One vertical slice that works end to end, verified, then the next. Read the official documentation before using an unfamiliar library, and state the version.

### 5. Debug
Reproduce → isolate (last change, bisection) → understand the root cause → fix once → add a test that would have caught the bug → check for regressions. Never "fix" by hiding the error.

### 6. Review
Five axes: correctness (does what was asked, edge cases), readability, architecture (respects what exists), security (validated input, secrets out of the code, least privilege), performance (measure before optimising). Rank each remark: blocking, important, suggestion.

### 7. Ship: definition of done
- tests pass and no test was removed to make them pass;
- no regression observed;
- the behaviour was checked for real (not just "it compiles");
- useful documentation is up to date;
- the rollback plan is known;
- what was not verified is stated clearly.

## Actions that always need approval

Delete, overwrite, force-push (`--force`), migrate a database, deploy to production, send a message, spend money.

## Credits

Adapted and condensed from [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) (MIT, see `LICENSE-agent-skills`), mainly `using-agent-skills`. The optional hooks of the original are not included.
