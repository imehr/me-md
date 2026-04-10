# me-md

> Build a `ME.MD` profile that captures **who you are and how you decide** — the personal counterpart to `CLAUDE.md`, `AGENT.md`, and `DESIGN.md`.

`me-md` is a Claude Code plugin that interviews you, reads your CliftonStrengths report (if you have one), analyzes your real prompt history across Claude Code / Codex / OpenCode, and synthesizes everything into a single markdown file: `ME.MD`.

Drop the resulting file in `~/ME.MD` (or any project root) and import it from your global `CLAUDE.md`:

```markdown
## Personal profile
@~/ME.MD
```

Now every AI session in every project starts with a clear picture of you — your decision style, your quality bar, your stress signals, your tooling stack — instead of you having to re-explain yourself in every new chat.

---

## What's in a ME.MD?

A 12-section structured markdown file with YAML frontmatter:

1. **Top-line identity** — name, mode, default stance, top strengths
2. **Operating principles** — your real, observable rules of engagement
3. **How you decide** — direct imperative vs option-menu, escalation ladder when you disagree
4. **Style & voice** — sentence structure, signature typos, stress tells
5. **Tooling stack** — daily drivers, defaults for new projects, anti-stack
6. **Work cadence** — bursty vs steady, hours, sprint patterns
7. **Domains you return to** — gravitational centers in your work
8. **Values & quality bar** — non-negotiables, in priority order
9. **How strengths map to behavior** — Clifton-style interpretation
10. **Rules for AI agents reading this file** — load-bearing operational guidance
11. **What this file is not** — scope boundaries
12. **Changelog** — versioned, with provenance

Each ME.MD is built with **direct quotes from your real prompts** as evidence. No invented traits. No flattery.

---

## How it works

```
/me-md build
```

The orchestrator walks you through:

1. **Consent** — explains exactly what it's about to read on your machine.
2. **Assessment detection** — asks if you have a CliftonStrengths PDF (or similar). If yes, parses it. If no, runs a structured 20–30 minute interview.
3. **Source detection** — auto-detects which AI tools you have installed (Claude Code, Codex, OpenCode) and asks which to include.
4. **Parallel analysis** — dispatches one subagent per source. Each agent extracts: prompt volume, voice, opening moves, decision signals, top projects, frustrations, signature quirks, time-of-day pattern, and the top quotes that capture how you write.
5. **Synthesis** — combines assessment + log analysis + (optional) interview answers into a draft ME.MD.
6. **Review** — shows you the draft, lets you edit before saving.
7. **Install** — optionally symlinks `~/ME.MD` and adds the import line to your global CLAUDE.md.

Run time: 5–10 minutes if you have a CliftonStrengths report; 25–40 minutes with the full interview.

---

## Two modes

### Mode A — You have a CliftonStrengths report

Pass the PDF path:

```
/me-md build path/to/your-clifton-report.pdf
```

The plugin uses the `parse-clifton` skill to extract your top themes and uses them as personality scaffolding. Then it triangulates against your actual prompt history.

### Mode B — You don't have an assessment

Just run:

```
/me-md build
```

The plugin runs the `interview-strengths` skill, which dispatches a `personality-interviewer` subagent that conducts a one-question-at-a-time conversational interview covering 8 dimensions:

1. Daily energy & cadence
2. Decision style
3. Learning vs shipping
4. Solo vs collaborative
5. Detail vs big-picture
6. Conflict & feedback
7. Tooling promiscuity
8. Quality bar & dealbreakers

The interview is **honest, behavior-anchored**, and explicitly **not a validated psychometric instrument** — it's a structured way to surface signals that the synthesizer can combine with observed behavior from your logs.

---

## Privacy

- **Everything stays on your machine.** No prompts, no answers, no logs leave your computer.
- **The plugin shows you what it's about to read** before reading it.
- **You can opt out of any source.** ("Skip Codex.")
- **No telemetry, no usage reporting.**
- **The output `ME.MD` is in `.gitignore` by default.** You decide if and where to commit it.

See [PRIVACY.md](PRIVACY.md) (shipped with the plugin) for details.

---

## Components

| Type | Name | Purpose |
|---|---|---|
| Skill | `build-me-md` | Orchestrator and entry point |
| Skill | `analyze-prompts` | Detects installed AI tools, dispatches log analysis |
| Skill | `parse-clifton` | Parses CliftonStrengths PDF reports |
| Skill | `interview-strengths` | Runs the structured interview |
| Skill | `synthesize-profile` | Combines all data into the final ME.MD |
| Agent | `prompt-analyzer` | Heavy log analysis (one per source, parallel) |
| Agent | `personality-interviewer` | Conducts the conversational interview |

---

## Installation

### Via the imehr marketplace

If you already have `imehr-marketplace` enabled, just turn on the plugin in `~/.claude/settings.json`:

```json
"enabledPlugins": {
  "me-md@imehr-marketplace": true
}
```

### Standalone

```bash
git clone https://github.com/imehr/me-md.git ~/.claude/plugins/me-md
```

Then enable in `~/.claude/settings.json` as above.

---

## Usage

After installation, in any Claude Code session:

```
/me-md build
```

Or trigger it conversationally:

> "I want to build a ME.MD profile for myself"
> "Can you analyze my Claude Code history and make me a personality file?"
> "Let's create my personal profile"

---

## Design philosophy

This plugin is built on three principles:

1. **Evidence over assertion.** Every claim in the output ME.MD must be traceable to either the assessment, the interview, or your actual prompt history. No invented traits, no flattery.

2. **One question at a time.** The interview never asks five things at once. It listens, probes, and confirms understanding before moving on.

3. **Local-first and reversible.** Nothing leaves your machine. The output is yours to edit, commit, or delete.

---

## Output example

The plugin's reference output is `MEHRAN.md`, the file Mehran Mozaffari built for himself when designing this plugin. It's a worked example of the structure and depth you can expect.

[See sample-me-md.md](skills/synthesize-profile/examples/sample-me-md.md) for a sanitized version.

---

## What this plugin is not

- **Not a validated psychometric assessment.** The interview is structured self-report. CliftonStrengths is a real assessment; this plugin's interview mode is a faithful approximation that surfaces useful signal — not a clinical instrument.
- **Not a replacement for CLAUDE.md.** CLAUDE.md says how your *tools* should behave. ME.MD says how *you* behave. Use both.
- **Not a one-shot.** Re-run it quarterly. People change. Tooling changes. The bottom half of the file (cadence, projects, stack) drifts faster than the top half (identity, decisions, voice).

---

## License

MIT — see [LICENSE](LICENSE).

## Author

Mehran Mozaffari — [github.com/imehr](https://github.com/imehr)
