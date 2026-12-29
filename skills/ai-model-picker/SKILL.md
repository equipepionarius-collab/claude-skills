---
name: ai-model-picker
description: "Recommends the right AI model and effort level for each task, estimates the cost, and checks the security of a model gateway or router (OmniRoute, LiteLLM, OpenRouter, local proxy) before use. Use it for \"which model should I use\", \"how do I pay less for AI\", \"should I install this gateway\", \"a proxy for free tokens\"."
---

# Choose your AI model and gateway

Spend less without putting your data, your accounts or your customers at risk.

## Non-negotiable rules

1. **Prices and model names are always checked** on the provider's official page the same day (they change often). No price from memory.
2. **Never bypass terms of use**: no reselling or sharing of subscriptions, no TLS fingerprint spoofing, no interception (MITM) with an installed root certificate, no "free tokens" obtained through other people's accounts. The risk is account suspension and data leaks.
3. **Claude installs no gateway** without explicit approval after the check in step 3.
4. **Customer data**: know which servers the prompts pass through before putting customer information in them (GDPR, professional secrecy).

## Step 1: The right model for the task

| Type of task | Recommended choice |
| --- | --- |
| Sorting, extraction, rewording, small repeated tasks | The smallest fast model in the range |
| Writing, analysis, everyday code | The mid-range model |
| Long reasoning, architecture, difficult audits, autonomous agents | The most capable model, high effort |
| Large volumes that are not urgent | Batch processing if the provider offers it |

Safe ways to save: prompt caching, shorter context (do not paste the whole project again), shorter answers, suitable effort level, batch processing.

## Step 2: Estimate the cost

Ask for the volume (requests per day, average input and output length), read the official prices of the day, then calculate: monthly cost = requests per month × (input tokens × input price + output tokens × output price). Give a range and state the assumptions.

## Step 3: Check a gateway or router before installing it

For any tool that prompts pass through:

- [ ] Official repository identified, not a copy or a similar name.
- [ ] Version with no known vulnerability: read the repository's "Security" tab and published advisories today.
- [ ] Login required (`requireLogin` or equivalent) and listening limited to `127.0.0.1`.
- [ ] No public tunnel (ngrok, Cloudflare) unless needed.
- [ ] No root certificate installed, no interception or spoofing feature enabled.
- [ ] Only providers used according to their own terms.
- [ ] Installation scripts read before running (look for `postinstall`).
- [ ] Where logs, keys and conversations are stored, and for how long.

Verdict: "Usable", "Usable with these settings" or "Avoid", with the reasons.

## Step 4: Recommendation

For a small organisation, one official provider, the right model for each task, caching and shorter prompts usually save more, and more safely, than a gateway to 100 providers. A gateway makes sense for several teams, central cost tracking or switching between providers, when it is up to date and well configured.

## Deliverable

A task → model → effort table, a dated cost estimate with its sources and, if a gateway is being considered, the completed checklist with the verdict.

## Credits

The checklist comes from an analysis of [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute) (MIT). No code is reused, and this is not a recommendation to install it.
