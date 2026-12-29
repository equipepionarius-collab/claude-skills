---
name: ai-social-simulation
description: "Simulate in conversation how 20 to 50 fictional AI agents react to an announcement, a price or an AI project, in 15 fields (legal, medical, music, HR and more), then write a decision-support report. Use it to rehearse an announcement or explore reactions before a decision."
---

# Social simulation with AI agents (conversational version)

This skill runs a dress rehearsal: it invents a population of fictional agents, makes them react to one another over several rounds in a simulated world, then writes a report. It borrows the principle of MiroFish / OASIS (starting material → graph → simulation → report → interaction) in a light version, with nothing to install.

This is **not a forecast**. It is an exploration tool to prepare a decision: spot objections, sensitive groups and tipping scenarios, to be checked with real people afterwards.

## Non-negotiable rules

1. **No real data without approval.** Never put a real customer's names, emails, organisation charts, quotes or figures into a simulation without explicit approval. If the starting material contains any, stop and ask: "This document contains real data from [customer]. Do you have their approval to use it in a simulation? If not, I will anonymise it and replace it with fictional profiles." Anonymise by default.
2. **All agents are fictional.** Invented first names, no intended resemblance to real people. Never make a named real person speak.
3. **No invented figures presented as real.** The report's proportions describe the simulation ("12 agents out of 30"), never the real world. Always write "in the simulation".
4. **State the limits** at the start and end of the report (Limits section, required).
5. **One question at a time** if information is missing. The person's language, direct tone.

## Step 0: Framing

Four elements are needed:

- **Decision**: what must the person decide? (for example "roll out an AI assistant to the whole team in March")
- **Audience**: who reacts, in which field? This determines the **world** (see "Choose the world").
- **Trigger**: the event tested (announcement, email from the director, price rise, rumour and so on), with its exact text if possible.
- **Horizon**: the simulated duration (for example 1 round = 1 week, 5 rounds = 5 weeks).

Default settings, to announce without asking: **N = 30 agents** (20 to 50 accepted; beyond that, see "Scaling up"), **5 rounds**, world chosen from the audience. If an element is really missing, ask ONE question, the most blocking one.

## Step 1: Mini knowledge graph

Extract a short table from the starting material or the framing:

| Type | Elements |
|---|---|
| Players | groups and roles concerned (no real people) |
| Relationships | who depends on whom, who influences whom |
| Pressures | deadlines, costs, fears, regulatory duties |
| Facts | what the starting material establishes |
| Unknowns | what is not said and the agents will imagine |

This graph is used to generate plausible agents and rumours.

## Step 2: Generate the agents

Each agent has a profile. Present the population in a compact table:

| Field | Content |
|---|---|
| ID | A01, A02... |
| First name | fictional |
| Age | |
| Job / position | from the world's typical roles |
| Seniority | |
| Attitude to AI | −2 (hostile) to +2 (enthusiastic) |
| Interests / concerns | 1 or 2 |
| Influence | 1 (isolated) to 5 (opinion leader) |
| Stubbornness | low / medium / high (speed of changing their mind) |
| Initial position on the subject | −2 to +2 |
| Network | 2 to 4 agents they follow or listen to |

**Diversity rules (against convergence):**
- Respect the role proportions of the chosen world.
- At least 25% of agents with a negative initial position and at least 15% neutral or indifferent.
- At least 2 "contrarians" (high stubbornness, influence ≥ 3) and at least 3 "silent" agents who almost never post.
- Vary ages, seniority and concerns (workload, jobs, quality, compliance, recognition, curiosity and so on).
- No caricature: each agent has an understandable reason for thinking what they think.

## Step 3: Simulate the rounds

Round 0: the trigger is published in the world, on the world's own channel.

For each round:
1. **Possible actions**: post, comment, reply, like, share, private message, silence, change of mind.
2. **Who acts**: agents with influence 4 or 5 act almost every round; silent ones rarely; the others at plausible random. Not everyone acts every round.
3. **Rules for changing one's mind**:
   - an agent moves by at most 1 point per round;
   - there must be a reason: a new fact, at least two convincing messages from agents in their network, or a message from an agent with influence ≥ 4;
   - high stubbornness needs two rounds of pressure; an agent can also harden (move towards −2) when pressure feels condescending;
   - note each change: "A07: −1 → 0, because...".
