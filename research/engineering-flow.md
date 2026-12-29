# Engineering flow: Spec Kit and PDD Kit

**Sources checked December 29, 2026.** This is a workflow explanation, not an installed or tested integration.

## They are not a mandatory sequence

Spec Kit is a GitHub project; PDD Kit is a Microsoft Research/GitHub Next effort. The inspected sources do not establish PDD as an official Spec Kit successor or require using Spec Kit first. Both include planning, so combining them blindly can duplicate artifacts and implementation work.

## Spec Kit

The [current quickstart](https://github.github.io/spec-kit/quickstart.html) describes project principles, specification, clarification, architecture/planning, requirements-quality checklists, tasks, consistency analysis, implementation and convergence. These are agent skills invoked in the coding agent, not terminal commands. People review the outputs between stages.

The full skill sequence is `constitution → specify → clarify → plan → checklist → tasks → analyze → implement → converge`. Project principles are normally established once. Convergence finds gaps against the artifacts and leads to review/PR; it is not inherently a mathematical proof.

## PDD Kit

The [README](https://github.com/githubnext/pdd-kit) and [pinned workflow guide](https://github.com/githubnext/pdd-kit/blob/74543c6415e80b6c2c367ef8100eaeee650cc80d/docs/getting-started/how-it-works.md) describe a standalone loop:

1. Describe new behavior or ask to verify existing code. Explicitly name TypeScript for a new TS project; the inspected README defaults an unspecified greenfield language to Lean.
2. `pdd-plan` reads relevant code/docs, asks unresolved questions, chooses a proof backend and writes specifications/examples. Two agent reviewers challenge the specification before human approval. Plans/research are written to `plans/` and `research/`.
3. The person approves intended behavior, proof scope and trusted assumptions. For a tiny pure function the kit can use a smaller direct-check path.
4. `pdd-prove` implements/refactors and produces proof artifacts. Formal tools supply proof verdicts. Two adversarial agents look for counterexamples; code/proof errors are repaired, while specification changes return for approval.
5. Add verification and relevant execution tests to build/CI. Report proven, tested, trusted and out-of-scope obligations separately.

The [November Microsoft Research article](https://www.microsoft.com/en-us/research/blog/formally-verifying-agent-written-full-stack-web-apps-with-pdd-kit/) demonstrates selected behavior in an existing Rust application and names a shipping stage. The December guide includes build/CI wiring in its proving flow. It is safer to follow the installed version's docs than assume stage names are immutable commands.

The [December backend guide](https://github.com/githubnext/pdd-kit/blob/74543c6415e80b6c2c367ef8100eaeee650cc80d/packages/core/docs/proof-backends.md) also lists TypeScript via LemmaScript/Lean. Unsupported portions may remain trusted with tests; protocol/state models are not automatically proofs of the implementation. See [the landscape](landscape-2026-12-29.md) for semantic and maturity caveats.

## Optional composition

A team already using Spec Kit could supply its approved requirements/design artifacts as context to PDD planning. That is a proposed composition, not a verified turnkey handoff. Keep one authoritative specification and one implementation loop:

```text
Approved product behavior and architecture
    → formal contracts + approved assumptions/evidence plan
    → agent implementation/proof loop
    → real integration/UI checks and release-bound evidence
```

For a first experiment, PDD alone can avoid duplicate planning. Keep existing checks while measuring requirement clarity, meaningful error detection, review effort and maintenance cost.
