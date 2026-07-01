# Operating Model

This repository turns source material and conversations into durable knowledge:
maps, claims, questions, architectures, and outputs. The operating model is
intentionally small so future agents can maintain it without learning a large
private taxonomy.

## Principles

- Distill, do not archive: raw material is input; stable knowledge is extracted.
- Keep maps before cards: update domain maps before creating small fragments.
- Ground claims: important judgments need sources, evidence, or explicit human
  confirmation.
- Preserve uncertainty: separate fact, source, interpretation, assumption, and
  judgment.
- Keep humans accountable: agents propose, connect, review, and maintain; humans
  decide priority, interpretation, and publication.

## Knowledge Lifecycle

1. Capture a source, question, conversation, or research idea.
2. Create or update a source note in `sources/` when external material matters.
3. Extract reusable concepts, claims, questions, mechanisms, and failure modes.
4. Promote stable insights into the relevant `domains/*/map.md` or topic page.
5. Update `index.md` and `log.md` when the structure or core map changes.

## Agent Update Protocol

Agents should start with `AGENTS.md`, `index.md`, this file, and the relevant
domain map. Each meaningful session should end with:

- `Summary`
- `New Concepts`
- `Claims`
- `Open Questions`
- `Suggested Updates`

Do not add files for one-off thoughts. Add a file only when it becomes a stable
entry point, source note, reusable template, or output.

## Repository Layers

- `sources/`: concise notes from papers, courses, essays, talks, and codebases.
- `domains/`: stable maps and topic frameworks.
- `templates/`: reusable structures for source notes, claims, questions, and
  reviews.

Add new top-level directories only when they contain real content. For example,
create `outputs/` when polished essays, reports, talks, or syntheses exist.

## Guardrails

Do not commit secrets, private conversations, raw PDFs, unreviewed datasets, or
future experiment artifacts. Use source notes and links instead of copying long
source passages.