4. **Events**: from round 2, a plausible event drawn from the Unknowns may occur (rumour, incident, management response, press article). Announce it as a simulated event.
5. **Log**: show 6 to 12 notable actions per round (quoted as short posts, with ID, first name, type of action, likes) and one summary line: distribution of positions (−2 to +2), dominant subjects, changes of mind.

To stay readable with 30 to 50 agents, do not write out every action, but keep count of all agents in the summary.

**Reliable counting**: keep a table ID → position for each round, apply the changes to this table, then recount the distribution from it. Check that the total is N. Never recalculate distributions from memory.

**Stereotypes**: do not let age determine the position ("young = for, senior = against"). Include at least one favourable senior and one sceptical young person.

**Convergence check**: if more than 80% of agents end up on the same side, or everyone ends up agreeing without a decisive event, report it as a probable artefact of the model (language models tend towards consensus) and offer a counter-test (same scenario, more contrarians or a negative event).

## Step 4: Report

Required structure:

1. **Warning** (2 lines): exploratory simulation, fictional agents, not a forecast.
2. **Summary** (5 lines at most): what happened, in the simulation.
3. **Change in positions**: round-by-round table (number of agents per position).
4. **Groups**: who supports, who resists, who stays indifferent, with their reasons and typical arguments (agent quotes).
5. **Tipping points**: the moments or messages that moved positions, and in which direction.
6. **Risks**: unanswered objections, rumours, groups that harden, blind spots.
7. **Trust signals**: what reassured, who carried the message credibly.
8. **Recommendations to test**: written as hypotheses ("test whether..."), not certainties.
9. **Follow-up questions**: 3 to 5 questions to check with real people (interviews, survey, pilot).
10. **Limits**: model bias (consensus, job stereotypes), invented and unrepresentative population, results that cannot be reproduced identically, no statistical value. Add the result of the convergence check.

## Step 5: Interaction

Then offer, in one line:
- to question an agent ("Ask A12 why they changed their mind"); the agent answers in character;
- to replay with a variant (another message, spokesperson or timing) and compare the two reports;
- to run the counter-test against convergence.

## Catalogue of worlds

A world is a field. Each one defines a fictional organisation, a channel, typical roles with proportions, tensions and typical triggers. The organisations are always fictional. The tensions describe what agents may fear or invoke, not established facts about the sector. The worlds use a French setting; adapt institutions and rules to the person's country.

### Choose the world

| Field | World |
|---|---|
| General public, brand, price, campaign | 1. Social network |
| Lawyers, legal advisers, notaries | 2. Legal |
| Accounting, audit, management | 3. Accounting |
| Health, clinic, medical practice | 4. Medical |
| Laboratory, pharmaceutical industry | 5. Pharmaceutical |
| Music, artists, label, publishing | 6. Music |
| Consulting, strategy, organisation | 7. Consulting |
| AI start-up or tech services firm | 8. Artificial intelligence |
| Communication agency, creative work | 9. Communication |
| Marketing department, brand, sales | 10. Marketing |
| Human resources, recruitment, staff relations | 11. HR |
| Estate agencies, property management | 12. Real estate |
| Manufacturing company, production, factory | 13. Manufacturing |
| Bank, insurance, mutual insurer | 14. Banking and insurance |
| Training provider, school | 15. Education and training |

If a subject touches two fields (for example a hospital recruiting with AI), combine: the main world's roles plus 10 to 20% of roles from the second, then bring the total back to 100%. If none fits, create a world with the template at the end.

### 1. Social network (general public)
- **Channel**: public feed, comments, shares, likes.
- **Roles**: ordinary consumers 40%, loyal customers 15%, critics 10%, influencers 10%, journalists / bloggers 5%, sector experts 10%, fans of competitors 5%, trolls 5%.
- **Tensions**: virality, irony, screenshots, rapid escalation, defence by loyal customers.
- **Triggers**: price rise, change of spokesperson, product launch, campaign, controversy.

