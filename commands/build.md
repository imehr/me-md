---
description: Build a ME.MD personality and decision-making profile by parsing a CliftonStrengths report (if provided) or running a structured interview, then triangulating against the user's real prompt history across Claude Code, Codex, and OpenCode.
argument-hint: "[optional path to CliftonStrengths PDF]"
allowed-tools: Read, Write, Edit, Bash, Glob, Grep, Task
---

# /me-md build

Build a comprehensive `ME.MD` profile for the user — a machine-readable specification of how they think, decide, and work.

Invoke the `build-me-md` skill to run the full workflow. Pass `$ARGUMENTS` through as the optional assessment PDF path:

- If `$ARGUMENTS` is a file path → pass it to `build-me-md` as the CliftonStrengths argument.
- If `$ARGUMENTS` is empty → invoke `build-me-md` with no argument so it prompts for an assessment path or falls through to interview mode.
- If `$ARGUMENTS` contains `--resume <path>` → pass the path as the resumable interview file; `build-me-md` will hand it to `interview-strengths` with resume mode.

Follow the build-me-md skill exactly. Do not improvise a shortcut workflow. Do not skip consent, source detection, or the draft review step.

## Examples

- `/me-md build` — no assessment, falls through to interview mode
- `/me-md build ~/Downloads/my-clifton-report.pdf` — parses the PDF, then analyzes prompt history
- `/me-md build --resume /tmp/me-md-interview-1760000000.json` — resume an unfinished interview
