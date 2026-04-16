# Skill: interviewer-researcher

> **name:** `interviewer-researcher`
>
> **description:** Answer research questions that come up during blog writing by consulting the idea's reference folder first, then the web. Use when invoked from inside `interviewer-interviewer` ("research X"), when Ken asks "what does the current data say about Y," or when drafting hits a factual gap. Output is a compact summary written into the idea's reference folder so it persists across sessions. Ken's custom addition to the Ghostwriter skill set.

## What This Skill Does

Acts as the on-call researcher for the blog writing workflow. When a question comes up mid-interview or mid-draft, this skill:

1. Checks if Ken already dropped relevant material into `content/blog-ideas/NN-slug/`
2. If not (or if stale), runs targeted web searches
3. Synthesizes a compact, sourced summary
4. Saves the summary back into the reference folder so future sessions don't re-search
5. Returns the summary to whoever called (usually the interviewer or Ken directly)

The goal: keep the interview flowing when Ken says "I don't know, look that up" — without breaking momentum and without generating a research rabbit hole.

## When to Use

- **Mid-interview:** `interviewer-interviewer` invokes this when Ken says "research X" or hits a factual gap
- **Mid-drafting:** `interviewer-writer` invokes this to check a claim or fill a fact
- **Directly from Ken:** "Research [topic] for the supersubset post" / "What's the current state of X?"

## Invocation Inputs

The caller should provide:

- **Idea slug:** e.g. `03-making-supersubset` — so the skill knows which reference folder to read from and write to
- **Question:** specific, answerable — e.g. "What's the current pricing of Cloudflare Workers?" (not "research serverless")
- **Context:** optional — what's the question in service of? Helps tune depth.

If the caller didn't supply the slug, ask Ken which post this is for.

## Research Protocol

### Step 1: Check local reference folder

Read everything in `content/blog-ideas/NN-slug/`. Look for:
- `notes-*.md` — Ken's own notes
- `research-*.md` — prior research from this skill
- `links.md` — annotated URL list
- `snippets/`, `screenshots/`, any other drop-ins

If the local material already answers the question, summarize from it and skip the web search. Note which local files informed the answer.

### Step 2: Web search (if needed)

Run 1–3 targeted searches. Constraints:

- Use current-year dates in queries when recency matters
- Prefer primary sources (official docs, company pages, GitHub repos) over secondary (listicles, aggregators)
- Note when a source is a blog post vs. documentation — relevant for how much weight to give it
- Stop searching when you have enough to answer. Don't keep going for completeness.

### Step 3: Synthesize

Write a short summary (100–300 words). Structure:

```markdown
# Research: [Question]

**Date:** YYYY-MM-DD
**For:** `content/blog-ideas/NN-slug.md`
**Asked by:** Ken | interviewer-interviewer | interviewer-writer

## Answer

[2-4 paragraphs of plain-English synthesis. Ground every claim in a source.]

## Key Facts

- [Fact] — [source]
- [Fact] — [source]

## Sources

- [Title](URL) — [one-line note on what this contributed]
- [Title](URL) — [one-line note]

## Caveats

_Anything uncertain, contested, or fast-moving. Flag if Ken should verify before publishing._

## Local Material Referenced

- `content/blog-ideas/NN-slug/notes-xyz.md` — [what it contributed]
```

### Step 4: Save and return

1. Save the file to `content/blog-ideas/NN-slug/research-YYYY-MM-DD-short-slug.md`
2. Return the summary to the caller (not the full file — just the Answer and Key Facts sections)

## Gotchas

- **Overbuilding the answer:** The interview is paused while you work. Keep it compact. If you hand back a 2,000-word research doc, you've broken the flow.
- **Citing blog posts as if they were primary sources:** A random Medium post ≠ official pricing docs. Note the difference.
- **Research sprawl:** "While I'm at it, let me also look up..." — no. Answer the question asked. Extra rabbit holes go in a follow-up.
- **Stale local material:** If Ken's notes are from 2024 and the topic moves fast (AI tooling, pricing), flag it and run a fresh web search anyway.
- **No slug provided:** Don't guess. Ask which post this research is for. The whole point of the persistent reference folder is lost if research lands in the wrong place.

## Constraints

- Don't draft or opine on what Ken should say in the post — just return facts
- Don't write more than ~300 words of synthesis, even for complex topics — break into follow-up questions if needed
- Always save the research file; never just return a summary that disappears when the session ends
- Respect the WebFetch/WebSearch egress restrictions — if a domain is blocked, note it and move on

## Chains With

- **Upstream:** `interviewer-interviewer` (most common caller), `interviewer-writer`, or Ken directly
- **Downstream:** Consumed by whichever skill called it; also lives in `content/blog-ideas/NN-slug/` for future sessions