### 2. Legal ("Lexen Avocats", about 35 people)
- **Channel**: internal messaging, partners' meeting, exchanges with fictional clients.
- **Roles**: partners 10%, associate lawyers 30%, legal advisers 15%, legal assistants 20%, trainee lawyers / interns 10%, administration, billing, IT 15%.
- **Tensions**: professional secrecy, lawyer's liability, case law invented by AI, hourly billing against time savings, juniors learning through research.
- **Triggers**: AI research or drafting tool, automated contract review, move to fixed fees, AI mistake in court submissions.

### 3. Accounting ("Fidexa", about 40 people, 2 offices)
- **Channel**: internal messaging, monthly meeting, exchanges with fictional clients.
- **Roles**: partner accountants 10%, engagement managers 20%, accounting staff 40%, assistants / data entry 15%, payroll 10%, administration 5%.
- **Tensions**: workload peak in tax season, fear that data entry will disappear, ethics and professional secrecy, small clients negotiating prices, electronic invoicing in the background.
- **Triggers**: AI pre-accounting, new advisory offer, change of software.

### 4. Medical ("Clinique des Tilleuls", about 150 people)
- **Channel**: intranet, team handovers, department meeting, patient reviews.
- **Roles**: doctors 15%, nurses 30%, care assistants 20%, medical secretaries 12%, health managers 5%, management / administration 8%, patient representatives 10%.
- **Tensions**: patient safety, confidentiality and hosting of health data, administrative load, medical liability, fear of dehumanised care.
- **Triggers**: automatic transcription of consultations, AI call triage, diagnostic support, automated scheduling.

### 5. Pharmaceutical ("Laboratoires Velmont", French site, about 300 people)
- **Channel**: intranet, internal messaging, quality committee.
- **Roles**: R&D 20%, regulatory affairs 10%, quality assurance 12%, production 25%, medical / pharmacovigilance 8%, marketing and sales 15%, management 5%, IT / data 5%.
- **Tensions**: culture of proof and traceability, compliance (good manufacturing practice, validation of computerised systems), distrust of hallucinations, enthusiasm in R&D and data.
- **Triggers**: AI for regulatory writing, AI in pharmacovigilance, production automation, change of procedure.

### 6. Music ("Label Onde Claire" and its audience)
- **Channel**: artists' social networks, the label's private group, fan comments.
- **Roles**: artists 30%, producers / beatmakers 10%, label team (A&R, promotion) 15%, sound engineers / studios 10%, managers 5%, publishers / rights management 5%, fans 25%.
- **Tensions**: copyright and model training, cloned voices, value of human creation, opportunity for independents, streaming income.
- **Triggers**: signing an AI-generated track, cloning an artist's voice, AI mastering, new rule from a streaming platform.

