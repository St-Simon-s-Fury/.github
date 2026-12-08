# Other proposed SSF projects

[System map](../../README.md) · [Organization repositories](https://github.com/orgs/St-Simon-s-Fury/repositories)

These names from the original architecture describe possible independent responsibilities. No standalone organization repository was confirmed for any of them in the December 2026 inventory. Their placement below is a design proposal, not an implementation or dependency claim.

| Project | Placement | Useful output and boundary |
|---|---|---|
| **Optikon** | Layer 5 · program analysis | Structural program facts with source or binary identity and analysis limitations. Where [SAT](sat.md) reports a ruleset observation, Optikon could supply lower-level facts useful to several analyzers. |
| **Chronos** | Layer 5 · replay and comparison | A comparison of recorded inputs, environment versions, and results. Distinguish retrieval of the historical record from a fresh execution; record nondeterminism explicitly. |
| **Metron** | Layer 5 · behavioral validation | Measurements against an explicit evaluation protocol, including sample size and comparison conditions. The domain owns why the measured property matters. |
| **Mneme** | Cross-layer · reviewed research knowledge | Attributed lessons with conditions of applicability, counterexamples, and links to case decisions. [Tekmerion](tekmerion.md) preserves artifacts; Mneme preserves revisable interpretations. |

A new domain belongs in Layer 3 if it contributes expertise a generic harness cannot supply. A new instrument belongs in Layer 5 if its operation is useful on its own and its output can be interpreted independently. Neither needs its own scheduler, case database, or desktop.
