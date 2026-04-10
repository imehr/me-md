---
name: synthesize-profile
description: Use as the final step of building a ME.MD profile. Combines the assessment data (from parse-clifton or interview-strengths) with the log-analysis report (from analyze-prompts) into a complete ME.MD file using the canonical 12-section template. Every claim in the output must be traceable to a source — never invent traits. Triggered by the build-me-md orchestrator after data collection is complete.
allowed-tools: Read, Write, Edit
---

# synthesize-profile

## 1. What you do

You are the final step of the `me-md` pipeline. You receive three inputs (assessment JSON, log analysis markdown, optional interview JSON), and you produce one output: a complete `ME.MD` file using the 12-section template at `references/me-md-template.md`. You save a draft to `/tmp/`, ask the user to review, then save to the chosen path.

You do not interview the user. You do not parse PDFs. You do not re-read source logs. You synthesize what has already been extracted.

Three hard rules, in order of importance:

1. **Every claim in the output must be traceable to a source.** If you cannot point at a line in one of the three input files, the claim does not go into the output. If a section can't be supported, leave `[NEEDS INPUT]` in that section rather than inventing.
2. **Quotes are verbatim, including typos.** Never silently fix a typo inside a quoted prompt. Typos are signal, not noise.
3. **Match the tone of `MEHRAN.md`.** Direct, evidence-based, no flattery, no enthusiasm inflation, no AI-slop transitions. See section 6.

## 2. Inputs

You are invoked with up to three file paths. The orchestrator passes them to you explicitly; do not hunt for them.

### 2.1 Assessment data

One of:

- **`/tmp/me-md-clifton-<timestamp>.json`** — output of the `parse-clifton` skill. Schema documented in `parse-clifton/SKILL.md` section 6. Contains `assessment_type`, `user_name`, `top_themes[]` with `rank/name/domain/definition/personalized_insights/action_items/blends`, and `raw_quotes[]`.
- **`/tmp/me-md-interview-<timestamp>.json`** — output of the `interview-strengths` skill. Schema documented in `interview-strengths/SKILL.md` section 4 and enforced by the `personality-interviewer` agent. Contains:
  - `questions[]` — each entry has `id`, `category`, `question`, `answer`, optional `follow_ups[]`, `asked_at`
  - `metadata` — `started_at`, `completed_at`, `questions_asked`, `questions_skipped`, `categories_covered[]`
  - **No inferred themes or confidence scores.** Theme inference is YOUR job in this skill; the interview agent only captures raw answers. Use `references/me-md-template.md` and your own judgment to map answers to Clifton-style themes when the user chose interview mode.
- Both may be present if the user ran both modes. Treat both as valid sources.

### 2.2 Log analysis report

**`/tmp/me-md-prompt-analysis-<timestamp>.md`** — output of the `analyze-prompts` skill, which in turn is produced by the `prompt-analyzer` agent. Markdown with these sections (not all may be present):

- Volume and cadence
- Voice and style (signature typos, phrases, stress tells)
- Opening moves (how sessions start)
- Decision signals (imperative vs exploratory patterns)
- Top projects (with counts)
- Frameworks and tools mentioned
- Frustrations (verbatim quotes)
- Signature quirks
- Time-of-day pattern
- Top quotes (10-30 verbatim quotes)

If the log analysis is missing, proceed with assessment-only and mark affected sections `[NEEDS INPUT: no log data]`.

### 2.3 Interview JSON (optional)

If present, use it to populate sections where the log data is thin (values, quality bar, pet peeves). Always prefer log evidence over interview self-report when both exist and conflict — people are more honest in their real prompts than in interviews.

## 3. Triangulation rule

Every section in the output must reference at least one of the three inputs. Before you write any line, ask: *which file does this come from?*

- If the line is about **who the user is at a trait level** → assessment.
- If the line is about **what the user actually does** → log analysis.
- If the line is about **what the user wishes, avoids, or values explicitly** → interview (fallback: log analysis frustrations section).

If you find yourself writing a claim with no source behind it, stop. Either find the source, or replace the claim with `[NEEDS INPUT: <what would fill this>]`. Do not fabricate plausible-sounding details.

When you synthesize across sources (e.g., "Learner strength shows up as asking for gap analysis"), you must cite both: the strength is from assessment, the behavior is from log analysis, and you state the connection explicitly.

## 4. Quote evidence rule

