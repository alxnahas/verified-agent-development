# Verified-source → JS/TS and TypeScript → formal-language routes

**As of / source inspection date:** 2026-12-29. Original public-source research notes, not upstream project code. **Method:** read-only inspection of public documentation, repositories, release records, and npm publication metadata. No installation, build, prover run, or execution of downloaded project code. This report assesses documentary/source evidence, not a reproduced verification run.

## Bottom line

1. **Dafny → JavaScript is an established, first-party-supported code-generation route.** It verifies Dafny, not arbitrary existing TypeScript. The manual documents `.dfy` → one `.js` file, Node execution, a required Dafny runtime, and `extern` interoperation. This is a different integration architecture from translating TS into a proof model. No named production deployment specifically using the **JavaScript backend** was established in this bounded survey.
2. **LemmaScript is the exact project `midspiral/LemmaScript`, not a similarly named tool.** Its own README labels it a **Tech Preview**. It takes annotated TypeScript to Dafny or Lean 4 + Velvet 2 models. The original TS is the application implementation; proving the generated formal model is not the same as proving an ECMAScript interpreter/compiler or a translation-correctness theorem.
3. **Current activity is real:** Dafny's latest stable release shown is **4.11.0 (2025-08-25)**, alongside an explicitly prerelease nightly titled **`nightly-2026-12-29-b7863ae`**. LemmaScript's npm latest is **0.6.26, published 2026-12-28 19:40:06.869Z**; the repository has a matching tag and a later main commit on December 29.
4. **LemmaScript does not currently promise full JS numeric or heap semantics.** `number` defaults to mathematical integers/exact reals, mutable aggregates are mostly modeled as values, and alias restrictions partly remain assumptions. Particularly important: `MODEL.md` points to “opt-in numeric models,” but the linked `DESIGN_NUMBERS.md` explicitly says **“Status: research proposal; no JavaScript-number mode is implemented.”** Neither a faithful binary64 mode nor a proved safe-integer mode should be reported as shipped.
5. **A substantiated Lean connection exists, but in the TS → proof direction.** Generated Lean/Velvet methods plus hand-written proof files are checked by Lean. These sources do not establish Lean → JS/TS extraction, a verified WASM compilation path, or a Lean-generated application deployed to JS. Do not reverse the arrows.
6. **A named published application artifact exists:** `eslint-plugin-with-lemmascript` **0.1.1** is in npm. Its source imports the verified core in the real ESLint rule, and its manifest builds with `tsc`, exports `dist/index.js`, and packages TS/Dafny evidence. Its own status is **“A LemmaScript case study”**. Publication and a working example are not evidence of independent production adoption.

## Scope and source discipline

Six primary-source groups are retained below: first-party Dafny documentation; Dafny release records; the LemmaScript repository/docs/tags; LemmaScript's npm publication record; the ESLint case-study repository/source; and that package's npm publication record. Multiple directly linked pages inside a source repository/documentation set are identified so claims remain auditable. All were retrieved on 2026-12-29.

The LemmaScript case-study index was used only to locate the ESLint application and was not taken as independent deployment confirmation. Search summaries and case-study indexes are not independent validation. This is not a recommendation to replace tests. Complementary layers are covered in [direct TypeScript/JavaScript verifiers](typescript-verifiers.md), the [TScert source-quality review](tscert/README.md), [behavioral state models](state-models.md), and [spec- and proof-driven agents](spec-driven-agents.md).

## Route comparison

| Route | Actual artifact chain | What the checker establishes | Key unproved boundary | Maturity / deployment assessment |
|---|---|---|---|---|
| Dafny → JS | Human-specified Dafny + implementation → verifier → Dafny JS compiler → `.js` + runtime → Node / surrounding JS | Dafny program meets its Dafny specifications, subject to selected verification settings and assumptions | Compiler/runtime/engine; foreign-code contracts and wrappers; valid external callers; resource limits | Established first-party backend, active project. Specific production JS-backend customer not established here |
| Annotated TS → Dafny (LemmaScript primary backend) | `.ts` + `//@` contracts → `lsc` → `.dfy.gen` / proof-enriched `.dfy` → Dafny check; original TS is shipped through the normal TS toolchain | Generated prover model satisfies contracts, invariants, termination measures | `lsc` translation, mathematical-vs-JS assumptions, user trust escapes, deployment/build correspondence | Active 0.x Tech Preview; several documented case studies; one npm-published plugin directly checked below |
| Annotated TS → Lean4/Velvet2 (LemmaScript secondary backend) | `.ts` → generated `.types.lean` + `.def.lean`; user `.spec.lean` + `.proof.lean` → `lake build` | Lean checks proofs about the generated formal definitions/Hoare specifications | Same source-model boundary, plus documented weaker obligations than Dafny | Working documented proof route, not parity with Dafny and not evidence of Lean→JS/WASM deployment |

