# Scoring Rubric

## This is not a validated psychometric instrument.

Read that line twice. It matters.

The `interview-strengths` skill runs a structured self-report interview and maps the answers to the public CliftonStrengths framework. It is **not** the CliftonStrengths assessment. It was not normed on a population. It has no reliability or validity statistics. It is a heuristic that a thoughtful interviewer could apply with pen and paper.

What it is good for:
- Giving the `synthesize-profile` skill enough signal to draft a useful personality section in ME.MD.
- Surfacing themes that are **obviously** dominant from the user's own words.
- Producing a starting point the user can correct.

What it is not good for:
- Coaching, hiring, clinical assessment, or any high-stakes decision.
- Claiming the user "has" a theme in the Gallup sense.
- Replacing the real CliftonStrengths report if the user has one.

Say this in the final ME.MD. Do not hide it in a footnote.

---

## The 0-3 scoring rubric

For each of the 34 themes, the synthesizer assigns a score from 0 to 3 based on the full set of interview answers:

| Score | Label | Meaning |
|---|---|---|
| **0** | No signal | The user said nothing that maps to this theme, or said things that clearly contradict it. |
| **1** | Weak signal | One answer softly points toward the theme. Could be coincidence. |
| **2** | Strong signal | Two or more answers clearly point toward the theme. The user's own words show the pattern. |
| **3** | Likely top theme | Three or more answers strongly point toward the theme, and at least one of them is a vivid, behavior-anchored example. The theme is almost certainly in the user's top 5-7. |

**Ranking rule:** the synthesizer lists themes with score 3 first (as "likely top themes"), then themes with score 2 (as "supporting themes"), then notes which domains had zero signal (as "missing domain" if an entire domain is at score 0).

**Cap rule:** show the user at most 7 themes total — anything beyond that is noise at this sample size.

---

## How to score an answer

For every answer, the synthesizer asks three questions:

1. **Which themes does the question's "Maps to" field point at?** (from `question-bank.md`)
2. **Does the answer positively, negatively, or neutrally reflect each of those themes?**
3. **Is the answer a vivid behavior-anchored story, or a vague one-liner?**

Scoring moves:

- Vivid + positive → **+1 to that theme** (or +2 if it is unmistakably dominant, e.g. "I work every weekend because I want to" for Achiever)
- Vague + positive → **+0.5** (round down at the end)
- Vague + neutral → **0**
- Explicit negative → **-1** (and cap at 0)

Themes can accumulate signal across multiple questions. A theme gets to score 3 by showing up in at least three different questions with at least one vivid example.

---

## Worked example

Assume a condensed interview of 10 questions with these answers (edited for brevity):

**Q1 (daily-cadence):** "My best day last week was Saturday. Started at 6am, shipped a new feature by lunch, kept going until 10pm. Felt great."
**Q2 (daily-cadence):** "I worked last weekend because I wanted to, not because I had to."
**Q7 (decision-style):** "I look at three options and pick the fastest path that keeps my options open. Last Tuesday I chose option 2 within 20 minutes."
**Q11 (decision-style):** "First thing I make is a plan doc in docs/plans. Then code starts."
**Q15 (learning-vs-shipping):** "I read Gallup's CliftonStrengths research for three hours on Sunday. Not for work. I wanted to understand the framework."
**Q26 (solo-vs-collab):** "When I get work back from a subagent, first thing I check is whether they followed the plan file, then I run it to see if it actually works."
**Q27 (detail-vs-big-picture):** "I open git log and look at the last 50 commits to understand what kind of codebase it is."
**Q47 (quality-bar):** "Done means I've seen it work in the browser with real data. Not 'tests pass'. I don't trust anyone's 'done' until I see it."
**Q49 (quality-bar):** "Any function over 200 lines. Immediately distrust."
**Q61 (stress):** "I go quiet and send screenshots instead of paragraphs. If I'm sending single-word replies, I'm frustrated."

### Scoring pass

Going theme by theme (only themes that scored > 0 are shown):

