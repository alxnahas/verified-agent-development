# Direct formal/safety verification of existing TypeScript and JavaScript

**As of / source inspection date:** 2026-12-29. Original public-source research notes, not upstream project code.
**Scope:** TScert positioning, historical esverify, and two additional direct-input projects: VerifyScript and formver-ts.
**Method:** read-only primary project documentation, repositories, public GitHub release/commit metadata, and one concrete upstream CI integration. No installation, builds, proof rebuilds, replay, or package execution. Observed public CI is distinguished from independently reproduced checks.

## Bounded outcome

**Direct verifiers do exist. Their proof targets and trust boundaries differ sharply.** TScert is substantial, actively developed research software for type/effect safety of an admitted strict-TypeScript fragment; it is not a general business-requirements verifier. esverify is a historical JavaScript contract verifier whose own documentation still calls it an alpha research prototype and lists TypeScript input as future work. VerifyScript is a very recent, actively released direct JS/TS contract verifier with unusually concrete scope/trust documentation and real same-author upstream CI integration. formver-ts is an explicitly non-production MVP demonstrating whole-term dependent-type checking for a narrow, pure, safe-integer TypeScript fragment.

**Concrete adoption evidence is not uniformly absent, but independent production deployment is not established in this bounded survey.** There is a meaningful distinction between (a) a published/adapted benchmark, (b) a tool author's own library using it in upstream CI, and (c) independent production adoption. VerifyScript supplies evidence for (b), not merely benchmark examples. TScert's Pretext result remains (a) plus a draft adoption proposal, according to the [TScert source-quality review](tscert/README.md). No surveyed evidence establishes (c). That is not a claim that no such deployment or other tool exists.

### Comparison at a glance

| Project | Proof target | Maturity/activity as inspected | Concrete adoption classification |
|---|---|---|---|
| **TScert** | Type/effect safety in a formal operational calculus, conditional on accepted entry/heap/environment contracts | Substantial young research tool; source-quality review inspected main `769d06c`; latest observed release **v2.2.0, 2026-12-25**; inspected main commit 2026-12-29 | Pinned self-census and adapted Pretext benchmark; draft upstream PR, not established independent deployment |
| **esverify** | Preconditions/postconditions/assertions/invariants of a restricted JavaScript model, using Z3 | Explicit **alpha research prototype, not ready for production**; latest GitHub release **v0.26.6, 2021-06-14**; latest default-branch commit 2023-05-01 (dependency update) | Examples/tests demonstrated; TypeScript input explicitly TODO; no concrete production TS adoption established |
| **VerifyScript** | Stated normal-return contracts plus built-in safety checks over permitted inputs in its JS/TS model; loop/recursion progress where supported | Actively released but very early: repository created **2026-12-19**, latest inspected release **v0.0.22, 2026-12-29**; inspected main `d5186a7`, 2026-12-29 | 20 project studies reported; large popular-library results mostly study forks. Actual VerifyScript CI verified in same-author TypeScript library axios-eventsource |
| **formver-ts** | Entire extracted function term checked against dependent type induced by specs; safe arithmetic/indexing and decreases/invariants | Explicit **MVP demonstration, not a production system**; latest commit **2026-10-10**, `a76c4eb`; 26 commits; no GitHub releases | Repository's own pass/fail/runtime examples; no external production TS deployment established |

## 1. TScert: reuse of the source-quality review, not a new audit

**Evidence reused:** [TScert source-quality review](tscert/README.md), its [translation and TCB analysis](tscert/translation-tcb.md), and previously inspected public release/repository/commit metadata. These findings were not independently re-audited or rebuilt for this comparison. Primary source mapping: [S1].

### Target and supported subset

The source-quality review found real operational safety definitions and subordinate soundness proofs, not merely empty theorem names. Accepted modeled execution preserves reference validity and the appropriate typed normal result, permitted exception, or safe next step. This is valuable safety evidence for the admitted strict-TypeScript functions and their effect summaries. It is **not a proof of arbitrary application requirements, correct algorithms, total termination, or complete whole-program execution**. Divergence and specified exceptions are allowed; contract inhabitance is not implied.

The accepted source fragment and conservative refusals matter. It supports a meaningful amount of ordinary strict-TypeScript code, including effects and contract-governed calls, but does not cover arbitrary JavaScript. The reviewed runtime premises include plain-data objects rather than arbitrary proxies/accessors, stable prototype/array/species invariants, and genuine native promises. Generators and `for await` are excluded in the cited fragment; async is abstracted, not a scheduler/event-loop model. Do not infer full language coverage from a high coverage percentage on a selected corpus.

