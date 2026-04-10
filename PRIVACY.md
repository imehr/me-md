# Privacy

This plugin runs entirely on your local machine.

## What it reads

When you run `/me-md build`, the plugin will (with your explicit consent) read from:

| Source | Path | What it extracts |
|---|---|---|
| Claude Code history | `~/.claude/history.jsonl` | Your typed prompts (filtered for noise) |
| Claude Code projects | `~/.claude/projects/<project>/<session>.jsonl` | Sample of session prompts |
| Codex history | `~/.codex/history.jsonl` | Your Codex prompts |
| Codex sessions | `~/.codex/sessions/<year>/<month>/<day>/*.jsonl` | Sample of session rollouts |
| OpenCode storage | `~/.local/share/opencode/storage/` | Session and message JSON |
| CliftonStrengths PDF | (you provide the path) | Top themes and descriptions |

The plugin **prints a summary line** for each source before reading it, so you can see exactly what's about to happen.

## What it sends over the network

**Nothing.** Beyond what your Claude Code session already does (which is a normal Claude API call), this plugin makes zero additional network requests. No telemetry, no usage tracking, no analytics.

The only optional network operation is `gh` CLI usage *if you ask the plugin to push the result to GitHub* — and even then, you confirm before it runs.

## Where the output goes

The default output path is `~/ME.MD`. You choose. The plugin never writes to a path without showing you first.

The output file is in `.gitignore` by default to prevent accidental commits of personal data. You decide if and where to commit it.

## What it stores

- **Interview answers** are temporarily stored at `/tmp/me-md-interview-<timestamp>.json` so the synthesizer can read them. This file is deleted when the synthesis completes.
- **Prompt analysis reports** are returned in-memory by subagents and never written to disk unless you ask.
- **No persistent state** beyond the final `ME.MD` you choose to save.

## Opting out of any source

At the source-detection step, the plugin asks which AI tools to include. You can skip any of them:

> "Skip Codex"
> "Don't read OpenCode"
> "Only Claude Code"

You can also skip the entire log-analysis step and rely only on the assessment + interview.

## Deleting your data

To delete the output:

```
rm ~/ME.MD
```

The plugin retains nothing else after a run completes.

## Trust model

This plugin is open source. You can read every skill, every agent prompt, and every line of code before running it. If you find anything that violates these guarantees, please file an issue.

---

*Last updated: 2026-04-10. Plugin version: 0.1.0.*
