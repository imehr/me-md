# CliftonStrengths Domains Reference

This file maps the four CliftonStrengths domains and their 34 themes to interview signals. It is used by the `synthesize-profile` skill to translate interview answers into a Clifton-style "top themes" section in the final ME.MD.

## Important caveat

This document is based on Gallup's **publicly described** CliftonStrengths framework — the names of the 34 themes, the four domains, and high-level plain-language descriptions. It does **not** reproduce the proprietary CliftonStrengths assessment, scoring methodology, or any copyrighted item bank. A real CliftonStrengths Top 5 report is a validated psychometric instrument; this interview is not. Treat the mapping as a structured heuristic, not a substitute for Gallup's actual product.

If the user has access to the real assessment, they should use it (via the `parse-clifton` skill path instead).

## The four domains

Gallup groups the 34 themes into four domains based on how the strength shows up in work:

1. **Strategic Thinking** — How people absorb information, think about it, and analyze it. Themes that help a person focus on what could be.
2. **Executing** — How people make things happen. Themes that help turn ideas into reality.
3. **Influencing** — How people reach broader audiences. Themes that help take charge, speak up, and make sure others are heard.
4. **Relationship Building** — How people build strong relationships. Themes that hold a team together and make the whole greater than the sum of its parts.

A person with all Top 5 in one domain is extreme in that direction. A spread across domains is more common. A person's *missing* domain is often as telling as their top themes — e.g., Mehran's Top 5 has zero Influencing themes, which explains a lot about how he communicates.

---

## Strategic Thinking domain (8 themes)

### Analytical
What it is: A need to understand causes, patterns, and evidence before acting. The "prove it" theme. Analytical people are skeptical by default and become more confident when a claim is grounded in data.

Interview signals:
- Q13, Q27, Q28, Q31, Q49, Q50 — any answer where the user reaches for data, examples, or evidence over intuition
- Phrasing like "show me", "prove it", "what's the data"
- Walking into a messy codebase and looking at git log, tests, or a specific module rather than "the overall feel"

### Context
What it is: Needs to understand history — how did we get here — before acting in the present. Finds the present confusing without the backstory.

Interview signals:
- Q27, Q30, Q32 — answers that prioritize reading history, decision logs, or prior designs before touching anything
- Wants to read the intro of a design doc, not skip to the schema
- Asks "why was it built this way?" before proposing a change

### Futuristic
What it is: Pulled toward what could be. Energized by descriptions of the future. Tends to pull others into visions.

Interview signals:
- Q11, Q30, Q59 — answers that describe an imagined end state vividly
- "5 years from now" questions where the user lights up
- Talks about projects in terms of what they will become, not what they are

### Ideation
What it is: Fascinated by ideas. Finds novel connections between disparate concepts. Generates options easily.

Interview signals:
- Q11, Q46 — answers that produce multiple alternative framings spontaneously
- When asked for one idea, the user offers three
- Builds tools for themselves because they saw a gap no one else did

### Input
What it is: Collector. Of information, books, tools, links, quotes. Archivist energy.

Interview signals:
- Q15, Q17, Q23, Q32, Q41, Q44 — answers that describe accumulating many tools, tabs, references, or bookmarks
- Reads docs end-to-end for the pleasure of it
- Uses many AI tools not because they need to, but because they find each one interesting

### Intellection
What it is: Likes to think. Enjoys mental activity for its own sake. Introspective.

Interview signals:
- Q8, Q14 — answers that describe thinking alone, turning problems over, preferring quiet
- "I make decisions better alone" with a concrete example
- Comfortable with long silences in a conversation

### Learner
What it is: Deeply drawn to the *process* of learning, not the credential. The journey matters more than the destination.

Interview signals:
- Q15, Q17, Q19, Q20 — answers that describe reading for the sake of reading, or picking up a framework just to see how it thinks
- "I build to learn" — tools and projects are vehicles for learning
- Gets restless if a week passes without learning something new

### Strategic
What it is: Sees patterns where others see complexity. Quickly sorts through clutter to find the best route forward.

Interview signals:
- Q7, Q9, Q11, Q27, Q29, Q30 — answers that describe quickly choosing a path through many options
- Estimates by pattern-matching to past projects
- First artifact on a new project is a plan or a sketch, not code

---

## Executing domain (9 themes)

### Achiever
What it is: Every day starts at zero. A constant hum of needing to make measurable progress. Works weekends because the clock resets.