### Trust boundary

The Lean safety theorem is about the lowered calculus. **No theorem proves source lowering preserves TypeScript meaning.** Parsing/rewrites/lowering, interpretation of declared types, host/library contracts, runtime linking, initialization, and native implementations remain material premises. The review found positive semantic care in sampled rewrites/contracts, but also a concrete mismatch: documentation says missing trust fields are refused, whereas the declarative loader supplies defaults for several fields before validation. This is a documentation/admission-policy assurance gap, not a demonstrated unsound accepted program.

The source-quality review reports an axiom guard and actual proof-chain evidence, plus observed successful public proof/test CI for the inspected commit. It did not independently rebuild the proofs. The current unified proved verifier must not be dismissed using the old v1 experimental-mode caveat; the source-quality review explicitly corrects that version confusion.

### Activity and adoption

Previously inspected public metadata: latest release v2.2.0 published 2026-12-25T17:04:37Z; reviewed main `769d06cdbd891dc3111c296262e1f9a3a8c133d5`, commit time 2026-12-29T10:48:48Z; repository created 2026-10-16. These support **active research development**, not production maturity by themselves.

Positive empirical evidence: published census reports **1,178 verified functions / 19 trusted extern functions** and 26,583 verified statements / 215 trusted extern statements. Negative qualification: its workflow pins an earlier corpus, so 100% of verifiable functions is not proof that every current HEAD edit is freshly verified.

The source-quality review establishes that Pretext is an **adapted corpus**, with a large author-reported integration diff, and that upstream PR #538 was open, draft, unmerged, with no review or ordinary comments at inspection. Real-browser gating was unfinished. This is not unchanged-upstream verification or independent deployment. Public artifacts retained from that review, not newly re-audited: [Pretext PR #538](https://github.com/chenglou/pretext/pull/538), [observed proof CI run](https://github.com/cristianoc/TScert/actions/runs/52504406535), and [pinned census](https://cristianoc.github.io/TScert/census/769d06cdb/).

**Position:** a serious safety-checker layer in a many-verifier architecture, not a replacement for requirements specifications or tests.

## 2. esverify: direct JavaScript contracts, historical prototype

Primary source: [S2]. The project site, https://esverify.org/ , duplicates the relevant README claims. Its explicit status is: **“Alpha: This is still a research prototype and not yet ready for production use.”**

### Target and supported subset

`requires`, `ensures`, inline assertions, and loop/class invariants are pseudo-calls in JavaScript. Verification conditions go to Z3. The documented model supports booleans, strings, integer/real arithmetic, mutable local variables, branching/returns, while loops with manually supplied invariants, recursion, closures/higher-order functions, purity checks, simple immutable classes without inheritance, immutable string-keyed objects, and immutable nonsparse arrays. Failed checks can produce counterexamples, and the project can run those as JavaScript to distinguish actual errors from model false negatives; I did not run this feature.

Explicit TODOs include **termination checking, mutable objects/arrays/classes, imports/exports, inheritance, ghost state, and TypeScript as an input language**. Its implementation being approximately 99% TypeScript is not TypeScript input support or TypeScript user adoption.

### Trust boundary

The inspected documentation bases results on a JavaScript-inspired restricted encoding, the frontend/verification-condition generator, Z3, and a restricted preamble for globals such as Math. Integer/real arithmetic support should not be silently promoted into complete IEEE-754 JavaScript-number fidelity. The README's “simple proof checking using Curry–Howard correspondence” feature is not evidence that every Z3 answer is independently certificate-checked. I did not establish end-to-end source-equivalence or independent proof-artifact checking from these selected sources.

### Activity and deployment evidence

Public GitHub metadata retrieved 2026-12-29:
- Latest listed release: **v0.26.6**, 2021-06-14T00:03:26Z.
- Latest default-branch commit: `183b077e0ecbf1904eb3b62a62ff73cf40b004c7`, 2023-05-01T22:43:20Z, a minimatch dependency update.
- Repository `pushed_at`: 2024-06-16; not archived. This is not the same fact as a new default-branch feature commit. `updated_at` in 2026 is not evidence of current code maintenance.

Examples/tests/editor integrations are concrete research-tool artifacts, but I found no concrete production TypeScript adoption in this source set. The stronger reason not to advertise it as a current TS verifier is the project's own explicit TypeScript-input TODO. **Classification: historical/dormant research prototype, not established current production tooling.**

