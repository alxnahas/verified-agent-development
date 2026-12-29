# Specification-first agents and verification for production TypeScript

**Research cutoff: December 29, 2026.** Public-source survey, with primary documentation, source/CI inspection, package metadata, and one deployed case-study landing page. No packages installed, untrusted repository code executed, proofs rebuilt, or application changes made. This is a bounded evidence review, not an exhaustive ecosystem census or tool qualification.

**Companion:** [The development philosophy](./philosophy.md). Start with the [research index](./README.md). Primary sources are linked in the source ledger below.

## Executive finding

**The philosophy has recognizable names, active practitioners, and working tools. It is not just a hypothetical extension of TScert.** The closest established descriptions are:

- **Spec-as-source:** people primarily maintain specifications, while implementation is generated.
- **Proof-driven development:** agents generate implementation and proofs against approved contracts, and formal tools check them.
- **Model-based development/testing:** behavioral state models drive execution checks against the real application.

The closest concrete workflow found is **Microsoft Research/GitHub Next's PDD Kit**. Its November 2026 case study explicitly moves human review toward intent, formal contracts, and trusted assumptions rather than exhaustive generated-code review. Importantly, its **current December repository lists TypeScript through LemmaScript**, not only Rust. Its documentation also distinguishes proofs of code from checked models tied to implementation by tests. [S01–S03]

For TypeScript itself, the pieces are usable but uneven: TScert for safety, newer direct contract verifiers, LemmaScript's TypeScript-to-prover pipeline, Quint and TypeScript trace-replay bridges, and established empirical tools such as XState and fast-check. These tools do not all have the same semantics, maturity, or assurance strength.

**Production evidence is real but modest:** an actual upstream CI integration in a verifier author's released library, an npm-published checked-core plugin, and a deployed TypeScript synchronization case study. This survey did **not** establish broad independent production adoption of the complete minimal-implementation-review architecture. It also did not establish that such deployments do not exist.

The realistic current picture is: **a credible, increasingly implementable architecture for selected properties and modules, with integration and trust-boundary engineering still a substantial part of the work.**

## 1. People are discussing almost exactly this

### Birgitta Böckeler: spec-first, spec-anchored, spec-as-source

In her **October 15, 2025** Thoughtworks/AI-assisted-delivery analysis on Martin Fowler's site, Böckeler separates three levels:

1. **Spec-first:** write a specification before asking the agent to implement a task.
2. **Spec-anchored:** preserve and maintain the specification throughout the feature's lifetime.
3. **Spec-as-source:** the specification becomes the primary human-edited source; implementation is generated.

The third is particularly close to the proposed human-touchpoint philosophy. Her analysis also connects this to earlier model-driven development and cautions about ambiguous specifications, non-deterministic regeneration, and tool overhead. It is valuable terminology and independent analysis, not a current product-capability audit: her 2025 observations about particular products should not be substituted for their December 2026 documentation. [S04]

### Alex Lavaee and Matthai Philipose: proof-driven development

Microsoft Research's **November 5, 2026** article describes PDD Kit with GitHub Next and collaborators. The workflow includes clarification before coding, an intent map, human sign-off on contracts and assumptions, agent-generated implementation/proofs, a formal verifier, tests of the trusted boundary, mutation checks, and CI. The reported developer reviewed intent without reading generated code line by line. [S01]

This is the strongest conceptual match found. The demonstrated Pet Store is approximately 5,000 lines of Rust, with an Axum/SQLite backend and Leptos/Wasm UI; the proof walkthrough concerns selected login behavior, not every property of the whole application. The article supplies contracts and a detailed process, but no standalone Pet Store proof repository or immutable proof-check run was identified. Treat it as a research demonstration, not a proven external production deployment.

The **December 26 PDD Kit 0.0.20 snapshot** lists a wider backend matrix, including **TypeScript → LemmaScript → Lean**. Thus the article's earlier Rust-only limitation is no longer the current project-wide support claim. The newer TypeScript path was inspected through documentation, not installed or independently exercised. [S02–S03]

