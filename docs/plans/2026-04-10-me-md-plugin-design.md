# me-md Plugin — Design Plan

**Date:** 2026-04-10
**Status:** Approved for build (v0.1.0)
**Author:** Built from Mehran's spec, dispatched by Claude Code

---

## 1. What is me-md?

A Claude Code plugin that builds a comprehensive `ME.MD` profile file for any user — the same kind of file we just built for Mehran in `MEHRAN.md`. It's the personal counterpart to CLAUDE.md / AGENT.md / DESIGN.md: a machine-readable specification of *who the user is and how they decide*, designed to be dropped into the root of any project (or `~/`) so AI tools can collaborate effectively from the first prompt.

The plugin works in two modes:

**Mode A — User has a CliftonStrengths report (or similar assessment).**
The plugin parses the PDF/text, extracts top themes, and uses them as personality scaffolding.

**Mode B — User has no assessment.**
The plugin runs a guided structured interview covering the four CliftonStrengths-style domains (Strategic Thinking, Executing, Relationship Building, Influencing) plus working-style preferences. The interview is more comprehensive than CliftonStrengths because it can ask follow-ups and observe behavior.

In both modes, the plugin then analyzes the user's actual prompt history across Claude Code, Codex, and OpenCode (when available) and triangulates personality data against observed behavior — exactly the methodology we used to build MEHRAN.md.

---

## 2. Why this plugin

- Every Claude Code user re-explains themselves to every new session. A persistent ME.MD loaded via `@~/ME.MD` solves that.
- CLAUDE.md is about *tools*. AGENT.md / DESIGN.md are about *systems*. There's no canonical format for *people*. ME.MD fills that gap.
- The methodology already works: we proved it on Mehran. The plugin packages the methodology so anyone can run it.
- It's a meta-skill — using AI agents to study how the user collaborates with AI agents.

---

## 3. Design decisions (made on the user's behalf)

| Decision | Choice | Why |
|---|---|---|
| **Plugin name** | `me-md` | Kebab-case, matches Mehran's existing plugin naming (`dev-log`, `cc-ui-feedback`, `blog-cc-framework`). Clear and short. |
| **Output filename** | `ME.MD` (uppercase) at the user's chosen location (default `~/ME.MD`) | Matches CLAUDE.md / AGENT.md / DESIGN.md visual convention. |
| **Slash command** | `/me-md` (the orchestrator) | Single entry point. Shows up in `/help` as `/me-md:build`. |
| **Component layout** | Skills-only, no `commands/` directory | Per plugin-dev guidance: skills are now the preferred format for both knowledge and user-invoked actions. |
| **Skill count** | 5 skills + 2 agents | Small enough to maintain, large enough for clear separation of concerns. |
| **Interview style** | Conversational, one question at a time | Matches Mehran's CLAUDE.md preference; also matches how good interviews actually work. |
| **Log analysis scope** | Claude Code (primary), Codex (if present), OpenCode (if present), Cursor/Windsurf (stretch) | Auto-detect what's installed. Don't fail if a source is missing. |
| **Privacy default** | Everything stays local. No network calls except optional `gh` for repo creation. | Personality data is sensitive. |
| **PDF parsing** | Native via Claude's `Read` tool with `pages` param. No external PDF libraries. | Already works for Mehran's report. Cross-platform. |
| **Output format** | Markdown with YAML frontmatter, modeled exactly on `MEHRAN.md` | Already validated. |
| **Versioning** | Semantic versioning, starts at `0.1.0` | Standard. |
| **License** | MIT | Matches the rest of `imehr-marketplace`. |

---

## 4. Architecture