## 3. VerifyScript: active early-stage direct contract verifier

Primary sources: [S3–S5]. Repository landing page was also read to establish the ordinary-JS/TS input path and release identity; its documentation, rather than its marketing comparison table, supplies the assurance assessment.

### Target and supported subset

The direct path checks existing `.js` and `.ts` with JSDoc `@requires` and `@ensures`, using TypeScript's strict frontend, symbolic reasoning, and Z3. It does not require moving application implementation to another proof language. Its separate `.vts` syntax/emitter is not necessary for this direct-input path and is not the basis of this recommendation.

A passing result means **every permitted input satisfies the stated normal-return guarantees and built-in checks in the model**. Built-ins include array bounds, division by zero, and safe-integer arithmetic. Preconditions/types restrict the quantified inputs. Checked callees supply contracts after their implementations are verified unless explicitly trusted. Loops use invariants/measures; recursion uses smaller nonnegative measures. Unsupported syntax, contradictory preconditions, or inconclusive solver results fail according to the docs.

Documented support includes named functions/top-level arrows, branches/local assignment, async functions, recursion, some loops, UTF-16 strings, records, arrays, restricted Map/Set use, and class methods. `number` models floating-point values including NaN/infinity/signed zeros, with narrower `int`/`bigint` options. Support is partial and combinations matter; there is no general borrow checker, and shared mutation/async/library support remains bounded.

Normal-return postconditions do **not** specify which throws occur or exception-state guarantees. Async postconditions describe fulfillment; cancellation, promise settlement/liveness, resource limits, and stack/time/memory exhaustion are outside the guarantee. A function with no postcondition can establish only built-in checks, not intended behavior.

### Trust boundary and independent checking

[S3] explicitly lists frontend/symbolic translation, external/library contracts, Z3 integration, callers, runtime, and, in emitted-code paths, the emitter as trusted. External package, built-in pack, and project `.d.ts` contracts are **trusted by default**, and may assume purity/normal return/noninterference. Contradictory external contracts can make a false contract pass. `--assumptions`, `--evidence`, and `--approved-contracts` expose/control this, but normal output/ordinary JSON do not list all external assumptions.

Checked certificates independently validate **some integer-arithmetic contradictions**, including products/division; they do not remove the overall source translation or general solver trust. Do not market this as a universally independently kernel-checked verifier.

The assumptions page is materially specific about hazards: unchanged built-ins/prototypes/methods, dense stable arrays, class-field/type integrity, aliasing/hidden writes, initialization, getters/proxies, and unchecked callers. Certain indirect/computed writes are assumed absent rather than exhaustively detected. Comment-only contracts add no runtime enforcement; unchecked boundaries still need validation (an optional checked-exports path exists). These are concrete limits on what a green result means, not minor footnotes.

### Maintenance

Public metadata inspected on 2026-12-29: repository created **2026-12-19T23:58:24Z**; inspected default-branch head **`d5186a76b5d3faec7a9d0a0d639660268798160a`**, 2026-12-29T20:41:58Z; latest listed release **v0.0.22**, 2026-12-29T20:03:25Z. This is an actively released tool but only about ten days old by repository creation date. Rapid commit/issue volume is not independent assurance or long production history. No independent soundness audit or clean reproduction was performed here.

### Production/adoption: preserve both positive and negative evidence

[S4] reports **20 studies / 1,818 verified functions and methods**. It explicitly distinguishes **“Upstream CI”** from **“Study branch”**, and says counts include extra study contracts at pinned revisions. date-fns, es-toolkit, Hono, PixiJS, and Recharts total 626 verified / 5,500 inventoried functions in the report; these are study branches. Three.js is 908 / 3,909 methods/functions in a separate study. These are useful direct source-contract evaluations but not evidence that these independent upstream projects adopted the verifier in production.