### GitHub Spec Kit, Kiro, and Tessl: useful, but different assurance levels

- **Spec Kit** provides constitution/specification/clarification/plan/tasks/analysis/implementation/convergence workflows. It is a specification and agent-orchestration front end, not itself a mathematical verifier. Its requirements “unit tests” are reviewer-owned quality checklists; convergence still leads to review or a PR. [S05]
- **Kiro Specs** links requirements, design and tasks, and can generate property-based tests from requirements. Its documentation explicitly calls PBT evidence rather than formal verification. PBT is optional by default and the inspected capability table limits it to the IDE. The full review-bearing workflow, not Quick Spec without approval gates, is the relevant comparison. [S06]
- **Patrick Debois's Tessl discussion** treats versioned specifications and separation of implementation/testing perspectives seriously, but explicitly retains human code review. It is useful discourse, not evidence that Tessl's product has solved the full proof-driven workflow. A current Tessl product/deployment audit was outside this survey. [S07]

**Takeaway:** specification-driven development is broader than formal verification. A Markdown requirements file, generated tests, and an LLM “verification” pass do not automatically constrain implementation the way a suitable formal checker can.

## 2. The relevant tool layers

| Layer / project | Actual checking relationship | Fit for the philosophy | Current evidence and maturity |
|---|---|---|---|
| **PDD Kit** | Orchestrates human-approved rules, agent code/proofs, formal tools, empirical tests and trust accounting | Closest end-to-end development-process reference | Research prototype; current TS backend documented through LemmaScript; Rust application demonstration, no independent full-chain production deployment established |
| **TScert** | Strict TypeScript subset → formal operational model → Lean-backed safety checker | Additional type/effect/bounds-safety gate | Substantive active research artifact; self-corpus and adapted Pretext evidence; source-model correspondence remains trusted |
| **VerifyScript** | Existing JS/TS + JSDoc contracts → symbolic verification/Z3, with some certificate checking | Direct behavioral contracts as well as safety checks | Very early active 0.0.x tool; actual same-author upstream library CI checked |
| **LemmaScript** | Annotated original TS → Dafny or Lean/Velvet model; ordinary TS is still executed | Keep TypeScript source while adding contracts and proof artifacts | Active Tech Preview; npm releases and case studies; substantial documented JS semantic assumptions |
| **Dafny → JavaScript** | Specify/implement in Dafny → verify → generate JS + runtime | Verified-source-first computational core callable from TS | Established first-party backend; no named production JS-backend deployment established in this survey |
| **Quint / Apalache / TLC** | State specification → simulation, bounded checking, finite-state exploration, or supplied-inductive-invariant proof | Review workflows and reason about event order/concurrency before implementation | Actual formal-model toolchain; checking a model does not automatically prove TS refinement |
| **TypeScript Quint connectors** | Generate traces from model → replay real TS actions → compare projected states | Connect approved behavior to executable implementation | Real published community bridges; sampled execution checks, not universal implementation proof |
| **XState model-based testing** | Behavioral state machine → generated sequences → drive API/UI and assert behavior | Particularly natural for visual review and integration/E2E boundaries | Current version-specific docs; formal proof is separate, not implicit |
| **fast-check** | Executable properties/commands → generated inputs and sequences, shrinking and async scheduling | Reduce hand-written example enumeration | Empirical property/model-based testing, not theorem proving |

The table is an architectural map, **not a claim these products already integrate into one supported stack**.

## 3. What the TypeScript-specific routes actually guarantee

### TScert: stronger safety, not the whole requirements verifier

The earlier source review found real mathematical and engineering substance: a meaningful operational safety theorem, negative/counterexample-oriented tests, an axiom audit, and relevant passing CI. The overall red run investigated there was a macOS runner-allocation failure, not a failed proof. No local proof rebuild was performed. [S08]

