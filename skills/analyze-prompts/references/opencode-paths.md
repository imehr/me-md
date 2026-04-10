# OpenCode — log paths, filters, and subagent prompt

Reference file for the `analyze-prompts` skill. Load this when dispatching the OpenCode subagent. The body below is the subagent's task prompt.

---

## Where OpenCode stores prompt history

### Primary: `~/.local/share/opencode/storage/`

OpenCode persists every session, message, message part, and project as individual JSON files under this directory tree. This is the **only** place to read. It's cheap, human-readable, and idempotent.

```
~/.local/share/opencode/storage/
├── session/
│   └── <session-id>.json        # one file per session
├── message/
│   └── <message-id>.json        # one file per message (role: user / assistant)
├── part/
│   └── <part-id>.json           # message content parts (text, tool calls, etc.)
└── project/
    └── <project-id>.json        # project metadata (name, path, created_at)
```

Each file is a small JSON object keyed by ID. Walk the tree with `find` and pipe to `jq`.

### DO NOT TOUCH

- `~/Library/Application Support/opencode/opencode.db` — this is a 2 GB+ SQLite database. Slow, duplicative of the storage directory, unclear schema. **Never read it.**
- Any `.wal`, `.shm`, or `.db-journal` files next to the sqlite.
- Any binary cache directories under `~/Library/Caches/opencode/`.

Stay inside `~/.local/share/opencode/storage/`.

### Secondary: `~/.local/state/opencode/prompt-history.jsonl`

A flat newline-delimited JSON log of raw typing history (what the user actually typed, before any session framing). Useful for typo hunting and length distribution. Check if it exists first:

```bash
test -f ~/.local/state/opencode/prompt-history.jsonl && echo "yes" || echo "no"
```

If present, treat it as a second, lighter-weight data source that complements the storage-directory walk.

## How to extract user prompts from storage

### Step 1 — Inspect a sample message file

```bash
ls ~/.local/share/opencode/storage/message/ | head -5 \
  | xargs -I{} cat ~/.local/share/opencode/storage/message/{} | jq .
```

Confirm the field names. Typical shape:

```json
{
  "id": "msg_01H...",
  "sessionID": "ses_01H...",
  "role": "user",
  "createdAt": 1730000000000,
  "parts": ["prt_01H...", "prt_01H..."]
}
```

The `parts` array lists part IDs — the actual text lives in `part/<part-id>.json`.

### Step 2 — Inspect a sample part file

```bash
ls ~/.local/share/opencode/storage/part/ | head -5 \
  | xargs -I{} cat ~/.local/share/opencode/storage/part/{} | jq .
```

Typical shape:

```json
{
  "id": "prt_01H...",
  "messageID": "msg_01H...",
  "type": "text",
  "text": "the actual prompt content here"
}
```

Parts can also be `tool_call`, `tool_result`, `image`, etc. Only `type: "text"` on a user-role message is a prompt.

### Step 3 — Walk user messages → their text parts

```bash
# Get all user-role message files
grep -l '"role":"user"' ~/.local/share/opencode/storage/message/*.json \
  > /tmp/opencode-user-messages.txt
wc -l /tmp/opencode-user-messages.txt

# For each, pull the part IDs
jq -r '.parts[]' $(cat /tmp/opencode-user-messages.txt) \
  > /tmp/opencode-user-part-ids.txt

# Fetch each part's text
while read -r pid; do
  f=~/.local/share/opencode/storage/part/${pid}.json
  [ -f "$f" ] && jq -r 'select(.type=="text") | .text' "$f"
done < /tmp/opencode-user-part-ids.txt > /tmp/opencode-user-prompts.txt

wc -l /tmp/opencode-user-prompts.txt
```

For large histories (thousands of files), prefer a single jq pass:

```bash
jq -r 'select(.role=="user") | .parts[]' \
  ~/.local/share/opencode/storage/message/*.json \
  > /tmp/opencode-user-part-ids.txt
```

### Step 4 — Or use prompt-history.jsonl as a shortcut

If `~/.local/state/opencode/prompt-history.jsonl` exists, it bypasses the walk:

```bash
jq -r '.text // .prompt // empty' ~/.local/state/opencode/prompt-history.jsonl \
  > /tmp/opencode-user-prompts.txt
```

Inspect the first line first to confirm field names.

## Useful recipes

### Total user prompts

```bash
wc -l /tmp/opencode-user-prompts.txt
```

### Total sessions