## 1. Dafny JavaScript backend

### Positive evidence

**[S1] First-party manual:** https://dafny.org/latest/DafnyRef/DafnyRef

Relevant anchors: `#sec-compilation`, `#sec-extern-decls`, `#1386-javascript`, `#sec-supported-features-by-target-language`, and `#sec-controlling-compilation`.

Selected exact evidence:

- §13.8.6: **“The Dafny-to-Javascript compiler translates all the given .dfy files into a single .js file, which can then be run using node.”** It gives `dafny build --target:js A.dfy` and `node A.js`.
- The introduction says the verifier is powered by Boogie and Z3; §13.1 describes verification as checking translated verification conditions.
- §13.6's `translate` description says it runs resolution and, unless `--no-verify` is set, verification. It **“intends”** a semantically faithful rendering, while acknowledging target/resource limits.
- §13.8: **“The compiled code originating from dafny can be combined with other source and binary code, but only the dafny-originated code is verified.”**
- The supported-features table marks JavaScript support for unbounded integers, real numbers, function values, iterators, multidimensional arrays, traits, and numerous other Dafny features. This is not a statement that Dafny mathematical values are ordinary JS `number`s.
- §13.9.8's legacy target description states the JS output requires `bignumber.js`. The general compilation section requires a Dafny-specific runtime; `build`/`run` include it by default, while `translate` does not unless `--include-runtime` is requested.

Directly linked integration page, part of this documentation source group:
https://dafny.org/latest/DafnyRef/integration-js/IntegrationJS

It independently confirms one `.js` file, Node execution, and `dafny run --target:js A.dfy`. It emphasizes matching names and types at the mixed-language boundary. Its present text is sparse and contains copy/edit errors (“Java” references inside the JS page), so it is not strong evidence for a polished TS API/packaging experience. It explicitly says **“The dafny tool is not yet able to automatically combine Dafny and Javascript source files.”**

### What this means for TS integration

This is verified-source-first development: implement/specify the kernel in Dafny, generate JS, then connect surrounding JS/TS. It is **not** a claim that a TS source file has been verified. The inspected documentation does not establish generated TypeScript declarations, automatic idiomatic npm packaging, or a turnkey TypeScript binding generator. Those remain unverified, not declared impossible.

Dafny mutable classes/arrays and `reads`/`modifies` specifications should not be conflated with LemmaScript's primarily value-oriented model. Conversely, passing a native JS object/number across the boundary does not automatically confer the Dafny representation or its invariants. The manual says custom runtime types commonly make hand-written wrappers necessary. Any conversion to ordinary JS numbers, sequence/array adapters, external mutation, and foreign callers' preconditions deserve their own evidence.

### FFI and runtime trust boundary

§13.8.2 says foreign constructors/methods/functions may have contracts **“which are then assumed to hold for the existing target-language code.”** Bodies can aid reasoning but are not compiled in the presence of `extern`. Dafny does not sanity-check `extern` naming arguments. Thus a checked Dafny caller does not prove its foreign implementation.

The manual also warns that language/resource limitations can break idealized source expectations; its example is arrays larger than a target's maximum signed 32-bit integer. This survey did not establish a machine-checked end-to-end compiler-correctness theorem for the JS backend. That is an evidentiary limitation, not an assertion that the backend is incorrect.

### Release/activity evidence

**[S2]** https://github.com/dafny-lang/dafny/releases

- **Dafny 4.11.0** carries the **Latest** stable label; tag `v4.11.0`, commit `fcb2042`, timestamp **2025-08-25T19:53:51Z**.
- Current displayed nightly title: **Dafny nightly-2026-12-29-b7863ae**, marked **Pre-release**. The page explicitly warns nightlies may be less stable and have no release notes. Its reusable `nightly` tag also shows an older timestamp, so the old tag timestamp must not be confused with the date in the current nightly title.
- Historical release notes include JS-specific fixes and generated-code size improvements. This supports backend maintenance over time, not a guarantee of defect freedom.
- No production application specifically attributed to generated JS was verified from these documents/releases. Examples are not production evidence. General Dafny deployments in other domains would not establish this backend's deployment.