Interview signals:
- Q1, Q2, Q4, Q20 — answers that describe "I worked last Sunday because I wanted to"
- A week where "nothing got done" feels emotionally bad
- Tracks progress compulsively even without a boss asking

### Arranger
What it is: Likes configuring. Sees multiple resources (people, tools, models) and orchestrates them into alignment. Enjoys the orchestration problem almost as much as the core problem.

Interview signals:
- Q26, Q45, Q46 — answers that describe dispatching work, building pipelines, or routing tasks to the right model
- "I dispatch to subagents by role" — enjoys assigning
- Builds their own tools to coordinate other tools

### Belief
What it is: Has enduring core values. Work has to align with them or it feels wrong.

Interview signals:
- Q55, Q56, Q57, Q58, Q59 — answers that describe a non-negotiable principle
- Walked away from a project because it violated something
- "I refuse to use X" with a reason that is ethical, not technical

### Consistency
What it is: Believes in equal treatment and fair rules. Dislikes favoritism.

Interview signals:
- Q10, Q34, Q37 — answers that describe applying the same standard to everyone
- Gives the same feedback to senior and junior
- Uncomfortable with "special case" exceptions

### Deliberative
What it is: Careful. Private. Anticipates obstacles. Does not rush decisions.

Interview signals:
- Q7, Q8, Q13, Q29, Q37, Q60 — answers that describe waiting, checking twice, thinking before speaking
- Slow to adopt new tools
- Keeps some things private even from close teammates

### Discipline
What it is: Creates structure and routine. Needs predictability and order to function well.

Interview signals:
- Q3, Q5, Q6, Q45, Q51 — answers that describe daily rituals, tracked logs, repeatable setups
- Has a morning ritual they guard
- Enforces their own standards even when no one is watching

### Focus
What it is: Sets direction and follows through. Filters out distractions. Asks "is this getting me where I need to go?"

Interview signals:
- Q6, Q12, Q16 — answers that describe saying no, guarding focus blocks, cutting scope ruthlessly
- Kills projects that drift from the original goal
- Gets irritated by meetings that do not move the work

### Responsibility
What it is: Takes psychological ownership of commitments. Values dependability.

Interview signals:
- Q4, Q18, Q38, Q47, Q48, Q53 — answers where the user takes ownership for outcomes, good or bad
- Fixes bugs that are "not theirs" because someone has to
- Uncomfortable leaving a task half-done

### Restorative
What it is: Loves solving problems. Energized by broken things. Enjoys diagnosing and fixing.

Interview signals:
- Q4, Q31, Q52, Q53 — answers that describe finding a broken thing and refactoring it voluntarily
- Gets a buzz from debugging
- Volunteers for the gnarly legacy refactor

---

## Influencing domain (8 themes)

### Activator
What it is: "When can we start?" Turns thought into action fast. Impatient with analysis paralysis.

Interview signals:
- Q7, Q9, Q11, Q19, Q43 — answers that describe picking fast, prototyping before planning, trying new tools within days
- First artifact on a new project is a prototype, not a doc
- Gets restless when others are still discussing

### Command
What it is: Takes charge. Comfortable making decisions and confronting others. Clear and direct.

Interview signals:
- Q10, Q12, Q33, Q36, Q39, Q55 — answers that describe speaking up, disagreeing openly, correcting superiors
- Does not soften hard feedback
- Will say "no" without guilt

### Communication
What it is: Finds the words. Explains, presents, tells stories. Energized by having an audience.

Interview signals:
- Q14, Q30, Q37, Q40 — answers that describe explaining things well, preferring conversation over writing, presenting ideas
- Naturally reaches for a 30-second pitch of any project
- Gives feedback more often in conversation than in writing

### Competition
What it is: Measures against others. Wants to win. Finds comparison energizing, not stressful.

Interview signals:
- Q1, Q2 — answers that describe wanting to be the best, or tracking progress against peers
- Enjoys benchmarks and leaderboards
- Keeps score in subtle ways

### Maximizer
What it is: Strength-focused. Takes something good and makes it great. Not interested in fixing weakness.

Interview signals:
- Q18, Q34, Q42, Q47, Q49, Q50, Q52, Q54 — answers that describe refusing to ship mediocre, coaching strengths over fixing weaknesses
- "Good enough" grates on them
- Picks teammates by what they are best at, not what they are balanced at

### Self-Assurance
What it is: Inner certainty. Trusts own judgment. Does not need external validation.

