# Behavioral state models → checks against production-like TypeScript

**Research cutoff and source inspection date:** 2026-12-29. Original public-source research notes, not upstream project code. Read-only inspection of public documentation, source/configuration artifacts, publication metadata, and a reachable case-study landing page. No installation, repository code execution, record creation, or live test invocation. Source-configured checks and author-reported results are not independently reproduced results.

## Bottom line

**Quint is a credible behavioral-specification/checking lane, with a real but community-maintained TypeScript implementation-checking bridge. It is not a TypeScript correctness verifier and does not replace ordinary tests.**

- Official Quint tooling separates randomized simulation from symbolic bounded checking through Apalache and explicit-state checking through TLC. Supplied inductive invariants provide a distinct route to proofs over unbounded execution length **of the model**, under its declared domains/assumptions.
- Model-based testing (MBT) can execute actual TypeScript through a reviewed driver and compare projected implementation state with the model after each sampled transition. That is stronger than merely checking a model, but weaker than proving refinement or all code executions correct.
- **`github.com/dearlordylord/quint-connect-ts` and npm `@firfi/quint-connect` are the same project, not two independent implementations.** The official community-language page links the npm name to that repository. Repository metadata and the npm registry independently establish the mapping.
- **The Quint team maintains the Rust connector only.** Officially listing a TS community port is not a commitment to its compatibility, support, or production readiness.
- **`lemmascript-quint/connect` is a second, real TypeScript replay harness.** Its runtime MBT surface can be inspected separately from its contract-emission/formal-compilation features, which are outside the runtime-testing scope of this report.
- **Named TS evidence:** Folio is a deployed, production-like TypeScript case study. Its replay adapter imports the actual `Sync`, storage, core, and wire modules. The deployed landing page was reachable. The harness substitutes network/server/socket surroundings and uses `fake-indexeddb`, so this is not evidence of verification of the live Cloudflare deployment or browser platform. No established commercial/large-scale TypeScript operational adoption was substantiated in this bounded survey.
- Official connector use cases name **Malachite and Emerald**, but those examples are **Rust**, not evidence that the TS community integration is production-hardened.

## Assurance categories: do not collapse these

| Technique | What runs / what is checked | What a successful result means | What it does not establish |
|---|---|---|---|
| Quint simulation (`quint run`) | Randomly sampled executions of the model; checks its invariants and counts observations | No violation found in those samples, within sample/step budgets; a recorded seed supports reproduction | Exhaustive design correctness, liveness, implementation correctness, or sufficient coverage |
| Apalache bounded model checking (`quint verify`, ordinary invariants) | Model translated into SMT constraints, solved with Z3 | No counterexample within the configured execution bound and modeled domains, subject to supported encoding/solver assumptions | Absence of a longer counterexample; arbitrary actual TS behavior. Quint docs give a default bound of 10 steps |
| TLC explicit-state checking (`quint verify --backend=tlc`) | Enumerates the fixed model's reachable states/transitions | If it completes, exhaustive checking for that finite configuration, including arbitrary execution length; supports temporal properties | All process counts, unbounded data domains, or implementation refinement. State explosion can prevent completion |
| Supplied inductive invariant (`--inductive-invariant`) | Base case, preservation under any step from a state satisfying the strengthened invariant, and optional implication to a target invariant | A model safety proof over unbounded execution length if the obligations succeed for the stated domains/assumptions | An automatically discovered proof, unrestricted parameter generality, a liveness proof, or a proof of TS code. Domain/TypeOK restrictions matter |
| Model-generated trace replay / MBT | Simulator or named-test trace drives calls into implementation through a driver; assertions/state projection serve as oracle | Actual tested implementation paths conform to the oracle in these scenarios | Universal code correctness, all schedules, all inputs, or correctness of an unreviewed driver/projection |
| Production trace validation | Instrumented production/staging histories checked for membership in model behaviors | A captured history is compatible with the model, under instrumentation/projection assumptions | Correct behavior outside observed histories, a universal implementation proof, or automatically sound distributed event ordering |

A reachability observation is existential: finding a state where a good event happens is **not** proving eventual progress in every fair execution. Quint's checking-properties page says this explicitly. Safety and liveness need different requirements and evidence.