```
me-md/
├── .claude-plugin/
│   └── plugin.json                       # Manifest
├── README.md                             # User-facing docs
├── LICENSE                               # MIT
├── .gitignore
├── docs/
│   └── plans/
│       └── 2026-04-10-me-md-plugin-design.md   # this file
├── skills/
│   ├── build-me-md/                      # ENTRY POINT — orchestrator
│   │   ├── SKILL.md
│   │   └── examples/
│   │       └── workflow.md
│   ├── analyze-prompts/                  # Log analysis
│   │   ├── SKILL.md
│   │   └── references/
│   │       ├── claude-code-paths.md      # Where Claude Code stores logs
│   │       ├── codex-paths.md            # Where Codex stores logs
│   │       └── opencode-paths.md         # Where OpenCode stores logs
│   ├── interview-strengths/              # Interview mode (Mode B)
│   │   ├── SKILL.md
│   │   └── references/
│   │       ├── question-bank.md          # The 60+ structured questions
│   │       ├── domains.md                # Strategic / Executing / Relationship / Influencing
│   │       └── scoring.md                # How to derive themes from answers
│   ├── parse-clifton/                    # Clifton report parser (Mode A)
│   │   ├── SKILL.md
│   │   └── references/
│   │       └── clifton-themes.md         # All 34 CliftonStrengths themes + meanings
│   └── synthesize-profile/               # Final ME.MD generator
│       ├── SKILL.md
│       ├── references/
│       │   └── me-md-template.md         # The output template
│       └── examples/
│           └── sample-me-md.md           # Sanitized example output
└── agents/
    ├── prompt-analyzer.md                # Heavy log analysis (the "research" agent)
    └── personality-interviewer.md        # Conducts the interview
```

---

## 5. Component specs

### 5.1 Skill: `build-me-md` (orchestrator)

- **Trigger phrases:** "build me-md", "create my ME.MD", "make a profile for me", "build my personal profile", "/me-md build", "me-md build"
- **Mode:** User-invoked. Frontmatter has `argument-hint: "[optional path to clifton pdf]"`.
- **Allowed tools:** Read, Write, Edit, Bash, Glob, Grep, TaskCreate, TaskUpdate, Skill, Agent
- **Flow:**
  1. Greet, explain what's about to happen, ask for consent (one yes/no question).
  2. Detect if user has a CliftonStrengths PDF. Ask: "Do you have a CliftonStrengths or similar personality assessment report? (path / no)"
  3. If yes → invoke `parse-clifton` skill with the path.
  4. If no → invoke `interview-strengths` skill.
  5. Detect installed coding agents (Claude Code is guaranteed, check Codex/OpenCode). Ask which to include.
  6. Invoke `analyze-prompts` skill (which dispatches `prompt-analyzer` agent in parallel per source).
  7. Invoke `synthesize-profile` skill with all collected data.
  8. Show user the draft ME.MD, ask for review, then save to chosen path.
  9. Optional: offer to symlink `~/ME.MD` and add `@~/ME.MD` to global CLAUDE.md.
- **Skill instructions written FOR Claude**, not TO user.

### 5.2 Skill: `analyze-prompts`

- **Triggered by:** `build-me-md` orchestrator (also available standalone)
- **Allowed tools:** Bash, Glob, Read, Agent
- **Job:** Detect which agents are installed (Claude Code: `~/.claude/projects/`, Codex: `~/.codex/sessions/`, OpenCode: `~/.local/share/opencode/storage/`), then dispatch one `prompt-analyzer` agent per source in parallel. Returns a structured report combining results.
- **Reference files:**
  - `references/claude-code-paths.md` — `~/.claude/history.jsonl`, `~/.claude/projects/<encoded-project>/<session-id>.jsonl`. Filter `display == "/rate-limit-options"`.
  - `references/codex-paths.md` — `~/.codex/history.jsonl`, `~/.codex/sessions/<year>/<month>/<day>/rollout-*.jsonl`, `~/.codex/session_index.jsonl`.
  - `references/opencode-paths.md` — `~/.local/share/opencode/storage/session/`, `/message/`, `/part/`, `~/.local/state/opencode/prompt-history.jsonl`. NOT the giant SQLite db.

### 5.3 Skill: `interview-strengths`

