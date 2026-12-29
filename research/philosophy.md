# Human touchpoints, agent implementation, independent verification

*Learning notes written December 29, 2026. This is a proposed development philosophy, not a claim that one existing product already implements it completely. The companion [current-state survey](./landscape-2026-12-29.md) separates existing capabilities from research and extrapolation.*

## 1. The central idea

Human attention should concentrate on agreeing **what the software must do**, not routinely checking how an agent implemented every function.

A person might supply a Figma design, describe the important workflows, resolve product decisions, and approve rules for observable behavior. Agents translate those decisions into reviewable specifications, generate implementations and proof/test artifacts, and iterate until independent checks accept the implementation.

The desired result is not merely more AI-generated code, more tests, or stricter TypeScript. It is a different allocation of trust:

> Humans approve intent and assumptions. Agents propose implementations and evidence. Independent tools enforce the approved agreement.

Implementation becomes increasingly replaceable. The enduring assets are requirements, behavioral models, interface contracts, design references, accepted environmental assumptions, and the evidence that a particular release satisfies them.

This is an architectural goal, not an empirical claim that nobody currently reads code. It aims to reduce exhaustive implementation review, not forbid targeted inspection of a verifier, adapter, dangerous change, or unexplained failure.

## 2. Why this is not simply an argument about unit tests

A large generated test suite can become a second implementation: an agent writes code and then creates expectations that repeat the same reasoning. Both artifacts can share a misunderstanding while producing a reassuring green result.

There is no intrinsic requirement that every function have its own test file. Functions are implementation boundaries, not necessarily the most useful boundaries for requirements or assurance.

Good example-based tests still have value. A small independently understandable example can record a requirement, detect a regression, and localize a failure cheaply. Integration and end-to-end tests can check whether real components and user workflows work together. Property-based tests can express general relationships and search many inputs or event sequences without maintaining hundreds of separate expected outputs.

But test count is not the objective. Nor is reaching zero tests a sufficient achievement. The objective is to minimize redundant implementation-level artifacts while obtaining stronger, more direct evidence for the behavior people actually approved.

A new application can reasonably have no conventional per-function unit-test suite if its assurance obligations are met through other mechanisms. That does not require abandoning integration/E2E tests. Conversely, renaming unit-level property tests does not turn them into proofs or eliminate their maintenance cost.

## 3. The specification is a principal human touchpoint

The unavoidable problem is deciding what “correct” means. A proof cannot discover an unstated product requirement. An E2E test can encode the wrong expected outcome. A generated contract can be too weak. The agent that misinterprets a requirement can repeat that mistake in code, tests, and formal models.

Therefore requirements-to-specification work is a first-class review activity, not an invisible preprocessing step.

People should be able to review the intended behavior through suitable representations:

- annotated designs and interaction prototypes;
- state diagrams and event traces;
- decision tables and acceptance examples;
- invariants and preconditions/postconditions in readable form;
- failure, retry, concurrency, authorization, and persistence rules;
- explicit lists of assumptions and properties that are not promised.

The formal artifact can be more technical than the human-facing view, but the relationship must be inspectable. The system should ask clarifying questions when multiple interpretations have different consequences.

### A hypothetical waitlist

These are example product decisions, not requirements imposed on all waitlist applications:

| Situation | Behavior a person might approve | Important question to settle |
|---|---|---|
| New valid email joins | Persist one membership and return its assigned position | What counts as the same email, and what exactly is a position? |
| Existing member joins again | Return the existing membership without duplication | Does a retry preserve an admission number or current rank? |
| Invalid input arrives | Reject it without changing membership state | Which validation rules and error messages are intended? |
| Two matching requests arrive concurrently | At most one membership exists | Which database constraint or transaction enforces this in reality? |
| The UI displays success | A committed membership has been confirmed | Does confirmation mean database acknowledgement or something stronger? |
| The connection fails after a possible commit | Represent the outcome as uncertain and make retry behavior safe | A failed response does not necessarily mean the write was rolled back. |

