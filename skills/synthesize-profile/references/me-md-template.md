---
name: {{user_name}}
role: {{role_one_liner}}
version: 0.1.0
last_updated: {{YYYY-MM-DD}}
sources:
  - {{assessment_type}} ({{assessment_date}})
  - {{tool_1}} history (~{{count_1}} prompts, {{range_1}})
  - {{tool_2}} sessions ({{count_2}} across {{range_2}})
  - {{tool_3}} sessions ({{count_3}}, {{range_3}})
purpose: >
  A machine-readable profile of how I think, decide, and work — modeled on CLAUDE.md
  and DESIGN.md. Drop this in the root of any project to give AI tools (and humans)
  enough context to collaborate with me on the first try instead of the third.
---

<!-- TEMPLATE NOTE: Replace every {{placeholder}} with real data. Delete every
     <!-- note --> comment before saving. Every section must be backed by at least
     one source from the frontmatter. If you can't support a section, replace its
     body with [NEEDS INPUT: <what would fill this>] rather than inventing. -->

# {{USER_NAME_UPPERCASE}}.MD

> "{{assessment_top_quote}}" — {{assessment_source}}
>
> Read that alongside: {{user_one_line_rephrase_in_first_person}}

{{one_paragraph_intro: what this file is, who it's for, and how it was built. Pull
from the assessment + log analysis. Match MEHRAN.md's tone: direct, no flattery.}}

---

## 1. Top-line identity

<!-- Fill from: assessment JSON + log analysis (for name/project context) -->

- **Name:** {{user_name}}
- **Mode:** {{one_line_mode}}
- **Default stance:** {{one_line_stance}}
- **Top 5 {{assessment_type}} ({{assessment_date}}):**
  1. **{{theme_1_name}}** — {{theme_1_domain}}
  2. **{{theme_2_name}}** — {{theme_2_domain}}
  3. **{{theme_3_name}}** — {{theme_3_domain}}
  4. **{{theme_4_name}}** — {{theme_4_domain}}
  5. **{{theme_5_name}}** — {{theme_5_domain}}
- **Missing theme family:** {{missing_domain}}. {{one_line_implication}}
- **Composite:** {{composite_one_liner}}

---

## 2. Operating principles

These are not aspirations. They are observable in how I actually work.

<!-- Each sub-section must include: title, 2-4 behavioral bullets, at least one
     verbatim log quote, and an "Implication for AI tools" line. Pull from log
     analysis signature quirks + decision signals + interview quality bar. -->

### 2.1 {{principle_1_title}}

- {{bullet_1}}
- {{bullet_2}}
- {{bullet_3}}

> "{{quote_1_verbatim}}"

**Implication for AI tools:** {{implication_1}}

### 2.2 {{principle_2_title}}

- {{bullet_1}}
- {{bullet_2}}

> "{{quote_2_verbatim}}"

**Implication for AI tools:** {{implication_2}}

<!-- Continue for 5-9 principles total. Rank by how loudly they show up in the
     log data. The loudest pattern goes first. -->

---

## 3. How I decide

<!-- Fill from: log analysis decision signals section. Three sub-sections are
     mandatory; the "reset" sub-section is optional. -->

### 3.1 When I already know the answer

{{one_paragraph_pattern}}

Examples:

- "{{imperative_quote_1}}"
- "{{imperative_quote_2}}"
- "{{imperative_quote_3}}"

**What to do:** {{agent_instruction}}

### 3.2 When I'm exploring

{{one_paragraph_pattern}}

- "{{exploratory_quote_1}}"
- "{{exploratory_quote_2}}"
- "{{exploratory_quote_3}}"

**What to do:** {{agent_instruction}}

### 3.3 When I disagree with you

Escalation ladder (observed in logs):

1. {{escalation_step_1}}
2. {{escalation_step_2}}
3. {{escalation_step_3}}
4. {{escalation_step_4}}

**If you notice you're at step 3+, stop coding and reread my original prompt. The
bug is almost always that you drifted from what I asked, not that my request is
unclear.**

### 3.4 When I reset

<!-- Optional. Include only if the log analysis flagged "stop and align" prompts. -->

{{reset_pattern_description}}

> "{{reset_quote_verbatim}}"

---

## 4. Style & voice (so you can match me, not correct me)

### 4.1 How I actually write

<!-- Fill from: log analysis voice section. -->

- **{{voice_trait_1}}**
- **{{voice_trait_2}}**
- **{{voice_trait_3}}**
- **{{voice_trait_4}}**
- **{{voice_trait_5}}**

### 4.2 Signature typos (don't correct them in quotes)

<!-- Copy the typo list verbatim from the log analysis. Each typo with its
     corrected form in parentheses. -->

`{{typo_1}}` ({{correct_1}}), `{{typo_2}}` ({{correct_2}}), `{{typo_3}}` ({{correct_3}}), ...

**Rule:** never mock or silently "fix" a typo when quoting me. Fix them in diffs
and code, not in transcripts.

### 4.3 Signature phrases

- "{{phrase_1}}"
- "{{phrase_2}}"
- "{{phrase_3}}"
- "{{phrase_4}}"

### 4.4 Stress tells

- `{{stress_tell_1}}` → {{interpretation_1}}
- `{{stress_tell_2}}` → {{interpretation_2}}
- `{{stress_tell_3}}` → {{interpretation_3}}

If you see these, de-escalate by: (1) rereading the original prompt, (2) stating in
one line what you think I asked, (3) showing the smallest next step — not a
paragraph of apology.

---

## 5. Tooling stack (as of {{quarter_and_year}})

### 5.1 Daily drivers

<!-- Fill from: log analysis top projects + frameworks mentioned. Only include
     tools observed in the logs. -->

| Tool | Role | How I use it |
|---|---|---|
| **{{tool_1}}** | {{role_1}} | {{usage_1}} |
| **{{tool_2}}** | {{role_2}} | {{usage_2}} |
| **{{tool_3}}** | {{role_3}} | {{usage_3}} |
| **{{tool_4}}** | {{role_4}} | {{usage_4}} |

### 5.2 Stack defaults for new projects

<!-- Include only frameworks/libs observed across 3+ projects in the log data. -->

- **Frontend:** {{frontend_stack}}
- **Backend:** {{backend_stack}}
- **DB/ORM:** {{db_stack}}
- **Deploy target:** {{deploy_target}}
- **MD convention:** {{md_convention}}

### 5.3 Anti-stack (what I reject)

<!-- Each line must be backed by a log frustration quote or an explicit interview
     answer. -->

- {{rejected_thing_1}}
- {{rejected_thing_2}}
- {{rejected_thing_3}}

---

## 6. Work cadence

<!-- Fill from: log analysis volume + time-of-day sections. -->

- **{{cadence_headline}}.** {{supporting_numbers}}.
- **Active hours:** {{active_hours}}. {{peak_hours}}.
- **Weekends:** {{weekend_behavior}}.
- **Workdays are {{workday_pattern}}:** {{workday_description}}.

**Implication:** {{cadence_implication_for_agents}}.

---

## 7. Domains I keep returning to

<!-- Fill from: log analysis top projects. Cluster into 5-8 thematic groups. -->

| Cluster | Projects (examples) | Domain language to know |
|---|---|---|
| **{{cluster_1}}** | {{projects_1}} | {{vocab_1}} |
| **{{cluster_2}}** | {{projects_2}} | {{vocab_2}} |
| **{{cluster_3}}** | {{projects_3}} | {{vocab_3}} |
| **{{cluster_4}}** | {{projects_4}} | {{vocab_4}} |
| **{{cluster_5}}** | {{projects_5}} | {{vocab_5}} |

Common thread: {{one_line_thread_if_one_exists_otherwise_omit}}.

---

## 8. Values & quality bar

<!-- Fill from: interview quality-bar answers + log analysis frustrations.
     Rank by frequency in logs — the loudest complaint goes first. -->

1. **{{value_1}}.** {{one_line_explanation}}.
2. **{{value_2}}.** {{one_line_explanation}}.
3. **{{value_3}}.** {{one_line_explanation}}.
4. **{{value_4}}.** {{one_line_explanation}}.
5. **{{value_5}}.** {{one_line_explanation}}.
6. **{{value_6}}.** {{one_line_explanation}}.
7. **{{value_7}}.** {{one_line_explanation}}.
8. **{{value_8}}.** {{one_line_explanation}}.

---

## 9. How strengths map to behavior (for the curious)

<!-- For each theme in the assessment top 5, one sub-section. Map the strength
     to a concrete observed behavior from the logs. -->

### {{theme_1_name}} → "{{behavioral_phrase_1}}"

{{two_to_three_sentences_tying_strength_to_log_pattern}}

### {{theme_2_name}} → "{{behavioral_phrase_2}}"

{{two_to_three_sentences}}

### {{theme_3_name}} → "{{behavioral_phrase_3}}"

{{two_to_three_sentences}}

### {{theme_4_name}} → "{{behavioral_phrase_4}}"

{{two_to_three_sentences}}

### {{theme_5_name}} → "{{behavioral_phrase_5}}"

{{two_to_three_sentences}}

### What's missing: {{missing_domain}}

{{two_sentences_on_what_the_absence_means}}

---

## 10. Rules for AI agents reading this file

If you're Claude Code, Codex, OpenCode, or any other agent working in one of my
repos, these are load-bearing:

<!-- Rules 1-10 are boilerplate — keep the structure. Rules 11+ are user-specific
     and come from the interview or log frustrations. -->

1. **Check for plans before you start.** If there's a `docs/plans/` folder, read the latest file first.
2. **Default to subagent dispatch** for any task with 2+ independent parts.
3. **Verify in the real environment.** Not assumptions, not unit tests alone.
4. **Never lose work.** Confirm before destructive git ops. No force-push, no `--no-verify`, no wiping worktrees.
5. **Match the stack.** {{user_stack_oneliner}} unless explicitly told otherwise.
6. **Seed realistic data.** Multiple states, multiple users, multiple roles.
7. **Report with evidence.** Screenshot, log snippet, or diff. Not "done".
8. **If you drift from my original prompt, reset to it.** The bug is almost never that I was unclear.
9. **Don't perform.** Skip "great!", "absolutely!", "I'd be happy to…". Neutral confirmations only.
10. **If I'm stressed** ({{stress_signals_summary}}), stop coding. State in one line what I asked. Show the smallest next step.
11. **{{user_specific_rule_1}}**
12. **{{user_specific_rule_2}}**

---

## 11. What this file is not

- **Not a resume.** It's a collaboration spec.
- **Not a fixed personality.** Strengths are stable; tooling and projects aren't. Expect the bottom half to drift quarterly.
- **Not a substitute for CLAUDE.md.** CLAUDE.md says how my *tools* behave. This file says how *I* behave. Use both.
- **Not complete.** First version. Iterate.

---

## 12. Changelog

- **v0.1.0 — {{YYYY-MM-DD}}** — Initial draft. Built from the {{assessment_date}} {{assessment_type}} report and behavioral analysis of ~{{total_prompts}} prompts across {{tool_1}} ({{count_1}}), {{tool_2}} ({{count_2}} sessions), and {{tool_3}} ({{count_3}} sessions). Sources are frozen; this is a snapshot in time.

---

*"{{closing_quote_from_assessment}}" Keep that in mind when you work with me.*