Positive integration evidence beyond studies: **axios-eventsource**, an existing released TypeScript SSE library, has a live upstream `.github/workflows/verify.yml` [S5]. It runs on PRs and pushes to main, invokes `bhouston/verifyscript` pinned at action commit `05f9ede574574eb147c129eac167192d677b820d`, specifies **version 0.0.21**, and checks `--project packages/axios-eventsource`. Public workflow UI showed successful main run [**52564390983**](https://github.com/bhouston/axios-eventsource/actions/runs/52564390983) for commit **56ec27e**, with multiple successful prior PR/main runs. The case study reports **7 / 30** functions verified. I verified the workflow contents and public success status, not the internals of every proof or all source annotations.

Critical independence qualification: the library's README identifies **Ben Houston**, and both this repository and the verifier are under **bhouston**. All “Upstream CI” links in the inspected index point to bhouston-owned repositories, including the verifier itself. This is **real same-author upstream CI integration**, not merely a fork, but is not an independent third-party deployment. A published library and an npm release do not establish operational production use by independent customers, complete library coverage, or validation of the entire SSE stack. No such independent operations evidence was established here.

**Position:** a relevant candidate contract checker for an evaluated pilot, with strict approved-assumption policy and independent tests; not yet a basis for a general production-grade assurance claim.

## 4. formver-ts: a small certifying direct TypeScript MVP

Primary source: [S6]. Its README expressly calls it **“an MVP demonstration, not a production system.”**

### Target and supported subset

The tool parses annotated `.ts`/`.mts` functions itself, elaborates the **entire function** into a dependent-type term, uses Z3 to search for Farkas certificates, and accepts “certified” only after its custom dependent-type kernel checks the term against the type induced by the JSDoc specification. Obligations include return contracts, call preconditions, array bounds/slices, safe-integer ranges, loop invariants, and decreasing measures. It is therefore more than trusting a solver's `unsat` answer.

Its fragment is deliberately narrow: `number` means **safe integer, not general floating point**; readonly vectors/arrays, limited generics and tagged unions; branches; restricted local loop-carried assignment; verified direct/relative-import calls; loops/recursion with measures. Contracts are quantifier-free linear-integer-style expressions, not arbitrary quantified properties. No closures/arrows/classes, arbitrary effects, mutable arrays/parameters, async/await, throw/try, `any`, casts/non-null assertions, recursive types, or arbitrary unverified calls. `.tsx` is not processed. The README documents narrower actual limits than its initial specification, including two-variant numeric unions, nested-loop limitations and several opaque-call/generic cases.

### Trust boundary

Z3 is treated as untrusted search: valid-but-uncertifiable obligations are “smt-only”, not kernel-certified. However, **the small checker is a custom trusted kernel**, not an independently proved source-to-JavaScript system. Its primitive lemmas/rules are trusted by fiat. “Zero axioms used” does not remove these primitives.

The README first describes only `src/kernel/` as trusted, then correctly explains the practical trusted base is wider: source parsing/extraction/elaboration must be faithful, and prelude operations must match JavaScript. A Bun normalization cross-check and differential execution on **200 seeded inputs per example** help test the bridge; they do not prove it. This honest caveat is essential when comparing it with TScert or general SMT tooling.

CLI defaults strict; plugin defaults **lenient**, injecting runtime checks for uncertified obligations. “Build succeeded” in lenient mode is not equivalent to “all functions certified.” Exported preconditions and guards remain even in production because unknown callers are not proved. Safe-integer array guards may be O(n). Strict certification and runtime-check fallback must be separate evidence states.

### Maintenance and adoption

Created 2026-10-09; latest default-branch commit `a76c4eb811d492ae2c7e37a9e2f55607047f097d`, **2026-10-10T08:02:48Z**. Repository page reports 26 commits and no releases; public release API returned an empty list. I found repository-owned examples/tests, not a concrete independent deployment or production TypeScript adopter in the inspected source. This is **an experimental certifying-kernel demonstration**, not evidence of a mature maintained production checker.

## Implications for an intent-approved, many-verifier architecture

1. **Human-reviewed requirements/specifications stay the primary touchpoint.** Have agents implement code and propose evidence, but separate approval of requirements, entry assumptions, trusted contracts, and exception/termination expectations from generated implementation. No verifier proves that a weak or mistaken approved spec expresses the real need.
2. **Use different verifiers for different goals.** TScert can add safety/effect evidence; direct contract checkers can address approved functional properties in supported subsets; ordinary typechecking and independent unit/property/integration/end-to-end tests still run the shipped artifact and exercise host/linking/translation boundaries. A safety theorem is not a substitute for a functional contract, and a functional contract is not a proof of deployment behavior.
3. **Make evidence explicit and fail closed.** Track unsupported/refused code, unverified functions, runtime-check fallbacks, solver-unknown/timeouts, trusted externs, package contracts, corpus revisions, and generated-to-source correspondence separately. A green subset result must not turn an unchecked region into an implicit proof. Pin verifier versions and corpus/source hashes; keep assumptions human-approved. For VerifyScript, the external-contract default particularly calls for an approved-contract allowlist and evidence/assumption export. For formver-ts, require strict certification rather than relying on default plugin leniency.
4. **Independence is an assurance property.** Prefer an independent checker/rebuild and independently selected expected results, not just multiple agents agreeing. TScert's theorem checking and formver-ts's certificate kernel constrain different failure modes, but neither automatically fixes a mistranslation or wrong requirement. The current evidence supports evaluating a portfolio, not announcing that any one tool replaces testing.

## Six primary source entries (bounded citation set)

Material originally inspected **2026-12-29**. Pinned links identify the snapshot corresponding to the main/master content inspected on that date. Release and commit dates are public metadata observations. TScert findings are inherited from the [source-quality review](tscert/README.md), not a new audit.

- **[S1] TScert repository at reviewed snapshot**: https://github.com/cristianoc/TScert/tree/769d06cdbd891dc3111c296262e1f9a3a8c133d5 . Evidence obtained from the source-quality review, not re-reviewed: operational safety proofs, source-to-model trust gap, pinned self-census, adapted/unmerged Pretext result. Review date 2026-12-29. Previously inspected public release metadata establishes v2.2.0/2026-12-25.
- **[S2] esverify repository README and repository metadata**: https://github.com/levjj/esverify/tree/183b077e0ecbf1904eb3b62a62ff73cf40b004c7 . Explicit research-alpha status; supported immutable/higher-order JS fragment; termination/modules/mutation/TypeScript TODOs; latest release and commit dates. Read live master; project site duplicates the README.
- **[S3] VerifyScript: How verification works**: https://github.com/bhouston/verifyscript/blob/d5186a76b5d3faec7a9d0a0d639660268798160a/packages/docs/docs/verification.md . Normal-return guarantee, built-in checks, TypeScript/Z3 architecture, partial integer certificate checking, external contracts trusted by default, exact runtime/mutation/class/initialization assumptions. Live repository landing page supplies direct `.js`/`.ts` JSDoc path and current release identity.
- **[S4] VerifyScript case studies**: https://verifyscript.org/docs/case-studies/ . Explicit upstream-CI vs study-fork labels, 20/1,818 figures, pinned 0.0.21 study revision, expanded-contract counts, owner links. Values are publisher-reported unless independently corroborated as noted.
- **[S5] axios-eventsource actual verification workflow**: https://github.com/bhouston/axios-eventsource/blob/56ec27ea678219f399ddddf1bf239a2fbb82ad2b/.github/workflows/verify.yml . Exact PR/main invocation of VerifyScript 0.0.21 on the TypeScript library; public Actions UI corroborates successful run 52564390983. Same-author ownership and TypeScript/library identity checked on the repository landing page.
- **[S6] formver-ts repository README**: https://github.com/n3m6/formver-ts/tree/a76c4eb811d492ae2c7e37a9e2f55607047f097d . Explicit MVP status, narrow supported fragment, full-term kernel certification, trusted source correspondence and primitive rules, strict/lenient difference, examples, no releases.

### Metadata provenance

Release dates, latest default-branch commit dates, repository creation dates, and archive status are from public GitHub repository/commit/release metadata inspected on 2026-12-29. Project documentation and the axios-eventsource workflow supplied the behavioral and CI observations described above. Public CI success was observed, not independently reproduced.

## Not verified / limits

- No installation, code execution, proof replay, full soundness audit, clean proof rebuild, or benchmark reproduction. Public CI status was observed, not independently reproduced.
- No independent operational production deployment established for these four tools. This is a bounded evidence conclusion, not an exhaustive nonexistence claim.
- The TScert findings are inherited from the source-quality review at its recorded snapshot, including its scope/limitations; they are not a fresh audit of whatever main later becomes.
- VerifyScript case-study bug counts and function inventories are publisher claims; the axios workflow and success state were separately corroborated, not every claimed bug or theorem.
- GitHub release listings do not establish npm provenance/security, support commitments, package download counts, or enterprise readiness.
- JaVerT and RefScript were discovery leads, not assessed alternatives in this report. For other assurance layers, see [verified-source and prover-model routes](verified-codegen.md), [behavioral state models](state-models.md), and [spec- and proof-driven agents](spec-driven-agents.md). This bounded comparison is not evidence that the wider ecosystem has no other tools.
