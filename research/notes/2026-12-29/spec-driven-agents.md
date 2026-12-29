# Spec- and proof-driven agent development: first-party evidence

**Research cutoff and source inspection date:** 2026-12-29. Original public-source research notes, not upstream project code.
**Scope:** human-approved intent/specification → agents generate implementation and evidence → checks against approved goals, with less implementation review. Seven direct first-party sources were inspected. Documentation and displayed artifacts are evidence of project claims and workflow design, not independent proof reproduction. No packages were installed or repository code executed. For complementary assurance layers, see [direct TypeScript/JavaScript verifiers](typescript-verifiers.md), [verified-source and prover-model routes](verified-codegen.md), and [behavioral state models](state-models.md).

## Outcome

**Strongest three in these sources for an intent-approved, many-verifier architecture: PDD Kit, GitHub Spec Kit, and Kiro Specs. Only PDD Kit provides a first-party case study of the full shift from human intent review to agent-generated code/proofs checked by an actual formal verifier, without exhaustive line-by-line implementation review.** Spec Kit and Kiro supply useful specification and empirical-check workflow patterns, but are not interchangeable with proof systems. Tessl is retained as important first-party discourse and negative evidence, not promoted as an equally verified no-code-review implementation platform.

No named external production deployment of the complete minimal-code-review workflow was established by these seven sources. PDD's Pet Store is a named, concrete proof/demo integration, not evidence of a deployed customer storefront. Wording such as “production login path,” a mature-looking product, repository popularity, and a “full path — for production features” are not deployment proof.

### Comparison

| Project / people | Human touchpoint and artifacts | Independent checking actually evidenced | Fit and production evidence |
|---|---|---|---|
| **Microsoft Research + GitHub Next PDD Kit**: Alex Lavaee, Matthai Philipose; collaboration with Catalyst Lab, RiSE, GitHub Next | Plain-language questions, intent map, formal contracts, separately accepted trusted assumptions, whole-plan sign-off; generated plans, code, proofs, tests, PR evidence record and CI | Actual formal tools: Verus in the Nov. case study; broader proof-tool matrix in Dec. repo. Also empirical tests, adversarial agent spec review, and mutation checks. Agent review is not itself mathematical verification. | **Closest match.** Pet Store login, roughly 5,000-line all-Rust demo application, with specific proved functions and trusted boundaries. Research prototype; no independently established external production deployment. |
| **GitHub Spec Kit**: GitHub project | Constitution → spec → clarify → plan → requirements checklist → tasks → analysis → implement → converge; review each result | Agent-driven consistency and implementation-completeness review; configurable quality gates/workflows and ordinary tests. No proof kernel or code-level theorem guarantee established. | **Strong specification orchestration, weaker assurance.** Taskify is a tutorial, not a named deployment. Docs still say proceed to review/PR after convergence. |
| **Kiro Specs**: Kiro project | `requirements.md` / `bugfix.md`, `design.md`, `tasks.md`; requirements/design review and task execution | Generated property-based tests (PBT), randomized inputs and shrinking, with requirement-to-property traceability. Explicitly not formal verification; PBT optional by default and currently IDE-only. | **Strong empirical complement.** No production project named in these docs. Quick Spec intentionally omits approval gates, so it is the wrong default for an intent-approved development workflow. |
| **Tessl / AI Native Dev discourse**: Patrick Debois; article also references Guy Podjarny | Requirements as versioned Markdown specs; distinguishes functional, identity, workflow, and usage/knowledge specs | Recommends tests and separate implementation/testing agent perspectives. No concrete proof checker or enforced product gate demonstrated by this source. | **Useful discourse, not a verified full-chain finalist.** Article explicitly says code review remains necessary. No named deployment or proof artifact. |

## 1. PDD Kit: actual proof-driven workflow, with explicit trust boundaries

### Evidence and people

[S1] Microsoft Research's **November 5, 2026** case study is by **Alex Lavaee (Research Software Engineer)** and **Matthai Philipose (Senior Principal Researcher)**. It credits Microsoft Research Catalyst Lab, GitHub Next, and RiSE, and names Maggie Appleton and Krzysztof Cieślak for collaboration on Chopin. This is a concrete first-party account, not independent reproduction.

The central workflow closely matches that architecture:

- “The developer reviewed the intent and never read the generated code line-by-line.”
- The plan is a contract. `pdd-plan` asks clarification questions before code, keeps a human-readable intent map, and links requirements to formal contracts and empirical checks.
- The example resolves the difference between “a token implies the right password” and requiring the converse as well; a spec that rejects all logins otherwise satisfies the first sentence. This is useful evidence that *spec adequacy*, not just proof production, is central.
- The team signs off on the whole plan. Changing proof scope/trusted assumptions returns the plan for new approval.
- `pdd-prove` gives a coding agent implementation/proof tasks; **Verus** checks the code against the derived formal specification. Generated tests cover the trusted boundary.
- Two agent reviewers challenge the formalization, an LLM verification pass looks for plan/spec/evidence gaps, and mutation checks insert bugs targeted at individual postconditions and require the formal verifier to reject them.
- `pdd-ship` adds formal verification to CI alongside empirical tests. The PR records evidence, separating formally verified from empirically checked requirements.

**Independence distinction:** Verus is the mathematical checker; the generating agent and the LLM “verifier” are not proof authorities. The LLM review and mutation checks provide additional spec-quality evidence but cannot prove that all human intent was captured. A checked proof is relative to the formal contract and assumptions.

### Named artifact and demonstrated integration

The named application is **Pet Store**, approximately **5,000 lines of Rust**, with an Axum/SQLite backend and a Leptos frontend compiled to WebAssembly. The walkthrough focuses on login, not a complete proof of every endpoint or the full application.

The article supplies displayed Verus contracts and an intent-map / proof-boundary walkthrough. It names `verified/src/login.rs` and the proved functions `login_flow`, `login_core`, `lookup_target`, `decide_login`, and `issue_token`. It reports generated PRs routing the real handler through the verified flow and adding verification to CI.

**Artifact limitation:** the reviewed case-study page does not link a standalone Pet Store repository, immutable proof-check log, or the actual PR/CI run. Its displayed contract includes an abridged illustrative body (`unimplemented!()`), so the blog listing should not be represented as a self-contained runnable verified artifact. The public PDD Kit repository [S2] is an actual open-source toolkit artifact; it is not by itself independent reproduction of the Pet Store claim.

**Production status:** this is a research demonstration built for the case study. “Your verified logic integrates with and hardens your production login path, not a copy of it” describes the integration pattern; it does not establish a named, operating production service or customer deployment. [S2] says PDD Kit is built with PDD Kit and links its own plans/research, which is self-dogfooding evidence at the README-claim level, not an external deployment.

### Languages: important temporal correction

- **Nov. 5 case study [S1]:** “PDD Kit only verifies Rust today,” using **Verus**. Other languages could be ported or call verified Rust through bindings.
- **Repository as retrieved Dec. 29 [S2]:** lists **Lean → Lean; Rust → Verus; C and C# → Pulse; Go → Gobra**, and also lists a TypeScript backend. See [the direct-verifier report](typescript-verifiers.md) for TypeScript verifier scope and trust boundaries. It claims proofs in the same modules that are built/shipped, while warning that not every language feature admits a proof on the code itself.
- Consequently, **do not repeat the November Rust-only statement as the current project-wide support matrix**. Conversely, the newer matrix does not prove that every backend has the same maturity or Pet Store-quality demonstration.
- [S2] separately warns that a checked state-machine model and implementation tests are not a proof of the implementation. Model-level checking and implementation replay are distinguished in [the state-model report](state-models.md).

[S2] showed release **0.0.20**, latest short commit **`74543c6`**, and MIT licensing. No publication date was displayed for the README; its claims are dated by retrieval, not by an invented launch date. `main` is mutable.

### Limits essential to the architecture

The proof trusts external operations behind contracts accepted by the developer. The case study separately tests database lookups, password-library integration, clock/expiry behavior, token-library integration, error mapping, and request unpacking. It assumes the verifier/compiler/solver and relevant standard library. This report examines only application integration and assumed-library boundaries, not the internal mathematics or security of any cryptographic scheme.

The article explicitly excludes guarantees of async completion, speed, out-of-range clock panic freedom, rate limiting, downstream role use, UI quality, and unspecified requirements. Therefore “every input” means **every input covered by the formal specification under its assumptions**, not all properties of the whole deployed service. It is a research prototype with significant proof effort and changing APIs, not a general replacement for tests.

