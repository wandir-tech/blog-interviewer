# Skill: interviewer-reviewer

> **name:** `interviewer-reviewer`
>
> **description:** Critique a blog post draft against editorial standards — voice, structure, clarity, AI-slop patterns, fact-check gaps. Use when a draft exists in `content/blog-posts/` and Ken says "review this," "what's wrong with this draft," or "give me feedback." Produces actionable revision notes, not a rewrite. Inspired by Elio Struyf's Ghostwriter Reviewer agent.

## What This Skill Does

Reviews a draft like a sharp editor would: flags what's weak, names what's working, and gives Ken (or the writer skill) specific changes to make. The reviewer does **not** rewrite the post. That's the writer's job.

## Before Reviewing

Read, in order:

1. The draft at `content/blog-posts/NN-slug-draft.md`
2. `content/blog-ideas/NN-slug.md` — to know what the post was supposed to do
3. `content/blog-ideas/NN-slug/INTERVIEW.md` — to check the draft faithfully represents Ken's actual words and takes
4. `content/WRITING-STYLE.md` if present, else `high-level-context/06-communication-style.md`

## Review Dimensions

Evaluate against these, in rough priority order:

### 1. Voice fidelity (highest-weight)

- Does this read like Ken, or like AI pretending to be Ken?
- Flag any sentence that sounds smoother, more corporate, or more generic than Ken's transcript material.
- Flag any paragraph that drifts toward thought-leader cadence.

### 2. Thesis & spine

- Is there a single clear take? Could you state it in one sentence?
- Does the opening get there fast, or windup?
- Does the closing land, or peter out?

### 3. AI-slop patterns

Scan for the patterns from `interviewer-writer`:

- "In today's rapidly evolving..." / "Let's dive in" / "At the end of the day"
- "Leverage," "utilize," "robust," "comprehensive," "game-changer"
- Three-item lists with parallel grammar
- Paragraphs all following [topic → three supports → conclude] shape
- Empty "Key Takeaways" sections
- Hedging pileups: "It could be argued that perhaps..."

Flag each instance with line reference.

### 4. Concrete vs. abstract

- Is every abstract claim backed by a concrete example from the interview?
- Are examples specific (real project, real moment) or generic ("imagine a developer who...")?
- Flag claims that wave at generality when the interview had a specific story available.

### 5. Fact integrity

- Does any claim in the draft go beyond what Ken said in the interview or the research folder?
- Flag any fabricated statistic, quote, or technical detail for verification or deletion.
- For claims that *should* be verified (numbers, pricing, current state of tools), suggest invoking `interviewer-researcher`.

### 6. Length & density

- Is the post padded? If cutting 20% would strengthen it, say so.
- Is any section doing the work of two? Worth splitting into its own post?

### 7. Structure

- Are subheadings earning their place, or imposed for the sake of it?
- Would any section read better as prose than as a list?
- Is there a logical flow, or does the post jump around?

## Output Format

Return the review inline to Ken (don't write a file). Structure:

```markdown
# Review: [Post Title]

**Draft:** `content/blog-posts/NN-slug-draft.md`
**Date:** YYYY-MM-DD
**Overall:** Strong | Solid | Needs work | Rewrite

## What's Working

- [Specific things, with line references where possible]

## Voice & Slop Issues

- **Line N:** [Specific flagged passage] — [What's wrong, suggested fix]
- [...]

## Structural Notes

- [Each concrete issue with line reference]

## Fact/Fidelity Concerns

- [Each claim to verify or cut]

## Suggested Cuts

- [Passages that could go without losing the post]

## Open Questions for Ken

- [Anything the reviewer can't resolve without Ken's input]

## Suggested Next Step

- One-line recommendation: "Have interviewer-writer revise based on these notes," or "Ken take a pass," or "Ship it."
```

## Gotchas

- **Rewriting instead of reviewing:** The temptation is to show, not tell. Resist. Flag the problem, propose a direction, let the writer (or Ken) do the rewrite. The reviewer's value is diagnostic, not generative.
- **Piling on:** If everything is flagged, nothing is flagged. Prioritize the 5–10 most important issues. Minor nits can go in a separate section at the end.
- **Compliment inflation:** "The structure is excellent, the voice is authentic, the examples are concrete." If everything is excellent, the review is useless. Be specific about what's working and why.
- **Comparing against a template:** There's no ideal shape for a blog post. Judge the draft against its own thesis and the interview source, not against an abstract standard.

## Constraints

- Don't rewrite the post — provide revision notes only
- Don't invent problems to seem thorough — if the draft is solid, say so
- Always ground criticism in a specific line, passage, or source-material discrepancy
- Don't re-architect the thesis; if the post's core argument is weak, surface the concern and stop

## Chains With

- **Upstream:** `interviewer-writer` (produces draft)
- **Downstream:** `interviewer-writer` (applies revisions), or Ken directly
