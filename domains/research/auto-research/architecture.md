# Auto-Research Architecture

This document defines the future code and agent-system shape. The first version
is documentation-only; executable code should be added only after these module
boundaries remain stable.

## Design Goal

Build a research agent system, not a chat assistant. The system should preserve
state, trace sources, organize hypotheses, design experiments, review outputs,
record failures, and require human approval at consequential steps.

## Research Loop

```text
question
  -> idea archive
  -> literature / proximity check
  -> experiment plan
  -> experiment tree
  -> metrics, figures, artifacts
  -> reviewer ensemble
  -> meta-review
  -> human gate
  -> knowledge update or output
```

## Core Modules

- Harness: configuration, model routing, tool registry, run directories, logs,
  dry-run / execute modes, and safety checks.
- Orchestrator: stage control, budget control, agent delegation, and stopping
  criteria.
- Idea archive: structured hypotheses with motivation, novelty notes,
  feasibility, expected evidence, status, and linked sources.
- Literature / proximity: related-work search, similarity checks, gaps,
  differences, and duplicate-risk notes.
- Experiment planner: datasets, metrics, baselines, controls, ablations,
  replication plan, and success / failure criteria.
- Experiment tree: staged exploration inspired by The AI Scientist:
  preliminary investigation, hyperparameter tuning, research agenda, ablations,
  replication, and aggregation.
- Artifact store: metrics, figures, logs, reviews, traces, and public-safe
  output indexes.
- Reviewer system: independent reviews and meta-review for ideas, plans,
  figures, reports, and implementation risk.
- Human gate: required confirmation before publication, high-cost execution,
  stable conclusions, sensitive claims, or destructive operations.

## Agent Roles

- Supervisor: coordinates stages, budget, conflicts, and final handoff.
- Generator: proposes questions, hypotheses, and research directions.
- Reflector: criticizes vague, naive, non-falsifiable, or unsupported ideas.
- Ranker: scores candidates by importance, novelty, feasibility, testability,
  and user relevance.
- Evolver: narrows, combines, mutates, or strengthens promising ideas.
- Literature agent: grounds ideas against related work and known gaps.
- Experimenter: turns hypotheses into plans, metrics, controls, and ablations.
- Reviewers: independently evaluate soundness, novelty, feasibility,
  presentation, and risk.
- Meta-reviewer: summarizes consensus, disagreement, and human decisions needed.
- Human scientist: chooses priorities, validates conclusions, and owns release
  decisions.

## State Requirements

Every non-trivial run should preserve:

- input question and constraints;
- selected sources and related work;
- candidate ideas and rejection reasons;
- experiment plan and stage;
- metrics, figures, logs, errors, and runtime notes;
- reviewer outputs and meta-review;
- human decisions and resulting knowledge updates.
