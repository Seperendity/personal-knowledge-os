# Personal Knowledge OS

A Markdown-first system for building durable personal knowledge maps from
papers, books, courses, web research, and daily conversations with AI agents.

The goal is not to collect more notes. The goal is to turn repeated questions
into a personal cognitive map: concepts, mechanisms, source-grounded claims,
counterexamples, open questions, and links across domains such as economics,
history, and research.

## Status

This repository is an early knowledge-system scaffold. It does not contain
executable agent code. The current focus is the operating model, domain maps,
source-note structure, and agent collaboration protocol.

Auto-research is kept as the first worked example because it is a complex topic
with papers, system descriptions, engineering patterns, and quality-control
questions. It is not the main purpose of the repository.

## Why This Exists

Most personal knowledge bases fail in one of two ways: they become raw archives,
or they become scattered summaries with no durable structure. This repository
takes a stricter stance:

- raw material is input, not knowledge;
- a conversation is useful only if it changes a map, a claim, a question, or a
  source note;
- stable knowledge should stay source-grounded, revisable, and connected;
- AI agents should help ask better questions, expose assumptions, maintain
  links, and suggest updates;
- human judgment decides what matters, what is credible, and what should be
  promoted into the long-term map.

## Knowledge-Building Loop

```text
question / paper / conversation
  -> curated session note
  -> source note when external material matters
  -> domain map update
  -> synthesis, claim, or open question
  -> next conversation with better context
```

This loop is intentionally small. It should make tomorrow's question sharper
than today's, not produce a large folder of disconnected files.

## Repository Layout

```text
.
├── AGENTS.md                         # Agent collaboration protocol
├── CLAUDE.md                         # Claude/Codex entrypoint
├── index.md                          # Global knowledge map
├── log.md                            # Structural update log
├── references.md                     # External reference index
├── framework/                        # Knowledge-system operating model
├── domains/                          # Stable domain maps and topic frameworks
├── sources/                          # Public source notes, grouped by source type
├── sessions/                         # Curated conversation takeaways
└── templates/                        # Reusable note/review templates
```

Important entry points:

- `framework/operating-model.md` defines the maintenance rules.
- `AGENTS.md` defines how an AI partner should question, answer, and update the
  repository.
- `index.md` is the global map across domains.
- `domains/economics/map.md`, `domains/history/map.md`, and
  `domains/research/map.md` are current domain entry points.
- `domains/research/auto-research/overview.md` is the first worked example of a
  topic-level literature map.
- `sessions/README.md` explains how daily conversations should be distilled.

## Source Notes

`sources/` stores concise, public-safe notes about external material. Raw PDFs,
private notes, long excerpts, and unreviewed files stay out of the repository.

Current source-note groups:

- `sources/papers/` for papers and preprints.
- `sources/courses/` for courses and structured learning material.
- `sources/articles/` for blogs, essays, gists, and public web material.

Source notes should explain what a source contributes, where it is limited, and
which domain maps it changes.

## Working With This Repository

For a new learning or research session:

1. Start from `index.md` and the relevant `domains/*/map.md`.
2. If the session produces durable insight, create or update a curated note in
   `sessions/`.
3. If external material matters, add or update a source note in `sources/`.
4. Promote stable concepts, claims, and open questions into the relevant domain
   map.
5. Update `log.md` when the structure or core map changes.

For agent-assisted work, follow `AGENTS.md`. The agent should not only answer a
question; it should also help identify the deeper concept, the evidence, the
counterexample, and the next question worth asking.

## Current Domains

- Economics: cycles, policy transmission, debt, productivity, industry, and AI's
  economic implications.
- History: chronology, causality, institutions, contingency, source quality, and
  historical interpretation.
- Research: paper reading, experimental design, scientific validation, writing,
  and agent-assisted research.

Auto-research sits inside the research domain as a worked example of how to map
a complicated research thread without turning the whole repository into an
agent-system project.

## Roadmap

- Use daily sessions to grow domain maps instead of accumulating raw chat logs.
- Expand economics and history maps through concrete questions.
- Refine the auto-research literature map as a worked example.
- Add more source notes from papers, books, courses, and public references.
- Add polished outputs only when a synthesis is mature enough to be reused.
