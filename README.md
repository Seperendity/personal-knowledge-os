# Personal Knowledge OS

A Markdown-first scaffold for building a long-term personal knowledge system with
AI agents.

Personal Knowledge OS is an experiment in turning reading, research, and
conversation into durable knowledge assets: maps, claims, questions, source
notes, system designs, and reusable outputs. The first reference domain is
**auto-research**: how AI agents can assist the scientific workflow while keeping
human judgment, evaluation, and traceability in the loop.

## Status

This repository is an early scaffold. It does not contain executable agent code
yet. The current focus is to define the knowledge architecture, maintenance
protocol, and auto-research system design before implementation begins.

## Why This Exists

Most personal knowledge bases become either raw archives or scattered notes.
This project takes a different stance:

- raw material is input, not knowledge;
- stable knowledge should be source-grounded and revisable;
- agents should maintain maps, links, reviews, and update suggestions;
- human judgment should decide priority, interpretation, and publication;
- research workflows should be explicit enough to become software later.

## Core Ideas

The repository is organized around three layers:

- `sources/` records concise, source-grounded notes from papers, courses,
  essays, talks, and codebases.
- `domains/` maintains stable knowledge maps by topic, including research,
  economics, and auto-research.
- `framework/` defines the operating principles for maintaining the knowledge
  system itself.

The auto-research track uses four anchor references:

- Nature: `Towards end-to-end automation of AI research`
- Google Research: `AI co-scientist`
- `agentic-ai-system-course`
- Andrej Karpathy's LLM Wiki notes

## Repository Layout

```text
.
├── AGENTS.md                         # Agent collaboration protocol
├── CLAUDE.md                         # Claude/Codex entrypoint
├── index.md                          # Global knowledge map
├── log.md                            # Structural update log
├── references.md                     # External reference index
├── framework/                        # Knowledge-system methodology
├── domains/                          # Stable domain maps and topic frameworks
├── sources/                          # Public source notes
├── templates/                        # Reusable note/review templates
├── inbox/                            # Temporary intake notes
├── cards/                            # Future reusable atomic cards
├── questions/                        # Long-running open questions
└── outputs/                          # Essays, reports, talks, and syntheses
```

Important entry points:

- `framework/vision.md` explains the project philosophy.
- `framework/knowledge-lifecycle.md` defines how material becomes knowledge.
- `domains/research/map.md` is the research domain map.
- `domains/research/auto-research/overview.md` introduces the auto-research
  track.
- `domains/research/auto-research/code-architecture.md` sketches the future
  code architecture for an auto-research agent system.

## Auto-Research Track

The auto-research scaffold is not a paper-generation toy. It is a design for a
verifiable research loop:

```text
question
  -> idea archive
  -> literature / proximity check
  -> experiment plan
  -> experiment tree
  -> metrics, figures, and artifacts
  -> reviewer ensemble
  -> meta-review
  -> human gate
  -> domain knowledge update or output
```

The current design covers:

- multi-agent roles such as supervisor, generation, reflection, ranking,
  evolution, literature grounding, experimenter, reviewer, and meta-reviewer;
- future modules such as harness, orchestrator, idea archive, experiment tree,
  artifact store, reviewer system, human gate, and observability;
- evaluation patterns including novelty checks, ablations, replication,
  figure review, reviewer ensembles, and meta-review;
- failure modes including naive ideas, weak experiments, implementation drift,
  misleading figures, hallucinated citations, and review-system overload.

## Working With This Repository

For a new reading or research session:

1. Start from `index.md`.
2. Read the relevant domain map under `domains/`.
3. Add or update a source note under `sources/`.
4. Promote stable insights into the relevant domain page.
5. Record structural changes in `log.md`.

For agent-assisted updates, follow `AGENTS.md`. Each meaningful session should
end with:

- `Summary`
- `New Concepts`
- `Claims`
- `Open Questions`
- `Suggested Updates`

## Roadmap

- Refine the auto-research framework through additional source notes.
- Add concrete examples of source-to-synthesis updates.
- Expand the research and economics maps.
- Decide the implementation stack for the future auto-research agent scaffold.
- Add executable code only after the architecture and evaluation contract are
  stable.
