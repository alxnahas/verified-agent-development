# Lean proof-substance review

Review date: 2026-12-29. Repository: [cristianoc/TScert](https://github.com/cristianoc/TScert). Pinned revision: [769d06cdbd891dc3111c296262e1f9a3a8c133d5](https://github.com/cristianoc/TScert/tree/769d06cdbd891dc3111c296262e1f9a3a8c133d5).

Original research note, not upstream vendor code. Method: pinned, read-only source inspection; **no builds, Lean invocation, Node invocation, repository code execution, or test execution**. This is not a fresh proof build.

[Review overview](README.md) · [Lean proof](lean-proof.md) · [Translation and trust boundary](translation-tcb.md) · [Tests and reproducibility](testing-repro.md) · [Dossier index](../README.md)

## Assessment

**The headline has substantial mathematical proof content on inspection.** It is not simply a restatement of acceptance, a conclusion defined as `True`, or an endpoint that leaves graph soundness as an unproved caller hypothesis. `unitAccepted_sound` closes the earlier graph-level hypotheses with actual theorem declarations. The inspected continuation of the chain reaches operational, step-indexed graph safety, and sampled proofs perform real invariant preservation, progress, simulation, and bookkeeping arguments.

This is a source-based assessment, not a fresh Lean kernel validation. The right strength claim is **conditional safety of certified request graphs in the formal calculus at every budget**, not termination, existence of a satisfiable runtime entry for each accepted signature, or end-to-end correctness of execution of original JavaScript. No concrete accepted-unit/inhabited-entry witness was constructed or kernel-checked during this review.

Five findings follow. Confidence labels refer to what can be established from source inspection, not to a successful build that was not performed.

## 1. Positive: the headline closes the immediate soundness obligations rather than assuming them

**Evidence**

- [`lean/Verification/Source/Claims/PassUnitRun.lean:27-40`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/lean/Verification/Source/Claims/PassUnitRun.lean#L27-L40): `UnitAccepted` has one constructor, requiring successful `unitPlan`, selection of the leader, and successful `passGroupUnit`. It does **not** take `PassUnitSafe`, `RequestSafe`, or `SafeGraph` as a constructor premise.
- [`PassUnitRun.lean:44-62`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/lean/Verification/Source/Claims/PassUnitRun.lean#L44-L62): `unitVerdict_sound` applies `passGroupUnit_safe` with `Verification.TolerantFrames.run_sound_single_pass` and `Verification.TolerantFrames.runKeepsSummaries`. It discharges the remaining frozen-store obligation using `UnitCheck.unitPlan_overStore`, `withHeadFacts_overStore`, and the preparation branches. `unitAccepted_sound` at lines 65-68 eliminates the acceptance witness and invokes this theorem.
- [`lean/Verification/Source/UnitCheck.lean:558-584`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/lean/Verification/Source/UnitCheck.lean#L558-L584): `unitPlan` is a computation producing plans, with `unitPlan_overStore` proved by inversion of successful results and the planning/store lemmas. `OverStore` is concretely equality of each successful request's store with the file's frozen store ([`Claims/PassUnitPlans.lean:26-39`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/lean/Verification/Source/Claims/PassUnitPlans.lean#L26-L39)), not an assumption that the request is safe.
- [`lean/Verification/Programs/TolerantFramesSinglePassSound.lean:28-50`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/lean/Verification/Programs/TolerantFramesSinglePassSound.lean#L28-L50): the supplied graph theorem composes records soundness/checks, node yields, regional tables/typing, and exit delivery. `run_sound_single_pass` supplies the exit premise from checked start assertions. [`Programs/TolerantFramesDriverSummaries.lean:149-225`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/lean/Verification/Programs/TolerantFramesDriverSummaries.lean#L149-L225) proves preservation of the summaries through setup, driver success/failure, and the result wrapper.

**Immediate chain traced**

```text
UnitAccepted f i
  -> unitAccepted_sound / unitVerdict_sound
  -> passGroupUnit_safe
     -> member acceptance for each member
     -> member_safe
        -> ordinary_requestSafe or qualified_requestSafe
        -> main_guarantee
        -> RunSound / GraphGuarantee
        -> SafeGraph
```

The ordinary and inferred routes of `passGroupUnit_safe` are explicit ([`Claims/PassUnitInferred.lean:392-420`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/lean/Verification/Source/Claims/PassUnitInferred.lean#L392-L420)). The ordinary route obtains accepted members via `passGroupChecks`; the inferred route uses accepted runs over recandidated plans and transports safety back, rather than trusting candidate facts. [`PassUnitWrapper.lean:83-119`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/lean/Verification/Source/Claims/PassUnitWrapper.lean#L83-L119) extracts every member's accepted result from the group fold. [`PassUnitMemberRun.lean:1342-1349`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/lean/Verification/Source/Claims/PassUnitMemberRun.lean#L1342-L1349) supplies the named `PassMemberSound`/`PassGroupChecks` statements as theorems. I inspected these interfaces, not all of the roughly 1,300-line member-run proof.

At the request boundary, [`Claims/PassUnitHeadline.lean:76-160`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/lean/Verification/Source/Claims/PassUnitHeadline.lean#L76-L160) derives checked-summary soundness, uses summary preservation to connect the sequential code checks, derives sound code tables, and calls `main_guarantee`. This matters because `RunSound` itself does require sound code tables, fresh-code tables, summaries, checker scope, and region entry conditions ([`Programs/TolerantFramesGuaranteeTarget.lean:323-346`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/lean/Verification/Programs/TolerantFramesGuaranteeTarget.lean#L323-L346)). Those are not unconditional claims about arbitrary data; the member proof is doing work to supply them. [`Claims/PassUnitSafe.lean:33-53`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/lean/Verification/Source/Claims/PassUnitSafe.lean#L33-L53) aligns the accepted run with the request's actual graph, inputs, goal, and entry facts before invoking `RunSound`.

The older `passUnitVerdict_safe` endpoint still takes `RunSound` and `RunKeepsSummaries` explicitly ([`Claims/PassUnitVerdict.lean:27-50`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/lean/Verification/Source/Claims/PassUnitVerdict.lean#L27-L50)). That weaker, parameterized statement should not be confused with the closed endpoint in [`PassUnitRun.lean`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/lean/Verification/Source/Claims/PassUnitRun.lean).

**Confidence:** high about the structure and absence of these open hypotheses in the endpoint; not independently kernel-rechecked.

## 2. Positive: safety is certificate-independent and operationally nontrivial, with substantive sampled proofs

**Definitions followed**

- [`Claims/PassUnit.lean:258-265`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/lean/Verification/Source/Claims/PassUnit.lean#L258-L265): `PassUnitSafe f i` requires `MemberSafe f j` for every group member. `MemberSafe` requires an actual successful stored plan, successful certification, and `RequestSafe` of the resulting graph request.
- [`Claims/PassUnit.lean:233-235`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/lean/Verification/Source/Claims/PassUnit.lean#L233-L235): `RequestSafe` is a conjunction of semantic clauses: safety, footprint, postconditions, regional guarantees, assertions, code assertions, effects, polymorphism, public preservation, and private-argument non-leakage. It does not merely require a certificate or another successful checker result.
- Its ordinary safety clause ([`Claims/PassUnit.lean:51-60`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/lean/Verification/Source/Claims/PassUnit.lean#L51-L60)) quantifies over admitted assignments and **every** budget `n`, world, heap, and entry environment meeting the specified conditions. Thus the proof's semantic budget is not just the search/checking fuel at which acceptance occurred.
- [`Programs/ControlFlow.lean:280-286`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/lean/Verification/Programs/ControlFlow.lean#L280-L286): at positive budget `SafeGraph` requires valid references and either a value satisfying the result family, an allowed closed exception, or a concrete graph transition to a recursively safe successor, with admissible world extension and a well-typed successor heap. At budget zero it still requires valid references.
- [`Semantics/Safety/Safety.lean:73-79`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/lean/Verification/Semantics/Safety/Safety.lean#L73-L79): `Safe` has the analogous obligation for terms and the `Step` relation. Result families are not uniformly trivial: for ordinary goals `GoalHolds` is `meaning G R`; guard/assertion goals constrain their return values and promised argument ([`Programs/ControlFlow.lean:94-98`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/lean/Verification/Programs/ControlFlow.lean#L94-L98)).

**Substantive samples**

1. [`Programs/SinglePass/GraphSafety.lean:443-566`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/lean/Verification/Programs/SinglePass/GraphSafety.lean#L443-L566), `graph_stepR`: explicit case analysis on graph states and continuations. It handles node entry, normal returns, binds, effects, branches, tag binds, exception handlers, expression steps, and terminal states. It preserves references, heap/world conditions, and the pending framed-return invariant. `graph_safeR` at lines 582-600 then inducts on the budget, and lines 603-627 erase the framed mode and specialize to entry states.
2. The connection of that sample to the acceptance chain is visible, not just inferred from its name: [`Programs/TolerantFramesConfined.lean:1725-1738`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/lean/Verification/Programs/TolerantFramesConfined.lean#L1725-L1738) dispatches the graph theorem to confined or unframed cases; the unframed case builds node obligations in [`Programs/TolerantFramesComposeYields.lean:899-1024`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/lean/Verification/Programs/TolerantFramesComposeYields.lean#L899-L1024). [`Programs/TolerantFramesGuaranteeWalk.lean:156-175`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/lean/Verification/Programs/TolerantFramesGuaranteeWalk.lean#L156-L175) assembles the guarantee and calls `graph_safe_at` from the checked walk and established start invariant.
3. [`Programs/GraphCode.lean:163-179`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/lean/Verification/Programs/GraphCode.lean#L163-L179) proves `safe_of_sim` by induction on the budget, translating graph transitions to term steps. Lines 191-247 prove the converse step/safety direction. This is a substantive connection between the formal graph machine and the formal term machine, **not** a claim about a JavaScript engine.
4. [`Programs/TolerantFramesDriverSummaries.lean:149-225`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/lean/Verification/Programs/TolerantFramesDriverSummaries.lean#L149-L225) handles both stopping and successful driver outcomes when proving summary preservation. [`Claims/PassUnitHeadline.lean:117-160`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/lean/Verification/Source/Claims/PassUnitHeadline.lean#L117-L160) actually consumes this fact when proving request safety.

These samples support a real semantic proof, not just a large layer of wrappers. They do not establish the correctness of every leaf theorem elsewhere in the library.

**Confidence:** high on the inspected definitions and proof substance; bounded sampling only.

## 3. Limitation: intended acceptance avoids empty-group vacuity, but does not establish entry inhabitation or termination

There are two different non-vacuity questions.

**Empty group:** `PassUnitSafe` alone is a universal over the group's members, and `Front.group` defaults to `[]` for a missing group-table entry ([`Claims/Elaboration.lean:364`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/lean/Verification/Source/Claims/Elaboration.lean#L364)). However, the intended `UnitAccepted` witness includes `hselected`. `Front.selected` selects only leaders ([`Claims/MemberRun.lean:126-134`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/lean/Verification/Source/Claims/MemberRun.lean#L126-L134)), and a leader is filtered by `(fr.group i).head? == some i` ([`Claims/Elaboration.lean:367-369`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/lean/Verification/Source/Claims/Elaboration.lean#L367-L369)). Reading these definitions together, a `UnitAccepted` leader has a nonempty group containing that leader. Thus an empty-SCC universal is **not** an apparent loophole in `unitAccepted_sound`. The lower-level `unitVerdict_sound`, which omits selection, is more general and need not itself exclude an empty group.

**Satisfiable entry and actual outcomes:** `SafeClause` remains an implication from the admitted assignment and entry assumptions. `EntryHolds` includes input typing, separation, index facts, world admissibility, and heap validity ([`Programs/TolerantFramesGuaranteeTarget.lean:44-47`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/lean/Verification/Programs/TolerantFramesGuaranteeTarget.lean#L44-L47)); the request clause additionally requires public-entry/closure facts and `RootsOk`. The same file explicitly demonstrates that entry typing does not automatically provide valid roots (`:54-69`). Acceptance is not a theorem that these conditions have a witness for every signature. An impossible input contract, absent admitted assignment in a qualified case, or unreachable assertion can make the corresponding semantic implication vacuous.

This is not uniform vacuity by construction: ordinary requests have `Admits = True` ([`Source/SourceRequests.lean:251-256`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/lean/Verification/Source/SourceRequests.lean#L251-L256)), and the ordinary request proof explicitly establishes it ([`Claims/PassUnitHeadline.lean:95`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/lean/Verification/Source/Claims/PassUnitHeadline.lean#L95)). The safety relation also has nonempty instances such as the fully proved `Safe_nul` ([`Semantics/Safety/Safety.lean:87-89`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/lean/Verification/Semantics/Safety/Safety.lean#L87-L89)). Nevertheless, these observations are not a concrete inhabited, accepted `UnitAccepted` instance.

Both `SafeGraph` and `Safe` permit exceptions of the specified exception family, and recursively safe steps can continue for all finite budgets. They do not promise termination or absence of exceptions. Optional semantic clauses are intentionally conditional on the corresponding claim being present; for instance, the ordinary `SafeClause` is disabled for polymorphic requests, whose actual guarantee is instead required by `PolyClause` ([`Claims/PassUnit.lean:160-174`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/lean/Verification/Source/Claims/PassUnit.lean#L160-L174)).

**Confidence:** high. These are exact statement-strength qualifications, not evidence that the proved implication is false.

## 4. Positive: the source has a meaningful anti-admission guard, but its success was not observed here

[`lean/Verification/Tests/AxiomCheck.lean:454-471`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/lean/Verification/Tests/AxiomCheck.lean#L454-L471) obtains the imported environment, walks constants in imported `Verification` modules, skips unsafe declarations, collects their axioms, and rejects anything except:

- `propext`
- `Classical.choice`
- `Quot.sound`

It also rejects checking zero declarations. This is stronger than checking only the headline's printed axiom list or grepping for a literal `sorry`: it is intended to reject nonstandard axiom dependencies of every safe imported declaration. The key files reviewed here are explicitly imported: graph safety at line 59, single-pass soundness at 169, pointer equality at 202, the headline at 318, and `UnitCheck` at 387.

[`tests/axiom-check-imports.mts:14-36`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/tests/axiom-check-imports.mts#L14-L36) recursively enumerates `.lean` files under `lean/Verification`, excludes the axiom-check module itself, extracts its direct imports, and fails if any module is missing. The import regex accepts the repository's `import all`, `public`, and `meta` forms. This complements the Lean check's imported-module boundary; it does not itself analyze proof dependencies. It is a textual import check, not a Lean parser or a check that the safety statement is strong. I did not run it or independently compare the complete current module/import sets.

A scoped textual search of the Lean sources found no explicit project `axiom` declaration, no proof `sorry`, and no `native_decide` proof; `sorryAx` occurred in the axiom-check documentation. The `admit` name found in [`Source/EffectJson.lean:85-91`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/lean/Verification/Source/EffectJson.lean#L85-L91) is a JSON parser definition, not a proof hole. This textual evidence is not a substitute for evaluating the environment-based axiom check.

Configuration inspected:

- [`lean/lakefile.toml:1-14`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/lean/lakefile.toml#L1-L14): default targets include the executable and `Verification`; library globs include semantic/type/program/source/test modules, with `warningAsError = true`.
- `lakefile.toml:16-19,28-31`: executable configurations also make warnings errors.
- `lean/lean-toolchain:1`: `cristianoc/lean4:v4.37.0-rc1-delta4`.

I inspected only the configuration, not the toolchain implementation or its external provenance. Warnings-as-errors and an axiom allowlist are useful safeguards, not evidence of a successful check in this environment and not validation of the modeled semantics.

**Confidence:** high about guard implementation; no claim that the pinned source passes a fresh build/check.

## 5. Limitation: mathematical soundness must be separated from compiled-verifier and source-JS correctness

The endpoint is `UnitAccepted f i -> PassUnitSafe f i` over `FilePlans`. Its semantic conclusion concerns the certified request graph and formal term calculus. No proposition about execution of the original JavaScript by a host engine occurs in that endpoint. Input/callee contracts are entry assumptions in this model. This is a statement boundary, not an assessment of the excluded source-JS transformation work.

There is also a distinct implementation boundary even before making a source-JS claim:

- [`Programs/CertificateProducer.lean:704-738,765-793`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/lean/Verification/Programs/CertificateProducer.lean:704-738,765-793) provides unsafe runtime implementations for `SearchM.orElse` and `firstOr`, selected by `@[implemented_by]`, while the logical definitions remain pure.
- [`Semantics/Calculus/PointerEquality.lean:16-19`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/lean/Verification/Semantics/Calculus/PointerEquality.lean#L16-L19) defines `sameObjectOr` logically as `k ()` but selects `withPtrEqUnsafe` at runtime. Its safety condition is reflected in the logical function's proof argument; the inspected file is not a Lean equality proof about that unsafe runtime implementation.
- The axiom-check loop explicitly skips unsafe declarations (`Tests/AxiomCheck.lean:465`). It cannot by itself certify the behavioral equivalence of such replacements.
- In contrast, some compiled rewrites use actual equality lemmas: [`Programs/ControlFlow.lean:299-302`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/lean/Verification/Programs/ControlFlow.lean#L299-L302) proves `carries_eq_indexed` and marks it `@[csimp]`. These two mechanisms should not be conflated.

These replacements do not make the mathematical theorem admitted. They do mean that a clean axiom report for the pure declarations is not, alone, a proof of the complete compiled executable's behavior. I sampled the boundary; I did not audit all replacements or establish a misbehavior.

A related statement-strength caution in the inspected headline file: `PublishedBinding` already contains `meets` at all relevant budgets ([`Claims/PassUnitRun.lean:115-125`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/lean/Verification/Source/Claims/PassUnitRun.lean#L115-L125)); `PartitionedInitStep` supplies accepted requests plus entry/exit worlds and publication-world relationships (`:141-160`); `InitChain` supplies earlier-read agreement (`:170-179`). `initPartition_sequence_safe` (`:198-257`) then proves sequential propagation by induction. This is a legitimate conditional composition theorem, but it must not be described as deriving all runtime published-value typing witnesses from raw unit acceptance alone.

**Confidence:** high about these statement and implementation boundaries; no source-JS correctness or runtime-equivalence audit performed.

## Precisely not verified

- Fresh elaboration/kernel checking of any theorem; compilation; evaluation of either axiom check; the complete current import inventory; any test result.
- A concrete accepted unit together with an inhabited positive-budget entry satisfying its full contracts. The intended acceptance predicate's nonempty-group property was reasoned from the definitions, not formalized in a new Lean proof.
- All transitive leaf proofs: record extraction, subtype soundness, effect/confinement/poly machinery, and all semantic rules were not exhaustively audited. The explicit deep samples are identified above.
- Behavioral equivalence of all `implemented_by` replacements, the compiler/runtime implementation, or an end-to-end source-JS execution theorem.
- Construction of initialization publication/entry witnesses from actual runtime values, beyond the conditional composition statement inspected.

## Scope and source ledger

This note does not assess CI-workflow quality, empirical coverage, JS lowering, or external provenance. Replay/cache cryptographic claims and cryptographic foundations were excluded.

The source ledger consists of the pinned, line-linked declarations and definitions cited in findings 1-5: the `UnitAccepted` endpoint and member/request chain; `SafeGraph`/`Safe` and the sampled graph/term proofs; [`lean/Verification/Tests/AxiomCheck.lean`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/lean/Verification/Tests/AxiomCheck.lean) and [`tests/axiom-check-imports.mts`](https://github.com/cristianoc/TScert/blob/769d06cdbd891dc3111c296262e1f9a3a8c133d5/tests/axiom-check-imports.mts); build/toolchain configuration; runtime replacement definitions; and initialization-composition premises. These are source observations, not a proof-build log. Public CI observations are separate in the [overview](README.md).