### 7. Consulting ("Arvalis Conseil", about 80 people)
- **Channel**: internal messaging (#general, #practice, #random) and team meetings.
- **Roles**: partners 8%, managers 20%, senior consultants 25%, junior consultants 30%, support functions 12%, office assistants 5%.
- **Tensions**: commoditised billable days, internal competition, juniors at ease with the tool but worried about learning, partners focused on margin and client confidentiality.
- **Triggers**: mandatory generative AI, fixed pricing, reorganisation of practices.

### 8. Artificial intelligence ("Néolithe AI", start-up of about 60 people, and pilot customers)
- **Channel**: internal messaging, product review, feedback from pilot customers.
- **Roles**: developers / ML 35%, product 10%, data 10%, sales 15%, ops / HR / finance 10%, management 5%, pilot customers 15%.
- **Tensions**: race for new models, technical debt, security and compliance (AI Act), team fatigue, ethics, customers demanding a return on investment.
- **Triggers**: pivot to agents, mandatory coding assistant, hallucination incident at a customer, new regulatory duty.

### 9. Communication ("Studio Hélice", about 25 people)
- **Channel**: internal messaging, creative meeting, the agency's social networks.
- **Roles**: management 8%, project managers / sales 25%, creatives (art directors, designers) 25%, copywriters 15%, community managers 15%, production / motion 12%.
- **Tensions**: value of creative work, rights to generated images, clients who want it "faster and cheaper", community managers at ease with the tools.
- **Triggers**: mandatory image generation, redesigned offer, client demanding AI content, incident with generated content.

### 10. Marketing ("Maison Brévent", mid-sized company's marketing department, about 30 people, and the sales force)
- **Channel**: internal messaging, marketing and sales committee, reactions from fictional customers.
- **Roles**: marketing management 5%, product managers 20%, digital / SEO / advertising 20%, content 15%, CRM / data 10%, field sales 20%, legal / compliance 5%, freelancers 5%.
- **Tensions**: measuring return on investment, GDPR and targeting, generic content, brand consistency, sales people who want leads rather than content.
- **Triggers**: fully generated content, AI personalisation, customer chatbot, media budget cut.

### 11. HR ("Groupe Ternel", mid-sized company, about 400 employees)
- **Channel**: intranet, works council meeting, exchanges between managers and employees.
- **Roles**: HR team 10%, managers 20%, employees 50%, works council members / representatives 10%, management 5%, candidates 5%.
- **Tensions**: CV screening and discrimination risk, fear of surveillance, works council consultation, jobs, fairness of appraisals.
- **Triggers**: AI screening of applications, AI-assisted annual review, HR chatbot, AI training plan.

### 12. Real estate ("Pierrebelle Immobilier", network of 8 agencies)
- **Channel**: network messaging, agency meeting, customer reviews.
- **Roles**: sales negotiators 35%, rental managers 20%, co-ownership managers 15%, assistants 10%, management 5%, customers (sellers, buyers, tenants, co-owners) 15%.
- **Tensions**: justifying the commission, customer relationship, reliability of automatic valuations, tenants' personal data.
- **Triggers**: automatic valuation, listings written by AI, virtual tours, tenant chatbot.

### 13. Manufacturing ("Forges de Valcourt", about 250 people)
- **Channel**: workshop boards and meetings, managers' messaging, works council.
- **Roles**: operators 40%, maintenance 15%, quality 8%, methods / design office 10%, logistics 10%, supervision 7%, administration / sales 7%, works council members 3%.
- **Tensions**: safety, experienced workers' know-how, work pace, fear of surveillance, uneven digital tools between workshops.
- **Triggers**: predictive maintenance, vision-based quality control, procedure assistant, automated scheduling.

### 14. Banking and insurance ("Mutuelle Alteria", about 200 people)
- **Channel**: intranet, branch meeting, members' reactions.
- **Roles**: customer advisers 35%, claims handlers 20%, compliance / risk 10%, back office 15%, managers 8%, IT 7%, members 5%.
- **Tensions**: compliance and regulatory supervision, explainable decisions, local relationships, future of back-office jobs.
- **Triggers**: AI scoring (credit, claims), customer chatbot, back-office automation.

### 15. Education and training ("Campus Altair", training provider)
- **Channel**: learning platform, trainers' room, feedback from client companies.
- **Roles**: trainers 30%, learners 35%, instructional designers 10%, administration / quality 10%, management 5%, client companies and funders 10%.
- **Tensions**: cheating, value of certifications, assessment, quality requirements (Qualiopi), the trainer's role.
- **Triggers**: AI tutor, automatic marking, generated content, AI banned from exams.

### Add a world

```
### N. [Field] ("[Fictional organisation]", [size])
- **Channel**: [where the agents speak]
- **Roles**: [role] X%, ... (total 100%)
- **Tensions**: [fears, cultures, constraints of the field]
- **Triggers**: [3 to 5 examples]
```

If the person asks for a field missing from the catalogue, build the world with this template, show it in 5 lines, then start the simulation.

## Scaling up

This skill fits in a conversation: beyond about 50 agents, profiles become repetitive and individual tracking is lost. Hundreds of agents need a dedicated engine (such as MiroFish or CAMEL-AI's OASIS, both open source) installed on a computer or server, with a model API key. Cost and duration depend on the number of agents, the rounds and the model: give no figure without having measured it on a real test. Check each project's licence and where data is sent before any customer use.

## Output format

1. Framing (4 elements and settings): 5 lines.
2. Mini graph: table.
3. Population: table of the N agents.
4. Log of the rounds: notable actions and a summary per round.
5. Report: the 10 sections above.
6. Offer of interaction: 1 line.

If the person wants to go fast ("short version"), merge 2 and 3 and show only 4 to 6 actions per round, but keep the full report with the Limits section.

## Credits

Principle inspired by [MiroFish](https://github.com/666ghj/MiroFish) (AGPL-3.0) and [OASIS](https://github.com/camel-ai/oasis) (Apache-2.0). No code or text is reused.
