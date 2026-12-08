# SAT — static analysis instrument

**Layer 5 · [Current source in Diakrisis](https://github.com/St-Simon-s-Fury/Diakrisis/tree/main/sat) · [System map](../../README.md)**

SAT is the architectural role for a separately usable static analyzer. It takes a pinned source snapshot, analyzer configuration, and ruleset version. It emits observations with source locations, rule identifiers, coverage limits, and tool identity. Preserve the difference between “supported source checked with no observations” and “source could not be analyzed.”

A researcher can inspect an observation without running an agent. [Diakrisis](diakrisis.md) can explain its relevance to a protocol and request review; SAT does not assign a program disposition or declare a payout-worthy finding. [Tekmerion](tekmerion.md) can preserve the original output even if a future analyzer uses a different representation.

**Repository context:** SAT currently has a build unit in the Diakrisis repository, not a confirmed standalone SSF repository. Independence here means a releaseable instrument contract and direct usability. Repository placement is a separate decision.