## 2. GitHub Spec Kit: specification orchestration, not a formal verifier

[S3–S4] directly establish a maintained GitHub-owned open-source toolkit. The repository describes structured processes, reusable templates, documented outcomes, integrations, extensions, quality gates, presets and workflows. At retrieval it showed release **1.5.1** and latest short commit **`571736d`**. The README and quickstart do not display a reliable publication/update date; retrieval is **2026-12-29**.

The quickstart's full feature flow is:

1. A project constitution.
2. A feature specification from natural-language “what and why.”
3. Clarification of underspecified behavior.
4. A technical plan and stack.
5. A custom requirements-quality checklist.
6. Dependency-ordered tasks.
7. Read-only cross-artifact analysis of conflicts/gaps/ambiguities.
8. Agent implementation.
9. Convergence against the spec, plan and tasks, creating more tasks for gaps.

Important exact distinctions in [S4]:

- Invoke skills separately and **“review the result before moving to the next step.”**
- “Unit tests for your requirements” means a **reviewer-owned requirements-quality checklist**, not executable evidence that the implementation meets a theorem. Checked items do not mean implementation work is complete.
- Implementation reads checkbox state and asks before proceeding with incomplete checklists; custom checklists remain reviewer-owned.
- `converge` checks the codebase against the artifacts and loops with implementation, but once converged the guidance is **“proceed to review or open a PR.”** It does not explicitly retire human implementation review.

**Actual checks:** useful agent/harness-based consistency and completion checks, plus project-specific tests and configurable external gates. Neither source establishes a deterministic independent proof checker for natural-language intent, mathematical soundness of convergence, or protection against an agent weakening specs/tests. This is an excellent *front-end process pattern* for a many-verifier architecture, not evidence that generated tests or an LLM evaluator alone enforce the approved intent.

**Artifacts:** constitution, `spec.md`, `plan.md`, `tasks.md`, requirements checklists, project workflow configuration and generated code. The running example **Taskify** is a small team-productivity tutorial, with an example .NET Aspire/Postgres/Blazor plan. The README also offers a Vite/vanilla-JavaScript/SQLite example. Neither is a demonstrated deployed customer service. A repository link named “How Spec Kit uses Spec Kit” is visible, but that linked page was not inspected, so its detailed dogfooding claim is not verified here.

**Language connection:** the CLI's Python implementation is not the generated app's required language. Plans select the implementation stack. The reviewed examples show cross-stack orchestration; they do not establish TypeScript proof support or a formal language-semantics guarantee. TypeScript projects could use a specification/agent workflow without that implying TypeScript verification. No language-specific verifier details are evaluated.

## 3. Kiro Specs: explicit requirements plus generated PBT, not proof

[S6] is updated **August 4, 2026**; [S7] is updated **December 15, 2026**. Both are first-party Kiro documentation, retrieved Dec. 29.

Kiro's persisted specification has three central files:

- `requirements.md` (or `bugfix.md`) for user stories/acceptance criteria or bug analysis;
- `design.md` for architecture, data flow, error handling and testing strategy;
- `tasks.md` for executable implementation tasks and progress.

The docs describe requirements-first and design-first feature variants and a Markdown Review interface for comments on precise passages. They distinguish **Quick Spec**, which produces all three artifacts **without approval gates**. For an intent-approved development workflow, the full review-bearing path is the relevant pattern; Quick Spec should not be casually treated as equivalent to approved intent.

[S6] describes extracting properties from **EARS-formatted natural-language requirements**, mapping properties to original requirements and linked tasks, generating randomized inputs, running them against the implementation, and shrinking failures to smaller reproductions. Failures can prompt changes to code, tests, or requirements.

**This is not a formal proof system.** The documentation says, “While not formal verification, PBT provides evidence for correctness,” and explicitly explains that passing tests do not guarantee absence of bugs. A universal-sounding property is a statement being tested, not an exhaustive proof over its input domain. Property quality, generators, external-service modeling and nondeterminism remain limits.

**Material gate limitations:**

