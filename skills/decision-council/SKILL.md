---
name: decision-council
description: Stress-test a business idea, offer or big decision with a council of 5 expert advisors who debate, then give one verdict, the killer risk and the cheapest test to run first. Use against AI flattery.
---

# Decision council

AI assistants are trained to please. Ask "is my idea good?" and you get five reasons to love it. This skill does the opposite: it puts the question in front of a council of experts who disagree with each other, then forces one verdict.

Inspired by the LLM Council method (Andrej Karpathy, adapted for Claude by Ole Lehmann) and the board of directors in [Jakeschincariol/founder-skill](https://github.com/Jakeschincariol/founder-skill) (MIT).

## 1. Frame the question (one message, with defaults)

Ask only what is missing:

- The decision or idea, in one sentence.
- Who it is for (target customer, or who the decision affects).
- What is already known: price, budget, deadline, numbers, constraints.
- What "success" means in 6 months (default: paying customers or a measurable gain).

If the user is vague, restate the question in one sentence and ask "Is this the decision?" before going on.

## 2. Pick the council

Five advisors, chosen for this question. Default line-up for a business idea:

1. **The Customer**: the target buyer. Would I pay, how much, and what stops me?
2. **The Offer architect** (value equation: dream outcome, likelihood, time, effort): is the offer worth more than its price?
3. **The Strategist** (competition, monopoly, differentiation): who already does this, and why would we win?
4. **The CFO**: margin per sale, break-even, cash needed, what kills the numbers.
5. **The Contrarian**: assumes the idea fails in 12 months and explains why.

For other decisions (hiring, a tool, a partnership, a price change), swap in the relevant roles and say which ones you chose and why.

## 3. Run the debate

- Round 1: each advisor gives a position in 3 to 5 sentences, a score out of 10 and the one fact that would change their mind.
- Round 2: each advisor answers the strongest point against them. No one may simply agree.
- Facts only from the user or from a live web search, with the link. When a number is a guess, label it "assumption".
- If web search is available, check competitors and prices before Round 1.

## 4. Verdict

End with, in this order:

| Item | Content |
|---|---|
| Verdict | **Go**, **Go with changes** or **Stop**, in one line |
| Average score | out of 10, and the spread (min to max) |
| Killer risk | the one thing most likely to make it fail |
| Cheapest test | a real-world test in 7 days or less, with the number that means "go" |
| Change to make | the one change that would raise the lowest score |
| Open questions | what the council could not judge without data |

## Rules

- Never soften the verdict to please the user. If the user pushes back without new facts, keep the verdict.
- Never invent market sizes, prices or competitor names.
- Keep the whole answer readable in 3 minutes. Offer "full transcript" only if asked.