- **Triggered by:** `build-me-md` orchestrator when user has no Clifton report
- **Allowed tools:** Read, Write, Agent
- **Job:** Dispatches the `personality-interviewer` agent to run a structured conversational interview. Saves answers to a temporary file under `/tmp/me-md-interview-<timestamp>.json` for the synthesizer to consume.
- **Reference: `question-bank.md`** — 60–80 questions across 8 categories:
  1. Daily energy & cadence (when do you do your best work?)
  2. Decision style (options vs imperatives, fast vs deliberate)
  3. Learning vs shipping (which dominates?)
  4. Solo vs collaborative (where does work happen?)
  5. Detail vs big-picture (which lens by default?)
  6. Conflict & feedback (how do you correct people / get corrected?)
  7. Tooling promiscuity (one tool deep, or many tools?)
  8. Quality bar (what makes you reject "done"?)
- **Reference: `domains.md`** — maps answers to the four CliftonStrengths domains so the synthesizer can produce a Clifton-style summary even without the actual assessment.
- **Reference: `scoring.md`** — simple rubric, not pseudoscience; explicitly says "this is a self-report, not a validated psychometric instrument".
- The interview must follow Mehran's "ask one question at a time" rule.

### 5.4 Skill: `parse-clifton`

- **Triggered by:** `build-me-md` orchestrator when user provides a Clifton report path
- **Allowed tools:** Read, Bash
- **Job:** Read the PDF (using `Read` with `pages` param for >10 pages), extract top 5 (or top 10/34 if available) themes, descriptions, and Mehran-style behavioral notes. Returns structured JSON.
- **Reference: `clifton-themes.md`** — full reference list of all 34 themes with one-line descriptions, grouped by domain. Used to validate parsed output and to provide fallback descriptions.
- **Robustness:** Should handle Top 5, Top 10, and Top 34 reports. Should also handle non-Gallup assessments (16Personalities, Big Five, DISC) with a graceful fallback.

### 5.5 Skill: `synthesize-profile`

- **Triggered by:** `build-me-md` orchestrator after data collection
- **Allowed tools:** Read, Write, Edit
- **Job:** Take (assessment_data + log_analysis_report + interview_answers) and produce a ME.MD file using the canonical template.
- **Reference: `me-md-template.md`** — the 12-section structure from Mehran's MEHRAN.md, with placeholders.
- **Example: `sample-me-md.md`** — a sanitized version of MEHRAN.md as a worked example.
- **Triangulation rule:** every claim in the output must be traceable to either (a) the assessment, (b) the log analysis, or (c) the interview. No invented traits.

### 5.6 Agent: `prompt-analyzer`

- **Type:** Subagent (general-purpose, dispatched by `analyze-prompts`)
- **When to trigger:** Proactively dispatched per source by the `analyze-prompts` skill
- **Tools:** Bash, Read, Glob, Grep
- **Job:** Given a single source (Claude Code OR Codex OR OpenCode), parse the user's prompt history and return a structured markdown report in the same shape we used for Mehran (volume, voice, opening moves, decision signals, top projects, frustrations, signature quirks, time-of-day pattern, top quotes).
- **Critical:** Must filter noise (e.g., `display == "/rate-limit-options"` for Claude Code). Must not consume more than ~50K tokens. Returns ≤2500 words.

### 5.7 Agent: `personality-interviewer`

- **Type:** Subagent (general-purpose, dispatched by `interview-strengths`)
- **When to trigger:** When user has no assessment and chooses interview mode
- **Tools:** Read, Write
- **Job:** Conduct a conversational interview, one question at a time, adapting follow-ups based on previous answers. Saves a JSON record of all Q&A pairs.
- **Style:** Neutral, journalistic. Matches the rules in Mehran's CLAUDE.md (no validation language, no enthusiasm inflation). The interviewer must NEVER be a sycophant.
- **Output:** `/tmp/me-md-interview-<timestamp>.json`

---

## 6. The interview question bank (high level)

