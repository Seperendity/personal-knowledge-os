# Auto-Research Quality Control

Auto-research is only useful if weak outputs are caught before they become
stable knowledge. Quality control combines evaluation, failure tracking, and
human gates.

## Evaluation Targets

- Idea: clear question, falsifiable hypothesis, importance, novelty,
  feasibility, and relation to existing work.
- Literature grounding: key related work found, sources interpreted correctly,
  differences not overstated, counterexamples included.
- Experiment plan: data, metrics, baselines, controls, ablations, replication,
  and failure interpretation.
- Implementation: method matches code, no hidden errors, no data leakage,
  reproducible environment, logged failures.
- Figures: clear axes, legends, units, captions, and alignment with claims.
- Report: contribution, evidence, limitations, citations, and disclosure.

## Review Pattern

Use multiple independent reviews plus meta-review. Each review should include
strengths, weaknesses, questions, limitations, and risk notes. Scores are
allowed, but text reasons matter more than numeric ratings.

Suggested dimensions:

- soundness
- novelty
- feasibility
- evidence strength
- presentation
- safety / publication risk

## Failure Modes

- Idea failures: duplicate ideas, vague hypotheses, non-falsifiable questions,
  and interesting-but-low-value directions.
- Literature failures: missing key work, hallucinated citations, source
  misreadings, and confirmation bias.
- Experiment failures: weak baselines, wrong metrics, data leakage,
  irreproducibility, and insufficient ablations.
- Implementation failures: code does not match the method, debugging changes the
  meaning of the experiment, or errors are hidden.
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
