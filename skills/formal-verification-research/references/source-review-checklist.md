# Source-review checklist

- What exact property is checked: safety, normal-return functional contract, termination, liveness, refinement, or something else?
- Does the checker inspect original code, generated formal code, an abstract state model, or a manually rewritten example?
- What connects the checked artifact to JavaScript execution and the released/deployed artifact?
- Which parser, translator, compiler, solver/kernel, libraries and extern contracts are trusted?
- Are numbers, aliases, identity, strings, mutation, exceptions, async operations and finite resource limits modeled faithfully on the claimed domain?
- Are unsafe assumptions/skips allowed, audited, or trusted by default? Does successful configuration imply every intended unit is included?
- Is checking sampled, bounded, exhaustive on a finite configuration, or inductive? What does timeout/unknown mean?
- Is an implementation feature actually shipped, a proposal, or a limitation listed as TODO?
- Is a secondary backend equally strong or documented to omit obligations?
- Is the deployment a toy example, adapted study, published artifact, same-author CI integration, independent production use, or verified release provenance?
- Were tests/proofs personally reproduced, or only documented/observed in CI? Record the distinction.