## 2. LemmaScript → Dafny: source-model and execution relationship

**[S3] Repository, documentation, and tag records:**
https://github.com/midspiral/LemmaScript

Direct evidence pages:
- https://github.com/midspiral/LemmaScript/blob/main/README.md
- https://github.com/midspiral/LemmaScript/blob/main/MODEL.md
- https://github.com/midspiral/LemmaScript/blob/main/DESIGN_NUMBERS.md
- https://github.com/midspiral/LemmaScript/blob/main/SPEC_LEAN.md
- https://github.com/midspiral/LemmaScript/tags

### Current project state

README: **“A verification toolchain for TypeScript”** generating verifiable Dafny or Lean4/Velvet2 code from TS with `//@` annotations. It says **“This is a Tech Preview: the core idea is there, but support, semantics, and ergonomics are still evolving.”**

Observed main HEAD: `e3704ca`, **2026-12-29T01:24:27Z**, commit message adding case studies to CI/docs. Repository showed 1,631 commits and 39 tags; those are activity signals, not quality/adoption measures. Latest tag `v0.6.26`, `3d4ab90`, timestamp **2026-12-28T19:36:18Z**.

**[S4] Primary npm metadata:** https://registry.npmjs.org/lemmascript

Registry metadata records `dist-tags.latest = 0.6.26`; publish timestamp **2026-12-28T19:40:06.869Z**; registry modified **2026-12-28T19:40:07.238Z**; `gitHead = 3d4ab90293ae3fc09d963971f5f2ed6f28b67a3c`, matching the observed latest tag. Registry metadata lists a `tsc -p tools/tsconfig.json` tool build and 44 package files / 1,348,318 unpacked bytes. No package was installed.

### What is proved

`MODEL.md` says a passing Dafny `lsc check` or Lean `lake build` certifies that **the generated prover model** satisfies `requires`, `ensures`, loop invariants, and termination measures. It lists a four-part TCB:

1. backend prover and standard libraries;
2. the `lsc` translator;
3. explicit user trust escapes (`assume`, `extern`, `skip`, `havoc`, type overrides, and backend preamble axioms);
4. assumptions connecting the model to JavaScript execution.

This is positive evidence of an explicit proof story, but **not** a translator-correctness proof or full ECMAScript semantics. `DESIGN_NUMBERS.md` is especially explicit: **“LemmaScript executes the original TypeScript.”** Dafny/Lean compilation behavior is secondary to this route. Shipping TS through `tsc` does not ship the `.dfy`/Lean executable instead.

README describes `.dfy.gen` as regeneratable and `.dfy` as the initial generated code plus proof additions; their diff must be additions-only. Its reusable CI regenerates artifacts, verifies them, and rejects stale committed artifacts. The source list `LemmaScript-files.txt` is user-maintained. This is useful source/evidence synchronization machinery, not a proof that all application files are in scope, that added assumptions are justified, or that the published build corresponds to a specific checked source revision.

The Dafny backend is labeled **primary** and documents bounds, zero-division, termination, and call-precondition checking. Passing only an unannotated or weakly specified model does not prove the intended business requirement.

### Actual semantic limits

The following are affirmative, current limitations in `MODEL.md`, not hypothetical concerns:

