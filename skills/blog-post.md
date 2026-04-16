# Skill: blog-post

> **name:** `blog-post`
>
> **description:** Orchestrate the end-to-end workflow for producing a blog post for fabrica.tech using the interview-first approach. Use whenever Ken says "let's work on a blog post," "write the [topic] post," references a file in `content/blog-ideas/`, or asks to start/continue any phase of blog writing. This skill delegates to the `interviewer-*` skill series for each phase and tracks progress via status checkboxes in the idea file. Inspired by Elio Struyf's Ghostwriter approach (https://www.eliostruyf.com/interviewed-ai-write-blog-posts/).

## What This Skill Does

Runs the full pipeline: brainstorm → interview → draft → review → iterate. It's the top-level entry point. The actual work of each phase is delegated to specialized skills. This skill's job is to know where a given post is in its lifecycle and invoke the right next skill.

## The Pipeline

Each blog post moves through these phases. The idea file in `content/blog-ideas/NN-slug.md` tracks progress via status checkboxes. The sibling folder `content/blog-ideas/NN-slug/` holds the interview transcript, research notes, and any drop-in reference material.

```
┌──────────────────────────────────────────────────────────────┐
│  Phase 0: Brainstorm                                         │
│  Skill: interviewer-brainstormer                             │
│  In:  vague idea from Ken                                    │
│  Out: idea file + reference folder                           │
└──────────────────────────────────────────────────────────────┘
                           ↓
┌──────────────────────────────────────────────────────────────┐
│  Phase 1: Writing-Style Profile (one-time / periodic)        │
│  Skill: interviewer-writing-style                            │
│  In:  existing writing corpus + 06-communication-style.md    │
│  Out: content/WRITING-STYLE.md                               │
└──────────────────────────────────────────────────────────────┘
                           ↓
┌──────────────────────────────────────────────────────────────┐
│  Phase 2: Interview                                          │
│  Skill: interviewer-interviewer                              │
│  In:  idea file, reference folder, WRITING-STYLE.md          │
│  Out: content/blog-ideas/NN-slug/INTERVIEW.md                │
│  Sibling: interviewer-researcher (on demand, mid-flow)       │
└──────────────────────────────────────────────────────────────┘
                           ↓
┌──────────────────────────────────────────────────────────────┐
│  Phase 3: Draft                                              │
│  Skill: interviewer-writer                                   │
│  In:  INTERVIEW.md, idea file, WRITING-STYLE.md, research    │
│  Out: content/blog-posts/NN-slug-draft.md                    │
└──────────────────────────────────────────────────────────────┘
                           ↓
┌──────────────────────────────────────────────────────────────┐
│  Phase 4: Review                                             │
│  Skill: interviewer-reviewer                                 │
│  In:  draft, interview, style profile                        │
│  Out: inline critique with actionable revisions              │
└──────────────────────────────────────────────────────────────┘
                           ↓
┌──────────────────────────────────────────────────────────────┐
│  Phase 5: Revise → loop back to Phase 4 until Ken approves   │
└──────────────────────────────────────────────────────────────┘
```

## How to Route

When Ken invokes `blog-post`, figure out which phase the post is in and invoke the right sub-skill:

1. **No idea file yet (or stub only)** → `interviewer-brainstormer`
2. **`content/WRITING-STYLE.md` doesn't exist, or Ken asks to refresh it** → `interviewer-writing-style`
3. **Idea file exists, no `INTERVIEW.md`** → `interviewer-interviewer`
4. **`INTERVIEW.md` exists, no draft in `content/blog-posts/`** → `interviewer-writer`
5. **Draft exists, Ken asks for feedback or next pass** → `interviewer-reviewer`
6. **Critique exists, ready to revise** → `interviewer-writer` (revise mode)
7. **Research question comes up in any phase** → `interviewer-researcher`

If Ken just says "let's work on the blog" with no specifics, check the status checkboxes in the most-recent idea file to figure out where to resume. If multiple posts are in flight, ask which one.

## Reference Folder Convention

Each blog idea has both a `.md` file and a sibling folder:

```
content/blog-ideas/
├── 03-making-supersubset.md          ← idea outline (input to interview)
└── 03-making-supersubset/            ← per-idea workspace
    ├── README.md                     ← what goes in here
    ├── INTERVIEW.md                  ← produced by interviewer-interviewer
    ├── research-*.md                 ← produced by interviewer-researcher
    ├── notes-*.md                    ← Ken's drop-in notes (manual)
    ├── links.md                      ← annotated URLs (manual)
    └── snippets/                     ← code, configs, screenshots
```

Ken can drop reference material into the folder at any time. The researcher, interviewer, and writer skills all read from it.

## Shared Artifacts (Not Per-Idea)

```
content/
├── WRITING-STYLE.md                  ← produced by interviewer-writing-style
├── blog-ideas/                       ← idea files + per-idea folders
└── blog-posts/                       ← drafts and published posts
```

## Sub-Skill Index

| Phase | Skill | Purpose |
|-------|-------|---------|
| 0 | [`interviewer-brainstormer`](../interviewer-brainstormer/SKILL.md) | Shape raw idea into an idea file |
| 1 | [`interviewer-writing-style`](../interviewer-writing-style/SKILL.md) | Build `WRITING-STYLE.md` from corpus |
| 2 | [`interviewer-interviewer`](../interviewer-interviewer/SKILL.md) | Structured interview → `INTERVIEW.md` |
| 2+ | [`interviewer-researcher`](../interviewer-researcher/SKILL.md) | On-demand research during any phase |
| 3 | [`interviewer-writer`](../interviewer-writer/SKILL.md) | Transcript → draft |
| 4 | [`interviewer-reviewer`](../interviewer-reviewer/SKILL.md) | Draft → critique |

## The Principle Behind the Pipeline

The entire point of this workflow is to produce content that reads like a practitioner wrote it — because one did. The AI's job is to extract what's already in Ken's head, shape it, and critique it — not to generate from thin air. Every phase protects that principle:

- **Brainstormer** pressure-tests the idea so we don't interview on something thin
- **Writing-style** gives the writer a concrete target so drafts don't drift to generic AI cadence
- **Interviewer** gets Ken's actual words and examples — the irreplaceable raw material
- **Researcher** fills factual gaps without breaking interview momentum
- **Writer** drafts from the transcript, not the outline
- **Reviewer** catches slop before it ships

Skipping phases (especially the interview) is how you end up with AI slop. Don't.

## Gotchas

- **Jumping to the writer without an interview:** The most common failure. The outline isn't enough. If there's no `INTERVIEW.md`, invoke `interviewer-interviewer` first — even if Ken pushes to skip ahead.
- **Invoking the wrong sub-skill because the status checkboxes are stale:** If the checkboxes don't match reality (e.g. "Interview completed" is checked but `INTERVIEW.md` doesn't exist), trust the filesystem, not the checkboxes, and reconcile.
- **Treating `blog-post` as a rewrite of the sub-skills:** This is an orchestrator. Keep it thin. Detail belongs in the sub-skills.

## Constraints

- Don't duplicate sub-skill content in this file — link to it
- Don't publish or push to the website — the pipeline ends at an approved draft
- Don't invoke multiple sub-skills in parallel; each phase produces input for the next

## History

Each run gets a folder in `history/` — see `skills/README.md` for the convention.