A state-based specification can describe states, inputs, allowed transitions, and properties that must remain true. It can also express completion/liveness requirements under stated scheduling and availability assumptions. Visual requirements and subjective usability need different kinds of checks and review.

## 4. Many verifiers, with different jobs

TScert is one possible component, not the proposed architecture itself. The architecture is deliberately plural.

| Obligation | Candidate evidence or enforcement | What it does not establish by itself |
|---|---|---|
| External data has an accepted shape | Runtime validation, schema enforcement | Correct business behavior or faithful schema intent |
| Code respects types and supported safety invariants | Type checking, static analysis, TScert-style checking | Arbitrary functional correctness |
| A calculation or transformation meets a contract | Deductive verification, checked proof, or suitable executable properties | Unstated requirements or unrelated modules |
| A workflow model respects state/concurrency rules | Model checking or an inductive proof | Automatic correspondence with arbitrary application code |
| Actual implementation follows a behavioral model | Refinement proof, or model-based execution checks | Universal implementation correctness when only finite traces were tested |
| Database/network adapters honor assumptions | Real integration tests, database constraints, fault injection | All possible operational conditions |
| UI interactions and observable workflows work | Browser/E2E checks, accessibility checks, visual comparison | Mathematical correctness of every internal calculation |
| Release is the checked artifact | Pinned toolchains, source/build correspondence checks, CI and provenance | Adequacy of the specification itself |
| Production continues meeting operational expectations | Monitoring, rollout controls and rollback | A proof that unobserved future failures are impossible |

Some rows are proofs, some are bounded checks, some are empirical tests, and some enforce rules at runtime. Combining them is useful precisely because their scopes differ. Calling all of them “verified” without identifying the evidence class hides the most important information.

## 5. The essential connection: check the implementation that runs

A correct Lean model plus independently generated TypeScript is not, by itself, a proof of that TypeScript.

There are several different routes:

1. **Verify the implementation directly within supported language semantics.** Contracts and proofs concern the actual program, subject to the verifier's modeled subset and trusted components.
2. **Translate the implementation into a proof model.** This can be practical, but the source-to-model correspondence is an additional trust obligation unless it is itself proved.
3. **Write verified source and generate executable code.** For example, Dafny can generate JavaScript. The compiler, runtime, foreign-function interfaces, and external callers still define a boundary.
4. **Use the behavioral model as an execution oracle.** Generate inputs or event traces and replay them against the real application. This connects the model to executable behavior but, for sampled traces, remains testing rather than universal refinement proof.
5. **Use the state machine itself as executable application logic.** This can reduce duplicated transition logic, but integration, rendering, side effects and the adequacy of the machine still need assurance.

The JavaScript correspondence question is especially important for numbers, string indexing, object identity, mutation, aliases, exceptions, async execution, and external APIs. A valid theorem about mathematical integers is not automatically a theorem about JavaScript `number` behavior.

## 6. Agents can be untrusted generators

The agent can propose code, contracts, invariants, proof scripts, tests and adapters. It does not need to be trusted to generate a valid mathematical proof: the designated proof checker checks the proof.

However, a checker only enforces the statement it is given, under its assumptions. It does not establish that the statement captures everything the person intended. Multiple agents, adversarial review, property mutation, and executable scenarios can expose weak specifications; they do not magically solve specification adequacy.

A robust workflow therefore prevents the implementation agent from silently changing its own acceptance criteria. Changes to approved requirements, contracts, input domains, trusted assumptions, verification exclusions, or checker configuration must be visible and receive the appropriate approval.

Two backends do not provide independent semantic confirmation when both receive the same mistranslated model. Diversity of tools should be evaluated by their actual common dependencies, not just the number of green badges.

## 7. The development loop

