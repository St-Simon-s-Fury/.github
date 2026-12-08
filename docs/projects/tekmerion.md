# Tekmerion — evidence capture and verification

**Layer 5, with a cross-layer archive · Proposed project; no standalone repository confirmed in the [organization inventory](https://github.com/orgs/St-Simon-s-Fury/repositories). · [System map](../../README.md)**

Tekmerion is an instrument researchers and agents can use to preserve and verify evidence. The archive is the durable storage it serves. An invocation may preserve an analyzer result, verify existing bytes against a reference, or retrieve the provenance of an artifact for review.

An evidence reference identifies content, schema version, producer, originating run or human import, and access scope. Keep original bytes and distinguish derived material: a normalized table, excerpt, or report cites its source and transformation. Two identical byte sequences can have the same digest and still have different origins and access rights.

The runtime records invocation receipts automatically; an agent does not have to remember to call Tekmerion for a trace to exist. When preserving an output fails, mark that evidence unavailable or incomplete rather than handing Aletheia a successful citation. Verifying integrity can establish that a reviewer is looking at the recorded bytes; it cannot establish that the producer was correct.

**Ownership boundary:** Tekmerion answers “what material was preserved, where did it come from, and is it intact?” A [domain](diakrisis.md) answers “what does it support?” [Aletheia](aletheia.md) records “what decision did the reviewer make?”