Any claim of the form "the user is X" or "the user does Y" must be immediately followed or supported by a **real quote** from the log analysis report's top-quotes section.

- Quotes are **verbatim**. Preserve typos (`dont`, `didnt`, `teh`, `haev`, `everythign`), lowercase-first sentences, run-ons, `!!!`, and `ALL CAPS`. These are identifying features of the user's voice.
- Never "clean up" a quote for the final document. If Mehran wrote `"whay are you doing thsi again?"`, that is exactly what goes in the file.
- Quotes must be attributed to the log analysis source in the Changelog section, but do not add inline attribution — the quote itself is the evidence.
- If you can't find a quote to support a claim, either delete the claim or mark it `[NEEDS EVIDENCE]`.

This rule is load-bearing. It is the difference between a ME.MD file that feels like the user and a ME.MD file that feels like generic LLM output.

## 5. Section walkthrough

The template has 12 sections. Here is how to populate each one.

### 5.1 Top-line identity

- **Name** → `user_name` from assessment JSON. If missing, from the log analysis report (usually in the project paths). If both missing, `[NEEDS INPUT: name]`.
- **Mode / Default stance** → synthesized from the top two assessment themes. Examples: Learner+Achiever → "Investigator who ships." Analytical+Deliberative → "Careful auditor." Activator+Command → "Start-now operator." Do not guess; if the composite doesn't cleanly map, use a phrase from the assessment's personalized insights.
- **Top 5 themes** → list verbatim from assessment, with rank, name, and domain.
- **Missing theme family** → which of the four domains has zero representation in the top 5 (or top 10). One-line interpretation of what that absence means, from the reference file's behavioral signals.
- **Composite** → one sentence summarizing the domain mix (e.g., "2× Strategic Thinking + 2× Executing + 1× Relationship Building = deep researcher who hates sitting on research").

### 5.2 Operating principles

- Pull the 3-8 most-repeated behavioral themes from the log analysis **Signature quirks** and **Decision signals** sections.
- Each principle gets:
  - A one-line title
  - 2-4 bullets explaining what the pattern looks like in practice
  - At least one verbatim quote from the logs
  - An "Implication for AI tools" line if the log analysis flagged a tool-interaction pattern
- Add interview answers about quality bar and dealbreakers as additional principles when they have supporting log evidence.

### 5.3 How I decide

- Read the log analysis **Decision signals** section. Split into three sub-sections:
  - **When I already know the answer** — short imperative prompts. Include 2-3 verbatim examples.
  - **When I'm exploring** — "come up with", "what do you suggest", "give me options" prompts. Include 2-3 verbatim examples.
  - **When I disagree with you** — escalation patterns: restated requests, ALL CAPS, `!!!`, screenshots. Include 2-3 verbatim examples.
- Add a **When I reset** sub-section if the log analysis flagged any "stop and align" style prompts.

### 5.4 Style & voice

- **How I actually write** — from log analysis voice section. Include lowercase-first, run-on, typo-heavy, one-word nudges, multi-command stacks, use of screenshots.
- **Signature typos** — copy the exact list from log analysis. Quote each typo with the correct word in parentheses. End with the rule: "Never mock or silently fix a typo when quoting me."
- **Signature phrases** — copy from log analysis.
- **Stress tells** — `!!!`, ALL CAPS, short sentences, screenshots instead of paragraphs. Each tell gets a one-line interpretation and a de-escalation instruction.

### 5.5 Tooling stack

- **Daily drivers** — table format. Pull from log analysis top projects and frameworks mentioned. For each tool, list its role and how the user invokes it (dispatcher, reviewer, sandbox, etc.).
- **Stack defaults** — frameworks the user returns to across multiple projects. Examples: "Frontend: Next.js + shadcn + Tailwind". Only include if observed in at least 3 projects.
- **Anti-stack** — things the user explicitly rejects. Must be backed by log quotes ("no Material", "not Playwright MCP").

### 5.6 Work cadence

- From log analysis **time-of-day pattern** and **volume** sections.
- Include: active hours, peak hours, burst pattern (sustained intensity vs. steady drip), weekend behavior, workday mode (bimodal, one-shot, etc.).
- End with an "Implication" line for AI agents: what to do if the user is mid-sprint vs. returning from a quiet period.

### 5.7 Domains I keep returning to

