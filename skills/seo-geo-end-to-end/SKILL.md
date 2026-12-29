---
name: seo-geo-end-to-end
description: "End-to-end SEO + GEO for any site: performance diagnosis, technical audit, AI visibility, keywords, content, local, links, logged fixes and monitoring. Use it for \"do all the SEO of this site\", \"why did my traffic drop\" or \"why do AI tools never cite me\"."
---

# SEO + GEO end to end

One method that brings together what SEO and GEO tools do separately: Search Console connectors, crawlers, AI visibility trackers, keyword tools, writers, local tools, link checkers and WordPress agents. It applies their methods with the sources available in the session (Semrush, Search Console and GA4 through a connector or the browser, PageSpeed, the site itself, AI assistants tested in the browser).

For a quick one-pass score, use `seo-geo-audit`. For an industry-led engagement, use `seo-agency`.

## 0. Non-negotiable rules

These rules settle conflicts between tools. They come before everything else.

1. **Impact before score.** A score out of 100 is only a thermometer. Prioritise by the clicks, leads or revenue at stake, never to gain audit points.
2. **First-party data before estimates.** Trust Search Console and GA4 first, then Semrush and other keyword databases, then estimates. When two tools give different volumes, keep the order of magnitude and say so, without choosing the convenient figure.
3. **Every statement carries a label**: [observed] (seen in a source, with the link or URL), [calculated] (give the formula), [inferred] (hypothesis to check), [not retrieved] (say why). No invented figure. A fact about how Google or an AI tool works is quoted from a primary source: Google Search Central documentation, official statement, patent. Otherwise write "to check".
4. **Every change follows the same cycle: propose, apply, log, retest.** Each fix is logged (date, URL, before, after, reason), checked live after it is applied, and can be undone.
5. **The site owner sets the level of autonomy.** Ask for it at the start. Without an answer, propose and wait. Anything that goes outside is always approved first: a new article, an email, a campaign, a link request, a post. On a customer's site, stay read-only until the customer has agreed in writing.
6. **Quality before volume.** Never publish AI articles in series. Each piece brings something real: data, experience, example, firm opinion. It also passes the check for AI tells (`humanize-content` if available).
7. **No risky shortcuts**: no bought link without rel="sponsored", no PBN, no forced indexing service, no hidden content, no doorway page, no fabricated review.
8. **Authorised sites only.** Public pages can be audited freely, but change only sites for which you have access and approval.

## 1. Framing (5 minutes, once per site)

Retrieve or ask for:
- the domain, CMS and page builder (WordPress, Elementor, Rank Math or Yoast, Shopify and so on);
- the business goal and the conversion that matters (form, call, purchase, booking);
- the language, the country, and the local area if any;
- 3 to 5 real competitors (those who take customers, not necessarily those who rank);
- the autonomy rule (see 0.5).

Then list the sources available: connectors, accounts open in the browser, Semrush credits. What is missing is noted [not retrieved] with the access it would need.

## 2. Modules

Run one module or all of them, depending on the request. For a full audit the order is A → B → C → D → E, then F and G if relevant, then H and I.

### A. Performance diagnosis (Search Console + GA4)
- **Quick wins**: queries in positions 4 to 20 with many impressions, and pages whose CTR is below the site's own CTR curve (calculated from its own Search Console, not a generic curve). Estimated gain = impressions × (expected CTR − current CTR) [calculated].
- **Content decay**: pages whose clicks fall by more than 20% against the same period of the previous year or the peak, separating the position effect from the CTR effect.
- **Cannibalisation**: one query sending impressions to at least two URLs, or whose ranking URL changes often. Decide to merge, differentiate or canonicalise.
- **Cause of a traffic drop**, in this order: broken tracking? deindexing or technical error? seasonality (compare year on year)? Google update (check dates in the official dashboard)? specific pages or queries? stable impressions but falling CTR, which suggests an AI Overview or another SERP feature? a competitor?
- **Brand and non-brand** separated, otherwise the brand hides reality.
- **Pages that convert**: cross organic landing pages with GA4 conversions. A page with little traffic that converts is worth more than a page with a lot of traffic that does not.
- **AI traffic in GA4**: referrers chatgpt.com, perplexity.ai, claude.ai, gemini.google.com, copilot.microsoft.com.
- **History**: Search Console keeps only 16 months. Offer a monthly export to a sheet owned by the site owner.

### B. Technical audit
- Indexability: HTTP status, noindex, canonicals, robots.txt, sitemaps (declared, read by Google, no URLs in error), orphan pages, redirect chains and loops.
- Tags: title, meta description, single H1, Hn, image alt, Open Graph, Google snippet preview on desktop and mobile.
- Structured data: presence, validity, consistency with visible content (Organization, LocalBusiness, Article, FAQ, Product, BreadcrumbList, Person).
- Performance: real Core Web Vitals (CrUX) before lab measures (Lighthouse); heavy images; render-blocking scripts.
- Security basics: HTTPS, mixed content, security headers.
- Accessibility: contrast, labels, heading order (WCAG 2.2).
- **Each finding gives** the URLs where it was seen, severity, estimated impact and the exact fix (the HTML tag or the precise setting, with the source of the proposed value).
- Compare with the previous audit to show what was fixed, what appeared and what regressed.

