---
name: humanize-content
description: "Turn AI-generated or heavily AI-assisted content into content polished by AI but carried by a human: substance audit, questions to the owner, line-by-line audit, AI tells removed (English and French), SEO intact. For articles and pages; use humanizer for a style-only pass."
---

# Humanize content

Most "humanizer" tools only fix style: they swap words until a detector stops ringing. That does not save a page. A hollow text stays hollow after rewriting, and what makes a page worth reading is what only its author can bring.

This skill does both, in this order: **substance first, style second.** The goal is a page a real expert would sign, whatever a detector says.

## Ground rules

1. **Never invent experience.** No invented anecdote, figure, customer, quote, test, date or review. When the text needs one, insert `[TO PROVIDE: what, by whom]` and ask the owner. This rule is what makes the result credible.
2. **Never change what the text claims**, unless it is false or unsourced: in that case, flag it.
3. **Keep the SEO skeleton**: main keyword, intent of the H1 and H2s, internal links, anchors, structured data, answer in the first two sentences.
4. **Write in the language of the text.** The tells below cover English and French.
5. **Detectors are a clue, not a goal.** They make mistakes, including on human texts. Never promise a score or a ranking.

## Choose the mode

- **Quick** (a post, an email, a short section): passes 3, 4 and 6.
- **Full** (an article or a page that must rank): all six passes. Default for anything published on a site.

## Pass 1: substance audit (what the text adds)

1. Write the role of the page in one line: the query or the reader, and the intended action.
2. If it must rank, search for the main query and read the top 5 results. List what they all already say.
3. Mark every sentence of the draft that only repeats this consensus: these are the sentences anyone could have written.
4. List the **proof gaps**: places where a real figure, case, screenshot, test result, price, mistake, before/after or firm opinion would replace a generality.

## Pass 2: interview the owner

Ask 3 to 5 short, precise questions to fill the biggest gaps. Examples:
- "What happened the last time a customer tried this? With figures if possible."
- "What do you disagree with in what everyone says on this subject?"
- "Which mistake do you see most often, and what does it cost?"
- "Which tool, setting or step do you really use, and why that one?"

If the owner is not available, keep the `[TO PROVIDE: ...]` markers and continue. Never fill them in yourself.

## Pass 3: line-by-line audit

Go through the text sentence by sentence and classify each one:
- **Keep**: precise, true, useful.
- **Cut**: filler, repetition, preamble, summary of what was just said.
- **Sharpen**: good idea, vague words. Replace with a concrete noun, a figure or an example.
- **Prove**: a claim that needs a source or first-hand evidence.

Cutting is the most powerful fix. A shorter text that says the same thing sounds more human.

## Pass 4: remove AI tells

Fix these, from most to least visible.

**Structure**
- Contrast formula: "It's not just X, it's Y" / « Ce n'est pas seulement X, c'est Y ».
- Forced triads: three adjectives or three parallel clauses, again and again.
- Staged openings: "In today's fast-paced world", "In the digital age" / « Dans un monde en constante évolution », « À l'heure où ».
- One-line closers and morals: "The bottom line?", "In short" / « En somme », « Au final ».
- Paragraphs all the same length; every section ending with a recap.
- Bold labels at the start of every bullet ("**Speed:** ...") when a sentence would do.
- A rhetorical question followed by its own answer.

**Words**
- Inflated vocabulary: delve, leverage, robust, seamless, unlock, game-changer, landscape, navigate, harness / « véritable levier », « incontournable », « crucial », « booster », « au cœur de », « révolutionner ».
- Stacked hedges: "could potentially help to".
- Signposts: "It is important to note that", "Let's dive in" / « Il convient de souligner », « Plongeons dans ».
- Vague sources: "experts say", "many studies show" with no source.
- Sales varnish: "unlock the full potential", "take it to the next level".

**Punctuation and form**
- Long dashes everywhere. Use commas, colons or full stops.
- Emoji or bold used as decoration.
- Title Case On Every Heading.

## Pass 5: the voice

1. If the owner gave a writing sample (post, email, old article), take 5 traits from it: sentence length, how it opens, words used, words never used, humour or not. Write like them.
2. Vary the rhythm: alternate short and longer sentences. A three-word sentence is allowed.
3. Use the first person where the owner has the experience ("we tested", "we saw it at a customer's"). Nowhere else.
4. Prefer concrete nouns and active verbs. Say who does what.
5. Keep one clear opinion per section where the owner holds one. An expert takes a position.

## Pass 6: check

- Reread against the original: same claims, nothing added that the owner did not provide, nothing important lost.
- SEO skeleton intact (keyword, headings, links, answer first, structured data).
- Every `[TO PROVIDE: ...]` listed for the owner.
- Optional: run the result through a free detector as a simple check. If it still reads as fully AI, the solution is more substance (passes 1 and 2), not more synonyms.

## Deliverable

1. The rewritten text, ready to paste.
2. **What changed**: sentences cut, sharpened, proved, as a short list.
3. **To complete**: each `[TO PROVIDE: ...]` with the exact question to answer.
4. **Still generic**: what will stay weak until the owner adds first-hand material.

## Credits

The work on tells draws on Wikipedia's "Signs of AI writing" (WikiProject AI Cleanup) and on the open project [blader/humanizer](https://github.com/blader/humanizer) (MIT). The substance passes come from Pionarius's editorial method.