Its role is to strengthen the gap between strict TypeScript acceptance and runtime type/effect safety in its admitted fragment. It can reason about array bounds and mutation/alias effects more strongly than ordinary TypeScript. Its headline result permits modeled exceptions and divergence; it is not a guarantee that every operation returns successfully or that a business calculation is right.

For production interpretation, parsing/lowering, source-model correspondence, library/host contracts and linking/initialization boundaries matter. Its self-verification census uses a pinned corpus with exclusions, and Pretext was adapted rather than an independently established upstream deployment. The source review identified a documentation/defaulting mismatch in trust metadata, but did not demonstrate an unsound accepted program from it.

**Position:** credible candidate safety layer for a scoped pilot, not a sufficient behavioral acceptance system by itself.

### VerifyScript: direct contracts, and unusually concrete CI evidence

VerifyScript accepts existing `.js`/`.ts` with JSDoc contracts and supports selected functional and built-in safety checks. Its published studies include substantial libraries, but the documentation distinguishes study forks from actual upstream CI. [S09–S10]

A stronger adoption signal was verified directly: **axios-eventsource's actual PR/main workflow** pins VerifyScript and checks its package; a successful main Actions run was corroborated. However, both projects are owned by the same author. This is real operational CI integration, not independent commercial adoption. [S11]

Material limits include a partial language/runtime model, trusted external contracts (including defaults from packages/built-ins/declarations), and normal-return postconditions that do not establish exception, cancellation, or promise-settlement behavior. Independent certificates cover some arithmetic results, not every verifier judgment. Its very early release stage warrants particular scrutiny of assumptions and gate behavior.

**Position:** relevant to the proposed direct-TS contract loop; evidence is stronger than a toy snippet but not yet a production-wide qualification.

### LemmaScript: a concrete bridge to Dafny and Lean, with important semantic caveats

LemmaScript is an actively published **Tech Preview**, not a hypothetical converter. It translates `//@`-annotated TypeScript to Dafny or Lean 4/Velvet 2. The application still executes the original TypeScript through its normal build. Its own model document says the proof certifies the **generated prover model**, with translator and runtime-correspondence assumptions in the trusted base. [S12]

This is also the current PDD Kit TypeScript backend. PDD's “in place” integration wording should not be interpreted as a proved ECMAScript-to-Lean semantics-preservation theorem.

The most important production caveats are unusually explicit:

- `number` is modeled using unbounded mathematical integers/exact reals, not complete JavaScript binary64 behavior.
- The linked numeric-design document explicitly says **no JavaScript-number mode is implemented**; proposed faithful/safe-integer modes are not shipped guarantees. [S13]
- Much mutable aggregate behavior is represented with mathematical values; cross-call aliases, object identity, insertion ordering, closure mutation and string representations introduce assumptions or restrictions.
- The secondary Lean route is not obligation-equivalent to Dafny: documented defaults/obligations around indexing and call preconditions differ, and its spec notes a method-lifting short-circuit caveat. [S14]

These are not reasons to dismiss every proof. They determine which code/domain can legitimately inherit the theorem. A valid proof about ideal arithmetic does not establish ordinary JS arithmetic outside the assumed agreement domain.

**Position:** one of the closest existing TS-to-formal-contract routes, with direct relevance to PDD; adopt only with a deliberately controlled subset and an explicit semantic trust account.

### Dafny-generated JavaScript: reverse the ownership of the core

Dafny's manual documents compilation to JavaScript with a Dafny runtime and Node execution. Here the specification and implementation live in the verification language; generated JS is the execution artifact. [S15]

That is different from proving a model translated from original TS. It can be attractive for a new kernel whose contracts are the durable artifact. But generated data/number representations, wrappers, foreign-call contracts and callers' preconditions matter. The manual says only Dafny-originated code is verified; foreign implementations are assumed to meet their contracts. Automatic idiomatic TypeScript bindings and polished mixed-source packaging were not established by the inspected docs.

