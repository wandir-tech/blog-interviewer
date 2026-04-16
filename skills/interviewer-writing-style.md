# Skill: interviewer-writing-style

> **name:** `interviewer-writing-style`
>
> **description:** Build or refresh Ken's writing-style profile used by the writer and reviewer skills when producing blog posts. Use when Ken says "update my writing style profile," "analyze my writing," or when `content/WRITING-STYLE.md` doesn't exist yet. Also use when Ken points to sample writing and asks the AI to match his style. Inspired by Elio Struyf's Ghostwriter Voice agent.

## What This Skill Does

Produces a publication-focused writing-style profile (not a general communication style). The output is `content/WRITING-STYLE.md` — a reference the `interviewer-writer` and `interviewer-reviewer` skills consult when drafting and critiquing blog posts.

`high-level-context/06-communication-style.md` is the *starting point*, but this profile goes deeper: sentence rhythm specific to long-form writing, how Ken opens and closes posts, vocabulary, examples of paragraphs that sound like him.

## Source Material

In priority order:

1. `high-level-context/06-communication-style.md` — baseline communication style (always read this)
2. Any completed posts in `content/blog-posts/`
3. Drafts or completed interviews in `content/blog-ideas/*/INTERVIEW.md`
4. `references/` or `decisions/` docs Ken has written
5. Supplemental samples Ken points to during the session

If fewer than 3 substantial long-form samples exist, say so and produce a profile marked `[DRAFT — expand after more posts are published]`. Don't pretend to extract patterns that aren't there yet.

## Output

Write to `content/WRITING-STYLE.md`. Structure:

```markdown
# Ken's Writing-Style Profile

_Last updated: YYYY-MM-DD. Source corpus: [list of files analyzed]. Status: Draft | Stable_

## Baseline
_Anchored in `high-level-context/06-communication-style.md`. Summarize the core directives (short, direct, conversational, no corporate-speak) so this file is self-contained for the writer skill._

## Tone in Long-Form
- [How Ken's voice shifts — or doesn't — when he has more than 500 words]

## Sentence Rhythm
- [Average length, use of fragments, questions, asides. Real examples from corpus.]

## Opening Patterns
_How Ken starts a post. With examples._

## Closing Patterns
_How Ken lands a post. With examples._

## Lexicon
### Words/phrases Ken uses naturally
- [concrete examples]

### Words/phrases Ken avoids
- [corporate-speak, hedging, AI slop patterns]

## Structural Habits
- [Headers, lists, code blocks, sidebars — what Ken uses and when]

## Examples
### A paragraph that sounds like Ken
> [short excerpt]

### A sentence to emulate
> [short excerpt]

## Anti-Patterns
_Things Ken would never write, with brief reasoning._
```

## Conversation Flow

1. List the corpus you're going to analyze. Confirm with Ken.
2. Read `high-level-context/06-communication-style.md` first — it's the anchor.
3. Read each additional sample and extract concrete examples of style traits.
4. Draft the profile. Every claim grounded in a specific excerpt.
5. Present to Ken: "Does this feel like you? What's missing or wrong?"
6. Revise and save.

## Gotchas

- **Vague adjectives with no evidence:** "Ken writes in an authentic, engaging voice" — useless. Every claim needs a short quoted example.
- **Profile drift:** Writing evolves. Re-run this skill when Ken's more recent posts feel different from what's captured, or periodically (every 6-10 published posts).
- **Confusing writing style with communication style:** This file is specifically about publishing prose. General communication (emails, AI chat, meetings) stays in `06-communication-style.md`.

## Constraints

- Don't invent stylistic traits the corpus doesn't exhibit
- Keep quoted examples short (one sentence to one paragraph)
- Keep the profile under ~300 lines — it's a reference, not a manifesto

## Chains With

- **Upstream:** `high-level-context/06-communication-style.md`
- **Downstream:** `interviewer-writer` (reads `WRITING-STYLE.md`), `interviewer-reviewer`
