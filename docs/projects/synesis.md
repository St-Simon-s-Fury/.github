# Synesis — the generic agent execution harness

**Layers 2 and 4 · [Repository](https://github.com/St-Simon-s-Fury/Synesis) · [System map](../../README.md)**

Synesis answers “what happened during this assignment?” It accepts a workspace assignment, a pinned domain package, approved input references, and resource limits. It manages sessions, prepares bounded model context, schedules work, supervises instrument processes, and returns run status and result references. Its interfaces should work equally well for editing a document or reviewing a contract.

The assignment defines the maximum authority. Synesis resolves permitted capabilities against the registry, checks data restrictions at both tool and model gateways, and records the versions actually used. Domain role names are configuration: loading a “reviewer” role does not grant human review authority.

**Durability:** persist transitions and invocation receipts independently of client connections. Distinguish cancellation requested from execution confirmed stopped, and a known failure from an uncertain external outcome. Restore a completed result for inspection without regenerating model output. A researcher’s approval of that result is bound to the reviewed version; the workspace separately owns the case decision.

**Repository context:** the inspected local `v0.1.0-alpha.2` Rust implementation documents a single-operator Linux runtime with durable campaign state, a capability registry, supervised workers, and an offline-tested model gateway. Its “campaign” is an execution record; do not assume it is the workspace’s case. Live inference and a real Diakrisis integration were not part of that baseline. The linked organization repository was empty when the architecture inventory was checked (2026-12-08); the local alpha is not evidence of a published release.

See [contracts and failure semantics](../boundaries.md) for what a future implementation, including a C++ one, must preserve.