**Position:** a real verified-source-first integration option, not a turnkey replacement compiler for a normal TS application. No named production deployment specifically using this backend was verified here.

### Historical and narrower alternatives

**esverify** is a genuine contract-verification research project, but its README calls it an alpha not ready for production; TypeScript *input* remains TODO despite the tool being implemented largely in TS. It should not be presented as an established current production TypeScript verifier. **formver-ts** is a relevant narrow certifying-kernel MVP, explicitly non-production, with its own elaboration/primitive trust boundary. These are included to avoid both “nothing exists” and “every research repository is ready to deploy” conclusions. [S16]

## 4. State models are especially close to the proposed workflow

Quint lets people describe state transitions and properties, then use different checking lanes. Ordinary Apalache checks are bounded by a configured execution depth; TLC can explore arbitrary execution length within a tractable finite state space; supplied inductive invariants provide a different route to unbounded model reasoning. Simulation is sampled. These outcomes must not be collapsed into one universal “proved” label. [S17]

The implementation bridge is equally important:

- **`dearlordylord/quint-connect-ts` and `@firfi/quint-connect` are the same connector**, not two independent implementations. It can replay traces and compare projected implementation state when configured. State checking is optional; a successful replay without it is a weaker result. Quint's own language-support page calls TS support community-maintained; its official maintained connector is Rust. [S18]
- **`lemmascript-quint/connect`** is a separate concrete async TS harness. Source inspection found awaited runtime actions, model/implementation state comparison and optional required-action coverage. It checks finite generated traces, not all real event-loop or network schedules. [S19]
- **XState's current documentation** describes generating behavior sequences and driving real APIs/UIs, including conversion of existing E2E checks. The human can review the state model visually. Its docs explicitly distinguish this from formal proof and warn against copying an implementation bug into the model. [S20]
- **fast-check** supplies command/state-model testing, shrinking, asynchronous and scheduled execution. Its guide says the model should be simpler than the system rather than a carbon copy. This addresses the original objection to maintaining a second full implementation, while remaining empirical evidence. [S21]

This lane is not restricted to unit tests. A model can drive a real server API or browser workflow, making it particularly compatible with an integration/E2E-oriented philosophy.

## 5. What “production” evidence was actually found?

| Evidence | What was directly established | What was not established |
|---|---|---|
| **axios-eventsource + VerifyScript** | Actual upstream workflow on PR/main, pinned verifier, public successful main run | Independent operator adoption, broad deployed-service correctness, or reproduction of all published case studies |
| **eslint-plugin-with-lemmascript** | npm publication; actual ESLint rule imports checked core; normal `tsc` build exports the application JS | Independent production user; current proof/source identity with the older published tarball. Later proof updates postdate the npm release |
| **Folio** | Reachable deployed checklist application; TS replay adapter imports actual sync/storage/core modules; model-state comparisons and action coverage configured | Live bundle/proof provenance, customer-scale workload, real browser/network/durable-backend correctness. Harness uses simulated surroundings/fake IndexedDB |
| **PDD Pet Store** | Detailed named full-stack research demonstration and claimed real-handler/CI integration | Independently runnable linked Pet Store proof artifact or external production deployment |
| **TScert / Pretext** | Pinned self-corpus and adapted library verification evidence, with inspected CI | Established merged upstream adoption or whole arbitrary application verification |

Folio is more relevant than a counter example because the harness invokes actual application modules. It is still a same-author case study; its simulated environment must not be confused with the deployed system. [S22]

The ESLint plugin is stronger than an installation command in a README because public npm metadata confirms publication and runtime source imports the verified core. It is weaker than proof-to-release attestation or demonstrated customer use. [S23]

### The ecosystem is smaller than a long tool list suggests

