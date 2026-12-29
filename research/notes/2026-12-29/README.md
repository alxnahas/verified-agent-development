# Detailed research, 2026-12-29

These are original public-source research notes behind the [landscape](../../landscape-2026-12-29.md), not reproduced verifier runs. Findings preserve their original inspection dates, source revisions, caveats, and source ledgers. Private workspace paths and operational receipts are not included.

| Dossier | What it preserves |
|---|---|
| [Spec- and proof-driven agents](spec-driven-agents.md) | PDD Kit, Spec Kit, Kiro Specs, Tessl, human approval, and actual versus claimed independent checking |
| [Direct TypeScript/JavaScript verifiers](typescript-verifiers.md) | TScert, esverify, VerifyScript, formver-ts, semantics/trust boundaries, and concrete CI evidence |
| [Verified source and prover models](verified-codegen.md) | Dafny-to-JavaScript, LemmaScript's Dafny/Lean routes, numeric/heap assumptions, and a published ESLint case study |
| [State models and actual-code replay](state-models.md) | Quint, checking modes, two TypeScript replay bridges, and Folio's real-module adapters and simulated environment |
| [TScert source-quality review](tscert/README.md) | Proof-chain inspection, axiom guards, translation/library trust, test controls, census, CI, and upstream-adoption qualifications |

The [integration guide](../../tools-and-integrations.md) separately explains skills, MCP, command-line adapters, and proof backends. The [catalog](../../tool-catalog.md) provides one navigation point for the repositories and case studies.

## Evidence boundary

The research was read-only: public documentation, source/configuration inspection, publication metadata, observed public CI, and a reachable case-study landing page. No packages were installed or repository scripts, verifiers, proof builds, or live record-creating application tests run. A configured check is not necessarily an observed successful check; observed success is not independent reproduction. Recommendations are analysis, not product guarantees.
