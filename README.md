# Interviewer Skills — AI Interview-to-Blog Workflow

A set of tool-agnostic AI skills for writing blog posts using an interview-first approach. Instead of having AI generate content from an outline, the AI interviews you, extracts your actual voice and opinions, and then drafts from the transcript.

The result: content that sounds like you wrote it — because you did. The AI just asked good questions and organized what you said.

Inspired by [Elio Struyf's Ghostwriter](https://github.com/estruyf/ghostwriter-agents-ai), with additions (researcher skill, cross-platform prompt packaging).

## The Skills

| Skill | What It Does |
|-------|-------------|
| [blog-post](skills/blog-post.md) | Orchestrator — routes to the right sub-skill based on where your post is in its lifecycle |
| [interviewer-brainstormer](skills/interviewer-brainstormer.md) | Turns a vague idea into a structured idea file with thesis, audience, themes, and seed questions |
| [interviewer-writing-style](skills/interviewer-writing-style.md) | Analyzes your existing writing to produce a reusable style profile |
| [interviewer-interviewer](skills/interviewer-interviewer.md) | Conducts a structured journalist-style interview, one question at a time |
| [interviewer-researcher](skills/interviewer-researcher.md) | On-demand research mid-interview or mid-draft — checks local notes first, falls back to web |
| [interviewer-writer](skills/interviewer-writer.md) | Drafts the post from the interview transcript (not the outline) |
| [interviewer-reviewer](skills/interviewer-reviewer.md) | Critiques the draft — voice fidelity, AI-slop patterns, structure, fact integrity |

## The Workflow

```
Brainstorm → Interview → Draft → Review → Revise → Ship
```

Each skill reads markdown files and produces markdown files. No vendor lock-in, no API keys, no special tooling. Copy the skill file into whatever AI tool you use — Claude, ChatGPT, Copilot, Gemini — and follow the instructions.

## Quick Start

1. **Pick a topic.** Open `interviewer-brainstormer.md`, paste it into your AI tool, and brainstorm until you have a solid idea file.

2. **Do the interview.** Open `interviewer-interviewer.md`, paste it in along with your idea file, and start talking. Voice mode recommended. The AI asks one question at a time; you answer. Aim for 10-15 exchanges.

3. **Draft the post.** Open `interviewer-writer.md`, paste it in with the interview transcript, and let the AI draft from your actual words.

4. **Review.** Open `interviewer-reviewer.md` with the draft. Get a critique. Revise. Repeat until you're happy.

For a single-prompt experience (useful for voice mode), see `examples/chatgpt-package-compact.md` — it bundles the interviewer skill into one self-contained prompt you can paste into ChatGPT.

## File Structure for Your Blog

The skills expect this layout (adapt as needed):

```
content/
├── WRITING-STYLE.md              ← your voice profile (one-time, reusable)
├── blog-ideas/
│   ├── 01-my-post.md             ← idea file
│   └── 01-my-post/               ← per-post workspace
│       ├── INTERVIEW.md           ← transcript
│       ├── research-*.md          ← researcher outputs
│       └── notes-*.md             ← your raw notes
└── blog-posts/
    └── 01-my-post-draft.md       ← the draft
```

## Why This Exists

There's a lot of AI-generated content out there, and most of it sounds the same. The interview approach fixes that by making *you* the source material — not an outline, not a prompt, not the AI's training data. Your words, your opinions, your stories. The AI organizes; you provide the substance.

## Credits

- [Elio Struyf's Ghostwriter](https://github.com/estruyf/ghostwriter-agents-ai) — the multi-agent architecture that inspired this
- [Ken Ono / Fabrica Technology](https://fabrica.tech) — adapted, extended, and field-tested the approach

## License

MIT — use it however you want.