### C. Visibility in AI answers (GEO)
- **AI robot access**: check robots.txt **and** the server's real answer. A firewall or Cloudflare can block what robots.txt allows. Separate three families: search robots or those fetching on a user's request (OAI-SearchBot, ChatGPT-User, PerplexityBot, Claude-SearchBot, Claude-User), which must be allowed in order to be cited; training robots (GPTBot, ClaudeBot, Google-Extended and so on), which the owner may choose to block; and Googlebot, on which AI Overviews depend. The list changes: check it at each audit.
- **Citation test**: write 10 to 20 real customer questions, from the most general to the closest to purchase. Put them to ChatGPT, Perplexity, Claude, Gemini and Google (AI Overview or AI Mode) through the browser. Note: brand cited or not, rank, competitors named instead, sources cited. This gives a share of voice [observed, on the test date].
- **Page citability**: direct answer in the first lines, clear definitions, sourced and dated figures, identifiable author with their expertise, tables and lists, FAQ faithful to real questions, consistent brand entity everywhere (site, Google Business Profile, LinkedIn, directories).
- **Citation gaps**: the sources AI tools cite on the subject (articles, directories, Reddit, comparisons) are places to obtain a presence.
- **llms.txt**: it can be written from the real pages, but its effect is not proven. Present it as a cheap option, never as a lever.

### D. Keywords and competition
- Start from the real Search Console queries, then widen with Semrush or another database: volume, CPC, difficulty, trend, intent.
- Live SERP for each priority keyword: type of pages ranking, features present (AI Overview, People Also Ask, local pack), what the top 5 cover.
- **Competitor gap**: topics competitors cover and the site does not, sorted by business intent.
- **Search journey**: the customer's questions at each stage (problem, solutions, comparison, choice of provider, purchase), on Google, in AI tools, on LinkedIn and Reddit.
- **Topic clusters**: a pillar page and its supporting pages, with an internal linking plan.

### E. Content
- **Brief**: intent, distinctive angle, questions to cover, entities and subtopics covered by the top 5, what they lack (information gain), first-party data to add, internal links, schema.
- **Writing** in the brand's voice (brand sheet if there is one). No invented figure: each piece of data is sourced, or replaced by a question to the owner.
- **Check before delivery**: coverage against the top 5, direct answer first, AI tells, facts verified, title and meta written for the click.
- **Refreshing an existing page** (often more profitable than a new page): page audit, comparison with the 5 best ranked, approved plan, rewrite, visible update date, new indexing request in Search Console.
- **Titles and metas in bulk**: before/after table, with the reason for each change.

### F. Local (if the client serves an area)
- Complete Google Business Profile: categories, services, photos, posts, questions and answers.
- Reviews: volume, rating, pace, replies drafted for approval.
- Maps ranking on a geographic grid around the location, compared with competitors.
- Consistent name, address and phone in directories and citations.
- Useful local pages, never duplicated city pages.

### G. Links
- Referring domains of the site and competitors; links competitors have and the site does not.
- Check that a promised link really exists and whether it is dofollow or nofollow.
- Toxic or PBN risk of domains offered for sale.
- Strategy: press relations, citable content (studies, data, tools), partners, serious directories. Every paid link carries rel="sponsored".

### H. Fixes and publication
1. Propose the batch of fixes, prioritised (section 3).
2. Apply what the autonomy rule allows, through the CMS interface (`wordpress-elementor-webmaster` if available), with no added code.
3. Log each change: date, URL, before, after, reason, expected result.
4. Retest live: clear caches, reload the public page, validate the schema, inspect the URL in Search Console and request indexing if the page is new or has changed a lot. IndexNow for Bing if available.
5. Annotate the date so the effect can be measured 2 to 6 weeks later.

### I. Monitoring and reports
- **Short weekly report**: organic clicks, impressions and conversions compared with the previous week and year; notable gains and losses; AI share of voice if measured; what was done; the next 3 actions.
- **Regression watch**: missing tags, 404 or 5xx pages, accidental noindex, changed robots.txt, broken sitemap, degraded Core Web Vitals.
- **Effect of changes**: link each logged change to the trend of the page concerned.
- **Customer report**: readable by a business owner, with the business consequence first and the jargon in an appendix.

## 3. Prioritisation

Priority = estimated gain (clicks, leads or money) × confidence (observed > calculated > inferred) ÷ effort.

Always deliver **the 3 priority actions first**, then the rest in batches: blocking technical issues, quick wins, content, GEO, local, links. Whatever blocks indexing or conversion comes before everything.

## 4. Format of deliverables

- Summary first: the state in one sentence, the 3 actions, the expected gain.
- Each finding follows the same model: what, where (URL), evidence, impact, exact fix, status (to do, done, checked).
- The deliverable goes where the owner keeps documents. Do not create a new file if a tracking file already exists.
- Raw data (Search Console exports, crawls) is analysed with code, never summarised by hand.

## 5. When tools contradict each other

- **Autopilot or human approval**: the autonomy rule decides (0.5).
- **Read-only or direct fixes**: read-only by default on a site that was not entrusted to you; direct fixes on an entrusted site, with a log and a way back.
- **Open to AI robots or protect content**: allow search and citation robots; training is the owner's choice, to be explained clearly.
- **Volume or quality**: quality. One article a month that wins beats one a day that dilutes the site.
- **Audit score or traffic**: traffic and conversions.
- **Figures that differ between tools**: first-party data wins; otherwise give a range and say so.
- **Fast indexing**: official channels only (Search Console, IndexNow), never a third-party service.

## 6. Never

- Invent a figure, quote, customer review or AI test result.
- Present a hypothesis as a fact, or an unproven effect (llms.txt, reading time, keyword density) as a certainty.
- Change a site without being able to undo it or say what changed.
- Publish or send anything outside without the planned approval.
- Type a password or credentials for the owner.