## Seven primary source dossiers

The seven dossiers below keep the survey bounded. Companion pages/files in the same documentation/project are linked to make each claim auditable. All were retrieved on **2026-12-29**. Code was read, not executed; authored test counts and CI descriptions are not independently rerun results.

### 1. Official Quint model-based testing documentation and community support boundary

**Primary:** https://quint.sh/docs/model-based-testing

**Companion:** https://quint.sh/docs/model-based-testing/other-languages

**Dates:** No publication date asserted for these live documentation pages. Search displayed a December 2026 date, but it was not used as authoritative publication metadata.

**Observed positive evidence:**

- Official documentation identifies two pragmatic model-to-code connections: **MBT** and **trace validation**.
- It explicitly says: “Both of these won't give you a proof that your code is correct.”
- MBT is described as model-generated JSON traces, a test driver calling implementation functions, and checks between calls or at the end. Inputs and expectations both originate from the model.
- Trace validation reverses the data direction: production/staging logs are checked against model expectations. The page still says a full trace-validation page is planned.
- The documented trace-generation mechanism is `quint run ... --mbt --n-traces=... --out-itf=...`, with `mbt::actionTaken` and `mbt::nondetPicks` supporting action replay. These are simulator traces, not proofs or automatic implementation verification.
- The community page states: “We maintain only the official Rust library, so check each community repository for its status and for the Quint versions it supports.”
- Its TypeScript row is **`@firfi/quint-connect`**, with plain and Effect APIs, linked to **https://github.com/dearlordylord/quint-connect-ts**.

**Negative evidence / caveats:**

- The detailed bank walkthrough is Rust and explicitly deprecated for Rust in favor of Quint Connect. The docs suggest implementing equivalent wiring for other languages; they do not claim language-independent automatic conformance proofs.
- The text's conditional transfer of system invariants assumes components implement the spec; MBT samples do not prove that premise universally.
- No ready-to-use general TypeScript production-log validator was established here. Do not relabel model-generated replay as production-trace validation.

### 2. Official Quint model-checker documentation: Apalache versus TLC

**Primary:** https://quint.sh/docs/model-checkers

**Observed positive evidence:**

- Quint supports two model-checker backends: TLC and Apalache.
- TLC is selected with `--backend=tlc`, enumerates states, checks arbitrary execution length within a manageable finite state space, and supports invariants and temporal properties.
- Apalache is automatically invoked by `quint verify`, translates model/property constraints to SMT, and uses Z3.
- The page gives the example `x=0; x'=x+1; inv = x != 2`: a one-step check misses the two-step violation. It states ordinary Apalache checking is bounded with `--max-steps`, default 10.
- Apalache can handle some large/numeric state spaces that explicit enumeration cannot feasibly cover; complex encodings can be slow. Temporal-property support is described as partial.

**Negative evidence / caveats:**

- The opening generic statement about model-checker “OK” is qualified by the later Apalache bound. Never quote that opening as an unconditional all-length guarantee for default `quint verify`.
- This is checking a behavioral model, not executing or statically analyzing a TS program. A TypeScript-like modeling syntax or TypeScript implementation of a simulator is not a TS verifier.
- TLC's unbounded path length for a completed finite-state exploration is not a parameterized theorem about arbitrarily many actors.

### 3. Official checking-properties documentation: inductive invariants and reachability

**Primary:** https://quint.sh/docs/checking-properties

**Observed positive evidence:**

- Distinguishes safety (“something bad never happens”) from liveness (“something good eventually happens”), including fairness considerations for temporal properties.
- Simulator observations count traces reaching a state predicate. The docs explicitly warn that this is **not** the same as a liveness property.
- `quint verify file.qnt --inductive-invariant ind_inv` checks a supplied strengthened invariant. Adding an ordinary invariant checks implication as well.
- The implementation is explained as 2–3 Apalache calls: base case (0 steps), preservation from an arbitrary state satisfying the invariant (1 step), and optional implication (0 steps). These are induction obligations, not merely short searches from the ordinary initial state.
- Variables must be constrained with values or membership domains (the “TypeOK” requirement). Finding an inductive strengthening is expert, iterative work. Simulation does not support these induction checks.

**Negative evidence / caveats:**

