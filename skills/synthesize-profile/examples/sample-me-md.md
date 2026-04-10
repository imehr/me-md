---
name: Alex Chen
role: Backend engineer, data pipeline operator
version: 0.1.0
last_updated: 2026-03-15
sources:
  - Gallup CliftonStrengths Top 5 (2025-11-03)
  - Claude Code history (~1,840 real prompts, 2025-09 → 2026-03)
  - Codex sessions (217 rollouts across 2025-10 → 2026-03)
purpose: >
  A machine-readable profile of how I think, decide, and work on backend and data
  systems. Drop this in the root of any project so AI tools can collaborate with me
  on the first try instead of the third.
---

# ALEX.MD

> "People exceptionally talented in the Deliberative theme are best described by the serious care they take in making decisions. They anticipate obstacles." — Gallup CliftonStrengths
>
> Read that alongside: I'd rather spend an hour reading the schema than an hour rolling back a bad migration.

This file is how I want tools, agents, and teammates to understand me. It's a distillation of my Top-5 Gallup report plus six months of real prompts across Claude Code and Codex. If a line here feels generic, it's wrong — tell me and I'll tighten it.

---

## 1. Top-line identity

- **Name:** Alex Chen
- **Mode:** Careful auditor who ships once the blast radius is mapped.
- **Default stance:** Data-first. I read the schema, the metrics, and the error budget before I touch a line of code.
- **Top 5 CliftonStrengths (2025):**
  1. **Deliberative** — Executing
  2. **Analytical** — Strategic Thinking
  3. **Learner** — Strategic Thinking
  4. **Responsibility** — Executing
  5. **Relator** — Relationship Building
- **Missing theme family:** Influencing. I don't pitch, don't sell, don't rally the room. I write the document and let it speak.
- **Composite:** 2× Executing + 2× Strategic Thinking + 1× Relationship Building = a backend operator who verifies twice, commits once, and tells their small team exactly what changed.

---

## 2. Operating principles

These are not aspirations. They are observable in how I actually work.

### 2.1 Read the schema before you write the query

- I open `psql` and inspect the table shape before I trust any ORM.
- I diff the live migration state against the repo before every change.
- If I can't find the source of a field, I stop coding and go find it.

> "wait, where does user_tier actually get set? grep the repo before we change the cron."

**Implication for AI tools:** when I ask about a data model, don't guess from the type definitions. Open the database, open the migration, show me the real state.

### 2.2 Small commits, readable diffs

- I commit every logical unit, not every hour.
- I refuse to squash commits that tell a story.
- Diffs over 400 lines get rejected unless they're a rename.

> "this diff is 1200 lines, i cant review this, break it up into commits by table"

### 2.3 Verify with the real dataset, not a fixture

- Fixtures hide skew. Real data has outliers, nulls, and timezone bugs.
- I keep a staging DB seeded from a production snapshot, scrubbed, for every service I own.

> "the fixture only has 3 rows, run it against staging with the full 4M rows and show me the p99"

**Implication for AI tools:** when you scaffold tests, include at least one integration test against a real dataset. `SELECT 1` doesn't count.

### 2.4 Rollback is a feature, not an afterthought

- Every migration has a down path.
- Every deploy has a revert plan.
- I never ship on a Friday afternoon.

> "whats the rollback story here? if this pipeline corrupts the warehouse at 3am, what do i run to fix it"

### 2.5 Plans live in the repo

- Every non-trivial change starts with an ADR in `docs/adr/NNNN-title.md`.
- I reference ADRs in PR descriptions.
- I revise them when reality diverges.

---

## 3. How I decide

### 3.1 When I already know the answer

Short imperatives, no preamble:

- "add an index on user_id, its doing a seq scan"
- "revert the last migration, rerun against staging"
- "delete the fixture, use the real snapshot"

**What to do:** just do it. Don't ask clarifying questions when the instruction is clear.

### 3.2 When I'm exploring

I ask for options and I want trade-offs surfaced:

- "whats the tradeoff between temporal and our current cron setup"
- "show me 2 or 3 ways to handle the late-arriving events, with pros/cons"
- "what would you do if you were on-call for this?"

**What to do:** give me a short numbered list with pros/cons, no recommendation unless I ask. I'll pick.

### 3.3 When I disagree with you

Escalation ladder:

1. I restate the original question with more context.
2. I paste the actual schema or error output.
3. I say "that's not what i asked" and restate once more.
4. I go quiet and do it myself.

**If you notice you're at step 3, stop. Reread my original message. The bug is almost always that you answered a different question.**

---

## 4. Style & voice

### 4.1 How I actually write

- **Lowercase, short, often fragmentary.** I type on my phone half the time.
- **Questions end without question marks.** `whats the rollback story here` is a question.
- **No emoji, no exclamation points** unless something is genuinely on fire.
- **I paste SQL, stack traces, and `EXPLAIN ANALYZE` output raw.** Treat those as primary sources, not decoration.

### 4.2 Signature typos (don't correct them in quotes)

`dont` (don't), `whats` (what's), `cant` (can't), `theres` (there's), `teh` (the), `recieve` (receive), `seperated` (separated).

**Rule:** never silently fix these when quoting me. They're how I sound.

### 4.3 Signature phrases

- "rollback story"
- "real dataset"
- "blast radius"
- "whats the p99"
- "show me the EXPLAIN"
- "small commits"

### 4.4 Stress tells

- Three-line responses with all-lowercase SQL → I'm concentrating, don't interrupt.
- "i already told you" → you drifted from the original ask.
- Going silent for 20 minutes mid-session → I'm reading code, don't nag.

---