**Achiever** (mapped in Q1, Q2):
- Q1 vivid positive (+1)
- Q2 vivid positive (+1, weekend by choice is dominant)
- **Score: 2 → 3** (because Q2 alone is the canonical Achiever signal)

**Arranger** (mapped in Q26):
- Q26 vivid positive — dispatches and verifies (+2, routing work is the Arranger signature)
- **Score: 2**

**Analytical** (mapped in Q13, Q27, Q49):
- Q27 vivid positive — "open git log" is data-first (+1)
- Q49 vivid positive — specific, evidence-based distrust (+1)
- Not asked Q13
- **Score: 2**

**Learner** (mapped in Q15, Q17, Q20):
- Q15 vivid positive — 3 hours reading, for its own sake (+2)
- **Score: 2**

**Strategic** (mapped in Q7, Q11, Q27):
- Q7 vivid positive — pick fast, keep options open (+1)
- Q11 vivid positive — first artifact is a plan (+1)
- Q27 already counted in Analytical; partial credit (+0.5)
- **Score: 2**

**Maximizer** (mapped in Q47, Q49):
- Q47 vivid positive — "don't trust anyone's 'done' until I see it" (+1)
- Q49 vivid positive — specific bar (+1)
- **Score: 2**

**Discipline** (mapped in Q11):
- Q11 vivid positive — plan file first, docs/plans convention (+1)
- **Score: 1**

**Responsibility** (mapped in Q47):
- Q47 vivid positive — won't declare done without verification (+1)
- **Score: 1**

### Final output

```
Likely top themes (interview-inferred, 2026-04-10):
1. Achiever — Executing (score 3)
2. Arranger — Executing (score 2)
3. Analytical — Strategic Thinking (score 2)
4. Learner — Strategic Thinking (score 2)
5. Strategic — Strategic Thinking (score 2)
6. Maximizer — Influencing (score 2)

Supporting themes (weak signal):
- Discipline, Responsibility

Missing domain signal: Relationship Building
```

This result closely matches MEHRAN.md's Top 5 (Learner, Achiever, Arranger, Individualisation, Analytical) — with the notable caveat that **Individualisation** was not surfaced because no question in this 10-question sample mapped to it strongly. That is exactly the kind of gap that larger interviews close.

---

## Confidence calibration

How reliable are the scores given the number of questions asked?

| Questions asked | What is reliable |
|---|---|
| **< 10** | Only the top 2-3 themes. Everything else is noise. |
| **10-15** | Top 3 themes are reliable. The 4th and 5th are suggestive. |
| **20-25** | Top 5 themes are reliable. Missing domains are detectable. |
| **30+** | Diminishing returns. You are not getting much better signal per question. |

**Target:** 20-30 questions, producing a reliable top 5.

The synthesizer should report these calibration bounds honestly in the ME.MD. Something like:

```
This profile is derived from a 23-question self-report interview. At this sample
size, the top 5 themes are directionally reliable; treat themes beyond the top 5
as suggestive only.
```

Do not dress up the confidence. Users can tell when they are being sold to.

---

## The user owns the final list

After the synthesizer produces a ranked theme list, the orchestrator (`build-me-md`) shows it to the user before writing the file. The user can:

- **Accept all** — write ME.MD as-is.
- **Reorder** — swap positions, add, or remove themes.
- **Override entirely** — replace the inferred themes with their own list.
- **Mark as uncertain** — add a "probably" or "this might be wrong" note to any theme.

This is not a feature; it is a contract. The file is the user's. The synthesizer drafts; the user ships. Any claim in the final ME.MD that the user did not approve is a bug.

## Reminder for the synthesizer

When writing the strengths section of ME.MD:

1. Name the themes.
2. Cite the specific interview answers that led to each theme (in a short `sources:` comment or footnote).
3. State the sample size.
4. State that this is interview-derived, not assessment-derived.
5. Offer the user a way to override.

Never present interview-inferred themes as if they came from Gallup. Never omit the caveat. Never claim certainty the rubric cannot support.
