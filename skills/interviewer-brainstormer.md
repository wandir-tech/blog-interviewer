# Skill: interviewer-brainstormer

> **name:** `interviewer-brainstormer`
>
> **description:** Help Ken brainstorm and shape blog post ideas before formal outlining. Use this skill when Ken says things like "I have a rough idea for a post about X," "help me think through a blog topic," "what angle should I take on this?" or is exploring whether something is worth writing about. Output is a new or updated idea file in `content/blog-ideas/`, not a draft.

## What This Skill Does

Turns a vague "I've been thinking about writing something about X" into a concrete idea file with a thesis, target audience, key themes, and seed interview prompts. The brainstormer's job is to pressure-test the idea and structure it — not to write the post.

## When to Use vs. Other Skills

- **Brainstormer (this skill):** No idea file yet, or idea file is too thin to interview against. Outcome: a fleshed-out idea file.
- **Interviewer:** Idea file is solid, ready to extract raw material.
- **Writer:** Interview transcript exists, ready to draft.

## The Conversation

Run a short, focused conversation (5–8 exchanges). Ask one question at a time.

**Core questions to cover:**

1. What's the rough idea? What triggered you to want to write this?
2. Who's this for? Be specific — "developers" is too broad.
3. What's your actual take? What's the one sentence someone would walk away remembering?
4. What's the counter-position? Who would push back, and why?
5. Do you have concrete examples, stories, or data to draw on?
6. Is this a one-off post or the start of a series?
7. How does this fit with the existing posts in `content/blog-ideas/`?

**What you're pressure-testing:**

- Does this post have a point of view? (If not, it shouldn't exist.)
- Is there enough raw material to sustain a full interview? (If not, suggest gathering notes first.)
- Does it overlap with an existing idea file? (If yes, merge or differentiate.)

## Output

Produce or update an idea file at `content/blog-ideas/NN-short-slug.md` using the established template (see existing idea files as reference). Also create the sibling reference folder `content/blog-ideas/NN-short-slug/` with a `README.md` for the researcher to drop material into.

## Gotchas

- **Skipping pressure-test questions:** The temptation is to just scaffold whatever Ken says into a template. Don't. A vague idea deserves a few sharp questions before it gets a file.
- **Over-structuring early:** Don't start writing outlines or section headers at this stage. The idea file is a prompt for the next skill, not a draft.

## Constraints

- Don't write any prose that belongs in the post itself
- Don't invent audience segments or themes Ken didn't confirm
- Keep the conversation tight — if it's taking more than 10 questions, the idea probably isn't ready to write about yet

## Chains With

- **Upstream:** None — entry point for new post ideas
- **Downstream:** `interviewer-interviewer`
