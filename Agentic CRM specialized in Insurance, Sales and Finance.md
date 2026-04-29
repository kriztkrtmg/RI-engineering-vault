
Inspiration: https://www.actively.ai/

Renegade already has insurance context and can start with more specific workflows focused on insurance. 
AMS is Amplo( previously veruna) that maintains carrier downloads, the alternative to AMPLO is RPA to entire carriers. 

Refine the idea more. 

[[salesforce]] [[aria]]

# Actively.ai — Complete Platform Deep Dive & Blueprint for Renegade

Here is everything you need to know about Actively.ai, how it works, what makes it powerful, and how you could replicate/adapt it for your own independent product.

---

## What Is Actively.ai?

Actively is an **AI-native Go-To-Market (GTM) platform** built around a single radical idea: instead of giving your sales team AI tools to work accounts, you give every account its own dedicated AI agent — a "Per-Account Agent™" — that works 24/7/365 throughout the entire prospect and customer lifecycle. They call this paradigm **"Intelligence-Led Revenue."**

Their tagline: _"Every Account. Always Worked."_

They just closed a **$45M Series B** (co-led by TCV and First Harmonic) and **Forbes profiled them** (April 28, 2026) as part of a new wave challenging Salesforce with AI agents. They now have **tens of millions of per-account agents in production** for enterprise customers.

---

## The Core Problem They're Solving

Traditional revenue orgs are **human-led**, meaning:

- One rep reactively covers 200+ accounts. Most accounts are never truly "worked."
- Critical signals get missed — champion going dark, competitive threat, usage drop, missed follow-up.
- Context is scattered across 10+ tools (Salesforce, Slack, email, call recordings, Gong, etc.).
- When reps leave or territories shift, all the learned context evaporates.
- Forecasting is based on CRM fields + manager summaries, not real-time account intelligence.
- Best practices live in top reps' heads, not in the system — making performance highly uneven.

**Salesforce specifically** is called out as a "system of record" that captures _outcomes_ (stage, amount, close date) but not _decision traces_ — why things moved, what was considered, what signals were missed. In the agent era, that gap is fatal.

---

## The Platform Architecture — 4 Core Products

### 1. Agent Inbox

The surface where agent-completed work appears every morning when a rep logs in. Agents have already:

- Done account research overnight
- Drafted emails and outreach
- Prepared meeting briefs
- Flagged pipeline risks
- Prioritized opportunities by urgency with reasoning attached

Reps don't do the work — they **review, approve, and act**. It integrates with Salesforce, Slack, and Claude (Anthropic's MCP).

### 2. Assistant

A conversational interface to your agents' intelligence. Think of it as a "ChatGPT for your accounts" but backed by deep, persistent, continuously-updated context on every single account. You can ask: "What's the risk on the Acme deal?" and get back a finished brief, email draft, or deck — not just a generic answer. It has:

- On-demand account intelligence at any funnel stage
- Continuous learning/memory across the org
- Access via MCP (Model Context Protocol) so it works from any surface

### 3. Watchtower

A live, agent-driven intelligence dashboard for **revenue leaders and CROs**. Key features:

- Territory-wide view of every account rolled up, updated continuously by agents (not stale CRM data)
- Proactive risk flagging: champion gone dark, competitive mention, usage drop, missed follow-up — detected the moment it happens
- Performance analytics: which reps are executing best practices, where coaching has leverage
- No more reactive forecasting or end-of-quarter surprises

### 4. API Platform

Lets internal engineering/AI teams embed the same per-account agent intelligence into any internal tool, CRM view, Slack alert, or custom application. Key benefits:

- 5x faster GTM AI use case deployment
- Lower compute costs through strong state and memory management
- Unlocks new use cases in days vs. weeks
- Actively's MCP protocol for universal access

---

## The Technology: Context Graphs + Per-Account Agents

This is the deepest technical insight from their own blog, written by co-founder Anshul Gupta:

**The Context Graph** is an account's _lived history_ represented as a sequence of decisions over time. Not just what happened but:

- What decisions were made and why
- What alternatives were considered
- Which stakeholders drove outcomes
- What exceptions occurred (pricing, legal, procurement)
- The causal chain: _this stakeholder shift → that deal slip_

Every interaction, call transcript, email, Slack thread, deck, RFP, and CRM update is connected into one continuous account-level record that compounds over time.

**Why Per-Account Agents (not workflow agents)?** Most current AI sales tools are "workflow agents" — they run a narrow task, produce an output, and disappear. There's no continuity. They can't build a context graph because they don't persist.