```bash
ls ~/.local/share/opencode/storage/session/ | wc -l
```

### Projects

```bash
jq -r '.name // .path // .id' ~/.local/share/opencode/storage/project/*.json \
  | sort | uniq -c | sort -rn | head -20
```

### Time-of-day (from message createdAt — epoch ms)

```bash
jq -r 'select(.role=="user") | (.createdAt/1000 | strftime("%H"))' \
  ~/.local/share/opencode/storage/message/*.json \
  | sort | uniq -c
```

### Month-by-month

```bash
jq -r 'select(.role=="user") | (.createdAt/1000 | strftime("%Y-%m"))' \
  ~/.local/share/opencode/storage/message/*.json \
  | sort | uniq -c
```

### Length distribution

```bash
awk '{print NF}' /tmp/opencode-user-prompts.txt \
  | sort -n | uniq -c | tail -20
```

### Signature typo hunt

```bash
grep -oE '\b(haev|teh|thsi|everythign|imporved|simialr|proeprly|coem|betetr|colelct|cna|liek|Wnat|whay)\b' \
  /tmp/opencode-user-prompts.txt \
  | sort | uniq -c | sort -rn
```

### Opening words

```bash
awk '{print tolower($1)}' /tmp/opencode-user-prompts.txt \
  | sort | uniq -c | sort -rn | head -20
```

---

## SUBAGENT PROMPT — send this to the prompt-analyzer subagent

> You are analyzing a user's OpenCode prompt history to extract a behavioral profile. Your output will feed into a ME.MD personality file.
>
> **Source:** OpenCode (multi-model sandbox, routes through GLM, Kimi, MiniMax, etc.)
> **Primary directory:** `~/.local/share/opencode/storage/`
> **Secondary file:** `~/.local/state/opencode/prompt-history.jsonl` (may not exist)
>
> **DO NOT touch** `~/Library/Application Support/opencode/opencode.db` or any sqlite/wal/shm files. Stay in the storage directory and the state-level jsonl.
>
> **Step 1 — Confirm the storage layout and schema:**
>
> ```bash
> ls ~/.local/share/opencode/storage/
> ls ~/.local/share/opencode/storage/message/ | head -3 \
>   | xargs -I{} cat ~/.local/share/opencode/storage/message/{} | jq .
> ls ~/.local/share/opencode/storage/part/ | head -3 \
>   | xargs -I{} cat ~/.local/share/opencode/storage/part/{} | jq .
> ```
>
> Confirm the field names (`role`, `parts`, `createdAt`, `text`, `type`). Adjust jq if they differ. If the directory does not exist, stop and return: "No OpenCode prompt history available."
>
> **Step 2 — Build a flat list of user prompts.** Prefer `prompt-history.jsonl` if it exists; otherwise walk `message/` → `part/` per the recipes in this reference file. Write the flat list to `/tmp/opencode-user-prompts.txt`.
>
> **Step 3 — Run aggregate analyses:** total prompts, session count, project list, time-of-day histogram, month-by-month volume, length distribution, signature typos, opening words.
>
> **Step 4 — Pull 10–15 representative raw quotes.** Cover: imperative commands, option-seeking prompts, fan-out / multi-model language, frustration, multi-command stacks. Preserve typos. Note the date.
>
> **Step 5 — Return a markdown report** with exactly these sections:
>
> 1. **Volume** — total user prompts, total sessions, date range, month-by-month.
> 2. **Voice** — avg length, lowercase vs mixed, emoji usage, politeness.
> 3. **Opening moves** — top 15 first-words, kickoff patterns.
> 4. **Decision signals** — imperative vs option-seeking, examples.
> 5. **Top projects** — top 10 by session count or name frequency.
> 6. **Frustrations** — stress tells, examples.
> 7. **Workflow signals** — model routing language (mentions of glm, kimi, minimax, gemini), fan-out requests, skill/plugin drafting.
> 8. **Tool specialization** — what the user uses OpenCode for specifically vs other agents.
> 9. **Signature typos** — list with counts.
> 10. **Time-of-day** — active hour range.
> 11. **10–15 raw quotes** — verbatim, typos intact, short date.
>
> **Hard rules:**
>
> - Never read the opencode sqlite database.
> - Verify schema before running aggregate jq.
> - Never fabricate a statistic.
> - Never paraphrase quotes.
> - Keep total output under **2500 words**.
> - Return markdown only.
>
> Output the report as your final message. Do not write any files.