```text
Design references + product intent
                  ↓
Clarification + human-approved behavioral specification
                  ↓
Requirements-to-evidence plan + approved assumptions
                  ↓
Agent proposes implementation, proofs and execution adapters
                  ↓
Independent checkers + boundary/integration/UI execution
                  ↓
Requirement-by-requirement evidence report
                  ↓
Review of changed intent, assumptions and release risk
                  ↓
Controlled deployment + operational feedback
```

A useful report distinguishes:

- **Proved:** precisely which property, for which source and assumptions.
- **Model-checked:** which model, configuration, state/input bounds and completeness result.
- **Tested:** which actual implementation, environments, cases/traces and fault conditions.
- **Runtime-enforced:** which constraint or guard rejects violations.
- **Trusted:** which behavior was assumed and why that assumption is accepted.
- **Unspecified or unchecked:** which obligations remain outside the claim.

The useful “coverage” view is requirements-to-evidence coverage, not just line coverage. A release can have excellent line coverage while missing a concurrency requirement; it can also have a complete proof of a weak property while omitting the behavior that matters.

## 8. Where TScert fits, and what we learned about it

The discussion began with TScert, a Lean-backed checker intended to strengthen strict TypeScript safety. TypeScript acceptance is not a proof of runtime type safety; examples include stale array bounds after mutation and aliases that invalidate assumptions. TScert can reject unsafe supported programs and establish bounds facts for some safe code without unchecked assertions or added runtime guards.

It is an extra development/build-time gate, not a replacement JavaScript compiler. Its core guarantee is type/effect safety within a formal model and assumptions, not that the application implements the intended product. Specified exceptions and nontermination are compatible with the headline guarantee.

A read-only review of the [TScert source snapshot](https://github.com/cristianoc/TScert/tree/769d06cdbd891dc3111c296262e1f9a3a8c133d5) found substantive formal work, meaningful negative tests and passing relevant CI. The proofs were not independently rebuilt. Parsing/lowering correspondence, host and library contracts, evaluation-scope qualifications, and limited independent adoption remain material. AI authorship alone neither invalidates a checked proof nor validates its specification.

The repository's pitch is stronger TypeScript safety and agent-assisted adoption. Using it as one layer of a low-unit-test development architecture was our extrapolation, not a claim that its authors advertise complete test replacement.

Nothing in this philosophy is inherently client-side or purely functional. Backend TypeScript, libraries, parsers, transformations, mutable data structures and stateful workflows are all relevant, depending on the available model and checker. React/Next, Node frameworks, databases and browser APIs are integration contexts, not automatically verified simply because their surrounding code is TypeScript.

## 9. Existing codebases versus new ones

For an existing codebase, making a refactored program type-safe does not prove behavioral equivalence with the previous version. Two implementations can both be type-safe and calculate different results.

A cautious improvement loop would initially hold existing checks fixed, change a bounded module, and compare behavior. Test reduction should then be a separate, reviewable change with explicit replacement evidence: a proved assertion, genuine duplicate, stronger general property, or preserved observable coverage. Production-incident regressions and meaningful business/boundary coverage should not disappear merely because a new gate is green.

For a new codebase, the architecture can start from approved specifications and an evidence plan rather than accumulating a conventional per-function suite. That is the more direct expression of the philosophy. Formalizing everything is not automatically economical: use stronger tools where their properties and cost fit, and empirical checks where they provide the most useful assurance.

These are architectural options, not authorization to delete existing tests, change a user's application, or let an agent independently approve and deploy its own changes.

## 10. The thesis in one paragraph

Treat human-approved intent as the durable source of truth; let agents synthesize replaceable implementation and evidence; use a collection of independent, explicitly scoped verifiers and real-system checks to enforce the agreement; make assumptions, exclusions and release correspondence visible; and focus human review on the places where meaning or trust changes. The ambition is not “trust the agent” or “one prover replaces all tests.” It is to build a development system in which trust in the agent's implementation ability is progressively replaced by checkable evidence.