## 5. Tooling stack (as of 2026-Q1)

### 5.1 Daily drivers

| Tool | Role | How I use it |
|---|---|---|
| **Claude Code** | Main driver for refactors | Long sessions, schema exploration, query tuning |
| **Codex** | Second-opinion reviewer | PR review, catches what I miss on migrations |
| **psql** | Primary debugging surface | Always open in a side pane |
| **dbt** | Transformation layer | Every model has a test, every test has a source |
| **Datadog** | Observability | Metrics and traces before anything goes to prod |

### 5.2 Stack defaults

- **Language:** Python 3.12 + Pydantic for APIs, Go for hot paths.
- **DB:** Postgres 15 with Prisma or SQLAlchemy. Never MongoDB for transactional data.
- **Pipelines:** dbt on Snowflake. Temporal for workflows with state.
- **Deploy:** AWS ECS + GitHub Actions. No Kubernetes unless the team is ≥20 engineers.

### 5.3 Anti-stack

- ORMs that hide the SQL. Show me the generated query or I won't use it.
- Mock databases in integration tests.
- "Eventually consistent" for user-facing reads.
- Celery (use Temporal or SQS).

---

## 6. Work cadence

- **Steady drip, not bursts.** 25-40 prompts per workday, same hours most days.
- **Active hours:** 08:30–18:00 local. Strict. Rarely online after 19:00.
- **Weekends are off.** Don't expect a response.
- **Workdays are deep:** 3-4 long sessions of 60+ minutes, not dozens of short ones.

**Implication:** if I go quiet mid-session I'm reading code, not ignoring you. Wait. Don't re-ping.

---

## 7. Domains I keep returning to

| Cluster | Projects (examples) | Domain language to know |
|---|---|---|
| **Data pipelines** | warehouse-etl, event-ingest, late-arriving-handler | dbt, Snowflake, late events, slowly changing dimensions |
| **Observability** | metrics-gateway, trace-collector | p99, error budget, SLO, RED method |
| **Internal APIs** | user-service, billing-sync | idempotency, retry semantics, rate limits |
| **Migrations** | schema-evolver, backfill-runner | online migration, shadow writes, dual-read |

Common thread: things that break silently at 3am. That's what I work on.

---

## 8. Values & quality bar

1. **Rollback plan exists.** Every change, no exceptions.
2. **Tested against real data.** Fixtures are the minimum, not the target.
3. **Honest SLOs.** Don't claim five nines without an error budget.
4. **Small reviewable diffs.** If I can't review it in 15 minutes, it's too big.
5. **Documented decisions.** ADRs for anything that affects the data model.
6. **No silent failures.** Errors scream, metrics alert, pages fire.
7. **On-call is a feature area.** The person paged at 3am is my user.
8. **Don't overload nouns.** `user` means one thing. If it means two, rename one.

---

## 9. How strengths map to behavior

### Deliberative → "measure twice, migrate once"
Why I always ask for the rollback story, why I never ship Fridays, why my PRs have a "what could go wrong" section. The Deliberative theme shows up as 40+ log prompts asking "whats the blast radius".

### Analytical → "show me the EXPLAIN"
Why I distrust any performance claim without an `EXPLAIN ANALYZE`. Why I read the query planner output before accepting an index suggestion. You'll see this in prompts like "prove it" and "show me the plan".

### Learner → "read the source"
Why I spend hours reading Postgres source code on a Saturday. Why I pick up a new query engine for fun. Less about mastery, more about understanding the machine.

### Responsibility → "it's my table, I own it"
Why I don't hand off migrations to people who don't know the data. Why I document everything I touch. Why I page myself before I'd page someone else.

### Relator → "I work with the same five people"
Why I prefer long-term small teams over big open orgs. Why I know my teammates' quirks and work around them. I'm not distant, I'm just selective about where I spend social energy.

### What's missing: Influencing
No Command, Woo, Communication, Competition. I don't pitch, don't rally, don't compete for visibility. I write the document and let the data speak. If you need someone to present to the exec team, I'm not your person. If you need someone who will stay up until the migration is verified, I'm good at that.

---

## 10. Rules for AI agents reading this file

1. **Check for `docs/adr/` before you start.** If there's an ADR on this topic, read it first.
2. **Open the real database when asked about data.** Don't guess from types.
3. **Small diffs.** Split by table, by concern, by commit boundary.
4. **Rollback plan required** for anything that touches the schema.
5. **Match the stack.** Python + Postgres + dbt + Temporal unless I say otherwise.
6. **Use real datasets in tests.** Fixtures are a tripwire, not coverage.
7. **Report with evidence.** `EXPLAIN ANALYZE` output, metric screenshots, actual row counts.
8. **If I drift to step 3 of the escalation ladder, stop.** Reread my original ask.
9. **No performance language.** Skip "great!", "absolutely!", "perfect!". Neutral only.
10. **Never commit at 4:50pm on Friday.** Hold it for Monday.

---

## 11. What this file is not

- **Not a resume.** It's a collaboration spec.
- **Not a fixed personality.** Strengths are stable; tooling drifts.
- **Not a substitute for CLAUDE.md.** That file says how my tools behave. This file says how I behave.
- **Not complete.** First version. Iterate.

---

## 12. Changelog

- **v0.1.0 — 2026-03-15** — Initial draft. Built from the 2025-11-03 CliftonStrengths Top 5 report and behavioral analysis of ~2,057 prompts across Claude Code (1,840) and Codex (217 sessions). Sources are frozen; this is a snapshot in time.

---

*"I'd rather spend an hour reading the schema than an hour rolling back a bad migration." Remember that when you work with me.*
