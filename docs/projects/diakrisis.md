# Diakrisis — blockchain research intelligence

**Layer 3 · [Repository](https://github.com/St-Simon-s-Fury/Diakrisis) · [System map](../../README.md)**

Diakrisis supplies the blockchain knowledge that [Synesis](synesis.md) lacks: protocol models, chain-specific semantics, project instructions, specialist configurations, research methodologies, and criteria for reviewing a contract claim. It interprets observations in the context of a particular version and set of assumptions.

**Unit of knowledge:** a protocol can span multiple deployments, revisions, and specifications. Diakrisis defines how to describe those relationships. The workspace records which ones are established for a particular case and what sources support them. A finding about supplied source is not automatically a finding about deployed code.

**Package example:** a specification-review role receives a pinned source snapshot, specification, and archived observations. Its instructions define how to cite clauses, distinguish stated invariants from inferred ones, and record unresolved assumptions. Its output is a reviewable claim with evidence references and limitations. A researcher can disagree with the interpretation without invalidating the underlying artifacts.

**Rebuild boundary:** the current repository contains Solana-oriented build units, including [`sat`](https://github.com/St-Simon-s-Fury/Diakrisis/tree/main/sat), and existing finding/evidence formats. These are implementation history, not prerequisites for the target design. A separately usable analyzer belongs with [instruments](sat.md); deciding what its observation means for a blockchain claim belongs here. Neither a frozen legacy crate nor a particular tool format is the SSF-wide evidence contract.
