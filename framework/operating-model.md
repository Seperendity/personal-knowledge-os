# Operating Model

This repository turns source material and conversations into durable knowledge:
domain maps, source-grounded claims, open questions, syntheses, and reusable
learning paths. The model stays intentionally small so future agents can
maintain it without learning a large private taxonomy.

## Principles

- Distill, do not archive: raw material is input; stable knowledge is extracted.
- Map before fragment: update domain maps before creating many small notes.
- Ground claims: important judgments need sources, evidence, or explicit human
  confirmation.
- Preserve uncertainty: separate fact, source, interpretation, assumption, and
  judgment.
- Make questions deeper: every useful session should sharpen the next question.
- Keep humans accountable: agents propose, connect, review, and maintain;
  humans decide priority, interpretation, and publication.

## Repository Layers

- `sessions/`: curated takeaways from meaningful conversations. These are not
  verbatim chat logs.
- `sources/`: concise notes from papers, courses, essays, talks, repositories,
  and public references.
- `domains/`: stable maps and topic frameworks for economics, history,
  research, and future domains.
- `framework/`: rules for maintaining the knowledge system.
- `templates/`: reusable structures for sessions, source notes, topic maps,
  claims, questions, and syntheses.

Add new top-level directories only when they contain real content and represent
a stable layer. Do not add `cards/`, `questions/`, or `outputs/` until the
repository repeatedly needs those layers.

## Knowledge Lifecycle

1. Capture a user question, source, conversation, or research idea.
2. Identify the real domain and the deeper problem behind the surface question.
3. If the conversation produced durable insight, create or update a curated
   session note in `sessions/`.
4. If external material matters, create or update a source note in `sources/`.
5. Extract concepts, claims, mechanisms, counterexamples, and open questions.
6. Promote stable insights into the relevant `domains/*/map.md` or topic page.
7. Update `index.md` and `log.md` when the global map or structure changes.

## Session Lifecycle

Use `sessions/YYYY-MM-DD-short-topic.md` for curated session notes. A session
note should answer:

- What did the user ask?
- What deeper concept or mechanism did the question reveal?
- What changed in the user's knowledge map?
- Which claims are supported, uncertain, or speculative?
- Which domain pages or source notes should be updated?
- What is the next better question?

Do not store private verbatim conversations, sensitive details, or raw pasted
material. A session note is a staging area. Stable knowledge must be promoted to
`domains/`; source-grounded material must be represented in `sources/`.

## Source Handling

Use `sources/` for public-safe notes about external material:

- `sources/papers/`: papers and preprints.
- `sources/courses/`: courses and structured learning material.
- `sources/articles/`: blogs, essays, gists, and public web material.

Raw PDFs, long excerpts, private annotations, and unreviewed files should not be
committed. A source note should capture contribution, limits, failure modes,
claims, and links to affected domain maps.

## Domain Map Standard

A domain map should stay small enough to read in one pass and should include:

- the purpose of the domain;
- current pillars;
- key mechanisms and concepts;
- long-running questions;
- links to source notes, sessions, or syntheses when useful.

For new domains, start with one `map.md`. Add subtopics only when the map has
become too dense or a topic needs its own stable entry point.

## Agent Update Protocol

Agents should start with `AGENTS.md`, `index.md`, this file, and the relevant
domain map. For a meaningful learning session, the agent should produce or
update the following when appropriate:

- `Summary`: the most important conclusion.
- `New Concepts`: concepts introduced or clarified.
- `Claims`: judgments worth preserving, with evidence strength.
- `Map Updates`: where the knowledge map should change.
- `Open Questions`: unresolved questions and next prompts.
- `Suggested Updates`: files to create or edit, with reasons.

Do not add files for one-off thoughts. Add a file only when it becomes a stable
entry point, source note, curated session note, reusable template, or mature
synthesis.

## Guardrails

Do not commit secrets, private conversations, raw PDFs, unreviewed datasets,
future experiment artifacts, caches, or long copyrighted passages. Use links,
short paraphrases, and source-grounded notes instead.
