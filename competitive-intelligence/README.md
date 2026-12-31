# Scout: competitive intelligence as a capability, not a prompt

> **Monitoring tells you what competitors are doing.**  
> **Competitive intelligence tells you what matters, why it matters, and retains the knowledge.**  
> **I built a tool that turns one into the other.**
>
> Scout is an always-on monitoring pipeline that continuously collects, verifies and analyses direct and indirect competitor moves, reducing the clutter to the few relevant signals that matter to your business.
>
> Scout removes the research overhead for Product teams, provides Leadership with a concise, trusted briefing every two weeks, while building an intelligence base that compounds over time.
>
>
> **This folder is documentation only:** product decisions, guardrails and evaluation. No code, workflow exports or configuration are published. [Why](#why-there-is-no-code-here).

**Built:** solo, end to end · **Status:** live in production, shipped July 2026

`Generator / validator separation` · `Golden-dataset + code-assertion evals` · `Grounded generation, rule-based entity gating` · `Cheap filters before expensive models` · `Deterministic where possible, probabilistic where necessary` · `12 workflows, ~90 nodes`

---

## The problem

### Product teams: the intelligence producer
**PMs need to know what competitors are doing and what it means for their product without the overhead.**

What happens **in reality:**

- **Competitor monitoring is done side of the desk:** Finding information is only half the work - signals, especially AI-generated, still need to be verified and interpreted.
- **The process is inconsistent:** When priorities compete for attention, competitor research is the first to drop.
- **Hard to build on over time:** One-off research and AI conversations produce snapshots rather than a structured body of competitive knowledge that can be queried and analysed later.

### Leadership: the intelligence consumer
**Decision-Makers only need the output: a reliable view of the competitive landscape - what matters, why it matters, and what requires strategic action.**

What happens **in reality:**

- **Insights are not delivered regularly:** they depend on Product teams having the time to research, analyse and share them.
- **There’s too much information:** Hard to distinguish signal from noise
- **Trends/Patterns are difficult to spot:** Individual updates don’t show the bigger picture or reveal patterns in competitor behaviour over time.
- **AI can be confidently wrong:** AI-generated intelligence can sound credible while being irrelevant, poorly sourced or inaccurate.

The gap is threefold. Product teams need intelligence without the research overhead. Leadership needs fewer, consistent, well-evidenced insights they can trust. The organisation needs competitive knowledge that is retained and builds over time.

> **Scout takes the heavy lifting out of competitive intelligence.**
>
> Product teams can focus on judgement rather than research, Leadership can focus on the signals that matter, and the organisation builds knowledge rather than losing it between cycles.

## Why not just ask / schedule with AI?

A chatbot searches, reads and answers "what have our competitors been doing?" in seconds. A PM can now schedule that same question for every Monday morning, so getting it regularly is no longer the hard part. Four things it still does not do:

**It only sees what is still there.** Small developments disappear from the news within days (an emerging move, a quiet pricing change, a hiring signal), only to become obvious when it’s too late to respond.

**It has no second opinion.** Asking a model to verify its own output can repeat or overlook the same unsupported claims and inaccuracies.

**It doesn’t connect the dots over time.** Each answer captures a moment, but does not reliably connect it to what came before. It cannot distinguish repeated news from repeated behaviour or spot emerging patterns.

**It fails quietly.** If a feed dies or a search gets blocked, nothing tells you. You get a short briefing, with no way to know whether it was a quiet two weeks or a broken pipeline.

## How the tool closes the gaps

**A signal is captured when it appears.** Collection runs daily; the briefing goes out every two weeks. A move that surfaced on Tuesday and was gone by Thursday still reaches you, early enough to decide what to do about it.

**It has a built-in second opinion.** A separate validation stage checks the AI’s work independently, and a human-in-the-loop makes the final call. The AI never grades its own work.

**It builds intelligence over time.** Every cycle adds structured, searchable knowledge enabling PMs to look across competitors, regions and time to uncover patterns and trends.

**It doesn’t confuse silence with no news.** Source failures are tracked and surfaced, providing confidence that a quiet briefing reflects the market, not a broken pipeline.

**A note on the editor, and on scaling.** The human sign-off is a deliberate, cost-based choice. At today’s scale, one editor for about thirty minutes a cycle is cheaper and safer than a second AI grading the first, which pays per item and can itself be confidently wrong. As the tool scales to more products, this step becomes the bottleneck, so the planned next move is an AI reviewer (an "LLM as judge"), scoped to a single yes-or-no check, that takes load off the editor while keeping the final human sign-off.

## Who it's for

| Reader | What they need | What they get |
|---|---|---|
| **Executives / Decision-makers** | The few signals that matter, at a glance | A 5-minute executive briefing: the most important competitive moves, why they matter, and a concise summary of the cycle |
| **PMs / Analysts** | Depth, evidence, and context to act on | A detailed intelligence view: every signal source-linked, with full analysis plus PDF and CSV export |

Readers never prompt anything. The briefing arrives with the filtering and validation already done.

## How it works

Scout turns continuous monitoring into approved, searchable intelligence through six stages.

```mermaid
flowchart TD
    A["Stage 1 · Collect<br/>monitor public sources"] --> B["Stage 2 · Filter<br/>remove duplicates and noise"]
    B --> C["Stage 3 · Draft<br/>facts and why they matter"]
    C --> D["Stage 4 · Validate<br/>independent checks"]
    D --> E["Stage 5 · Human-in-the-loop<br/>edit · reject · approve"]
    E --> F["Stage 6 · Publish and retain<br/>briefings + searchable knowledge"]
```

**Stage 1: Collect.** Scout monitors public sources continuously so relevant developments are captured when they appear.

**Stage 2: Filter.** Duplicates and clear mismatches are removed before AI is used. The goal is to reduce noise before asking the model to make a judgement.

**Stage 3: Draft.** For each remaining item, AI drafts the facts and a short explanation of why the development matters.

**Stage 4: Validate.** A separate stage checks the draft independently. The AI does not grade its own work.

**Stage 5: Human-in-the-loop.** The system presents a validated shortlist for approval; an editor can edit or reject exceptions where needed. Nothing publishes without human sign-off.

**Stage 6: Publish and retain.** Approved intelligence becomes a briefing for readers and part of the searchable knowledge base for future analysis.

## Guardrails

**Independent validation by design.** Drafting and validation are separate, with a person making the final call.

**Evidence comes before interpretation.** Quote-first drafting, source restrictions and explicit permission to return insufficient evidence keep analysis grounded in what the source actually says, rather than what the model assumes.

**Rules handle fixed decisions.** Entity eligibility, controlled tags and source requirements are enforced through deterministic checks. AI is reserved for tasks that require interpretation.

**Nothing publishes without human approval.** Collection and analysis can run automatically, but every briefing requires an editor’s sign-off.

**Failures are anticipated and visible.** Known failure modes are documented stage by stage, with detection and mitigation defined for each. Error handling, source-failure tracking and stale-query warnings make operational gaps visible rather than allowing incomplete coverage to pass unnoticed.

## Evaluation

**Error analysis.** The first editorial pass was more useful than another round of prompt changes. I grouped mistakes into patterns and found that the main problem was source quality, not model quality. That moved the fix earlier in the process: improve what reaches the model rather than asking the model to repair weak input.

The rejected items form an annotated error corpus: a reusable set of real failures and their causes. I use it to check whether later changes fix known problems instead of relying on a general impression of quality.

**Golden dataset, MVP scope.** For the MVP, I maintain a human-labelled source-verification dataset built from real items. Each case has an expected decision: keep, reject, correct the date, or replace the source. It covers stale events, wrong links, duplicates and pages with no genuine event. I used it to compare proposed checks before deciding what to build.

**Code assertions.** Rules with one correct answer are checked in code rather than by AI. The same input produces the same result, and a failed assertion shows which requirement was not met.

| Assertion | What it catches |
|---|---|
| Tracked entity | Items about companies outside the monitored set |
| Valid categories | Labels outside the agreed vocabulary |
| Source evidence | Claims without a traceable source |
| Duplicate detection | The same story appearing more than once |
| Time period | Items that do not belong in the current cycle |

**Customer feedback.** Every item is approved as-is, approved with edits, or rejected. Those decisions show whether the drafting is improving because the editor’s actions provide a direct quality signal.

Implicit feedback from readers (opens, portal visits, exports) is specified but not yet instrumented.

**Experiments.** The drafting model was chosen by testing the same real items across different models. Each result was graded *pass*, *fixable* or *fail* against written examples. The success threshold was set upfront, and the model was selected based on how it performed against it.

**Next evaluation step.** The current golden dataset tests source verification, not the full journey from article to published intelligence. The next step is an end-to-end golden dataset covering relevance, entity classification, duplicate handling, evidence quality, factual accuracy, the quality of "why it matters", and the final publish or reject decision. Each case would include a fixed input, expected structured decisions, and a human-written reference answer or scoring guide. I would run it before changing the model, prompt or pipeline.

### What isn't used, and why

**No LLM-as-judge.** A second model grading the first is the obvious move for semantic quality, and it is deliberately absent: it costs money per item, needs its own alignment work, and adds a second thing that can be confidently wrong. Deterministic assertions plus a human editor cover this system's failure modes more cheaply. If the editorial pass ever becomes the bottleneck at scale, a judge is the first thing I would add.

## Why there is no code here

Scout runs in production for real readers. Publishing its implementation would expose configuration, prompts and operational details.

This folder therefore focuses on the problem, the product decisions, the guardrails and the evaluation.

---

**Status:** Live in production, shipped July 2026, biweekly cadence. Reads public news about public companies only. Screenshots in this folder use a demonstration edition with fictional companies; no real edition content is published.
