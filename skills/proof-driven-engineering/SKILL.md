---
name: proof-driven-engineering
description: Plan and carry out a bounded specification-first implementation or refactor with approved contracts, independent verifiers, and requirement-to-evidence reporting. Use when implementing behavior against explicit rules or designing a proof-driven pilot, not for a source-only tool survey.
---

# Proof-driven engineering

## Default workflow

1. Identify the observable behavior, implementation boundary and existing acceptance checks. Resolve ambiguities before treating a generated formalization as approved intent.
2. Use [the behavior-contract template](assets/behavior-contract.md) to record states/inputs, required outcomes, errors/retries/concurrency, preconditions and non-goals. Keep the human-readable rules traceable to formal contracts.
3. Choose the smallest suitable checking approach. Check the supported language fragment and source/runtime correspondence, especially JavaScript numbers, identity, strings, mutation, exceptions and async behavior. Do not invent backend support.
4. Use [the evidence matrix](assets/evidence-matrix.md) to assign every requirement a proof, model check, execution check, runtime enforcement or explicit trusted assumption. Obtain the required review of intent, scope and assumptions.
5. Implement and generate proof/test artifacts. Keep an existing codebase's meaningful checks fixed initially. Run the actual independent checker when authorized; do not use an LLM judgment as a proof verdict.
6. Classify failures: implementation, proof, environment, or specification. Repair code/proofs; return substantive requirement, assumption, input-domain or checker-scope changes for approval. NEVER silently weaken the goal to obtain a passing result.
7. Verify that evidence concerns the actual built/shipped source, not only a separate model or later source revision. Exercise relevant external boundaries and observable workflows.
8. Report requirement-by-requirement evidence, assumptions, unrun checks and remaining risk. Keep deployment/publication as separately authorized actions.

## Completion and failure handling

A result is complete when each in-scope requirement has reviewed evidence or is explicitly marked unresolved/trusted, and all claims identify the source/version/environment checked. A model theorem alone MUST NOT be described as universal correctness of arbitrary TypeScript. Sampled tests MUST NOT be described as proofs.

If the verifier rejects required syntax, times out, cannot establish a property, or relies on an unacceptable semantic assumption, report that limit and narrow the proposed experiment only with approval. Do not disable the gate or replace production code with a toy copy and call the original verified.

This skill supplies a process, not permission to install tools, create credentials, publish, delete tests or deploy.