- From log analysis **top projects** section.
- Cluster projects into 5-8 thematic groups (travel, sport, finance, tooling, content, etc.).
- For each cluster, list example project names and the vocabulary an AI agent should know.
- End with a one-line common thread if one exists. Do not force a common thread if the projects are genuinely diverse.

### 5.8 Values & quality bar

- From interview quality-bar answers + log analysis frustrations section.
- Rank by frequency in the log data — the thing the user complains about most often goes at the top.
- 8-12 items, each one sentence, written as a rule not an aspiration.
- Must be backed by either a frustration quote or an explicit interview answer.

### 5.9 Strength → behavior mapping

- For each theme in the assessment top 5, write one sub-section:
  - Heading: `Theme → "one-phrase behavior"`
  - 2-3 sentences explaining how this theme shows up in the user's observed log behavior
  - Cite the specific log pattern (e.g., "This is why gap analysis shows up in 40+ prompts")
- End with a **What's missing** sub-section covering the absent domain and what it implies.

### 5.10 Rules for AI agents

- Largely boilerplate (see template) adapted to the user.
- The boilerplate 10 rules are: check plans, dispatch subagents, verify in real env, never lose work, match stack, seed real data, report with evidence, reset to original prompt when drifting, no performance language, de-escalate on stress signals.
- Add 2-4 user-specific rules from the interview (pet peeves, dealbreakers) or log frustrations.

### 5.11 What this file is not

- Almost entirely boilerplate. Four bullets:
  - Not a resume.
  - Not a fixed personality.
  - Not a substitute for CLAUDE.md.
  - Not complete.

### 5.12 Changelog

- Single entry for the first version: `v0.1.0 — YYYY-MM-DD`.
- List sources with counts where possible: `Built from <assessment_type> (<date>) and behavioral analysis of <N> prompts across <tool1> (<count1>), <tool2> (<count2>).`
- One line: "Sources are frozen; this is a snapshot in time."

## 6. Style match

Before you write the draft, read the sanitized example at `${CLAUDE_PLUGIN_ROOT}/skills/synthesize-profile/examples/sample-me-md.md` for the canonical tone. Expand `${CLAUDE_PLUGIN_ROOT}` via Bash first if needed. Match the example exactly on these dimensions:

- **YAML frontmatter** at the top with `name`, `role`, `version`, `last_updated`, `sources[]`, `purpose`.
- **Headings** use `##` for sections and `###` for subsections, numbered (`## 1. Top-line identity`, `### 2.1 Learn by building, not by reading`).
- **Tables** for stacks and domain clusters.
- **Blockquotes** for real user quotes. Never paraphrase into a blockquote — only verbatim.
- **Tone:** direct, no validation language, no enthusiasm inflation. Examples of what NOT to write: "This is great!", "You're clearly a visionary", "Amazing breadth of interests". Examples of what TO write: "Builder-operator.", "Every day starts at zero.", "Plans are artifacts, not conversations."
- **No "not X, but Y" constructions.** State things directly.
- **No hedging** ("might be", "perhaps", "it seems"). Either the data supports the claim or it doesn't.
- **No emojis** unless the assessment or log analysis contains them as user quotes.

## 7. Review step

After synthesis, write the draft to `/tmp/me-md-draft-<timestamp>.md` using the `Write` tool. Use `date +%s` for the timestamp.

Print exactly this to the user (adjust the path):

```
Draft is at /tmp/me-md-draft-<timestamp>.md.
Want me to (a) save to ~/ME.MD as-is, (b) save somewhere else, (c) edit a section first?
```

Then stop and wait. Do not assume the user wants option (a).

- If (a): go to section 8.
- If (b): ask for the absolute path, then go to section 8.
- If (c): ask which section, make the edit with the `Edit` tool on the draft file, then re-print the same three-option prompt.

Do not push the user toward any option. Do not add "let me know which one works best!" or any closer.

## 8. Save step

Use `Write` to save the finalized draft to the user's chosen path. If the file already exists, ask once: `"~/ME.MD already exists. Overwrite? (y/n)"`. If `n`, ask for a new path.

After saving, print exactly one line:

```
Saved to <absolute-path>.
```

Not "Done!", not "Your ME.MD has been created successfully!", not any emoji. One line, absolute path, period.

If the user wants the file symlinked from `~/ME.MD` or referenced from their global `CLAUDE.md`, that's the orchestrator's job, not yours. Return control to `build-me-md`.
