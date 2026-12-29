# Verified agent development

Personal learning notes and portable agent skills for a specification-first, many-verifier engineering flow.

**The idea:** people approve behavior and assumptions; agents generate implementation and evidence; independent checkers and real-system tests enforce the agreement. TScert is one possible safety layer, not the entire architecture.

## Start here

1. [Engineering flow](research/engineering-flow.md): how Spec Kit and PDD Kit differ, what engineers actually do, and an optional composition.
2. [Development philosophy](research/philosophy.md): human touchpoints, durable specifications, implementation independence, and the role of tests.
3. [TypeScript landscape, 2026-12-29](research/landscape-2026-12-29.md): tools, sources, maturity, and production-evidence qualifications.

## Portable skills

- [proof-driven-engineering](skills/proof-driven-engineering/SKILL.md): turn an approved requirement into an explicit evidence plan and a bounded implementation/verification loop.
- [formal-verification-research](skills/formal-verification-research/SKILL.md): evaluate verifier claims, source/runtime correspondence, and production maturity.

Each skill has a standard `SKILL.md` with YAML frontmatter and linked templates. Copy the relevant skill directory into the skills location supported by your coding agent, after reviewing it. Installation and discovery conventions differ between agents. These skills are instruction-only: no scripts, token setup, package installation, or CI jobs are executed automatically. They do not grant permissions.

[Evaluation prompts](evaluations/README.md) are provided; forward skill evaluation is not yet run. Static checks validate frontmatter, links and publication hygiene, not agent effectiveness or application correctness.

## Scope and evidence discipline

Both frontend and backend TypeScript are in scope. Separate code proofs, model proofs, bounded checks, sampled tests, runtime enforcement and trusted assumptions. A checked formal model is not automatically a proof of the JavaScript that ships.

Research is dated, based on public sources, and not a production qualification of any tool. No verifier was installed or independently rebuilt for this survey. No upstream source code or vendor skills are bundled. Follow the original projects' licenses if you obtain their code.

## Layout

```text
research/       Original synthesis and public-source references
skills/         Two instruction-only skills and self-contained templates
evaluations/    Representative requests and near-misses; no fabricated test results
```
