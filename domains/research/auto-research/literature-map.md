# Auto-Research Literature Map

This document maps the auto-research thread as literature and system lineage,
not as a code architecture. It should help answer: what ideas exist, how they
relate, where they are strong, and where human judgment remains necessary.

## Guiding Question

How can AI agents assist scientific work while preserving source grounding,
evaluation, human judgment, and traceable knowledge updates?

## Source Lineage

### The AI Scientist / End-to-End Automation

Source note: `sources/papers/nature-ai-scientist.md`

Core contribution: decomposes machine-learning research into an end-to-end loop
of idea generation, novelty checking, experiment execution, figure generation,
paper drafting, review, replication, and aggregation.

Useful mechanism for this repository: it shows that research work can be mapped
as stages with artifacts, failure modes, and review points.

Main boundary: automated paper production does not imply trustworthy science.
The strongest lesson is decomposition and traceability, not replacement of
scientific judgment.

### Google AI Co-Scientist / Hypothesis Collaboration

Source note: `sources/articles/google-ai-co-scientist.md`

Core contribution: models scientific ideation as a multi-agent process with
generation, reflection, ranking, evolution, grounding, and meta-review.

Useful mechanism for this repository: different cognitive moves should be
separated. Generating an idea, criticizing it, ranking it, and synthesizing it
are not the same task.

Main boundary: multi-agent structure can create diversity, but it can also hide
shared blind spots if all reviewers reason from similar assumptions.

### agentic-ai-system-course / AI Partner and Memory Patterns

Source note: `sources/courses/agentic-ai-system-course.md`

Core contribution: provides durable agent-design concepts such as memory
writing, curation, state, human-in-the-loop, observability, and evaluation. Its
`AGENTS.md` is especially useful as an example of how an AI partner should ask
questions and adapt depth.

Useful mechanism for this repository: the interaction protocol matters as much
as the file structure. The agent should help the user build understanding, not
just produce summaries.

Main boundary: this repository is not an agent-course clone. Its target artifact
is a personal knowledge map, not a course workspace or executable agent system.

### Karpathy LLM Wiki / Distilled Knowledge Maintenance

Source note: `sources/articles/karpathy-llm-wiki.md`

Core contribution: separates raw material, distilled wiki, index, and schema.

Useful mechanism for this repository: source material and durable knowledge must
remain separate layers.

Main boundary: a wiki still needs active curation, otherwise it becomes another
archive.

## Mechanism Map

| Mechanism | Where It Comes From | Use In This Repository | Main Risk |
|---|---|---|---|
| Idea archive | The AI Scientist | Track candidate questions and hypotheses | Shallow or duplicate ideas |
| Literature grounding | The AI Scientist, AI co-scientist | Link claims to sources and prior work | Missed key sources or hallucinated novelty |
| Generation / reflection / ranking | AI co-scientist | Separate creative, critical, and prioritization moves | Shared blind spots across agents |
| Experiment journal | The AI Scientist | Preserve evidence, failures, and decision trails | Treating logs as conclusions |
| Memory writing and curation | agentic-ai-system-course | Decide what a session should preserve | Saving everything as low-value memory |
| Distilled wiki | Karpathy LLM Wiki | Promote stable knowledge into maps | Losing uncertainty and provenance |
| Human gate | All anchors | Keep final judgment with the user | Rubber-stamping agent output |

## Tensions

- Automation vs. understanding: faster generation can create more material than
  the user can evaluate.
- Novelty vs. grounding: ideas should be different from prior work without
  becoming detached from evidence.
- Review scale vs. review quality: more reviewers do not automatically mean
  better criticism.
- Session memory vs. privacy: daily conversations should produce curated
  knowledge, not raw transcript archives.
- Code architecture vs. knowledge architecture: executable systems may come
  later, but the current repository should first stabilize the knowledge map.

## Links

- `overview.md`
- `synthesis.md`
- `domains/research/map.md`
- `framework/operating-model.md`
