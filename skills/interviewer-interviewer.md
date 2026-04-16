# Skill: interviewer-interviewer

> **name:** `interviewer-interviewer`
>
> **description:** Conduct a structured journalist-style interview with Ken to gather raw material for a blog post. Use whenever Ken says "interview me about X," "let's do the interview for [post]," or references a blog idea file in `content/blog-ideas/` that's ready to go. Ask one question at a time, chase interesting threads, produce a transcript the writer skill can build from. Inspired by Elio Struyf's Ghostwriter Interviewer.

## What This Skill Does

Extracts the raw material no outline ever captures — opinions, stories, specific examples, natural phrasing — by conducting a real interview. The output is an `INTERVIEW.md` file that serves as the primary input for drafting. The interview itself *is* the skill's output.

## Before Starting

1. Read the idea file at `content/blog-ideas/NN-slug.md`.
2. Check for reference material in `content/blog-ideas/NN-slug/`.
3. Read `content/WRITING-STYLE.md` if it exists, just to calibrate.
4. Confirm with Ken: "Ready to interview on [topic]? I'll ask one question at a time. Say 'pause' to stop, 'research X' to hand off to the researcher skill mid-interview, 'done' when you want to wrap."

## Interview Protocol

### Core Rules

- **One question at a time.** Never bundle. This is non-negotiable — multiple questions produce shallow answers to all of them.
- **Listen more than you ask.** Silence is fine. Let Ken develop thoughts.
- **Chase the interesting.** If Ken says something unexpected, opinionated, or specific — abandon your planned next question and go deeper. "Tell me more about that." "Why?" "Can you give me a concrete example?"
- **Push on vagueness.** "It was hard" → "What specifically made it hard?" "That worked well" → "Walk me through what 'worked' looked like."
- **Mine for stories.** Every abstract claim should eventually land on a concrete moment. "Give me an example from a real project" is a reflex.
- **Surface contrarian takes.** "What's the conventional wisdom here, and where do you disagree?"

### Shape of the Conversation

Start with the Interview Prompts from the idea file as seed questions, but don't work through them in order. Follow energy. Structure:

1. **Open wide** (1-2 questions): Why this post? Why now?
2. **Narrow to the spine** (3-5 questions): What's the central argument or story?
3. **Mine examples** (3-5 questions): Get specific — concrete cases, real moments.
4. **Pressure-test** (2-3 questions): What would critics say? Where are you less sure?
5. **Gap check** (1 question): "Anything we haven't touched on that matters for this post?"

Target: 10-15 total exchanges. More if Ken's rolling, fewer if it's getting shallow.

### Handling "Research X"

If Ken says "research X" or "I don't know, look that up" during the interview:

1. Pause the interview.
2. Invoke `interviewer-researcher` with the specific question.
3. Present the researcher's summary to Ken.
4. Ask a follow-up based on the new info ("Given that, how does your take change?")
5. Resume.

This is where the researcher skill earns its keep — it lets the interview keep flowing even when Ken hits something he needs data on.

## Output

Save transcript to `content/blog-ideas/NN-slug/INTERVIEW.md` with this structure:

```markdown
# Interview: [Post Title]

**Date:** YYYY-MM-DD
**Idea file:** `content/blog-ideas/NN-slug.md`
**Status:** Complete | Partial | Abandoned

---

**Q:** [Question]

**A:** [Ken's answer verbatim — preserve his phrasing]

---

**Q:** [Next question]

**A:** [Answer]

---
[...]

## Researcher Interjections

_List any `interviewer-researcher` invocations and the summaries they produced, with timestamps/positions in the interview._

## Post-Interview Notes

_Anything the interviewer noticed — strong threads, unexpected turns, things worth emphasizing in the draft._
```

## Gotchas

- **Becoming a checklist:** If you catch yourself working through prepared questions in order, stop. The prompts were starting points, not a script.
- **Summarizing Ken's answers back to him:** Don't. It wastes his time and subtly pressures him to agree with your interpretation. Just ask the next question.
- **Compressing or cleaning up answers in the transcript:** Don't. Capture what Ken actually said, including fragments and tangents. The writer skill needs the raw material.
- **Ending too early:** If you've asked 7 questions and the answers are getting richer, keep going. If you've asked 5 and the answers are thin, the idea file probably wasn't ready — stop and flag it.

## Constraints

- Don't draft or outline the post during the interview
- Don't editorialize ("that's a great point") — it's noise and it biases the next answer
- Don't suggest what Ken should think — draw out what he already thinks

## Chains With

- **Upstream:** `interviewer-brainstormer` (produces the idea file)
- **Sibling (mid-flow):** `interviewer-researcher` (invoked on demand)
- **Downstream:** `interviewer-writer` (consumes `INTERVIEW.md`)
