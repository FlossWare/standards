# ADR-0035: Model Cost Tiers for Multi-Model Workflows

## Status
Accepted

## Date
2026-11-29

## Deciders
User (set interactively, 2026-11-29); validated empirically during the
2026-11-29 ensemble campaign and family builds.

## Context

FlossWare multi-model workflows (review, decision, solve) invoke models
through the EnMaaS gateway (free: Muse Spark, DeepSeek V4.1 Flash,
GLM 5.3) and paid Claude models (Haiku, Sonnet, Opus). Before this
decision, composition varied per run: reviews mixed free workers with a
paid Opus arbiter by default, decisions were ad hoc, and solve sessions
ran whatever model the operator launched.

The 2026-11-29 session produced direct evidence:

- A free-tier session (GLM) implemented ~20 contract/realization
  repositories in one day, including conformance-tested stores.
- Paid models' unique value appeared in the CHALLENGE role: every
  significant catch that day (a silently unapplied patch, a sort
  inversion, a SQL-injection vector) came from review structures, not
  from paid implementation.
- Free workers independently found the majority of real defects;
  paid arbiters added verdict discipline and caught what free workers
  missed.

## Decision

Workflows are organized in two cost tiers, symmetric across review,
decision, and solve:

### Single tier — entirely free ($0)

- Workers: Muse Spark + DeepSeek V4.1 Flash.
- Arbiter: GLM 5.3.
- Applies to: single review (ce-review), single decision (ce-decision),
  and the review hook of ce-solve.

### Double tier — free first, then paid challenge

- Group 1 (free): Muse + DeepSeek workers, GLM arbiter — produces the
  first verdict.
- Group 2 (paid): Haiku + Sonnet workers review Group 1's OUTPUT (its
  decision, not the original task); Opus delivers the final verdict
  (adopt / amend / overturn).
- Applies to: ce-review-review, ce-decision-decision,
  ce-solve-review-review.

### Solve policy

- The implementing session runs on a free gateway model by default.
- Paid models do not implement; they challenge (via the review tiers).
- Escalation is surgical: a stuck free solver hands the specific
  blocker to a paid model for that piece only, then resumes. Wholesale
  handoff is prohibited — it discards the context that made the solve
  cheap.
- Static for now; Thompson routing by measured per-task capability may
  replace the static rule once outcome data exists.

### Structural rules (inherited, unchanged)

- Within a group, no model appears twice; the arbiter is never a
  worker.
- Across groups, no model arbitrates twice.
- Every worker in a group gets the same full task and context.
- No self-review across groups.

## Consequences

- Single-tier runs cost nothing; paid spend concentrates where evidence
  shows it adds value: challenging conclusions.
- Free arbiters are weaker verdict-writers than Opus; the double tier
  exists precisely to catch that gap.
- Escalation requires the operator (or session) to recognize "stuck";
  a future measurable trigger may automate it.
- The two free workers in the single tier (vs three in mixed runs) is
  the accepted price of $0.
