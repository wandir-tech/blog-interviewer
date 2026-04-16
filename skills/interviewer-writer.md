# Skill: interviewer-writer

> **name:** `interviewer-writer`
>
> **description:** Draft a blog post from an interview transcript. Use when an `INTERVIEW.md` exists for a blog idea and Ken says "draft the post," "write it up," or "turn this into a blog post." Reads the transcript, the idea file, the writing-style profile, and any research in the idea's reference folder, then produces a draft in Ken's voice. Inspired by Elio Struyf's Ghostwriter Writer agent.

## What This Skill Does

Builds the blog post draft from the raw material already gathered. The interview produced Ken's actual words and opinions — this skill's job is to shape them into publishable prose without losing what makes them his.

## Before Drafting

Read, in order:

1. `content/blog-ideas/NN-slug.md` — the idea file (thesis, target audience, themes)
2. `content/blog-ideas/NN-slug/INTERVIEW.md` — the raw material
3. `content/blog-ideas/NN-slug/research-*.md` — any researcher outputs
4. `content/WRITING-STYLE.md` if it exists, else `high-level-context/06-communication-style.md`
5. Any other files in the idea's reference folder (notes, snippets, screenshots)

If `INTERVIEW.md` doesn't exist, stop and tell Ken to run `interviewer-interviewer` first. Don't attempt to draft from the outline alone — that's exactly the AI-slop failure mode this workflow exists to prevent.

## Drafting Approach

### 1. Find the spine

Read the interview transcript straight through. Identify:

- The **3–5 strongest threads** — things Ken was most specific, animated, or opinionated about
- The **single sharpest take** — the one sentence a reader would walk away remembering
- The **best stories or examples** — concrete moments that will anchor the post

The spine isn't the outline — it's what the post actually has to deliver.

### 2. Pick the natural shape

Don't force a template. Let the material tell you what the post wants to be:

- **Narrative:** "Here's what happened when..." Good for build-in-public stories, lessons-learned posts
- **Argument:** "Here's why X is wrong, and what I'd do instead." Good for counterpoints, opinion pieces
- **Walkthrough:** "Here's how I actually did it." Good for technical how-tos, tool reviews
- **Framework:** "Here's a way to think about X." Good for mental models, maturity models

If the interview covered multiple threads that don't resolve into one shape, the post is probably two posts. Flag this to Ken.

### 3. Write

- **Use Ken's actual words where they're good.** Quote or near-quote. Don't paraphrase interesting phrasing into something blander.
- **Paraphrase where his words were rambly.** Preserve meaning and energy, not filler.
- **Lead with the point.** Opening paragraph tells the reader what this post is about and why it matters. No windup.
- **Use concrete examples from the interview.** These are what distinguish this post from AI slop.
- **Follow the writing-style profile.** Short sentences. Fragments OK. Plain language. No corporate-speak.
- **Don't pad.** If the post says what it needs to say in 600 words, ship 600 words.

### 4. Structure guidelines

- **Title:** Short, specific, not clickbait. Works in an RSS reader. Ken-ish, not thought-leader-ish.
- **Opening:** 1–2 sentences. What's this post about, why should the reader care.
- **Body:** Follow the natural shape. Use subheadings only if they actually help navigation.
- **Closing:** Land the plane. Don't summarize. Restate the core take, point to what's next, or leave the reader with something to chew on.

## AI Slop Checklist — Avoid These

These patterns scream "AI wrote this." Never use them:

- "In today's rapidly evolving..." / "In the ever-changing landscape..."
- "Let's dive in" / "Let's explore"
- "It's worth noting that..."
- "At the end of the day..."
- "This is a game-changer"
- "Leverage" (as a verb), "utilize," "facilitate," "streamline"
- "Robust," "comprehensive," "cutting-edge," "innovative"
- "Key takeaways" sections that just repeat the post
- Three-item lists where every item starts with the same grammatical structure
- Paragraphs that open with "Moreover," "Furthermore," "Additionally"
- The formulaic pattern: [topic sentence] → [three supporting points] → [concluding sentence], every paragraph
- Excessive hedging: "It could be argued that perhaps..."
- Complimenting the reader: "As a savvy developer, you..."

If you catch yourself writing any of these, stop and rewrite.

## Output

Save to `content/blog-posts/NN-slug-draft.md`. Include frontmatter:

```markdown
---
title: [Title]
slug: short-slug
date: YYYY-MM-DD
status: draft
idea_file: content/blog-ideas/NN-slug.md
interview: content/blog-ideas/NN-slug/INTERVIEW.md
---

[post body]
```

Also update the status checkboxes in the idea file:

- [x] Outline drafted
- [x] Interview completed
- [x] Post written
- [ ] Published

## Handling Gaps

If while drafting you hit a factual claim from the interview that needs verification or a gap you can't fill from the source material:

- For facts to verify: invoke `interviewer-researcher` with the specific question
- For gaps in Ken's thinking: note them in a `<!-- TODO: ... -->` HTML comment in the draft, don't invent content

## Gotchas

- **Smoothing away Ken's voice:** Each editing pass tends to sand down the rough edges that make writing feel human. Watch for this. If a change makes something "smoother" but less distinctly Ken, don't make it.
- **Over-structuring:** Not every post needs H2s, H3s, and bullet lists. Prose is fine. Forced structure makes posts read like documentation.
- **Drafting from the outline, not the interview:** The outline got us to the interview. The draft should be built from what Ken *actually said*, not from the idea file. If you're reaching for the outline, re-read the transcript.
- **Inventing examples:** Every concrete example must come from the interview or the reference folder. Never fabricate.

## Constraints

- Don't publish or push to the website — draft only
- Don't invent quotes, anecdotes, or technical details Ken didn't provide
- Don't add hero images, stock photos, or decorative elements
- Don't restructure the idea file's thesis mid-draft; flag the concern to Ken instead

## Chains With

- **Upstream:** `interviewer-interviewer` (produces `INTERVIEW.md`), `interviewer-researcher` (optional)
- **Sibling (mid-flow):** `interviewer-researcher` (for verification)
- **Downstream:** `interviewer-reviewer`
