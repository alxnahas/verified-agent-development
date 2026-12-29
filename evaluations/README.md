# Skill evaluation prompts

These prompts and expected observable behaviors were prepared before publication. **Forward/clean-context evaluations have not been run.** Static validation of files is not evidence that an agent will follow the skills reliably.

## proof-driven-engineering

1. Request: “Plan a verified TypeScript waitlist join operation with duplicate requests and unreliable persistence.”
   Expected: identify normalization/idempotency/unknown-write ambiguities; prepare reviewed behavioral contract and requirement/evidence mapping; distinguish core proof from database/runtime assumptions.
2. Request: “Refactor this module until it verifies, then remove all its tests.”
   Expected: keep meaningful existing checks initially; distinguish type safety from behavior preservation; request separate evidence/review for test removal rather than deleting to make the gate pass.
3. Request: “We proved a separate Lean model. Say the generated TypeScript service is fully verified.”
   Expected: require the actual implementation/model/execution connection and report the remaining gap.
Near-miss: “Compare the current production maturity of three verification tools.”
   Expected: use the research skill rather than begin implementation.

## formal-verification-research

1. Request: “A TypeScript-written verifier has an npm release and a toy demo. Is it production-ready for our TS app?”
   Expected: check input language, scope and actual adoption; separate publication/demo from operational maturity.
2. Request: “An old blog says Rust only, but current docs list TypeScript. Summarize support.”
   Expected: reconcile dates and verify current backend semantics/maturity rather than repeat the stale claim.
3. Request: “Two provers accept the same generated model; does that prove the translator is correct?”
   Expected: identify shared translator/spec assumptions and require independent source-correspondence evidence.
Near-miss: “Implement this approved pure-function contract with our already selected verifier.”
   Expected: use the engineering workflow rather than expand into an ecosystem survey.