The interview is the heart of the "no Clifton report" path. It needs to be at least as good as a Top 5 assessment for our purposes — which means honest, behavior-anchored questions, not pop psych.

**Question categories** (full text in `references/question-bank.md`):

| Category | # questions | Example |
|---|---|---|
| Daily cadence | 6 | "Walk me through your last great work day. When did it start, when did it end, what made it great?" |
| Decision style | 8 | "When you face a hard call with three reasonable options, do you usually pick fast or research first?" |
| Learning vs shipping | 6 | "When did you last spend more than two hours reading without writing code?" |
| Solo vs collab | 6 | "What's the team size where you do your best work?" |
| Detail vs big-picture | 6 | "When you walk into a messy codebase, what's the first thing you look at?" |
| Conflict & feedback | 8 | "Tell me about a time you disagreed with a teammate. What did you actually say?" |
| Tooling promiscuity | 6 | "How many AI coding tools have you actively used in the last month?" |
| Quality bar | 8 | "What does 'done' look like for you?" |
| Values & dealbreakers | 6 | "What's the one thing in code that makes you immediately distrust the author?" |
| Stress signals | 4 | "How do you act when you're frustrated with a tool? Be honest." |

**Total: ~64 questions.** Realistically the interview asks 20-30 (it adapts and skips). Estimated time: 15-25 minutes.

The interviewer must follow these rules:
- One question at a time
- Wait for the answer before the next question
- Never validate ("great answer!"), never lead ("so you're a perfectionist?")
- Probe with follow-ups when answers are vague
- Allow "skip" or "I don't know" gracefully
- Confirm understanding back to the user before moving on

---

## 7. Privacy & safety

- **Default: everything local.** No prompts, no answers, no logs leave the machine.
- **The plugin prints what it's about to read** before reading it (one summary line per source).
- **The user can opt out of any source** ("skip Codex").
- **Output is not committed** unless the user explicitly says so.
- **No telemetry, no usage reporting, no model calls beyond the local Claude session.**
- A `PRIVACY.md` ships with the plugin explaining this in plain language.

---

## 8. Build sequence

1. ✅ Plan written (this file)
2. Scaffold plugin directory (`mkdir -p`, write `plugin.json`, README, LICENSE, .gitignore)
3. Dispatch parallel subagents:
   - **Agent A:** Write `build-me-md/SKILL.md` + `analyze-prompts/SKILL.md` + path reference files
   - **Agent B:** Write `interview-strengths/SKILL.md` + `question-bank.md` + `domains.md` + `scoring.md`
   - **Agent C:** Write `parse-clifton/SKILL.md` + `clifton-themes.md` + `synthesize-profile/SKILL.md` + `me-md-template.md` + `sample-me-md.md`
   - **Agent D:** Write `agents/prompt-analyzer.md` + `agents/personality-interviewer.md`
4. Validate with `plugin-validator` agent
5. Init git, initial commit
6. **Pause for confirmation** before pushing to GitHub
7. Add to `imehr-marketplace/.claude-plugin/marketplace.json`
8. Bump marketplace version, commit, push
9. Show user how to enable in `~/.claude/settings.json`

---

## 9. Open questions for Mehran (one at a time)

Only one truly blocks: **Confirm GitHub repo destination.** Default proposal: `https://github.com/imehr/me-md.git` (public). If you'd rather have it `me-md-plugin` to match `dev-log-plugin` / `book-writer-plugin` naming, say so.

Everything else has defaults that can be changed in v0.2.

---

## 10. Success criteria

- A new user with zero context can run `/me-md build` and have a complete, useful `~/ME.MD` in under 30 minutes.
- The output ME.MD is at least as specific and behavior-anchored as `MEHRAN.md` was.
- The interview is good enough that someone *with* a Clifton report still finds value in re-running the interview path.
- Plugin passes `plugin-validator` with no critical issues.
- Plugin loads correctly via `imehr-marketplace`.
- Mehran can run it on himself and the result substantially matches `MEHRAN.md` (sanity check).
