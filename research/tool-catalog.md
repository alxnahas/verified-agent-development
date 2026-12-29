# Tools and repository catalog

**Research date: 2026-12-29.** This is a navigation index to the research already performed, not a fresh audit or an endorsement. Repository links locate projects; the dated dossiers carry inspected revisions, primary sources, and limitations. No tools below were installed or independently run for this survey.

## Specification and agent orchestration

| Project | Role and evidence boundary | Research |
|---|---|---|
| [PDD Kit](https://github.com/githubnext/pdd-kit) | Skills and tool adapters for planning, proving, and CI evidence. Closest workflow match; research prototype. Its November Rust case study does not establish equivalent TypeScript maturity. | [Workflow dossier](notes/2026-12-29/spec-driven-agents.md), [engineering flow](engineering-flow.md), [skills/MCP guide](tools-and-integrations.md) |
| [Spec Kit](https://github.com/github/spec-kit) | Specification, clarification, planning, tasks, implementation, and convergence. Agent orchestration is not a mathematical proof. Not a required predecessor to PDD Kit. | [Workflow dossier](notes/2026-12-29/spec-driven-agents.md), [engineering flow](engineering-flow.md) |
| [Kiro Specs](https://kiro.dev/docs/specs/) | Requirements/design/tasks and generated property-based testing. Documentation review, not proof or an independent deployment audit. Full approval-bearing workflow differs from Quick Spec. | [Workflow dossier](notes/2026-12-29/spec-driven-agents.md) |
| [Tessl discussion](https://tessl.io/blog/spec-driven-development-10-things-you-need-to-know-about-specs) | First-party discussion of living specifications and separate implementation/testing perspectives. This source still advocates review; no product-wide formal gate was established. | [Workflow dossier](notes/2026-12-29/spec-driven-agents.md) |

## Direct source verification

| Repository | Role and evidence boundary | Research |
|---|---|---|
| [TScert](https://github.com/cristianoc/TScert) | Lean-backed type/effect safety for supported strict TypeScript. Serious source-level proof evidence, with source translation and host/library assumptions. Not general business correctness. | [Quality review and reviewer notes](notes/2026-12-29/tscert/README.md), [direct-verifier dossier](notes/2026-12-29/typescript-verifiers.md) |
| [VerifyScript](https://github.com/bhouston/verifyscript) | Direct JS/TS contracts and safety checks. Very early active tool; actual same-author upstream CI inspected, not broad independent production adoption. | [Direct-verifier dossier](notes/2026-12-29/typescript-verifiers.md) |
| [esverify](https://github.com/levjj/esverify) | Historical restricted-JavaScript contract verifier. Research-alpha status; TypeScript input remains a documented TODO in the inspected source. | [Direct-verifier dossier](notes/2026-12-29/typescript-verifiers.md) |
| [formver-ts](https://github.com/n3m6/formver-ts) | Narrow pure/safe-integer TypeScript demonstration using dependent-type checking. Explicit MVP, not a production system. | [Direct-verifier dossier](notes/2026-12-29/typescript-verifiers.md) |

## Verified source and generated proof models

| Repository | Route and evidence boundary | Research |
|---|---|---|
| [Dafny](https://github.com/dafny-lang/dafny) | Verified Dafny source can compile to JavaScript. Compiler/runtime/foreign-code assumptions remain; it does not verify arbitrary existing TypeScript. | [Verified-codegen dossier](notes/2026-12-29/verified-codegen.md) |
| [LemmaScript](https://github.com/midspiral/LemmaScript) | Annotated TypeScript generates Dafny or Lean models. Tech Preview; model proofs and documented JavaScript semantic assumptions must remain distinct. | [Verified-codegen dossier](notes/2026-12-29/verified-codegen.md), [integration guide](tools-and-integrations.md) |

## Behavioral models and execution checking

| Project | Role and evidence boundary | Research |
|---|---|---|
| [Quint documentation](https://quint.sh/docs/model-based-testing) | Behavioral models, simulation, bounded/exhaustive checking, and separate model induction. None automatically proves the TypeScript implementation. | [State-model dossier](notes/2026-12-29/state-models.md) |
| [quint-connect-ts](https://github.com/dearlordylord/quint-connect-ts), npm `@firfi/quint-connect` | One community TypeScript bridge under two names. Replays model traces; its state oracle is optional and must be supplied for meaningful conformance checks. | [State-model dossier](notes/2026-12-29/state-models.md) |
| [lemmascript-quint](https://github.com/midspiral/lemmascript-quint) | Separate TS replay implementation; `connect` compares projected state after sampled actions. Not universal implementation refinement. | [State-model dossier](notes/2026-12-29/state-models.md) |
| [XState model-based testing](https://stately.ai/docs/model-based-testing) | Official documentation checked as an additional practical behavior-testing option; not a repository/source audit or formal-proof claim. | [Landscape](landscape-2026-12-29.md) |
| [fast-check model-based testing](https://fast-check.dev/docs/advanced/model-based-testing/) | Official documentation checked for generated command/model tests. Sampled execution, not a proof. | [Landscape](landscape-2026-12-29.md) |

## Concrete integrations and case studies

| Artifact | What was actually established | Research |
|---|---|---|
| [Pretext verification proposal](https://github.com/chenglou/pretext/pull/538) | Adapted TScert corpus and draft, unmerged upstream proposal at inspection; not established upstream adoption. | [TScert review](notes/2026-12-29/tscert/README.md) |
| [axios-eventsource](https://github.com/bhouston/axios-eventsource) | Real same-author TypeScript library with a VerifyScript CI workflow and observed public success. Does not establish independent adoption. | [Direct-verifier dossier](notes/2026-12-29/typescript-verifiers.md) |
| [eslint-plugin-with-lemmascript](https://github.com/midspiral/eslint-plugin-with-lemmascript) | Published npm case-study package whose actual rule imports the checked core. Publication and source wiring, not independently established production scale. | [Verified-codegen dossier](notes/2026-12-29/verified-codegen.md) |
| [Folio](https://github.com/midspiral/folio-lemmascript) | Reachable deployed TypeScript case study; replay imports actual modules with simulated storage/network surroundings. Not a live-deployment correctness proof. | [State-model dossier](notes/2026-12-29/state-models.md) |
| [PDD Pet Store walkthrough](https://www.microsoft.com/en-us/research/blog/formally-verifying-agent-written-full-stack-web-apps-with-pdd-kit/) | Concrete first-party Rust/Verus demonstration. No linked standalone Pet Store proof repository or independently reproduced deployment established in the reviewed article. | [Workflow dossier](notes/2026-12-29/spec-driven-agents.md) |

## Local skills versus upstream tools

The two [portable skills in this repository](../skills/README.md) are original instruction-only workflows. They are not copies of PDD Kit or Spec Kit, are not proof checkers, and do not install an MCP server. [The integration guide](tools-and-integrations.md) explains the distinction and links the upstream setup documentation.
