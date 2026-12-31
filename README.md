# Neda Vacheva — product work, in public

Hi there, I'm Neda!

I'm a fintech professional passionate about connecting business opportunities, customer needs, technology and AI.

This repo holds a selection of products and skills I’ve built. Some are prototypes, and others are live. Each started with a real problem I wanted to solve.

I also share each project’s write-up, what I built, who it’s for, how it works, guardrails and evals.

---

## Projects

### 🚀 [ActionPilot](./actionpilot) — Turning messy emails into actions

🏆 **Top 5 of 350 teams** at the AI Agent Buildathon, and featured on [Product Compass](https://go.productcompass.pm/gallery/9338100b-3a28-4c7b-817f-09a6cd4005bc).

An AI execution layer on top of email, it turns messy emails into clear next steps and tasks in Trello.

Email summarizers help you read faster; ActionPilot creates execution artifacts (tasks, follow-ups, reminders) and drives follow-through.

**Core hypothesis:** email is high-frequency, high-fragmentation work — and the “cost” isn’t reading, it’s turning messages into execution without dropping balls.

**Built in:** a 10-day AI Buildathon, with [Deeksha Sharma](https://www.linkedin.com/in/deekshasharma-pm) · **Stack:** Gmail, n8n, GPT-4o-mini, Lovable, Trello · **Status:** prototype, not deployed

`Suggest → Preview → Approve → Execute` · `Extractor / verifier agent split` · `Schema-validated output + confidence scoring` · `Four-layer code assertions` · `Hard fail vs. clarification routing` · `Idempotent execution, no silent failures`

**→ [Read the full write-up](./actionpilot)**

---

### 📡 [Scout](./competitive-intelligence): competitive intelligence as a capability, not a prompt

An always-on intelligence pipeline that continuously finds, filters, verifies and accumulates the few market signals that matter — sending decision-makers a briefing they can trust while building a growing knowledge base of market intelligence.

The system monitors 30+ competitors continuously — feeds pulled daily, full search sweeps twice a week. In a typical two-week cycle, it processes approximately 2,700 raw articles and reduces them to around 10–15 vetted signals — selected specifically for their relevance to target customers, markets, products and competitive priorities.

The value is the intelligence infrastructure around the AI: continuous collection, ~99% noise reduction, business-specific relevance, evidence traceability, independent validation, human approval, automated delivery and an intelligence base that compounds over time.

**Built:** solo, end to end · **Runtime:** n8n, Supabase (Postgres + RLS), Lovable, OpenAI, Brave Search · **Built with:** Claude Code, Codex, Cursor · **Status:** live in production, shipped July 2026

`Generator / validator separation` · `Golden-dataset + code-assertion evals` · `Grounded generation, rule-based entity gating` · `Cheap filters before expensive models` · `Deterministic where possible, probabilistic where necessary` · `12 workflows, ~90 nodes`

**→ [Read the full write-up](./competitive-intelligence)**

---

### 📥 [Digest](./digest) — Turn AI content into experiments you can run at work

I built Digest because I couldn’t keep up with the AI content I am subscribed to or the articles and videos I saved. The backlog kept growing, and even when I found a useful idea, I rarely tried it on a real task.

Digest turns newsletters, articles, and videos into a short briefing and connects the most relevant ideas to a task you’re already working on. It suggests up to two experiments you can run in under 30 minutes, each with a clear way to tell whether it helped.

**Built:** solo · **Tested:** YouTube in Claude Code, videos without captions in Codex · **Status:** personal tool in use since March 2026. MIT-licensed release in preparation.

`Task and outcome confirmation` · `Source-linked experiments with success checks` · `YouTube with captions + local video without a transcript` · `Gmail sender allowlist` · `Save before marking sources as processed` · `Transcript-cleaning tests` · `Opt-in experiment feedback + automated review checks`

**→ [Read the full write-up](./digest)**

---

## Get in touch

💼 [LinkedIn](https://linkedin.com/in/nedavacheva)

---

<sub>Code and documents here are from personal and hackathon projects. Anything built with a teammate is credited in that project's write-up.</sub>
