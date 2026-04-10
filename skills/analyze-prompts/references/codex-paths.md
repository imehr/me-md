# Codex — log paths, filters, and subagent prompt

Reference file for the `analyze-prompts` skill. Load this when dispatching the Codex subagent. The body below is the subagent's task prompt.

---

## Where Codex stores prompt history

### Primary: `~/.codex/history.jsonl`

Newline-delimited JSON of every prompt submitted to Codex across all sessions. Lean and fast to read.

**Fields per line (confirm by reading the first line):**

| Field | Type | Meaning |
|---|---|---|
| `session_id` | string | UUID linking this prompt to a rollout file |
| `ts` | number | Epoch seconds (NOT milliseconds — Codex uses seconds) |
| `text` | string | The prompt as the user typed it |

Note: Codex's exact field names have changed across versions. Always verify by reading the first line:

```bash
head -n 1 ~/.codex/history.jsonl | jq .
```

If the field is `prompt` instead of `text`, or `timestamp` instead of `ts`, adjust all downstream jq accordingly.

### Secondary: `~/.codex/sessions/<YYYY>/<MM>/<DD>/rollout-<timestamp>-<uuid>.jsonl`

Full per-session rollouts. Each file is a single session captured as an event stream. Format varies by Codex version — do not assume a schema. Inspect first:

```bash
# Find a recent rollout
find ~/.codex/sessions -name 'rollout-*.jsonl' -type f \
  | sort | tail -5

# Inspect structure
head -n 20 ~/.codex/sessions/<YYYY>/<MM>/<DD>/rollout-<ts>-<uuid>.jsonl | jq .
```

Common shapes seen in recent Codex versions:

- Events with a `type` field (`user_message`, `assistant_message`, `tool_call`, etc.) and a `payload` or `content` field.
- Events keyed by `role` (`user`, `assistant`, `system`).
- Events with `kind: "turn"` and nested `.turn.user.text`.

**Do not hardcode.** Read one sample, identify the shape, then write the extraction jq.

### Tertiary: `~/.codex/session_index.jsonl`

Flat index of all sessions — useful for counting sessions and mapping session_id → rollout file path. Fields typically include `session_id`, `started_at`, `ended_at`, `rollout_path`, and `project` or `cwd`.

### DO NOT TOUCH

- `~/.codex/state_5.sqlite` — binary, schema unclear, slow to parse with sqlite3 CLI.
- `~/.codex/logs_2.sqlite` — same. Ignore.
- Any `.wal` or `.shm` files next to those sqlite files.

All the text data you need lives in the `.jsonl` files. Stay there.

## Useful jq recipes

### Total Codex prompts

```bash
wc -l ~/.codex/history.jsonl
```

### Session count

```bash
wc -l ~/.codex/session_index.jsonl 2>/dev/null \
  || find ~/.codex/sessions -name 'rollout-*.jsonl' | wc -l
```

### Time-of-day histogram (ts is epoch seconds here)

```bash
jq -r '.ts | strftime("%H")' ~/.codex/history.jsonl \
  | sort | uniq -c
```

### Month-by-month volume

```bash
jq -r '.ts | strftime("%Y-%m")' ~/.codex/history.jsonl \
  | sort | uniq -c
```

### Length distribution

```bash
jq -r '.text | split(" ") | length' ~/.codex/history.jsonl \
  | sort -n | uniq -c | tail -20
```

### Signature typo hunt

```bash
jq -r '.text' ~/.codex/history.jsonl \
  | grep -oE '\b(haev|teh|thsi|everythign|imporved|simialr|proeprly|coem|betetr|colelct|cna|liek|Wnat|whay)\b' \
  | sort | uniq -c | sort -rn
```

### Opening words

```bash
jq -r '.text | ascii_downcase | split(" ")[0]' ~/.codex/history.jsonl \
  | sort | uniq -c | sort -rn | head -20
```

### Extract user turns from a rollout (example — adjust after inspection)

```bash
# Version A: events with type + payload.text
jq -r 'select(.type == "user_message") | .payload.text' rollout-*.jsonl

# Version B: role-keyed events
jq -r 'select(.role == "user") | .content' rollout-*.jsonl

# Version C: turn-nested
jq -r '.turn.user.text // empty' rollout-*.jsonl
```

Always pipe through `grep -v '^$'` to drop empty lines.

---

## SUBAGENT PROMPT — send this to the prompt-analyzer subagent

> You are analyzing a user's Codex prompt history to extract a behavioral profile. Your output will feed into a ME.MD personality file.
>
> **Source:** Codex (gpt-5.x-codex)
> **Primary file:** `~/.codex/history.jsonl`
> **Secondary:** `~/.codex/sessions/<YYYY>/<MM>/<DD>/rollout-*.jsonl` (event streams — schema varies)
> **Index:** `~/.codex/session_index.jsonl` (if present)
>
> **DO NOT read** `~/.codex/state_5.sqlite`, `~/.codex/logs_2.sqlite`, or any `.wal`/`.shm` files. Stay in `.jsonl`.
>
> **Step 1 — Verify the history schema:**
>
> ```bash
> head -n 1 ~/.codex/history.jsonl | jq .
> ```
>
> Confirm which fields hold the prompt text and the timestamp. Codex uses `text` + `ts` in recent versions but has used `prompt` and `timestamp` in older builds. Adjust all downstream jq to match. If the file does not exist, stop and return: "No Codex prompt history available."
>
> **Step 2 — Inspect a rollout sample** before extracting from rollouts:
>
> ```bash
> find ~/.codex/sessions -name 'rollout-*.jsonl' -type f | sort | tail -1 \
>   | xargs head -n 20 | jq .
> ```
>
> Identify the user-turn shape (type-based, role-based, or turn-nested). Write your extraction jq only after you see the structure.
>
> **Step 3 — Run aggregate analyses** using jq recipes for total prompts, session count, time-of-day histogram, month-by-month volume, length distribution, signature typos, opening words.
>
> **Step 4 — Pull 10–15 representative raw quotes** from `history.jsonl` or rollouts covering: imperative commands, gap-analysis language, review requests, frustration, and multi-command stacks. Preserve typos. Note the date from `ts`.
>
> **Step 5 — Return a markdown report** with exactly these sections:
>
> 1. **Volume** — total prompts, session count, date range, month-by-month.
> 2. **Voice** — avg prompt length, lowercase vs mixed case, emoji frequency, politeness markers.
> 3. **Opening moves** — top 15 first-words, how the user kicks off a Codex session.
> 4. **Decision signals** — direct imperatives vs option-seeking.
> 5. **Top projects** — top 10 projects or working directories by session count (from `session_index.jsonl` if present, otherwise inferred).
> 6. **Frustrations** — stress tells, examples.
> 7. **Workflow signals** — how the user uses Codex specifically (review? gap analysis? PAL dispatch? worker mode?).
> 8. **Tool specialization** — any signal that the user routes specific kinds of work to Codex vs other agents.
> 9. **Signature typos** — list with counts.
> 10. **Time-of-day** — active hour range, peak hours.
> 11. **10–15 raw quotes** — verbatim, typos intact, short date.
>
> **Hard rules:**
>
> - Verify the `history.jsonl` schema before running any jq.
> - Inspect one rollout before writing rollout extraction jq.
> - Never touch the sqlite files.
> - Never fabricate a statistic.
> - Never paraphrase quotes.
> - Keep total output under **2500 words**.
> - Return markdown only.
>
> Output the report as your final message. Do not write any files.
