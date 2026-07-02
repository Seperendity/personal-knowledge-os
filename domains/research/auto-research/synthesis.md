# Auto-Research Synthesis

This page holds the current integrated view of auto-research as a knowledge
thread. It should be updated only when source notes or sessions change the
stable understanding.

## Thesis

The most useful near-term framing is not fully autonomous science. It is
human-led, agent-maintained research: agents help generate candidates, organize
evidence, check literature, design tests, expose failure modes, and review
artifacts, while humans own priority, interpretation, verification, and release
decisions.

## Current Claims

### Claim 1: Auto-research is most valuable as a workflow decomposition.

Evidence strength: medium

Evidence: The AI Scientist and related systems show that research can be broken
into explicit stages, artifacts, reviews, and replication steps. The durable
lesson for this repository is the staged map, not the promise of automatic paper
generation.

### Claim 2: Multi-agent review helps only when roles create real cognitive diversity.

Evidence strength: medium

Evidence: AI co-scientist style systems separate generation, reflection,
ranking, evolution, and meta-review. This can reduce single-pass reasoning
errors, but reviewers can still share assumptions, prompts, or missing sources.

### Claim 3: Knowledge systems need curation gates more than memory volume.

Evidence strength: strong

Evidence: The agentic course and LLM Wiki pattern both emphasize that memory
writing and distilled knowledge need filtering. Saving everything makes future
retrieval noisier and can turn a knowledge base into a raw archive.

## Failure Modes

- Idea failures: duplicate ideas, vague hypotheses, non-falsifiable questions,
  and interesting-but-low-value directions.
- Literature failures: missing key work, hallucinated citations, source
  misreadings, and confirmation bias.
- Experiment failures: weak baselines, wrong metrics, data leakage,
  irreproducibility, and insufficient ablations.
- Reporting failures: misleading figures, cherry-picked cases, unsupported
  claims, and weak limitation sections.
- Review failures: shared reviewer blind spots, over-reliance on scores, and
  meta-review that hides important disagreement.
- Knowledge-base failures: conversation summaries treated as facts, missing
  sources, stale maps, and unclear uncertainty.

## Acceptance Rule

An agent review cannot promote a claim into stable knowledge by itself. A stable
claim needs source or experiment evidence, known limitations, a failure-mode
check, and human confirmation.

## Questions To Pursue

- Which parts of auto-research are immediately useful for personal knowledge
  mapping without building code?
- What would a minimal paper-intake workflow look like for a folder of PDFs?
- How should the economics map evaluate claims about AI-driven research
  productivity?
- Which research domains are least suitable for current auto-research systems?

## Links

- `overview.md`
- `literature-map.md`
- `domains/research/map.md`