- **Numbers:** TS `number` → unbounded `int`, or exact `real` when fractional literals/real division occur. `bigint` → unbounded `int`. JavaScript binary64 rounding, NaN, infinities, negative zero, and precision loss beyond ±(2^53−1) are not thereby modeled. Bitwise operations' signed-32-bit truncation and masked shift counts can diverge. The stated assumption is arithmetic agreement on the application's domain, including intermediates, not merely bounded final outputs.
- **No shipped faithful numeric mode established:** `DESIGN_NUMBERS.md` starts **“Status: research proposal; no JavaScript-number mode is implemented”**, dated August 2026. Its `idealized`, `safe-integer`, and `javascript` settings are a proposed interface. It says the immediate deliverable is research/oracles, **not the config key**, and describes safe-integer proof/boundary obligations that must be designed before shipment. `MODEL.md`'s “opt-in numeric models” pointer must not be treated as implemented capability. The more specific design/status statement is decisive here.
- **Mutation:** arrays, records, Maps and Sets are immutable mathematical values; source in-place updates lower to functional rebinding. Dafny class declarations are the exception, becoming mutable classes with `var` fields on `this`.
- **Aliasing:** an intra-procedural, explicitly **best-effort** pass rejects obvious live-alias mutation. Cross-call mutable aliasing, mutation through container-held aliases, old-binding reads after callee mutation, and mutation of values retained elsewhere remain assumptions. Closure captures are modeled at creation; later mutation of captured variables is not preserved. Mutating/resizing the collection being iterated in `for..of` is unmodeled.
- **Identity/order:** nonprimitive `===`, Map keys and Set membership use structural equality rather than JS reference identity. Map/Set iteration is modeled in arbitrary rather than JS insertion order.
- **Strings:** default Unicode scalars: `"😀".length` is modeled as 1, unlike JS UTF-16 length 2. `javascript-utf16` is documented for Dafny only. Case conversion is ASCII-only; `split` needs nonempty delimiters; `fromCharCode` wrapping is not modeled.
- **Effects/boundaries:** plain-data objects only, no Proxy/prototype/custom coercion/side-effecting accessor semantics. Invalid `any` casts, untrusted callers violating types, and violated preconditions lie outside the static proof. `throw` is shown unreachable under preconditions, not generally modeled exception behavior. Stack overflow/OOM are unmodeled; even proved-terminating/tail-recursive code can overflow JS's finite stack. `async` without `await` unwraps Promise types in the model. Externs are assumed deterministic unless marked impure.

README advertises a separate runtime-precondition-wrapper command. I did not evaluate that package or infer that arbitrary annotations become automatically enforced JS boundary checks. Runtime guards still require coverage/equivalence evidence.

## 3. LemmaScript → Lean4/Velvet2: substantiated direction only

Within [S3], README pins Lean **4.35.0** and a sibling `namin/velvet` checkout on **`lemma2`**, explicitly not the older `lemma` branch. It says Velvet2 does not need Loom or external Z3/cvc5 binaries. `SPEC_LEAN.md` substantiates the mechanism:

- Generated `.types.lean` contains Lean data definitions and pure mirrors; `.def.lean` contains Velvet methods. User `.spec.lean` and `.proof.lean` supply ghost definitions, helper lemmas, `prove_correct`, and tactics.
- The import chain is checked by Lean. Verification-condition generation uses Lean `Std.WP`, `velvet_vcgen`, and `grind` infrastructure. Generated files are regeneratable from TS; proof/spec files are separate.
- **Not parity:** `MODEL.md` calls Lean/Velvet2 **secondary**, with **defaulted array/string indexing rather than verified bounds** and **unchecked preconditions on executable Pure mirrors**. `SPEC_LEAN.md` expressly notes Pure calls in guards/lambdas/HOFs/pure callers do not recheck the callee's `requires`.
- Lean numbers default to `Int`; `nat` annotations become `Nat`; real arithmetic is unsupported. Unicode-scalar strings only. Impure externs are rejected.
- Another material translation caveat in `SPEC_LEAN.md`: lifting method calls out of `&&` / `||` **loses short-circuit semantics (both sides execute)**. This is not general TS semantics and can affect effects and preconditions.

**Assessment:** an actual alternative proof backend, with source-model assumptions shared with the Dafny route and additional documented gaps. Checking both can give two backend proof judgments, but they share the TS translator/model and approved specifications; no independence claim about those common parts is warranted.

**Not established:** direct Lean-to-TS/JS code extraction, a production Lean→WASM application path, verified JavaScript/WASM compilation, or equivalence between such an artifact and the model. No such path is included as a supported route in this survey.

## 4. Named shipped artifact vs production application

**[S5] `eslint-plugin-with-lemmascript` first-party repository/source:**
https://github.com/midspiral/eslint-plugin-with-lemmascript

Direct source checks:
- https://github.com/midspiral/eslint-plugin-with-lemmascript/blob/main/package.json
- https://github.com/midspiral/eslint-plugin-with-lemmascript/blob/main/src/rule.ts

README says the real ESLint rule uses the checked core, identifies `src/core.verified.ts`, and reports **30 Dafny proof obligations** for sound/complete reachability decisions, a sound/complete witness chain, and the formal Domination/Strictness properties relative to direct-edge checking. These are author-reported check results; I did not rerun them. I did not adopt its broad marketing comparison against all other linters as independently established fact.