- A successful induction argument concerns all reachable **model** states under those domains/assumptions. It does not prove adapter correctness, TS execution, browser behavior, or fairness/liveness by itself.
- The page is marked under construction. Keyword syntax has changed (`invariant`/`observation` added in v0.34.0), so pipeline evidence must pin tool versions and not blindly combine snippets from different revisions.

### 4. Official Quint Connect launch/use-case report: Rust evidence and reviewed glue

**Primary:** https://quint.sh/posts/quint_connect

**Publication:** 2025-12-23, Gabriela Moreira and Erick Pintor. Retrieved 2026-12-29; live article may have evolved since original publication.

**Observed positive evidence:**

- Describes Quint Connect explicitly as a **Rust** library connecting specification traces to implementation state/action mappings.
- Separates model design checking from model-based implementation testing.
- Argues for agents to generate reviewed glue code, then deterministic CI tests without AI judgment in the acceptance path.
- Names **Malachite** (Fast Tendermint change experiment) and **Emerald** (Quint-backed testing effort). The authors report finding a known Emerald issue in less than one person-week, and later reproducing/finding crash-related behavior through explicit Quint scenarios.
- The article acknowledges historical MBT maintenance failures and the cost of overly detailed models that duplicate implementation code.

**Negative evidence / caveats:**

- These are authors' reports about Rust projects; this survey did not rerun their tests or independently audit the underlying changes.
- The DynamoDB outage passage is motivation and reports an AI/model comparison story. It is **not** evidence that DynamoDB used Quint Connect, a TS integration, or a deterministic proof of code/model correspondence.
- Trace validation is called future work in this article. Do not present it as a completed universal product feature.
- Authors' claims about LLM labor savings are experience reports, not a controlled performance evaluation.

### 5. `dearlordylord/quint-connect-ts` / npm `@firfi/quint-connect`: concrete TS bridge

**Primary:** https://github.com/dearlordylord/quint-connect-ts

**Inspected revision:** `0023169daa8dc240a8aeff764bb0c7ecdfde9ade`, 2026-12-25 18:51:20Z. Repository `package.json` version **4.1.0**.

**Publication cross-check:** https://registry.npmjs.org/@firfi%2Fquint-connect returned latest **4.1.0**, published **2026-12-25T19:03:28.498Z**, with repository URL pointing to the same GitHub project. No package downloaded or installed.

**Inspected artifacts (use the revision above rather than floating `master` for future audits):**

- https://github.com/dearlordylord/quint-connect-ts/blob/0023169daa8dc240a8aeff764bb0c7ecdfde9ade/package.json
- https://github.com/dearlordylord/quint-connect-ts/blob/0023169daa8dc240a8aeff764bb0c7ecdfde9ade/examples/counter/counter.test.ts
- https://github.com/dearlordylord/quint-connect-ts/blob/0023169daa8dc240a8aeff764bb0c7ecdfde9ade/src/runner/runner.ts
- https://github.com/dearlordylord/quint-connect-ts/blob/0023169daa8dc240a8aeff764bb0c7ecdfde9ade/src/runner/state-check.ts
- https://github.com/dearlordylord/quint-connect-ts/blob/0023169daa8dc240a8aeff764bb0c7ecdfde9ade/test/runner-state-check.test.ts
- https://github.com/dearlordylord/quint-connect-ts/blob/0023169daa8dc240a8aeff764bb0c7ecdfde9ade/test/integration.test.ts
- https://github.com/dearlordylord/quint-connect-ts/blob/0023169daa8dc240a8aeff764bb0c7ecdfde9ade/BUG_REPORT.md

**Observed positive evidence:**

- Package metadata establishes a real ESM library, Node >=22.19.0, plain API, Effect API, Vitest adapters, schemas, and CLI trace generation. Its dev tooling pins Quint 0.35.1; Effect 4 support is on the current release line, with Effect 3 users directed to v2.
- README: `run`/`quintRun` generates traces with `quint run --mbt`, or a named `quint test`, and replays them through user handlers. Includes reproducible seeds, sample/step budgets, bigint/Set/Map ITF conversion, action-pick schema typing, and optional state comparison.
- Source `runner.ts` creates a fresh driver for each trace, iterates steps, decodes action/picks, dispatches handlers, and invokes `checkReplayState` when supplied. Empty initial action metadata can be skipped; later anonymous actions error. These details affect coverage and should be audited for the selected backend.
- Source `state-check.ts` requires `getState` when a state check is provided; deserializes spec state, reads implementation state, and raises mismatch on a comparator failure.
- Authored tests include actual Quint CLI integration cases, unknown-action failure, and deliberate state mismatch (implementation returns count 999); state-check tests also reject missing `getState`. This is substantive implementation evidence, not just a README promise.