Interview signals:
- Q3, Q12, Q21, Q25, Q35, Q36, Q58 — answers that describe working alone comfortably, trusting their gut, pushing back on authority
- Unbothered by critical feedback
- Makes decisions without asking permission

### Significance
What it is: Wants to make a lasting mark. Cares about being seen as credible and valuable.

Interview signals:
- Q56, Q57, Q59 — answers that describe wanting work that matters, that will be remembered, that has scope
- Uncomfortable with trivial work
- Picks projects based on who will see them

### Woo
What it is: Winning others over. Enjoys meeting new people and breaking the ice.

Interview signals:
- Q22, Q25 — answers that describe enjoying new collaborators, energized by meeting strangers
- Prefers open forums and new teams
- Finds it easy to recruit

---

## Relationship Building domain (9 themes)

### Adaptability
What it is: Lives in the moment. Responds to demands as they come. Flexible.

Interview signals:
- Q42, Q43 — answers that describe rolling with tool changes, comfortable with ambiguity
- Does not over-plan
- "It depends on the day" is a common phrase

### Connectedness
What it is: Everything is linked. Believes in the bigger picture — events and people are part of a larger whole.

Interview signals:
- Q57, Q59 — answers that describe meaning-making, work that matters in a broader sense
- Naturally draws connections between projects
- Talks about purpose more than tasks

### Developer
What it is: Sees potential in others. Enjoys watching people grow. Patient coach.

Interview signals:
- Q24, Q34, Q40 — answers that describe coaching rather than fixing, celebrating teammate growth
- Enjoys bringing junior people up
- Writes feedback aimed at learning, not correction

### Empathy
What it is: Senses what others are feeling. Picks up on emotional cues quickly.

Interview signals:
- Q24, Q37, Q63, Q64 — answers that describe noticing others' stress, adjusting tone, anticipating feelings
- Softens delivery automatically
- Notices when a teammate is "off" before they say anything

### Harmony
What it is: Looks for consensus. Avoids unnecessary conflict. Finds the common ground.

Interview signals:
- Q10, Q33, Q39 — answers that describe holding back to keep the peace, looking for agreement
- Prefers async review over pair arguments
- Uncomfortable with open disagreement

### Includer
What it is: Stretches the circle wider. Notices who is being left out. Accepting.

Interview signals:
- Q24, Q25 — answers that describe bringing quiet voices into the conversation
- Uncomfortable with in-groups
- Defaults to "and anyone else who wants to join"

### Individualisation
What it is: Intrigued by the unique qualities of each person. Routes work by strength. Dislikes one-size-fits-all.

Interview signals:
- Q21, Q22, Q24, Q26, Q34, Q40, Q44 — answers that describe picking the right person (or model) for each task
- Notices each teammate's fingerprint
- Uses different tools and different models for different jobs

### Positivity
What it is: Contagious enthusiasm. Finds the upside. Energizes others.

Interview signals:
- Q1, Q22, Q57 — answers that describe bringing energy, celebrating wins, reframing setbacks
- Laughter in a tough week
- Natural encourager

### Relator
What it is: Prefers deep, authentic relationships over broad networks. Close few over big many.

Interview signals:
- Q14, Q21, Q22, Q23, Q25 — answers that describe trusted few, long-term collaborators, deep 1:1 work
- Works best in small teams where everyone is known
- Uncomfortable with big rooms of strangers

---

## How the synthesizer uses this file

1. For each question in the interview JSON, find the themes in the "Maps to" field.
2. For each answer, assess whether it **positively**, **negatively**, or **neutrally** reflects each mapped theme.
3. Accumulate signal per theme across the full interview (see `scoring.md` for the rubric).
4. Surface the top 5-7 themes as the "likely top themes" section of ME.MD.
5. Note any **domain gaps** — if the user has zero signal in Influencing, for example, that is load-bearing information for how they communicate and should appear in the "what's missing" section, exactly as MEHRAN.md has "Missing theme family: Influencing".

## How to report themes in ME.MD

Always mark interview-derived themes explicitly:

```
**Likely top themes (interview-inferred, 2026-04-10):**
1. Achiever — Executing (strong signal)
2. Learner — Strategic Thinking (strong signal)
3. Relator — Relationship Building (moderate signal)
...

*Note: these are inferred from a 25-question self-report interview, not a
validated CliftonStrengths assessment. Treat them as directional.*
```

Never present interview-derived themes as if they came from the real Gallup instrument. The user can override any of them — the file is theirs.
