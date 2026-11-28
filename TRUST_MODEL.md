# Trust model

Trust means justified confidence in a specific decision, within stated limits. It is not a global model rating.

## Different properties require different checks
A source reference identifies text. Reference verification establishes that supported quoted text matches its selected source/version. Semantic sufficiency asks whether those facts justify a particular conclusion. Functional correctness, security, coverage and release approval require their own evidence and authority.

## Example
A fictional inventory requirement says cancellation must return a reserved plant to available inventory. The cited source says “available = 3”. Even if the quote matches the selected commit, it does not show what cancellation does. A reviewer needs relevant behavior evidence. Lite does not decide sufficiency.

## Measurement
Benchmark reference tests supply a benchmark-specific operational outcome proxy for particular tasks, not universal ground truth. A silent false-accept rate is tied to the population, workflow, scoring and denominator. It cannot establish correctness of an unrelated change or production risk.

## Decision authority
A reviewer or authorized delivery policy decides what to accept, escalate or reject. A matching citation, reported test result or benchmark statistic is not approval. See [Boundaries](BOUNDARIES.md) and [Research](RESEARCH.md).
