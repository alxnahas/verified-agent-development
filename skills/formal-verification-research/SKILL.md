---
name: formal-verification-research
description: Research and assess application-verification tools, proof-driven agent workflows, and TypeScript formal-methods claims using dated primary sources and explicit production-evidence levels. Use for tool comparisons or adoption research, not to claim an implementation has been verified.
---

# Formal verification research

1. Fix the question, target language/runtime, relevant property and research cutoff. Focus on application/type/behavioral correctness rather than an undifferentiated list of formal-methods projects.
2. Use official docs, pinned source, papers, release metadata and actual CI/deployment artifacts. Search summaries and vendor claims are leads, not independent confirmation. Read [the source-review checklist](references/source-review-checklist.md).
3. For each candidate, record the implementation/proof artifact chain, guarantee, supported subset, trusted components, semantic gaps, current activity and failure behavior. Distinguish a tool implemented in TypeScript from a tool that accepts TypeScript input.
4. Separate formal proof, model exploration, sampled trace replay, runtime checks and agent critique. State boundedness and the actual link between a model and shipped code.
5. Inspect production evidence rather than inferring it from a package release, study fork or polished demo. Label same-author integration and shared translators/backends; do not count aliases or shared assumptions as independent confirmations.
6. Reconcile publication dates with current docs. Do not present design proposals, secondary-backend parity, or stale support matrices as implemented features.
7. Write findings with [the research-note template](assets/research-note.md), linking claims to sources and recording what was not reproduced. Mark absent evidence as not established by this survey, not proof that no deployment exists.

## Completion

Return a bounded comparison with clear evidence categories, primary links, cutoff date, important unknowns and a justified next evaluation. Never claim a proof rebuild, successful runtime check, production deployment or universal guarantee that was not actually established.

This skill does not authorize executing untrusted code, installing packages, changing accounts, publishing or contacting maintainers.
