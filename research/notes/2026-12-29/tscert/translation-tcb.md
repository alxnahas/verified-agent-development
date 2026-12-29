# Translation and trusted-boundary quality review

Review date: 2026-12-29. Repository: [cristianoc/TScert](https://github.com/cristianoc/TScert). Pinned revision: [769d06cdbd891dc3111c296262e1f9a3a8c133d5](https://github.com/cristianoc/TScert/tree/769d06cdbd891dc3111c296262e1f9a3a8c133d5).

Original research note, not upstream vendor code. Scope: source-to-JavaScript claims, translation TCB, imported contracts, host externs, source rewrites, and async. Method: pinned, read-only source inspection, not a proof build or execution-based reproduction. Source citations link to the pinned commit with 1-based line ranges.

[Review overview](README.md) · [Lean proof](lean-proof.md) · [Translation and trust boundary](translation-tcb.md) · [Tests and reproducibility](testing-repro.md) · [Dossier index](../README.md)

## Assessment

**The project generally bounds its claims responsibly rather than hiding the major source-to-JavaScript assumptions.** Its trust documentation explicitly says that the theorem concerns the lowered calculus, that source correspondence is unproved, and that declarations, native implementations, and linking supply real premises. A small translation sample shows attention to evaluation order, receiver identity, and conservative refusals; a small contract sample distinguishes callback effects, array density, and exceptional behavior rather than simply inheriting TypeScript signatures.

The remaining caveats are substantial, not cosmetic: this is not an unconditional end-to-end JavaScript guarantee; imported or omitted code can remain assumed; the runtime must satisfy stronger invariants than ordinary structural TypeScript types express; and async is abstracted without the job queue and with a documented throw/rejection mismatch. There is also **one concrete documentation/admission mismatch**: the stated “missing trust field is refused” policy is stronger than the declarative loader, which supplies several trust-field defaults before validation. This does not by itself show a currently false native contract, but makes the claim of explicit, fail-closed trust metadata too strong.

Six bounded findings follow.

## 1. Positive: The semantic gap is explicit, and the translation sample reflects real semantic care

**Evidence**

- [`docs/TRUST-REDUCTION.md:11-26`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/docs/TRUST-REDUCTION.md#L11-L26) separates parser rewrites, AST lowering, declared-type interpretation, and the host, and expressly says that running lowering in Lean does **not** prove that it preserves source meaning. It says the Fragment AST has no semantics in Lean and faithfulness is reviewed.
- [`docs/TRUST-REDUCTION.md:44-64`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/docs/TRUST-REDUCTION.md#L44-L64) describes the additional semantics/simulation work needed, including the fact that pre-Fragment bugs would escape a preservation theorem unless rewrites were also covered.
- [`docs/SEMANTICS.md:676-685`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/docs/SEMANTICS.md#L676-L685) independently labels source-to-calculus correspondence unproved and links it to the fragment boundary.
- [`docs/SOURCE-FRAGMENT.md:3-25`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/docs/SOURCE-FRAGMENT.md#L3-L25) distinguishes refusal from unsafety and separates principled exclusions from model limits rather than presenting all rejected programs as bugs.
- In the bounded code sample, [`tools/fragment-expressions.mts:930-956`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/tools/fragment-expressions.mts#L930-L956) refuses unsupported optional-call variants; [`tools/fragment-expressions.mts:971-1017`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/tools/fragment-expressions.mts#L971-L1017) saves the method receiver, places the member read in the optional test, and puts arguments/call inside the taken body. [`lean/Verification/Source/Lowering/Expression.lean:161-178`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/lean/Verification/Source/Lowering/Expression.lean#L161-L178) implements the saved receiver with a let binding and nullish branch, and a separate saved object for method calls.

**Interpretation**

These are concrete positive engineering signals, not just aspirational prose. The sampled optional-method-call rewrite treats `this`, single evaluation, and short-circuiting as first-class issues and rejects some unsupported shapes rather than approximating them silently. The trust documents also explain why a correctly checked proof would not discover a mistranslation.

**Material qualification**

The sample is not a preservation proof or exhaustive rewrite audit. The project still asks the reader to trust a substantial TypeScript front end and Lean lowering definitions. The architecture's phrase “semantics-preserving desugarings” ([`docs/DESIGN.md:65-69`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/docs/DESIGN.md#L65-L69)) should be read under the explicit review assumption in [`docs/DESIGN.md:238-245`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/docs/DESIGN.md#L238-L245), not as a separately established theorem.

Confidence: **high** for the disclosure and sampled implementation structure; no conclusion about all admitted translations.

## 2. Positive: Native contracts contain meaningful behavioral detail and executable consistency checks

**Evidence**

- [`docs/SOURCE-CONTRACTS.md:40-65`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/docs/SOURCE-CONTRACTS.md#L40-L65) explicitly calls native declarations specifications to audit, not evidence; names reentrancy, coercion, iterator/thenable callbacks, alias mutation, species, and result construction; and requires full representation or refusal rather than erasing admitted behavior.
- [`tools/contracts/README.md:3-18`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/tools/contracts/README.md#L3-L18) identifies a unified declarative contract source and loader; [`tools/contracts/README.md:55-110`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/tools/contracts/README.md#L55-L110) enumerates internal models that deliberately remain in code, including resolution and AST-dependent intrinsics and parser rewrite triggers.
- [`tools/contracts/arrays.d.ts:71-126`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/tools/contracts/arrays.d.ts#L71-L126) distinguishes dense and sparse `map` receivers/results and spine-preserving/growing callback effects. The unrestricted callback overload yields a sparse result instead of claiming density regardless of callback mutation.
- [`tools/builtin-trust.mts:81-100`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/tools/builtin-trust.mts#L81-L100) rejects missing/invalid normalized metadata, requires a nonempty specification citation, and checks that `onThrow` agrees with the effects' exceptional frames. [`tools/builtin-trust.mts:140-148`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/tools/builtin-trust.mts#L140-L148) requires a corresponding trust entry for each stated method and rejects surplus method names.
- [`tools/contracts/node-globals.d.ts:231-248`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/tools/contracts/node-globals.d.ts#L231-L248) explicitly marks timer callbacks `@callsArgs later`, rather than treating them as ordinary synchronous callback invocations.

**Interpretation**

The project has made important JavaScript semantic hazards visible in its contract language and validation paths. Exceptional writes and callback retention are not interchangeable with return types, and density is not presumed after arbitrary callbacks. Centralized contracts and an explicit inventory of exceptions make review more tractable.

**Material qualification**

These checks establish internal consistency and annotation discipline, not the truth of a native implementation's behavior. The project itself says that even passing proofs and suites do not establish faithful annotation interpretation or native conformance (`docs/SOURCE-CONTRACTS.md:190-203,229-234`). I did not inspect or validate the claimed test coverage in the contract README. The source-level presence qualification in finding 3 also matters.

Confidence: **high**, based on the sampled declarations and validator implementation.

## 3. Concern: Declarative trust metadata is less fail-closed than the documentation promises

**Evidence**

- [`docs/SOURCE-CONTRACTS.md:158-172`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/docs/SOURCE-CONTRACTS.md#L158-L172) says the trust fields are declared via JSDoc directly on every entry and that a contract missing one is refused. The validator's own documentation repeats that missing fields are refused (`tools/builtin-trust.mts:20-23,64-69`).
- However, [`tools/foreign-contracts.mts:172-178`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/tools/foreign-contracts.mts#L172-L178) supplies `onThrow = "top"`, `stores = "operands"`, and `callsArgs = "during"` when their tags are absent, and interprets absence of `@passesOwnAllocations` as `false`, **before** calling `checkTrust`.
- The normalized validator then sees those fields as present ([`tools/builtin-trust.mts:83-99`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/tools/builtin-trust.mts#L83-L99)). `@spec` is not defaulted and exceptional-frame agreement is still checked.
- The metadata is consequential: [`tools/builtin-trust.mts:47-50`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/tools/builtin-trust.mts#L47-L50) defines outside-code classification by `stores === "other"`, `callsArgs === "later"`, or `passesOwnAllocations`.
- Partial source metadata is used in real declarations: [`tools/contracts/node-globals.d.ts:231-248`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/tools/contracts/node-globals.d.ts#L231-L248) provides the nondefault `@callsArgs later` for `setTimeout` but omits the other trust tags; [`tools/contracts/arrays.d.ts:48-69`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/tools/contracts/arrays.d.ts#L48-L69) provides `@spec`/`@reviewed` for `forEach` without spelling the trust rows.

**Interpretation and impact**

The low-level runtime check is fail-closed for an absent *normalized field*, but the declarative source format is not fail-closed for an omitted tag. In particular, omission of a needed `@callsArgs later`, `@stores other`, or allocation-passing marker yields the stronger ordinary assumptions, not an omission error. A reviewer adding or modifying an entry must know and review those defaults; the validator cannot tell that a necessary exception was forgotten.

This is a documentation/admission assurance gap, **not evidence that any sampled current native implementation violates its contract**, and I did not run a mutation experiment. A reasonable resolution would be either to require explicit trust rows at source admission or to document defaults as trust-bearing assertions and narrow the “missing one is refused” claim. These are possible policy resolutions, not changes implemented or validated by this review.

Confidence: **high** for the source-level mismatch and defaults; no independently established runtime unsoundness.

## 4. Concern: Certified imports improve effect trust, but partial lowering and linking remain conditional boundaries

**Evidence**

- [`docs/SOURCE-CONTRACTS.md:351-362`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/docs/SOURCE-CONTRACTS.md#L351-L362) makes imported values assumptions and distinguishes bodyless declarations from implementation imports: effects beyond a precondition are available from a body only through an established module entry.
- The sampled implementation matches that distinction. [`lean/Verification/Source/Claims/Elaboration.lean:109-129`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/lean/Verification/Source/Claims/Elaboration.lean#L109-L129) gives representable body-import signatures the ordinary top effect while preserving preconditions, refusing unsupported effectful variadic signatures. [`lean/Verification/Source/Claims/Elaboration.lean:525-535`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/lean/Verification/Source/Claims/Elaboration.lean#L525-L535) selects that treatment for body imports, but reads declaration-only imports at their declarations.
- [`tools/fragment-parse.mts:1664-1698`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/tools/fragment-parse.mts#L1664-L1698) retries imported-module lowering after excluding a refused function or initialization step; an unlowerable module can be returned as refused ([`tools/fragment-parse.mts:1701-1707`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/tools/fragment-parse.mts#L1701-L1707)). This is intentional partial lowering, not all-or-nothing whole-program translation.
- The corresponding disclosure is explicit: [`docs/SOURCE-CONTRACTS.md:947-969`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/docs/SOURCE-CONTRACTS.md#L947-L969) says omitted code is checked by no run, imports of absent code can be safe only under the imported-declaration assumption, and some unresolved imported reads are refused. [`docs/SOURCE-CONTRACTS.md:977-988`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/docs/SOURCE-CONTRACTS.md#L977-L988) says an unchecked initializer never supplies an established entry.
- [`docs/SOURCE-CONTRACTS.md:1044-1077`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/docs/SOURCE-CONTRACTS.md#L1044-L1077) states that the theorems do not construct the runtime module environment, prove initialization succeeds, or prove the runtime import is the certified closure. The linking invariant and module composition remain review obligations. [`docs/DESIGN.md:187-195`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/docs/DESIGN.md#L187-L195) likewise distinguishes unit checking from whole-module execution composition.

**Interpretation and impact**

There is a useful safety valve against trusting unestablished *stronger effects*: the sampled ordinary-import path strips those guarantees instead of silently inheriting them. Nevertheless, acceptance of an importer is not evidence that all reachable implementation code or initialization was translated and checked. Ordinary return types and other environment premises remain assumed where certification is absent, and correct binding/initialization/captures must hold at runtime. Omitted initialization or external mutation must be understood under those premises, not treated as eliminated by certification.

The project discloses this well; consumers need to retain the distinctions between a checked unit, an established import effect, a declaration assumption, and a fully linked program.

Confidence: **high** for the sampled fallback mechanism and documented limitations. I did not audit the cross-module theorem chain or all entry-eligibility code.

## 5. Concern: Source rewrites and small host externs are openly accounted for, but do not eliminate the runtime TCB

**Evidence**

- [`docs/SOURCE-REWRITES.md:25-61`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/docs/SOURCE-REWRITES.md#L25-L61) requires observational equivalence for avoidance (including exceptions, mutations, identity, aliasing, receivers, and async effects), explicitly says passing the verifier does not prove equivalence, distinguishes host extern wrappers from trusted local units, and limits self-verification to the source as rewritten.
- The wrappers are not concealed as verified bodies: [`docs/SOURCE-REWRITES.md:4875-4880`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/docs/SOURCE-REWRITES.md#L4875-L4880) says their implementations remain refused. For reflection, [`docs/SOURCE-REWRITES.md:5082-5093`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/docs/SOURCE-REWRITES.md#L5082-L5093) identifies unrestricted-effect external signatures and dependent callers.
- The sampled `tools/extern-runtime.mts:1-6,14-46` labels itself trusted and confines stack/cause reads and descriptor/key reflection to small exported functions. Its stack result is dynamically checked as a string, while arbitrary cause/property values remain `unknown`; comments do not claim an unrestricted getter is pure.
- A second small boundary, [`tools/url-strings.mts:1-29`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/tools/url-strings.mts#L1-L29), keeps constructed URLs local and exposes string-to-string functions, explicitly relying on unmodified standard objects/prototypes and a reviewed Node behavior premise. [`docs/SOURCE-FRAGMENT.md:318-326`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/docs/SOURCE-FRAGMENT.md#L318-L326) documents why URL member operations/aliases are restricted.
- The broader runtime premise is stronger than ordinary structural typing: [`docs/DESIGN.md:279-289`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/docs/DESIGN.md#L279-L289) assumes plain data objects without proxies/accessors, stable prototype and array/species/key invariants, preservation of external effects/class behavior, and genuine native promises.

**Interpretation and impact**

The project makes a credible effort to shrink and label unmodeled host operations, rather than reclassifying them as proved code. The inspected wrappers expose narrow results and keep the unverified implementation boundary visible. The rewrite policy also correctly refuses to equate “verifies after a rewrite” with a proof about the original program.

However, structural TypeScript annotations alone do not establish the stronger runtime object, prototype, and external-mutation invariants. Callers and packages must actually satisfy them. A verified caller plus a handwritten wrapper contract is still conditional on that wrapper and host behavior; a rewrite's equivalence remains an independent review obligation. I did not establish equivalence of the rewrite inventory or independently validate the cited Node internals.

Confidence: **high** for the disclosures and small sampled wrappers; host behavioral truth was not independently verified.

## 6. Limitation: Async has careful thenable boundaries but is not a scheduler-level JavaScript model

**Evidence**

- [`docs/TRUST-REDUCTION.md:84-88`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/docs/TRUST-REDUCTION.md#L84-L88) says promises/await/built-ins have no step rules and enter as typed environment values. [`docs/TRUST-REDUCTION.md:133-176`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/docs/TRUST-REDUCTION.md#L133-L176) explains how an unconstrained await/promise contract can make a theorem's external premises false or vacuous, then names the qualification and non-thenable restrictions used instead.
- The sampled implementation uses distinct qualifications: [`tools/intrinsics.mts:605-619`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/tools/intrinsics.mts#L605-L619) gives `%Await%` an Awaitable observation result and `%AsyncReturn%` a Resolvable result wrapped in a promise. [`tools/fragment-parse.mts:810-815`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/tools/fragment-parse.mts#L810-L815) rewrites await to an intrinsic; [`tools/fragment-statements.mts:1592-1617`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/tools/fragment-statements.mts#L1592-L1617) rewrites async returns/completion separately.
- `docs/SOURCE-CONTRACTS.md:6859-6868,6897-6907` distinguishes lifetime non-thenability from a current observation; [`docs/SOURCE-CONTRACTS.md:6919-6943`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/docs/SOURCE-CONTRACTS.md#L6919-L6943) states the genuine-native-promise/prototype/species premise and explains why observation differs from fresh resolution. [`docs/SOURCE-FRAGMENT.md:128-134`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/docs/SOURCE-FRAGMENT.md#L128-L134) lists concrete refused thenable/promise cases and non-top async footprints.
- The semantic mismatch is not hidden: [`docs/SOURCE-CONTRACTS.md:6909-6914`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/docs/SOURCE-CONTRACTS.md#L6909-L6914) says a throw in an async body remains a throw in the model whereas JavaScript returns a rejected promise; accordingly the definition's footprint is top. The sampled admission predicates enforce that conservatism: [`lean/Verification/Source/RequestJson.lean:455-465`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/lean/Verification/Source/RequestJson.lean#L455-L465) requires async footprints to be top and async signatures to admit every change.
- [`docs/DESIGN.md:275`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/docs/DESIGN.md#L275) explicitly says the job queue and non-settling promises are unmodeled; [`docs/SOURCE-FRAGMENT.md:208`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/docs/SOURCE-FRAGMENT.md#L208) excludes generators and `for await`.

**Interpretation and impact**

This is materially better than copying TypeScript's `Promise<T>` surface signature or treating every object as safely awaitable. The implementation sample reflects the documented observation/resolution distinction, and conservative effect admission avoids claiming a narrow call footprint from the synchronous-looking body abstraction.

It still does not establish event-loop ordering, scheduling/liveness, non-settlement behavior, or a full operational correspondence for rejection delivery and interleavings. Those are not consequences of unit acceptance. Native promise identity, stable prototypes, and external code keeping declared promise contracts remain real assumptions. This is an openly bounded model limit, not a discovered async implementation defect.

Confidence: **high** for the stated abstraction and sampled restrictions; no operational async execution was performed.

## Scope, source ledger, and unverified claims

- Read-only source inspection using file listing, text searches, and numbered excerpts. No builds, repository scripts, application execution, or test execution.
- Primary documentation: [`docs/TRUST-REDUCTION.md`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/docs/TRUST-REDUCTION.md), trust/guarantee sections of [`docs/DESIGN.md`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/docs/DESIGN.md), [`docs/SOURCE-FRAGMENT.md`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/docs/SOURCE-FRAGMENT.md), operational TCB/model-limit statements in [`docs/SEMANTICS.md`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/docs/SEMANTICS.md), selected owning sections of [`docs/SOURCE-CONTRACTS.md`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/docs/SOURCE-CONTRACTS.md) and [`docs/SOURCE-REWRITES.md`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/docs/SOURCE-REWRITES.md), and [`tools/contracts/README.md`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/tools/contracts/README.md).
- Bounded implementation sample: optional-chain/method-call parser lowering and corresponding Lean expression lowering; imported-module refusal/retry and ordinary-import admission; trust-tag normalization and trust consistency validation; array-map/timer declarations; await/async-return intrinsic construction and async-effect predicates; small reflection and URL extern wrappers. This is not a complete parser, declaration reader, host-family, imported-binding, or lowering audit.
- Did not independently audit the headline Lean theorem chain, proof completeness, CI/test coverage or empirical census, external package/provenance claims, or the runtime truth of all native/extern contracts. Test descriptions and cited upstream specifications were treated as project assertions, not validated results.
- Did not assess hashes or cryptographic foundations.

The source ledger above is pinned to the revision in the header. Native conformance, translation preservation, and rewrite equivalence remain assumptions or unverified obligations even where the declarations and consistency checks are substantive. See the [overview](README.md) for separately observed public CI and census evidence.