Several layers share people, code and assumptions. PDD's TypeScript path uses LemmaScript. LemmaScript, its Quint harness and several applications belong to the same project family. The two TS connector names above identify one package. VerifyScript's strongest inspected upstream CI adopter is owned by its author.

That does not invalidate the work. It means these are not all independent confirmations of production maturity. Likewise, checking the same translated model with Dafny and Lean does not independently validate a shared mistranslation or weak requirement.

## 6. A plausible production-TypeScript architecture now

This is a proposed composition of available capabilities, not a stack installed or tested by this survey.

1. **Reviewable, durable intent:** design references, user workflows, state diagrams, failure/retry rules and approved acceptance criteria.
2. **A requirements-to-evidence plan:** each requirement names its verifier/check, implementation scope, assumptions, and evidence class.
3. **Ordinary TS and boundary hygiene:** strict types, runtime validation, database constraints, narrow adapters, observability and appropriate security controls.
4. **Selective formal checking:** choose a direct contract/safety verifier or a verified-source kernel according to the needed properties and admitted semantics. Do not select all tools just to accumulate green results.
5. **Behavioral model and real execution:** use a state model to generate API/UI sequences, compare real implementation state, and deliberately exercise failures and controlled schedules.
6. **Boundary/E2E evidence:** real databases, browser behavior, storage, network adapters, integrations, visual/accessibility expectations and operational failure modes.
7. **An approval boundary around the goal:** agents may repair implementation/proofs, but may not silently weaken requirements, generators, assumptions, scope or checker configuration.
8. **A release-bound evidence report:** distinguish proved, model-checked, tested, enforced, trusted and unchecked, tied to the approved spec and shipped source/build.

A waitlist could therefore have a proved or checked membership algorithm, a model covering retries/concurrent joins, a real database uniqueness constraint and integration tests, and browser checks that success is only shown after confirmation. These are complementary obligations, not alternative names for the same proof.

There need not be a blanket per-function unit-test quota. Existing tests should only be removed when their meaningful obligations are covered elsewhere; a green type-safety gate is not behavioral equivalence evidence. For new code, designing the evidence architecture first is more coherent than deleting a large generated suite later.

## 7. What is still missing or immature?

- **Specification adequacy:** humans must still recognize missing, weak, contradictory or vacuous requirements. Agent review and mutation checks help, not solve this universally.
- **Faithful broad TS semantics:** supported fragments and idealized numeric/heap models remain a central limitation of particular proof routes.
- **Framework and library coverage:** React/Next, Node frameworks, databases, host APIs and external libraries are not verified merely by being called from a checked function.
- **Model-to-implementation refinement:** sampled trace replay is useful but weaker than proving every implementation behavior obeys the model.
- **Operational semantics:** real concurrency, crash recovery, persistence, timeouts, cancellation, liveness, performance and environmental failures require explicit modeling or empirical evidence.
- **Stable tool integration and diagnostics:** rapidly evolving early releases and proof maintenance add cost. We did not measure compatibility or developer effort in a user repository.
- **Artifact correspondence:** current source proofs, published packages, CI success and the deployed bundle are different artifacts unless their relationship is established.
- **Independent adoption evidence:** this survey found concrete integration, not broad independent proof of operational maturity.

**Judgment:** the individual pieces are far enough along for a serious bounded pilot. The complete touchpoint-first, many-verifier workflow for ordinary production TypeScript remains early-adoption engineering and research, not a universally solved or turnkey discipline.

## 8. Best starting reading

1. **PDD case study** [S01]: closest narrative to the philosophy and the intent/trust review interface.
2. **Current PDD backend guide** [S03]: essential correction to the older Rust-only description, including the TS path and model/testing distinction.
3. **Böckeler's taxonomy** [S04]: useful language for spec-as-source versus merely writing a plan first.
4. **LemmaScript's model and numeric-design documents** [S12–S14]: unusually direct statements about what a TS-to-proof theorem actually covers.
5. **Quint/XState model-based checking guides** [S17–S20]: the most direct connection from approved states/events to real API/UI execution.