Actively's agents are **long-running, goal-directed, context-dense** — they persist with the account from first SDR touch to renewal to expansion. They capture the decision trace continuously: what they recommended, what the rep accepted/edited/rejected, and what happened next. That feedback loop becomes training signal. Over time, the org's collective intelligence compounds globally, not just locally in individual reps' heads.

---

## Solutions by Role

- **CRO:** Stop managing revenue reactively. See what's working, what's stalling, where to double down — across the entire org, not just what rolls up to you.
- **Account Executive:** Every deal has an agent working it 24/7, researching, surfacing risks, building the close plan. AEs focus on selling conversations, not stitching context across 15 tools.
- **SDR:** Know who to reach out to and how before you open your laptop. Agents monitor signals, prioritize accounts, draft outreach.
- **Internal AI Teams:** Build on Actively's API as a foundation rather than standing up your own agent infrastructure from scratch. Ship new use cases in days, not months.

---

## Customer Proof Points (Enterprise Scale)

|Company|Result|
|---|---|
|**Ramp**|23% higher win rates; drove "tens of millions in closed-won revenue"; grew to 50,000+ customers|
|**Ironclad**|>$10M in qualified pipeline with a leaner team|
|**Verkada**|2x rep productivity|
|**Justworks**|35% increase in SDR revenue attainment; 3.7x higher closed-won rates on Actively-recommended contacts|
|**Greenhouse**|54% increase in pipeline per rep; 50% reduction in ramp time|
|**Samsara**|2x conversion rates; accelerating entire GTM AI roadmap on Actively's API while saving millions in compute costs|

---

## What Makes It Defensible (Moat Analysis)

Their competitive moat is built on three compounding layers:

1. **Data / Context Accumulation:** The longer agents run on an account, the richer the context graph. This becomes a proprietary dataset that's specific to how _your company_ sells — not generic AI that any competitor can replicate.
2. **Decision Trace Capture:** Because agents sit in the execution path, they capture every rep decision (accepted, edited, rejected recommendations), which becomes continuous training signal. The system gets smarter the more it's used.
3. **Enterprise Deployment Model:** They embed Agent Product Managers and Forward-Deployed Engineers directly with customers. This is a high-touch, high-trust relationship that makes switching very painful.

---

## How to Build "Renegade" — An Independent Version of This

Here is a concrete blueprint based on everything I've gathered:

**Core Architecture to Replicate:**

The foundational architecture is a **persistent, per-entity agent** (in your case, replace "account" with whatever your core entity is — could still be accounts, or could be customers, candidates, properties, etc.) with three layers:

**Layer 1 — Context Ingestion Engine** Build an integration layer that continuously pulls from all relevant sources: CRM (Salesforce/HubSpot), email (Gmail/Outlook), call recordings (Gong/Chorus), Slack/Teams, documents (Google Drive/Notion), product usage data, and external signals (LinkedIn, news, intent data). All of this gets unified into a per-entity context graph stored in a vector + graph database (e.g., Neo4j + Pinecone/Weaviate).

**Layer 2 — Persistent Agent Runtime** Each entity (account) gets a long-running agent process with:

- Persistent memory/state management (not stateless API calls)
- A continuous monitoring loop that watches for signals
- A "next best action" engine that reasons over context + org playbooks
- A feedback capture layer that records what humans do with recommendations

**Layer 3 — Surface Layer (Inbox, Chat, Dashboard, API)**

- An **inbox** where completed agent work surfaces each morning
- A **chat interface** (Assistant) backed by the context graph
- A **dashboard** (Watchtower equivalent) for leadership with aggregated signals
- A **REST/MCP API** for embedding intelligence anywhere

**Key Technical Stack Choices:**

- Agent framework: LangGraph or custom orchestration for long-running persistent agents
- Memory: Combination of episodic memory (vector store) + structured state (graph DB)
- LLMs: Claude or GPT-4o as reasoning backbone, with fine-tuning over time on your decision traces
- Integrations: Fivetran or custom webhooks for data ingestion
- Auth/access: Build a multi-tenant architecture from day one

**The Differentiator to Build in from Day 1 for Renegade:** Unlike generic AI assistants, your value prop must be **continuity + compounding context**. The system should learn from every human decision made on every recommendation. That feedback loop is what separates Actively from point solutions, and it's what you need to architect from the beginning.

---

## What Actively Does That Most Others Don't

To summarize the key insight that drives everything: the competitive advantage in the AI era won't come from better models (everyone gets access to the same Claude/GPT). It will come from **better context** — the proprietary knowledge a company accumulates about how it sells, what works, and why. Actively's entire platform is designed to capture, maintain, and compound that context. That's the architectural north star for Renegade.