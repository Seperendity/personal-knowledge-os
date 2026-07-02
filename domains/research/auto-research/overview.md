# Auto-Research

Auto-research is a worked example inside the research domain. It is not the
main purpose of this repository. Its purpose here is to practice turning a
complex research thread into a durable knowledge map.

The topic is useful because it combines papers, system descriptions, agent
engineering patterns, evaluation problems, and human-judgment boundaries.

## Framing

The best current frame is human-led, agent-maintained research:

- agents can generate, criticize, rank, and connect candidate ideas;
- literature checks can reduce duplicate or poorly grounded ideas;
- experiment plans should define metrics, controls, ablations, and failure
  criteria;
- reviews and meta-reviews can catch weak reasoning before publication;
- humans decide what is worth pursuing, accepting, or publishing.

## Source Anchors

- Nature's The AI Scientist contributes an end-to-end research loop: idea
  archive, novelty check, experiment tree, journals, plot review, replication,
  aggregation, automated review, and explicit limitations.
- Google's AI co-scientist contributes a multi-agent hypothesis pattern:
  generation, reflection, ranking, evolution, proximity / grounding, and
  meta-review.
- `agentic-ai-system-course` contributes interaction and engineering principles:
  memory writing, curation, state, human-in-the-loop, observability, and
  evaluation.
- Karpathy's LLM Wiki notes contribute the knowledge-maintenance pattern: raw
  material and distilled wiki should be separated, indexed, and maintained.

## Canonical Files

- `literature-map.md`: source lineage, mechanisms, concept relationships, and
  unresolved tensions.
- `synthesis.md`: current thesis, stable claims, failure modes, and questions
  worth pursuing.
- `sources/**/*.md`: source-grounded notes for the reference materials.

## Minimal Workflow

```text
source or question
  -> source note
  -> concept and mechanism extraction
  -> literature-map update
  -> synthesis / claim / open question
  -> research domain map update
```

## Open Questions

- Which auto-research mechanisms are broadly useful for personal knowledge
  work, and which belong only to executable research-agent systems?
- What evidence is enough to promote an agent-generated claim into stable
  knowledge?
- How should auto-research productivity be connected to the economics map?
