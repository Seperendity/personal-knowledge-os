# Auto-Research

Auto-research is the first reference domain for this repository. The goal is not
automatic paper generation; the goal is a verifiable research loop that can turn
questions into hypotheses, evidence, reviews, and stable knowledge.

## Thesis

The best current frame is human-led, agent-maintained research:

- agents generate, criticize, rank, and connect candidate ideas;
- literature checks prevent rediscovering obvious prior work;
- experiment plans define metrics, controls, ablations, and failure criteria;
- reviews and meta-reviews catch weak reasoning before publication;
- humans decide what is worth pursuing, accepting, or publishing.

## Source Anchors

- Nature's The AI Scientist contributes the end-to-end research loop: idea
  archive, novelty check, experiment tree, journals, plot review, replication,
  aggregation, automated review, and explicit limitations.
- Google's AI co-scientist contributes the multi-agent pattern: generation,
  reflection, ranking, evolution, proximity / grounding, and meta-review.
- `agentic-ai-system-course` contributes engineering principles: harness,
  state, delegation, human-in-the-loop, observability, and evaluation.
- Karpathy's LLM Wiki notes contribute the knowledge-maintenance pattern: raw
  material and distilled wiki should be separated, indexed, and maintained.

## Canonical Files

- `architecture.md`: future agent/code system shape, modules, roles, and state.
- `quality-control.md`: evaluation targets, review pattern, failure modes, and
  acceptance rule.
- `sources/*.md`: source-grounded notes for the reference materials.

## Minimal Workflow

```text
source or question
  -> source note / idea
  -> literature grounding
  -> experiment or reasoning plan
  -> review and failure-mode check
  -> human decision
  -> domain update or output
```

## Open Questions

- Which steps should remain document-only, and which should become executable?
- What evidence is enough to promote an agent-generated claim into stable
  knowledge?
- How should auto-research productivity be connected to the economics map?