**Important limitations / negative evidence:**

- **State comparison is optional.** The README explicitly says omitting `stateCheck` checks only that the driver can execute actions without crashing. The source corroborates that no state oracle is invoked in that mode. A passing run with a no-op handler is not conformance evidence.
- The visible counter example maintains `count` inside the test driver. It demonstrates the wiring, not testing a separate production module. For a real project handlers must invoke the actual implementation rather than reimplementing the model.
- The repository does not establish named external production TS adopters. npm publication and official community listing are availability/discovery evidence, not operational validation.
- README retains a known issue with Quint's **TypeScript simulation backend**: single-body step actions can corrupt `mbt::actionTaken`; disjunctive named actions are described as unaffected. `BUG_REPORT.md` says tested on Quint 0.31.0, whereas current dev metadata pins 0.35.1. This survey did **not** confirm whether upstream has fixed it. Treat it as a maintained warning needing version-specific reproduction, not a proven current upstream defect.
- Rust simulation backend versus TypeScript simulation backend is independent of the language of the implementation being tested. Choosing Rust simulation to generate traces does not turn the SUT into Rust, and official Rust connector adoption does not establish TS wrapper maturity.
- `integration.test.ts` conditionally skips compiled-cache integration when no Rust evaluator is installed; its comment says CI machines without one show these tests as skipped. No live CI run or coverage report was audited here.
- `package.json` directly depends on Effect despite optional peer metadata and a plain public API. “Plain API” should not be read as proof of zero transitive Effect dependency.
- `fast-check` appears as a dev dependency, but this alone does not establish a fast-check model-integration feature. That would require separate evidence.

### 6. `midspiral/lemmascript-quint`: second TS runtime replay harness, not this report's formal-compilation topic

**Primary:** https://github.com/midspiral/lemmascript-quint

**Inspected revision:** `10f71ad212ac68b49e0d0bccd5e3cc1e27d9900d`, 2026-12-29 11:01:06Z; commit message **0.2.1**.

**Inspected runtime artifact:** https://github.com/midspiral/lemmascript-quint/blob/10f71ad212ac68b49e0d0bccd5e3cc1e27d9900d/src/connect.ts

**Inspected CI configuration:** https://github.com/midspiral/lemmascript-quint/blob/10f71ad212ac68b49e0d0bccd5e3cc1e27d9900d/.github/workflows/ci.yml

**Observed positive evidence:**

- `lemmascript-quint/connect` exports `runQuintMBT`. `connect.ts` invokes `quint run --mbt`, reads ITF, and replays steps against a fresh driver for each trace. Driver methods can return Promises; state is read after each awaited action.
- Default decoding preserves exact `bigint` integers and distinct Set, Map, and ordered array/tuple representations. Canonical comparison sorts object keys and unordered collections while preserving ordered arrays.
- Every replayed state is compared using canonicalized spec/implementation projections; unlike the optional `@firfi` state oracle, this API requires `getState` and `extractSpecState`.
- Optional `requiredActions` rejects a sample suite if named actions were not observed at least once. A useful minimal coverage guard, not transition-pair or schedule completeness.
- README names Quintet, Folio, Baton, and Runoff as case studies. CI configuration has a corresponding four-app matrix that invokes each project's `npm run test:mbt`; it pins Quint **0.32.0**. This is inspectable configured integration, not an assertion that CI was green at retrieval time.

**Limitations / negative evidence:**