The actual rule source imports `findReachPath` from `./core.verified.js`; it calls it with graph edges, current module, and sinks, and reports a violation iff the returned chain is nonempty. This is concrete runtime-to-core linkage, stronger than an isolated algorithm example.

`package.json` version **0.1.1**:
- build: `tsc -p tsconfig.build.json`;
- `prepublishOnly`: `npm run build`;
- main/default export: `./dist/index.js`; declarations: `./dist/index.d.ts`;
- package files include `dist`, `src/core.verified.ts`, and `src/core.verified.dfy`.

This supports the **intended** shipping relationship: normal TS compilation of the original checked TS core, not running Dafny-generated JS. It is not an independent proof of `tsc`, a byte-for-byte comparison of published tarball code against source, or proof-to-artifact provenance attestation.

The README names the trust boundary: import-graph extraction and resolution. Exotic dynamic imports or unusual aliases may yield missed edges; completeness is relative to the extracted graph. It expressly disclaims an end-to-end verification claim. The rule shell additionally handles options, graph caching, path conversion, and reporting outside the proved pure core.

The README status is **“A LemmaScript case study, working end-to-end and published on npm.”** The repo showed 17 commits, one contributor, no GitHub releases/tags, and latest main commit `1faa79d`, **2026-11-23T23:00:42Z**. These are small-project/activity observations, not user counts.

**[S6] npm publication record:** https://registry.npmjs.org/eslint-plugin-with-lemmascript

Registry metadata records npm latest **0.1.1**, published **2026-06-09T05:55:37.650Z**, `gitHead = 17ccae8b807884c6ccff9d61e564ae262599fbe7`. Metadata confirms `dist/index.js`, declarations, `tsc` build, and 13 files / 56,603 unpacked bytes.

**Important provenance limit:** latest main proof regeneration occurred in November, after the June npm release. Therefore the current README/source proof story cannot be silently equated with proof/artifact provenance for the published 0.1.1 tarball. I did not download/inspect that tarball or run its verifier/build. Nonetheless registry metadata independently corroborates actual publication, not just an installation command in a README.

**Deployment judgment:** credible published working case-study artifact, **not established independent production adoption**. No named production operator/customer, sustained workload, production release approval, or field outcome was verified. Brownfield forks in the case-study index are not evidence their changes shipped in upstream products.

## Implications for an intent-approved, many-verifier architecture

This is an evidence interpretation, not a speculative product recommendation:

- Human-reviewed requirements/specifications remain the primary approval object. Both routes prove what formal contracts state, not that those contracts match intent.
- Dafny-source-first and TS-source-first offer different implementation ownership and trust boundaries. A verified generated JS kernel is not evidence about the rest of the TS shell; a proof about a translated TS model is not full-language execution verification.
- Regeneration/staleness checks and independent backend proof checks are useful evidence types. Neither eliminates the shared translator/model assumptions or validates build, FFI, I/O, numeric-domain, aliasing, and deployment correspondence by itself.
- No source supports a claim that one tool replaces all tests, integration checks, requirements review, or other independent enforcement of approved goals.

## Explicitly not verified / negative findings

- Any named production deployment specifically using Dafny's JavaScript backend.
- Any independent production adoption of LemmaScript, as distinct from case studies and npm publication.
- Full ECMAScript semantics or a proven-correct `lsc` translator; the project's own TCB includes the translator and modeling assumptions.
- Implemented faithful JS binary64 or proved safe-integer modes. The linked design explicitly says unimplemented.
- Dafny/Lean obligation parity; current documentation explicitly says otherwise.
- Direct Lean→JS/TS or Lean→WASM deployed application route, or verified compiler equivalence for such a route.
- Full TS syntax/library coverage; no broad TypeScript acceptance claim is made. Dynamic/coercive/effectful behavior is materially restricted.
- Runtime precondition-wrapper coverage or equivalence.
- Successful verification/build during this research; numbers of discharged obligations are publisher reports.
- Exact published npm JS ↔ checked TS/model byte correspondence, reproducible build, or supply-chain/proof attestation.
- Automatic TS declaration generation for Dafny JS, or automatic JS/Dafny source combination. The linked integration page says automatic combination is not yet supported.

All URLs above were retrieved on 2026-12-29. Mutable `main`/`latest` pages were read at that date; observed commit/tag/version identifiers are recorded to avoid treating future changes as evidence for this snapshot.
