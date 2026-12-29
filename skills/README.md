# Portable research and engineering skills

**2026-12-29.** These are two original, instruction-only skills. They are not copies of upstream vendor skills, proof checkers, executable adapters, or an installed PDD Kit/Spec Kit integration.

| Skill | Use it for | Templates and references |
| --- | --- | --- |
| [proof-driven-engineering](proof-driven-engineering/SKILL.md) | Bounded implementation or refactoring against approved behavioral contracts, with requirement-to-evidence reporting. It calls for an actual independent checker when authorized; an agent's judgment is not a proof. | [Behavior contract](proof-driven-engineering/assets/behavior-contract.md), [evidence matrix](proof-driven-engineering/assets/evidence-matrix.md) |
| [formal-verification-research](formal-verification-research/SKILL.md) | Dated tool/adoption research that separates documentation, source inspection, proofs, model checks, tests, trusted assumptions, and deployment evidence. It does not claim an implementation has been verified. | [Research-note template](formal-verification-research/assets/research-note.md), [source-review checklist](formal-verification-research/references/source-review-checklist.md) |

## Use and discovery limits

Start by reading the selected `SKILL.md` and its linked assets. Follow your agent host's documented skill-loading process, preserving the directory layout and relative links. Explicitly supplying the skill as context is an option when automatic discovery is unavailable; it still does not validate compliance.

Cloning this repository does not establish that any host will discover, register, or activate these skills. No cross-agent installer, plugin manifest, MCP configuration, executable helper, or bundled verifier is supplied. Host-specific installation and automatic discovery have not been tested. The skills grant no permission to install tools, change accounts, publish, deploy, or remove meaningful tests.

PDD planning/proving/shipping is an **optional upstream integration**, not an installed capability here. Spec Kit skills orchestrate specifications and implementation work; they are not proofs. Neither toolkit is a prerequisite for these local instructions, and no Spec Kit-to-PDD chain is required. See the [dated tools and integration guide](../research/tools-and-integrations.md) for the layer distinctions, limitations, and source ledger. Its primary references include [PDD Kit](https://github.com/githubnext/pdd-kit), the [pinned architecture](https://github.com/githubnext/pdd-kit/blob/74543c6415e80b6c2c367ef8100eaeee650cc80d/docs/agent-guides/architecture.md), and the [Spec Kit quickstart](https://github.github.io/spec-kit/quickstart.html), which is an unpinned documentation snapshot.

## Evaluation status

[Evaluation prompts and expected behaviors](../evaluations/README.md) are prepared, but forward/clean-context evaluations have **not been run**. Static checks of Markdown, links, and front matter do not show reliable agent adherence, sound proofs, successful tool invocation, or production readiness. No verifier installation, proof rebuild, runtime boundary test, or end-to-end host integration is claimed by these files.

When using either skill, record what actually ran, on which artifact and revision, with what assumptions or bounds. Preserve the difference between a code proof, a model result, sampled execution, an upstream CI observation, an author claim, and independent reproduction. Report unrun checks as unrun.
