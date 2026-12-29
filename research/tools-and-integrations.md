# Skills, tools, and proof integrations

**Research date: 2026-12-29.** This is an original guide to existing public-source research, not bundled upstream software or an installation report. [PDD Kit](https://github.com/githubnext/pdd-kit) describes itself as a research prototype. Its optional planning/proving/shipping integration is not installed or provided by this repository. The two [local skills](../skills/README.md) are instructions only. No upstream code, installer, verifier, or agent integration was run for these findings. [P01]

PDD-specific documentation below is pinned to **`74543c6415e80b6c2c367ef8100eaeee650cc80d`**. The [source ledger](#source-ledger) distinguishes those documents from the unpinned Spec Kit quickstart. Documentation establishes the described interface, not successful execution or production maturity.

## Keep five layers separate

| Layer | What it supplies | What it does not establish |
| --- | --- | --- |
| **Skill: instructions** | Workflow text telling an agent how to plan, review, invoke checks, and report evidence. This includes PDD skills and the two local skills. | A skill is not a running tool, permission to act, or a proof verdict. Agent compliance and discovery need separate evaluation. |
| **MCP exposure: transport and invocation** | A host-visible tool interface to a local process or remote service. PDD's local stdio server exposes structural search; `pldb` is a separate remote paper-search service. | A connected MCP server does not mean a verifier ran or a property holds. MCP is not the proof authority. |
| **CLI/backend: execution** | The `pdd-kit` command selects and invokes backends, checks artifacts, and can manage pinned proof tools. Skills call it through the agent's shell. Native adapters can expose search without MCP. | A wrapper, successful setup, or process exit alone is not a universal correctness result. Inspect the actual verdict and checked scope. |
| **Formal checker: proof authority** | Lean, Verus, F*/Pulse, Gobra, or a model checker checks the specified obligations using its own semantics and trusted components. | It does not decide whether the requirements express intent or automatically establish correspondence to an arbitrary deployed system. |
| **Independent boundary tests: execution evidence** | Separately designed checks of real entrypoints, runtime behavior, dependencies, persistence, UI, or model-to-code traces. | Passing samples do not prove all executions. Tests sharing the generated spec or translator may share its mistakes. |

This decomposition follows the documented [architecture][P05] and [backend guide][P03]. Independence has several meanings: a checker distinct from the generating agent, separately designed boundary tests, and an independent reproduction by another evaluator are not interchangeable.

## Upstream PDD skills and workflow

The pinned architecture routes requests through `pdd-kit-manual` to planning, proving, or shipping. The Claude Code and Kiro CLI guides describe these instruction roles: [P02] [P05] [P06] [P07]

| Upstream skill | Documented role and review boundary |
| --- | --- |
| `pdd-kit-manual` | Routes the request, including a smaller direct path for one small, pure function. A separate plan is not mandatory for every request. |
| `pdd-plan` | Clarifies intent, chooses backends, writes contracts and examples, and uses two agent reviewers before human approval. Plans and supporting research live under `plans/` and `research/`. |
| `pdd-prove` | Implements or repairs code and proofs against approved rules. Two adversarial agents seek counterexamples. A material spec change returns for approval, rather than silently weakening the goal. The formal checker, not those agents, supplies the proof verdict. |
| `pdd-ship` | Adds proof checks to build and CI. Generated workflow configuration is not evidence that CI has executed it. The workflow guide also includes CI wiring at the end of proving. |
| `pdd-setup` | Prepares a proof backend. Tool installation is not proof checking. |

The integration guides also list backend guidance such as `verus`, `lemmascript-typescript`, `pulse-c`, `pulse-csharp`, and `tla`; Lean helpers (`lean4`, `lean-proof`, `lean-mwe`); Pulse/F* helpers; and research/artifact-writing helpers such as `pl-research`, `create-plan-artifact`, and `pdd-voice`. These are examples from the documented skill inventory, not proof tools or a complete language-support matrix. Use the backend guide for that matrix, including Gobra. [P03] [P06] [P07]

A practical use of this workflow is to review the behavior, input domain, assumptions, and excluded obligations before implementation. The final report should retain separate **proven**, **tested**, **trusted**, and **out-of-scope** entries. Two reviewers agreeing can improve a specification; it does not prove its adequacy. Two adversaries failing to find a defect is not independent reproduction. [P01] [P02]

## MCP, CLI, and native-adapter surfaces

PDD is documented as one core with thin agent adapters, not a different prover for each agent. The key paths are: [P02] [P05]

- Agent instructions lead to `pdd-kit tool` and a selected backend, then to that backend's pinned checker.
- Atomic, Pi, OpenCode, and Amp expose `ast_grep` as a native tool. Here, “native” means an agent integration surface, not a proof guarantee. Structural search uses PDD's Rust native module.
- Other documented agents receive `ast_grep` through `pdd-kit mcp`, a local stdio MCP server. Do not describe this search endpoint as a generic MCP proof service.
- `pldb` is a separate, read-only remote MCP paper catalog. Finding a paper or invoking search does not check a proof.

The [installation guide][P04] documents extensions/packages for Atomic, Pi, and Gemini CLI; plugins for Claude Code, Codex, Copilot CLI, Droid, OpenCode, and Amp; and a Kiro CLI power. Installation changes user-level command and agent configuration. Proof tools install separately, potentially on first use. A verification request can later add contracts, proofs, tests, plans, research, and CI files to a project. Neither cloning these notes nor reading a skill performs those operations.

### Two concrete adapter examples

| Adapter | Documented exposure and discovery | Important limitations |
| --- | --- | --- |
| **Claude Code plugin** | Skills, a local `pdd-kit` MCP server, and remote `pldb`. The structural-search tool is named `mcp__plugin_pdd-kit_pdd-kit__ast_grep`. The guide describes checking plugin details and MCP connection listings after restart. | A loaded plugin or connected server is only integration evidence. Optional progress/status UI is not the proof verdict. The `/pdd-status` mod is documented as checked with Claude Code 2.1.346, can be disabled by host modes/settings, and was not tested on Windows in this guide. [P06] |
| **Kiro CLI power** | A power is Kiro's plugin form. The guide describes activation on words such as “prove” or “verify” and discovery through `/powers` in a new chat. It supplies skills plus local search MCP and remote `pldb`. | Setup supports this power on macOS/Linux, not Windows. Search requires absolute project paths because the server does not receive the project directory. Kiro has no status line; `/pdd-status` uses a model turn to run and relay progress, so it is not an unmediated checker report. [P07] |

These are upstream descriptions, not discovery checks performed here. Consult the pinned setup and adapter guides before choosing an integration. This guide deliberately supplies no installer snippets, plugin manifests, server configuration, or executable adapters.

## What the proof backends actually cover

The following is the pinned backend guide's support claim, not an independent compatibility test. Acceptance depends on the unit's supported language fragment and tool checks. [P03]

| Input or subject | Documented path | Boundary to retain in a report |
| --- | --- | --- |
| Native Lean | Lean through the project's Lake package, without a separate PDD backend. | Name the checked targets, theorem statements, assumptions, and toolchain. Installing Lean checks nothing. |
| Rust | `verus`, in place. | Contracts and accepted functions, trusted external specifications, and release/proof build correspondence still matter. |
| TypeScript | `lemmascript`, using LemmaScript to translate TypeScript and `//@` contracts to Lean. | “In place” does not establish a proved ECMAScript-to-Lean semantics-preservation theorem. Check supported constructs and source/runtime correspondence. |
| C | `pulse-c`, using PAL annotations with Pulse/F*. A refused construct can require a Pulse rewrite extracted back to C. | Distinguish code accepted in place from a rewrite/extraction chain and its compiler/build assumptions. |
| C# | `pulse-csharp`, using `palcs` and Pulse/F*. | Retain translation assumptions and production-build checks, including annotation removal. |
| Go | `gobra`, for self-contained accepted packages and contracts. | The guide requires Go 1.24+, a 64-bit target, and a restricted subset. Proof checks and ordinary Go test execution are separate. |
| Protocols or state machines | `tla`, a TLA+ model explored by TLC, with model-to-code crosschecks; Apalache is also exposed. | A checked model is not a proof of implementation refinement. Record configurations, bounds, completeness, and the actual trace/test connection. |
| Unsupported code, such as Python in this matrix | No implementation backend. | Keep it trusted with tests or explicitly unchecked, not proven by association with a nearby model. |

The documented routing first respects an explicit plan or unit choice, then considers subject, native Lean, in-place acceptance, a state-machine model, or a trusted boundary. Language-level defaults may fall back when a tool rejects a unit; an explicit unit/plan backend choice must stop with a reason rather than silently switch. Project choices can be recorded in `.pdd-kit/backends.json`. [P02] [P03]

For TypeScript semantic and maturity qualifications, see the [dated landscape](landscape-2026-12-29.md). This guide did not re-audit LemmaScript or verify the translator. For any pilot, record the actual PDD revision, checker/toolchain versions, source revision, contracts, and checked targets. The PDD documentation pin is not a substitute for recording the tools actually used.

### Trust gates and named artifacts

The backend guide documents `.github/pdd-kit/trust-gate.mjs` for in-place backends. It accounts for reported assumptions using `// TRUSTED:` explanations, refuses specified proof escapes, and checks aspects of correspondence between proof inputs and release builds. This is documented enforcement, not an implementation audit performed here. A justified trust account records why an assumption is accepted; it does not prove that assumption true. [P03]

Named artifacts include Rust `src/verus_specs.rs`, C `pal_specs.h`, C# `PalSpecs.cs`, Go `gobra_specs.gobra`, TypeScript tests and generated Lean/Lake files, and colocated `<Module>.model/` directories with TLA+ configuration and `crosscheck/` material. Do not replace these chains with a generic “verified” badge. TLA+ has no corresponding in-place trust gate in this guide. Its documented CI policy rejects violations, errors, and unchecked runs. [P03]

## Read the evidence at its actual strength

| Evidence kind | Defensible interpretation |
| --- | --- |
| **Code proof** | The identified checker accepted the stated obligations for the identified artifact and domain, under recorded semantics and trusted components. Do not infer all product behavior or release identity. |
| **Model proof** | A theorem holds for a formal model under its assumptions. A separate implementation correspondence argument is still needed. |
| **Model checking** | State whether exploration is bounded, exhaustive only for a finite configuration, or incomplete. TLC's documented `PASS`, `COUNTEREXAMPLE`, `UNCHECKED`, and `ERROR` outcomes differ. Timeout or a depth-limited incomplete run is not a pass. An Apalache invocation alone establishes neither its bounds nor its result. |
| **Sampled tests and trace replay** | The named examples or traces passed in the recorded environment. Boundary tests should exercise the actual entrypoint and dependencies; they do not become universal proof through association with a model. |
| **Trusted assumptions** | Dependencies, extern contracts, translator/compiler behavior, or environment facts remain relied upon. Comments and trust gates make them reviewable, not mathematically discharged. |
| **Observed CI** | A particular workflow/run reports a result at a revision. Inspect what it checked. Observing it is not independently rebuilding it; no new CI run was inspected for this guide. |
| **Author claim or documented capability** | The publisher describes support or an outcome. This guide's PDD integration/backend matrix is in this category, grounded in pinned documentation. |
| **Independent reproduction** | Another evaluation actually reran identified checks with recorded artifacts, versions, scope, and results. None was performed here. Static Markdown checks are not verifier or agent evaluations. |

The distinctions above are the reporting policy used in these notes, informed by PDD's reporting and checker documentation and the [local evidence matrix](../skills/proof-driven-engineering/assets/evidence-matrix.md). A useful bounded evaluation would keep meaningful existing tests, select a real unit, approve its contract, run the actual checker only when authorized, and separately exercise its runtime boundaries. That is an evaluation design, not a result reported by this publication.

## Spec Kit and the two local skills

[Spec Kit](https://github.com/github/spec-kit) orchestrates specifications, clarification, plans, requirements-quality checklists, tasks, consistency analysis, implementation, and convergence. Its quickstart describes agent-chat skills, not terminal proof commands. Reviewer-owned requirements checklists are not implementation tests, and “converged” is not a mathematical theorem. The supplied quickstart is an unpinned 2026-12-29 snapshot, so its invocation details should not be treated as immutable. [S01]

There is **no required Spec Kit-to-PDD chain**. PDD can plan independently. Feeding approved Spec Kit artifacts into PDD planning is an optional composition, not an installed or evaluated bridge. Keep one authoritative specification and avoid duplicate implementation loops. See [the engineering flow](engineering-flow.md).

The local [proof-driven-engineering skill](../skills/proof-driven-engineering/SKILL.md) provides a bounded contract/evidence workflow. The local [formal-verification-research skill](../skills/formal-verification-research/SKILL.md) provides a source-assessment workflow. Neither is an upstream PDD or Spec Kit skill, a formal checker, an MCP server, or an adapter. They can guide use of separately available tools, but do not supply them. [Installation, discovery, and evaluation limitations](../skills/README.md) apply even if the Markdown files parse successfully.

## Source ledger

All findings are dated **2026-12-29**. P01-P03 reuse the supplied research copies; P04-P07 were retrieved as the four exact pinned public raw documents for this guide. Links below point to their public, revision-specific documentation. S01 reuses the supplied quickstart copy and has no supplied commit pin. No additional upstream source, implementation, live integration, CI run, or proof build was examined for this guide.

| ID | Public source | Evidence used |
| --- | --- | --- |
| P01 | [PDD Kit README at the pinned revision][P01] | Prototype status, approved-rule limits, reporting labels, language/integration overview. |
| P02 | [How PDD Kit works, pinned][P02] | Planning/proving review loops, backend routing, and connection surfaces. |
| P03 | [Proof backends, pinned][P03] | Accepted-code/model distinction, commands, named artifacts, trust gates, restrictions, and CI policy. Documentation, not reproduced behavior. |
| P04 | [Installation, pinned][P04] | Setup scope, supported agent forms, separate proof-tool installation, and system requirements. No installation performed. |
| P05 | [Architecture, pinned][P05] | Shared core, skill routing, CLI/backend execution, native search, and stdio MCP. |
| P06 | [Claude Code plugin README, pinned][P06] | Skill inventory, MCP names, discovery instructions, and progress UI limitations. |
| P07 | [Kiro CLI power README, pinned][P07] | Power activation/discovery, macOS/Linux scope, search-path requirement, and model-mediated progress. |
| S01 | [Spec Kit quickstart][S01] and [upstream repository](https://github.com/github/spec-kit) | Mutable documentation snapshot used for workflow meaning, not a pinned implementation audit or proof claim. |

[P01]: https://github.com/githubnext/pdd-kit/blob/74543c6415e80b6c2c367ef8100eaeee650cc80d/README.md
[P02]: https://github.com/githubnext/pdd-kit/blob/74543c6415e80b6c2c367ef8100eaeee650cc80d/docs/getting-started/how-it-works.md
[P03]: https://github.com/githubnext/pdd-kit/blob/74543c6415e80b6c2c367ef8100eaeee650cc80d/packages/core/docs/proof-backends.md
[P04]: https://github.com/githubnext/pdd-kit/blob/74543c6415e80b6c2c367ef8100eaeee650cc80d/docs/getting-started/installation.md
[P05]: https://github.com/githubnext/pdd-kit/blob/74543c6415e80b6c2c367ef8100eaeee650cc80d/docs/agent-guides/architecture.md
[P06]: https://github.com/githubnext/pdd-kit/blob/74543c6415e80b6c2c367ef8100eaeee650cc80d/apps/claude-code-plugin/README.md
[P07]: https://github.com/githubnext/pdd-kit/blob/74543c6415e80b6c2c367ef8100eaeee650cc80d/apps/kiro-cli/README.md
[S01]: https://github.github.io/spec-kit/quickstart.html