- PBT is **optional by default**; completion of required tasks does not inherently certify every optional test.
- Current capability tables put PBT in the **IDE only**, not CLI/Web/Mobile, even though feature specs themselves span those surfaces.
- The doc allows adjusting a failing test or refining a requirement. For immutable approved-goal enforcement, changes to those artifacts would need a separate human approval policy; the reviewed page does not prove that policy is enforced.
- A generated property and an implementation may share the same misinterpretation. An executable independent test runner helps, but is not equivalent to independent requirements adequacy.

**Production and languages:** these docs contain generic application examples, not a named deployed production system with traceable test artifacts. They do not provide a language compatibility matrix or name supported TypeScript PBT libraries, so neither is asserted here. This is empirical workflow evidence, not a TypeScript verifier.

**Unverified lead:** the exact separately named **`spec-validator`** was not verified in the selected direct sources. Do not relabel Kiro's documented PBT capability as a formal `spec-validator`, nor infer an SMT/proof checker from the product's use of words such as “formalize,” “correctness,” or “universal properties.”

## 4. Tessl discourse: useful, but counterevidence to the strongest no-code-review claim

[S5] is **Patrick Debois, October 29, 2025**, “Spec-Driven Development: 10 things you need to know about specs,” on Tessl's own site. It advocates the shift from implementation micromanagement to intent and requirements delegation, treating specs as versioned, living artifacts. It distinguishes functional specs, agent identity specs, workflow specs, and usage/knowledge specs, placing Tessl particularly in the latter category.

It also supplies unusually valuable negative evidence:

- Markdown and related spec conventions remain prompt engineering and are model-sensitive; interchange and context-window overload are real issues.
- Stable regeneration is hard; different agents/models can produce different implementations from the same spec.
- On code review: **“Short answer: yes, absolutely, review is crucial.”** It says someone still needs to judge whether generated implementation makes sense, is maintainable and follows practices.
- It recommends tests in specs, and suggests that implementation and testing agents should have different perspectives (a different LLM or identity), while saying both can miss cases and human oversight remains necessary.
- The discussion notes broad language/model dependence, giving Python/JavaScript versus COBOL as examples; it offers no formal TypeScript guarantee.

This is a named person's first-party position on the workflow and separation of concerns, **not** proof of an implemented Tessl gate, a formal proof system, or a named production deployment. The article's dates should not be treated as a statement about every Tessl product's capabilities in Dec. 2026. Tessl Framework/Registry product maturity and deployment evidence were not established by the cited article. Within this comparison, it is weaker than the three finalists but should remain in the evidence base to avoid attributing “no review needed” to Tessl.

## Implications for an intent-approved, many-verifier architecture (analysis, not product claims)

1. **Put humans at intent and trust-boundary approval.** PDD's traceable intent map and explicit renewed approval when scope/assumptions change are the strongest precedent.
2. **Version approved artifacts and prevent goalpost movement.** Bind implementation/proof/test results to the approved spec and source revision. Any agent request to change requirements, assumptions or executable properties should return to human review, not silently make CI green.
3. **Keep distinct evidence classes.** Formal proof under assumptions, empirical test results, model-level results, LLM critique and trusted assumptions must not collapse into one “verified” status. PDD's Proven/Tested/Trusted/Not applicable labels are a useful starting point.
4. **Use independent checkers with complementary scope.** Formal verifiers for suitable code/properties; property tests and boundary/integration/end-to-end tests for execution and outside-world assumptions; ordinary compilation/static checks; agent reviewers for coverage gaps. Agent critique is not a substitute for a proof checker, and tests remain essential.
5. **Treat spec adequacy as a separate unsolved obligation.** Clarification, cross-artifact analysis, adversarial review and mutation checks help identify vacuous/weak goals, but none automatically proves that a human's full intent has been captured.
6. **Do not infer deployment assurance from the development loop.** Async liveness, performance, UI behavior, external services and operational invariants need their own evidence. Nothing here supports a claim that TScert or any single verifier replaces tests.

## Seven direct-source ledger

All retrieved **2026-12-29**. Search results / AI Overview are intentionally not citations.

### S1: Microsoft Research case study
- **Title:** Formally verifying agent-written full-stack web apps with PDD Kit
- **URL:** https://www.microsoft.com/en-us/research/blog/formally-verifying-agent-written-full-stack-web-apps-with-pdd-kit/
- **Publication:** November 5, 2026.
- **Evidence:** Named authors and collaboration; Pet Store Rust/Verus login walkthrough; intent/spec sign-off; generated implementation/proof; trusted-boundary tests; mutation checks and CI; explicit no exhaustive line-by-line review; precise limitations.
- **Artifact/deployment strength:** displayed contracts and detailed first-party demonstration; no linked Pet Store proof repository/actual PR/CI run identified on the reviewed page; no external deployment established.