- This is still simulator-generated finite traces. Sequentially awaiting driver steps does not automatically explore all JS microtask/timer/network interleavings. The model and driver must expose the relevant scheduling decisions.
- `requiredActions` is optional in the source even though the README emphasizes required action coverage. Require it in the architecture rather than assuming it always runs.
- The number-decoding mode explicitly converts with `Number`, and alternate map/set modes can lose distinctions; defaults are safer for model integers. Review decoder/projection configuration, not just library name.
- This harness is an independent implementation of trace replay, not demonstrated here as a wrapper around `@firfi/quint-connect`.
- No broad production-operations or independent customer adoption was established. Same-author live case studies are useful positive evidence but weak ecosystem-maturity evidence.
- Contract emission, Hoare/Dafny proofs, formal compilation correctness, and contract mutation tooling are intentionally **not assessed** here. Their presence does not change the sampled nature of the async runtime MBT lane. Related source/model distinctions are discussed in [verified-source and prover-model routes](verified-codegen.md).

### 7. Folio: named deployed TS case study checking actual application modules

**Primary:** https://github.com/midspiral/folio-lemmascript

**Inspected revision:** `22d355dccbdbf3c4301ab747fbb3fdb4007399da`, 2026-12-25 23:43:39Z.

**Read-only availability observation:** https://folio.lemmascript.app/, title **“Folio — A little more together”**. The reachable landing page presented a shared/offline checklist. This was not a functional smoke test or an inspection of the deployed backend; no records were created.

**Inspected application replay artifacts:**

- https://github.com/midspiral/folio-lemmascript/blob/22d355dccbdbf3c4301ab747fbb3fdb4007399da/test/mbt-sync.ts
- https://github.com/midspiral/folio-lemmascript/blob/22d355dccbdbf3c4301ab747fbb3fdb4007399da/test/mbt.ts
- https://github.com/midspiral/folio-lemmascript/blob/22d355dccbdbf3c4301ab747fbb3fdb4007399da/package.json

**Observed positive evidence:**

- README describes a deployed React/TypeScript offline checklist with IndexedDB, a service worker, and a Cloudflare Worker/SQLite Durable Object backend. It says the app, worker, and replay harness share `src/core.ts`.
- `test/mbt.ts` imports actual `merge`, `applyLocal`, and `applyRemote` implementation functions; it models two replicas, messages, offline edits, duplicate delivery, crash/recovery, and merge behavior. Much environment/world orchestration is in the driver, so this is not a full deployed-system test.
- More importantly, `test/mbt-sync.ts` imports **`Sync` from `../src/sync`**, real storage from `../src/storage`, and core/wire helpers. It constructs the real `Sync` class through injectable dependency seams rather than duplicating its state machine.
- Its configured replay uses `specs/folio-sync.qnt`, 60 traces, maxSteps 25, seed `0xf0110`, `SyncSafety`, and required actions for local edits/removal, remote edits/server push, offline/online, access rotation, and staged imports. It compares implementation/storage/state after each action. Sixty full 26-state traces would be 1,560 compared states; that arithmetic is **not** a measurement rerun by this survey.
- `package.json` wires `test:mbt` to both replay scripts and keeps ordinary build/integration tests, Quint model checks, and other verification lanes in `verify:all`. This concretely exemplifies a many-checker architecture rather than “one proof replaces tests.”

**Boundaries / negative evidence:**

- `mbt-sync.ts` imports **`fake-indexeddb/auto`** and substitutes fetch, socket, online status, timer, and in-memory server behavior. It exercises actual application logic with simulated surroundings, **not** real browser IndexedDB durability, the public network, or deployed Cloudflare backend.
- The driver waits for selected settled states. This can be a useful abstraction but may hide intermediate concurrency behavior unless explicit model actions expose it. Timers are overridden, so real timing coverage is not established.
- The README itself limits formal results to the pure core and a **bounded protocol abstraction**, and explicitly excludes proof of browser behavior, transport reliability, storage durability, and capability security.
- This is a named deployed demonstration/case study by the tool author. No production customer count, operational SLA, independent deployment audit, or binding of the live bundle to the inspected commit was established.
- No live record-creating integration check was run. No compilation/proof results were rerun or assessed.

## Practical fit for a many-verifier agent-development architecture

### Recommended separation of responsibilities

