# Claude Code — log paths, filters, and subagent prompt

Reference file for the `analyze-prompts` skill. Load this when dispatching the Claude Code subagent. The body below becomes the subagent's task prompt — substitute `<USER>` with the actual username if needed, but most of the paths are already absolute via `~`.

---

## Where Claude Code stores prompt history

### Primary: `~/.claude/history.jsonl`

Newline-delimited JSON. One line per user input across all projects. This is the cheapest, densest source of prompt data and the one to read first.

**Fields per line:**

| Field | Type | Meaning |
|---|---|---|
| `display` | string | The prompt text as the user typed it (may include `[Image #N]` refs) |
| `pastedContents` | object | Text blobs the user pasted into the prompt (keyed by ID) |
| `timestamp` | number | Epoch milliseconds when the prompt was submitted |
| `project` | string | Working directory at submission time (the encoded project root) |

### CRITICAL FILTER — `/rate-limit-options` noise

On most machines, 80–95% of lines in `history.jsonl` have `display: "/rate-limit-options"`. These are harness telemetry, not user prompts. **ALWAYS filter them out before any analysis.**

```bash
jq -c 'select(.display != "/rate-limit-options")' ~/.claude/history.jsonl > /tmp/claude-history-clean.jsonl
wc -l /tmp/claude-history-clean.jsonl
```

If the cleaned file is more than 90% smaller than the original, the filter is working. If not, inspect for other harness noise (e.g., `/login`, empty `display` strings) and add them to the filter.

Also drop empty `display` strings:

```bash
jq -c 'select(.display != "/rate-limit-options" and .display != "" and .display != null)' ~/.claude/history.jsonl > /tmp/claude-history-clean.jsonl
```

### Secondary: `~/.claude/projects/<encoded-project>/<session-id>.jsonl`

Full session transcripts (every user message, every assistant message, every tool call). The project directory name is URL-encoded (e.g., `-Users-mehran-Documents-github-mehran-md`). Each session is a jsonl file. These files are much larger than `history.jsonl` — only read them when you need per-session context, not for volume counting.

**To extract just the user turns from a session:**

```bash
jq -r 'select(.type == "user" and .message.role == "user") | .message.content' \
  ~/.claude/projects/<encoded-project>/<session-id>.jsonl
```

**To list all sessions:**

```bash
find ~/.claude/projects -name '*.jsonl' -type f | head -50
```

## Useful jq recipes

Run these against the cleaned history (`/tmp/claude-history-clean.jsonl`).

### Total clean prompt count

```bash
wc -l /tmp/claude-history-clean.jsonl
```

### Length distribution of prompts (words)

```bash
jq -r '.display | split(" ") | length' /tmp/claude-history-clean.jsonl \
  | sort -n | uniq -c | tail -20
```

### Top 20 projects by prompt count

```bash
jq -r '.project' /tmp/claude-history-clean.jsonl \
  | sort | uniq -c | sort -rn | head -20
```

### Time-of-day histogram (local hour)

```bash
jq -r '.timestamp | (./1000 | strftime("%H"))' /tmp/claude-history-clean.jsonl \
  | sort | uniq -c
```

### Month-by-month volume

```bash
jq -r '.timestamp | (./1000 | strftime("%Y-%m"))' /tmp/claude-history-clean.jsonl \
  | sort | uniq -c
```

### Signature typo hunt

```bash
jq -r '.display' /tmp/claude-history-clean.jsonl \
  | grep -oE '\b(haev|teh|thsi|everythign|imporved|simialr|proeprly|coem|betetr|colelct|cna|liek|Wnat|whay)\b' \
  | sort | uniq -c | sort -rn
```

### Most common opening words

```bash
jq -r '.display | ascii_downcase | split(" ")[0]' /tmp/claude-history-clean.jsonl \
  | sort | uniq -c | sort -rn | head -20
```

### Frustration markers

```bash
jq -r '.display' /tmp/claude-history-clean.jsonl \
  | grep -iE 'wtf|omg|!!!|what the hell|you supposed to|i(\s|m|\')?\s?(really\s)?tired|seriously' \
  | head -30
```

---

## SUBAGENT PROMPT — send this to the prompt-analyzer subagent

> You are analyzing a user's Claude Code prompt history to extract a behavioral profile. Your output will feed into a ME.MD personality file.
>
> **Source:** Claude Code
> **Primary file:** `~/.claude/history.jsonl`
> **Secondary:** `~/.claude/projects/<encoded>/<session>.jsonl` files — use only for quote extraction, not volume.
>
> **Step 1 — Clean the source:**
>
> ```bash
> jq -c 'select(.display != "/rate-limit-options" and .display != "" and .display != null)' \
>   ~/.claude/history.jsonl > /tmp/claude-history-clean.jsonl
> wc -l /tmp/claude-history-clean.jsonl
> ```
>
> If this returns 0 or fails, stop and return: "No Claude Code prompt history available."
>
> **Step 2 — Run aggregate analyses** using the jq recipes for length distribution, top projects, time-of-day histogram, month-by-month volume, signature typos, opening words, and frustration markers.
>
> **Step 3 — Pull 15–20 representative raw quotes** covering: imperative commands, option-seeking questions, frustration blasts, reset moments, praise, and multi-command stacks. Do not paraphrase. Keep typos intact. Reference the date.
>
> **Step 4 — Return a markdown report** with exactly these sections:
>
> 1. **Volume** — total clean prompts, date range (first → last), month-by-month distribution.
> 2. **Voice** — lowercase vs mixed case, avg prompt length, run-on tendency, emoji usage, politeness markers, screenshot frequency (`[Image #N]` count).
> 3. **Opening moves** — top 15 first-words, what the user typically says when starting a session, whether they brief long-form or cold-start short.
> 4. **Decision signals** — direct imperatives vs option-seeking (ratio), examples of each.
> 5. **Top projects** — top 15 by volume, with 1-line gravitational theme per cluster.
> 6. **Frustrations** — stress tells (!!!, ALL CAPS, wtf/omg), what triggers them, examples.
> 7. **Workflow signals** — parallel dispatch language, subagent mentions, plan-file references, gap-analysis language, verification demands.
> 8. **Values and quality bar** — what the user rejects, what they demand as "done", what they compliment.
> 9. **Signature typos** — the list of misspellings that appear 3+ times.
> 10. **Time-of-day** — active hour range, peak hours, weekend presence.
> 11. **15–20 raw quotes** — verbatim, typos intact, short date.
>
> **Hard rules:**
>
> - Filter `/rate-limit-options` — no exceptions.
> - Never fabricate a statistic. Every number must come from a jq run you actually executed.
> - Never paraphrase quotes. Copy them verbatim.
> - Never correct the user's spelling.
> - Keep total output under **2500 words**. If you hit the limit, drop the longest section first.
> - Return markdown only, no commentary outside the report sections.
>
> Output the report as your final message. Do not write any files.