## Source ledger

All sources retrieved **December 29, 2026**, unless a publication/update date is stated. Mutable source pages describe the inspected state, not future guarantees. Critical PDD and LemmaScript revisions were pinned; detailed track reports preserve further source paths, dates and caveats. Search-engine AI overviews were discovery leads only, never evidence.

- **S01:** [Microsoft Research: Formally verifying agent-written full-stack web apps with PDD Kit](https://www.microsoft.com/en-us/research/blog/formally-verifying-agent-written-full-stack-web-apps-with-pdd-kit/), Alex Lavaee and Matthai Philipose, **Nov. 5, 2026**. Detailed research demonstration and limits, not independently reproduced.
- **S02:** [PDD Kit README, pinned Dec. 26 revision](https://github.com/githubnext/pdd-kit/blob/74543c6415e80b6c2c367ef8100eaeee650cc80d/README.md), release 0.0.20.
- **S03:** [PDD Kit proof-backend guide, same revision](https://github.com/githubnext/pdd-kit/blob/74543c6415e80b6c2c367ef8100eaeee650cc80d/packages/core/docs/proof-backends.md). TS/LemmaScript/Lean path, TLA+ model boundary and documented trust gates; implementation enforcement was not audited.
- **S04:** [Understanding Spec-Driven-Development: Kiro, spec-kit, and Tessl](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html), Birgitta Böckeler, **Oct. 15, 2025**. Conceptual taxonomy and independent commentary, not current product audit.
- **S05:** [Spec Kit quickstart](https://github.github.io/spec-kit/quickstart.html) and [repository](https://github.com/github/spec-kit). Current workflow, requirements checklists and convergence/review guidance.
- **S06:** Kiro [Specs](https://kiro.dev/docs/specs/) (**updated Dec. 15, 2026**) and [Correctness with Property-based tests](https://kiro.dev/docs/specs/correctness/) (**updated Aug. 4, 2026**). Explicitly empirical, optional-by-default PBT.
- **S07:** [Spec-Driven Development: 10 things you need to know about specs](https://tessl.io/blog/spec-driven-development-10-things-you-need-to-know-about-specs), Patrick Debois, **Oct. 29, 2025**. Discourse and continued human-review position.
- **S08:** [TScert reviewed snapshot](https://github.com/cristianoc/TScert/tree/769d06cdbd891dc3111c296262e1f9a3a8c133d5), with [trust-reduction discussion](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/docs/TRUST-REDUCTION.md). The findings reuse a read-only source/CI review at that snapshot; no independent proof rebuild was performed.
- **S09:** [VerifyScript verification model, pinned revision](https://github.com/bhouston/verifyscript/blob/d5186a76b5d3faec7a9d0a0d639660268798160a/packages/docs/docs/verification.md).
- **S10:** [VerifyScript case-study provenance](https://verifyscript.org/docs/case-studies/). Publisher studies were not independently rerun.
- **S11:** [axios-eventsource actual verification workflow](https://github.com/bhouston/axios-eventsource/blob/56ec27ea678219f399ddddf1bf239a2fbb82ad2b/.github/workflows/verify.yml) and [observed main CI run](https://github.com/bhouston/axios-eventsource/actions/runs/52564390983). Same-author adoption.
- **S12:** [LemmaScript MODEL.md, pinned Dec. 29 revision](https://github.com/midspiral/LemmaScript/blob/e3704ca11f3533743577f77f59e70b3d62a67962/MODEL.md) and [README](https://github.com/midspiral/LemmaScript/blob/e3704ca11f3533743577f77f59e70b3d62a67962/README.md). Tech Preview; original TS executes; source/model TCB.
- **S13:** [LemmaScript DESIGN_NUMBERS.md, same revision](https://github.com/midspiral/LemmaScript/blob/e3704ca11f3533743577f77f59e70b3d62a67962/DESIGN_NUMBERS.md). **August 2026 proposal**, explicitly not implemented numeric modes.
- **S14:** [LemmaScript SPEC_LEAN.md, same revision](https://github.com/midspiral/LemmaScript/blob/e3704ca11f3533743577f77f59e70b3d62a67962/SPEC_LEAN.md). Secondary-backend details/limitations; see MODEL.md for obligation comparison.
- **S15:** [Dafny reference manual](https://dafny.org/latest/DafnyRef/DafnyRef), especially §§13.8, 13.8.2, 13.8.6, and [JavaScript integration](https://dafny.org/latest/DafnyRef/integration-js/IntegrationJS). Supported route, runtime and extern assumptions.
- **S16:** [esverify reviewed revision](https://github.com/levjj/esverify/tree/183b077e0ecbf1904eb3b62a62ff73cf40b004c7) and [formver-ts reviewed revision](https://github.com/n3m6/formver-ts/tree/a76c4eb811d492ae2c7e37a9e2f55607047f097d). Explicit alpha/MVP scope; not production endorsements.
- **S17:** Quint [Model Checkers](https://quint.sh/docs/model-checkers), [Checking Properties](https://quint.sh/docs/checking-properties), and [Quint Connect article](https://quint.sh/posts/quint_connect) (**Dec. 23, 2025**). Separate model-checking, induction and sampled replay lanes.
- **S18:** Quint [community language support](https://quint.sh/docs/model-based-testing/other-languages) and [quint-connect-ts](https://github.com/dearlordylord/quint-connect-ts), inspected revision `0023169daa8dc240a8aeff764bb0c7ecdfde9ade` (**Dec. 25, 2026**), npm package `@firfi/quint-connect` 4.1.0.
- **S19:** [lemmascript-quint](https://github.com/midspiral/lemmascript-quint), inspected revision `10f71ad212ac68b49e0d0bccd5e3cc1e27d9900d` (**Dec. 29, 2026**), especially runtime connector source and case-study CI configuration.
- **S20:** [Stately/XState model-based testing](https://stately.ai/docs/model-based-testing). Current guide distinguishes XState v5 stable and v6 beta tooling; choose version-specific APIs rather than treating beta examples as production recommendations.
- **S21:** [fast-check model-based testing](https://fast-check.dev/docs/guides/model-based-testing/). Commands, simplified models, shrinking, sync/async/scheduled execution and replay.
- **S22:** [Folio repository](https://github.com/midspiral/folio-lemmascript), inspected revision `22d355dccbdbf3c4301ab747fbb3fdb4007399da` (**Dec. 25, 2026**), and [deployed landing page](https://folio.lemmascript.app/). No live data created; deployed artifact identity not audited.
- **S23:** [eslint-plugin-with-lemmascript](https://github.com/midspiral/eslint-plugin-with-lemmascript) and [npm metadata](https://registry.npmjs.org/eslint-plugin-with-lemmascript). Publication of 0.1.1 confirmed **June 9, 2026**; later source proof updates are not automatically release evidence.

## Method and explicit exclusions

Four research tracks covered native TS verifiers, spec/proof-driven agent workflows, verified JS/code-generation routes, and state models connected to TS. Integration included checking the current PDD TypeScript backend and LemmaScript semantic caveats, pinning source revisions, and reading primary XState/fast-check documentation and Böckeler's taxonomy.

No tool was installed or qualified against the user's codebase. Existing TScert work was reused rather than represented as a fresh independent rebuild. Reported case-study proof counts were not reproduced. No enterprise support claim, production-scale reliability claim, exact release-to-proof attestation, or general Lean-to-TS/JS/Wasm deployment route was established. Private company data was not used or sent to public search. Cryptographic scheme analysis was outside scope.
