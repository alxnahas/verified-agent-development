# Research

Public-source research and original synthesis, dated **2026-12-29**. Start with the overview, then follow the evidence for the parts you want to try.

## Overview

- [Development philosophy](philosophy.md): human touchpoints, durable specifications, independent checking, and the role of tests.
- [Engineering flow](engineering-flow.md): Spec Kit, PDD Kit, and why using both is optional.
- [TypeScript landscape](landscape-2026-12-29.md): comparison, maturity, and production-evidence qualifications.
- [Tools and repository catalog](tool-catalog.md): the projects, packages, case studies, and documentation reviewed.
- [Skills, MCPs, and integrations](tools-and-integrations.md): what orchestrates the agent, what exposes tools, and what actually checks a proof.

## Detailed evidence

[The dated research dossiers](notes/2026-12-29/README.md) preserve the deeper findings behind the synthesis:

- Specification- and proof-driven agent workflows.
- Direct TypeScript and JavaScript verification.
- Verified-source compilation and TypeScript-to-prover routes.
- State models, model checking, and actual-code replay.
- TScert's Lean proof chain, source translation boundary, tests, CI, and adapted benchmarks.

## Reading the claims

Separate **proved**, **model-checked**, **tested**, **trusted**, and **not established**. Source inspection and a publisher's passing CI are not an independent proof rebuild. A theorem about a model does not automatically cover shipped JavaScript, a browser, a database, or a deployed service.

The survey did not install verifiers, execute downloaded repository code, or reproduce proof builds. Short upstream quotations and source links are evidence, not bundled vendor implementations or installation authorization. Tool behavior and maturity can change after the research date.