1. **Human-reviewed goals/specification first.** Review requirements as actor/state/transition definitions, explicit safety invariants, progress/fairness assumptions, environmental fault assumptions, and useful reachability scenarios. Keep the model intentionally more abstract than the implementation. Do not let the same implementation-generating agent silently weaken invariants, remove actions, or shrink domains to obtain a pass.
2. **Independent design-checking lane.** Run simulator exploration for cheap feedback; run Apalache at recorded bounds; run TLC on a deliberately finite representative configuration where tractable. For critical safety arguments, separately review supplied inductive invariants and their obligations. Label results by category instead of one undifferentiated “verified.”
3. **Actual-code conformance lane.** Have agents generate the TS driver, but independently review action mappings, state projections, decoder choices, and dependencies. Force `stateCheck`/state access in `@firfi`; configure action-coverage guards; make unknown/missing actions fail. Ensure handlers call actual production modules. Folio's injectable `SyncDeps` is a concrete pattern for making runtime code testable without global monkey-patching.
4. **Coverage and oracle validation lane.** Check that each approved requirement has an invariant, scenario, or observable acceptance condition. Add deliberately broken implementation/adapter negative controls so a trivial/no-op oracle is rejected. Require nonzero traces and meaningful actions, preserve failing traces and seeds, and test edge cases around initial states and backend metadata. A suite can replay many traces while checking almost nothing if its projection is weak.
5. **Keep complementary tests/checkers.** Typechecking/lint, unit and property tests, browser/storage/platform integration, protocol/network fault tests, and security/permission checks remain separate. A runtime harness simulating network/storage cannot certify those substitutes match production. Additional approved code-level checkers may join this architecture; this survey makes no claim that TScert or any one checker replaces tests.
6. **CI evidence is immutable and scoped.** Record approved requirements/model revision, implementation revision, driver/projection revision, exact tool/backend versions, domains, sample/step limits, seeds, action coverage, skip counts, and counterexamples. Gate changes to goals/specs separately from generated implementation. Deterministic checks, not an agent's “looks correct,” decide acceptance once the artifacts are approved.
7. **Production histories are a later, explicit lane.** Instrument relevant transitions/state with attention to ordering, privacy, missing events, and abstraction. Treat log/model validation as additional observed-history evidence, not a universal proof. The inspected official docs do not establish a general ready-made TypeScript trace-validation solution.

### Bounded recommendation

- **Adopt/pilot now:** Quint as the reviewed behavioral-spec lane and bounded/exhaustive model-checking lane; TS replay as an additional CI checker for a small, important stateful subsystem with a stable state projection.
- **For a generic TS project:** `@firfi/quint-connect` has the clearer general-purpose package surface and current npm publication; require its state oracle, pin versions, and test backend compatibility explicitly.
- **For async/runtime examples:** `lemmascript-quint/connect` plus Folio offers inspectable implementation-checking patterns, exact integer/collection handling, and minimal action-coverage gates. Its surrounding compilation system is not required evidence that sampled runtime conformance is a proof.
- **Do not claim today:** full automatic requirements-to-TS proof; universal TS refinement; large-scale TS production maturity inferred from Rust; liveness inferred from sampled observations; actual production trace validation inferred from simulator replay; or that tests/platform integration can be removed.

## Not verified / intentionally excluded

- No installed package or repository code was executed. All reported checks/step counts are source/configuration evidence or explicitly attributed author claims, not newly generated verification results.
- No live GitHub Actions run, measured test coverage, or release-to-deployment identity was audited.
- No current upstream reproduction/fix status of the connector's TypeScript-backend metadata warning was established.
- No commercial/large-scale named TypeScript operational adopter was verified. Folio is positively established as a reachable deployed case study with actual-code replay wiring, not as proof of customer-scale maturity.
- Other LemmaScript case studies were identified through first-party README/CI, not independently audited. Only Folio's actual-code adapter was followed in depth.
- XState and fast-check were not separately assessed; fast-check's presence in package devDependencies is not treated as integration evidence.
- Other assurance layers are kept separate: [spec- and proof-driven agents](spec-driven-agents.md), [direct TypeScript/JavaScript verifiers](typescript-verifiers.md), [verified-source and prover-model routes](verified-codegen.md), and the [TScert source-quality review](tscert/README.md). None of those evidence classes turns sampled runtime MBT into a universal implementation proof.
