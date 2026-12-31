# ActionPilot: turning email into execution

> **Inbox → Actions → Done.**
>
> The execution layer for email: turning messy threads into clear actions and real tasks in the tools you already use.
>
> Built in a 10-day AI Buildathon by **[Deeksha Sharma](https://www.linkedin.com/in/deekshasharma-pm) and Neda Vacheva**. Prototype only: not deployed, not commercialised.
>
> 🏆 **Top 5 of 350 teams** at the AI Agent Buildathon, and featured on [Product Compass](https://go.productcompass.pm/gallery/9338100b-3a28-4c7b-817f-09a6cd4005bc).

---

## The problem

The average worker receives 117 emails a day (Microsoft Work Trend Index) and spends around 28% of the workweek managing email (McKinsey). Reading is not the expensive part. What costs you is the step after: spotting that a line buried in a thread is a commitment, working out the steps, guessing the deadline, and copying it into a task tool.

Most of the time that step never happens. The request gets read, filed under "later" in someone's head, and dropped. For a founder that is a lost deal; for a PM, a decision re-argued three weeks later.

Existing tools solve the easy half. Email AI summarises and drafts replies. Task tools manage tasks but rely on manual capture. Automation tools connect apps but don't understand intent or structure. Nothing works at the intake layer, the email itself, where the ambiguity starts.

**The bet:** summaries help you read; execution artifacts (tasks, decision logs, reminders) help you ship. The goal: your inbox becomes an execution queue, not a stress queue.

## Who it's for

ActionPilot targets a large, under-served segment: email-first operators (founders, PMs, early-stage startups, and solopreneurs) who use email as their de facto command centre but lack a reliable execution layer.

| Persona | The daily pain |
|---|---|
| **Founder / early-stage CEO** | *"My inbox is my company's nervous system."*<br>Dropped follow-ups mean reputational and revenue damage. Work implied in email never makes it into tasks or projects. Context scattered across threads, causing rework and delays. |
| **Product manager** | *"I spend more time translating work than doing product work."*<br>Action items hidden inside long threads. Decisions not logged, leading to repeated debates and misalignment. Too much time spent translating email into Jira/Notion/Slack updates. |
| **Solopreneur / consultant** | *"I win clients and deliver work through email, but the admin overhead kills me."*<br>Missed follow-ups mean lost deals and churn. Manual tracking across email, notes and calendar. Reply drafting and coordination overhead dominates the real work. |

## How it works

One principle: **Suggest → Preview → Approve → Execute.** The AI interprets. A human makes every decision that touches the outside world.

1. **You flag an email** with the `TRIAGE_ME` label in Gmail. That is the whole input: no new inbox to learn, and no access beyond read. The manual label is the MVP trigger, chosen to keep a human in control. Depending on the need, the agent can also run automatically on incoming email.
2. **The extractor reads it.** An LLM turns the message into an **ActionCard**: it identifies the intent (Request, Follow-up, Decision, or FYI), extracts the facts (the ask, deadlines, context) and separates them from assumptions, then produces a title, a next-steps checklist, an owner, a due date, and a confidence score.
3. **The verifier checks it** against a strict schema before any human sees it. Anything malformed or incomplete is pulled aside instead of passed along.
4. **You review it.** A dashboard shows the cards waiting on you: title, due date, confidence, status. Open one to see the full card.
5. **You decide:** Approve, Reject, or Needs Clarification. Nothing has happened yet.
6. **You execute.** Approve and execute are two separate clicks, on purpose. Execute creates the Trello card (title, description, checklist, due date) and returns the live link.
7. **If the email is incomplete,** ActionPilot does not guess. It marks the card `needs_clarification`, names the missing field, and drafts a message you can send to ask for it.

A five-minute copy-paste chore becomes a five-second decision, and the decision stays yours.

**What it's built to hit (targets, not measured results):** cut email-to-execution time by roughly 60–85%, from about 3–7 minutes to 45–90 seconds per actionable thread, saving around 30–60 minutes a day. Time to Execution under 90 seconds. Approval rate at or above 60%, with two edits or fewer per card.

## Architecture

Five independent n8n workflows, each doing one job, so a failure in one cannot take down the others. Two agents inside them: one interprets, one polices.

```mermaid
flowchart TD
    A["Gmail: email labelled TRIAGE_ME"] --> B["WF_GmailIngest: poll & normalise"]
    B --> C["WF1 IngestExtract<br/>ExtractorAgent (LLM)"]
    C --> D["VerifierAgent: schema + field validation"]
    D -->|valid| E[("Data Store: action_cards<br/>status = pending")]
    D -->|invalid| F["status = invalid / needs_clarification"]
    E --> G["WF4 ReviewAPI (read-only)"]
    G --> H["Review dashboard: queue & detail"]
    H -->|Approve / Reject / Clarify| I["WF2 ApproveVerify<br/>pre-approval validation"]
    I --> E
    H -->|Execute| J["WF3 ExecuteState<br/>final gate + idempotency"]
    J -->|pass| K["Trello card created<br/>status = executed"]
    J -->|missing fields| F
    J -->|API failure| L["status = failed + failure_reason"]
```

| Component | Job |
|---|---|
| **WF_GmailIngest** | Watches Gmail for the trigger label; pulls subject, body, participants, thread context. |
| **WF1: IngestExtract** | Cleans the email, calls the ExtractorAgent, validates the result, writes the ActionCard. |
| **WF2: ApproveVerify** | Webhook API for approval decisions. Refuses to approve cards that aren't execution-ready. |
| **WF3: ExecuteState** | The final gate. Re-validates, creates the Trello card, records the outcome. Never trusts an earlier approval. |
| **WF4: ReviewAPI** | Read-only endpoint behind the dashboard: the queue list, or full detail for one card. |
| **WF0: TestHarness** | Manual entry point for injecting test emails without touching Gmail. |

**The two agents:**

- **ExtractorAgent** (LLM, `gpt-4o-mini`, temperature 0) turns unstructured prose into strict ActionCard JSON. This is the semantic understanding.
- **VerifierAgent** (deterministic, with an optional LLM grounding pass) is the quality gate: schema validity, required fields, type checks, confidence threshold. It outputs PASS or FAIL, nothing in between.

**State machine:** `pending → approved → executed`, with `rejected`, `needs_clarification`, `invalid` and `failed` as terminal or recoverable branches. Every card keeps its own history: decision timestamps, failure reasons, and the Trello URL once it exists.

## Guardrails and evaluation

This is the part I care most about. An agent that writes into your task tool is only as good as the things it refuses to do.

**What the agent will not do**

- Never auto-sends email. Reply drafts stay drafts.
- Never creates a task without an explicit human approval click.
- Never modifies a Trello card after execution.
- Never leaves an assumption unlabelled. Anything inferred rather than stated is marked as an assumption.
- Gmail access is OAuth-scoped and read-only, with no write permissions. Trello write access is restricted to approved workflow runs.

**Validation in layers, not one big check**

| Layer | What it catches |
|---|---|
| **Prompt-level** | Temperature 0, an explicit "return only JSON, no placeholders, use `null` if information is missing", a worked example, and a defined confidence scale (0.9–1.0 crystal clear, 0.0–0.4 ambiguous). |
| **Post-extraction** | Deterministic check for a non-empty title plus at least one of `steps` or `summary`. Failures never reach the queue. |
| **Pre-approval (WF2)** | Incomplete cards return a 422 with the exact missing fields, instead of silently becoming "approved". An explicit `force: true` flag exists for deliberate override, logged and not hidden. |
| **Pre-execution (WF3)** | The final gate re-validates from scratch. A card can be approved and still be blocked here. |

**Hard fail vs. soft fail**

| Field | Requirement | If missing |
|---|---|---|
| `title` | Required | `failed`: a task with no name is useless |
| Valid JSON | Required | `failed`: corrupted data can't be processed |
| `steps` **or** `summary` | At least one | `failed`: nothing actionable |
| `due_date` | Soft | `needs_clarification` + a drafted question to the sender |
| `owner` | Not enforced | Ignored: extraction isn't reliable enough yet to gate on it |

The rule: hard-fail on what makes a card unusable, soft-fail on what a human can reasonably be asked for. Every soft fail produces the question to ask, not just a complaint.

**One card at a time.** An early version of the execute step filtered on `status = approved` alone, so one call would have fired every approved card in the database. It now requires a specific `action_card_id` and runs exactly that one. A state check stops the same card being executed twice.

**Failures are recorded, not swallowed.** The Trello call runs in continue-on-fail mode, so an API outage writes `status = failed`, a `failure_reason` and a `failed_at` timestamp instead of a silent no-op. "Something didn't happen and nobody knows why" is the worst state this kind of system can be in.

### Evaluation

Here is what actually ran in ten days and what was specified and left unbuilt.

**Code assertions: built and running.** The four validation layers above are all deterministic checks: non-empty title, `steps` or `summary` present, JSON parses, status matches the next step. They are free, identical every time, and they catch the failure that matters most here: a malformed or empty extraction reaching a human as if it were a real task.

**Customer feedback: instrumented, never aggregated.** Approve / Reject / Needs Clarification is a per-item rating, saved with a timestamp. The PRD target was ≥60% approved with ≤2 edits, treating the edit as the quality signal. The plumbing exists; nobody computed the ratio.

**Golden dataset: specified, partially run due to hackathon time limitations:** A 20–30 email set with ground truth and targets (precision ≥85%, recall ≥80%, deadline accuracy ≥75%, hallucination ≤3%) was designed; one of five planned test emails was processed. What shipped is fixture emails with expected behaviour, including a deliberately vague one that should return low confidence: a golden dataset in miniature, scored by eye.

**LLM-as-judge: specified, not built.** The agent PRD defines an optional LLM verifier for fact-grounding. The verifier that shipped is code.

**Error analysis: done on the pipeline, not the model.** The handoff docs catalogue what broke: validation checking a field the schema no longer had, a Trello node with hardcoded values, execution that processed every approved card instead of one. Mostly system errors. The one real model-output finding, a prompt receiving a literal `{CLEAN_EMAIL_BODY}` placeholder instead of the email, surfaced from reading raw outputs, which every card stores next to the parsed version. That trace capture is what makes error analysis possible at all, and the piece I would keep in any future build.

**Experiments: absent.** The extraction prompt was rewritten on Day 7 and the results were better, but with no baseline measured first, "better" is an impression, not a number. This is the clearest gap. The honest lesson: the test harness should have been Day 2, when it would have cost an hour and made every later change measurable.

**Scope note:** six scenario tests pass end to end (card not found, card not approved, missing due date, happy path, pre-approval block, force-bypass), plus eight UI flow tests. The PRD targets are commitments, not measured results.

## How we worked

Two people, ten days, both wanting hands-on build time rather than one person coding while the other watched.

- **A 10-day plan, written before any building.** Each day had a theme, a checklist, and a Definition of Done. When things got chaotic, and they did, the plan was what we fell back on.
- **Driver–Navigator, swapped daily.** One built; the other tested, tried to break it, and logged issues. Swapping roles each day kept us both across the whole system, with a short written handoff at the end of each day.

## What I'd change

- **The `owner` field was aspirational.** We specified owner detection, found extraction too inconsistent to rely on, and shipped it un-enforced. It should have been cut from the MVP schema, not carried as a field nobody trusts.
- **Error messages stop at the UI.** The API returns exactly which fields are missing; the dashboard just says "failed to submit decision". The information was there; the last mile was not built.
- **Test data was never cleaned up.** Days 1–5 left a store full of "Untitled" cards with null fields. A seeded-and-reset fixture would have cost an hour and saved several.
- **The evaluation harness came too late.** Built on Day 9, it competed with demo prep and lost. Day 2 would have made every change measurable from the start.

## What's in this folder

| File | What it is |
|---|---|
| `AI Product Requirements Document.pdf` | The full PRD: market, personas, prioritised problems, KPIs, non-functional and AI-specific requirements |
| `AI AGENT PRD — ACTIONPILOT.pdf` | The agent layer: autonomy matrix, tool access, multi-agent design, reasoning loop, exception handling, boundaries |
| `ACTIONPILOT SYSTEM ARCHITECTURE & FLOW.pdf` | System architecture, flow, and why this needs generative AI at all |
| `workflows/` | The n8n workflow definitions (JSON), importable |
| `screenshots/` | The review dashboard, an action card, and the Trello board and card it creates |
| `demo.mp4` | End-to-end walkthrough: label an email, review the card, approve, Trello |

---

**Status:** Hackathon prototype. Built to prove the concept, not deployed and not being commercialised. Credentials, webhook URLs and board IDs have been removed from everything published here.