### S2: PDD Kit repository
- **Title:** githubnext/pdd-kit: Proof-Driven Development Kit
- **URL:** https://github.com/githubnext/pdd-kit
- **Date:** undated README; current state retrieved Dec. 29, 2026; release 0.0.20 and latest short commit 74543c6 observed.
- **Evidence:** Human approves rules, agent proves plan, checker and tests run, CI integration; multiple language/proof backends; explicit research-prototype warning, rule/assumption limits and evidence labels; self-dogfooding claim.
- **Caution:** mutable `main`; language matrix is a support claim, not a backend-by-backend capability audit. No installation or execution performed.

### S3: Spec Kit repository
- **Title:** github/spec-kit: Spec Kit
- **URL:** https://github.com/github/spec-kit
- **Date:** undated README; retrieved Dec. 29, 2026; release 1.5.1 and latest short commit 571736d observed.
- **Evidence:** Structured agent processes, integrations and customizable quality gates/workflows; constitution/spec/plan/tasks/implement/converge flow; human review each result.
- **Caution:** no mathematical proof checker or named external production deployment established. Community catalogs are explicitly not audits/endorsements.

### S4: Spec Kit workflow documentation
- **Title:** Spec-Driven Development Quickstart
- **URL:** https://github.github.io/spec-kit/quickstart.html
- **Date:** no publication/update date visible; retrieved Dec. 29, 2026.
- **Evidence:** Taskify tutorial; full command flow; reviewer-owned requirements checklists; analyze consistency; implementation gate; convergence loop then review/PR.
- **Caution:** requirements “unit tests” are checklists, and convergence is not a formal proof.

### S5: Tessl first-party discourse
- **Title:** Spec-Driven Development: 10 things you need to know about specs
- **URL:** https://tessl.io/blog/spec-driven-development-10-things-you-need-to-know-about-specs
- **Author/date:** Patrick Debois, October 29, 2025.
- **Evidence:** Shift from implementation to intent; structured requirements and versioned specs; separate implementation/testing perspectives; explicit continued code/human review; model/language/context/regeneration limits.
- **Caution:** discourse, not demonstrated formal checker, deployment or current product feature audit.

### S6: Kiro empirical correctness documentation
- **Title:** Correctness with Property-based tests
- **URL:** https://kiro.dev/docs/specs/correctness/
- **Updated:** August 4, 2026.
- **Evidence:** EARS → executable properties → random input testing and shrinking; traceability; explicit not-formal-verification statement; weak property risk; tests optional by default; IDE-only capability table.
- **Caution:** no exhaustive proof or guarantee of bug absence; no specific language matrix or named deployment in the reviewed document.

### S7: Kiro spec artifact/workflow documentation
- **Title:** Specs
- **URL:** https://kiro.dev/docs/specs/
- **Updated:** December 15, 2026.
- **Evidence:** requirements/design/tasks files; review UI; feature/bugfix workflow; cross-surface support; Quick Spec explicitly without approval gates; optional subtasks do not count toward required task completion.
- **Caution:** workflow “formalization” is not mathematical formal verification; no named production deployment in the reviewed document.

## Not verified / preserved gaps

- Exact `spec-validator` project identity and any separate formal-analysis functionality.
- Public runnable Pet Store proof artifact, immutable proof-check logs, and actual PR/CI links; none identified on S1's reviewed page.
- Named external production use of the complete intent-approved, minimal-implementation-review workflow for any finalist.
- Equal maturity/feature coverage of PDD Kit's newer proof backends; no backend execution or independent reproduction.
- Specific Kiro TypeScript PBT library/language support and gate-enforcement guarantees beyond the documented workflow.
- Tessl Framework/Registry implementation/deployment state as of Dec. 29, 2026, beyond the cited discourse.
- Detailed Spec Kit self-dogfooding linked from README; visible link only, not opened.

**Evidence boundary:** seven direct sources support this comparison of three workflow finalists plus Tessl counterevidence. This is not an exhaustive ecosystem survey or an independently reproduced verification result.
