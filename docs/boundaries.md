# Project boundaries and durable contracts

[System map](../README.md) · [Example case](case-review.md)

## Who owns which record?

| Record | Writer of record | Meaning |
|---|---|---|
| Program and case | Aletheia workspace | Scope snapshot, research question, source material, owner, allowed work, and review history. A case may span many runs or close without a finding. |
| Assignment and run | Workspace issues the assignment; Synesis owns the run | Assignment fixes the inputs, permitted capabilities, data restrictions, and budget. A run records a particular attempt, including the package, model, tools, and environment actually used. |
| Domain package | Diakrisis, Rhegma, Nous, or another domain author | Reusable expertise and validation criteria at a particular version. Facts about a particular target and revision are attributed case inputs. |
| Invocation | Synesis capability gateway | Requested operation, resolved version, dispatch state, resource usage if known, outputs, and failure or uncertainty. |
| Evidence artifact | Instrument produces it; Tekmerion preserves and verifies it | Addressable content plus provenance. A matching digest establishes identity, not accuracy or impact. |
| Claim and review | Domain supplies its interpretation; workspace records the researcher’s decision | Exact claim, evidence for and against, limitations, reviewer, and disposition. A later review may supersede an earlier one. |
| Submission and award | Aletheia workspace | What was actually sent, correspondence, external disposition, award, and payment. An accepted claim, a paid bounty, and a completed run are separate events. |

Each owner can persist its own data. Other projects keep references and use the owning interface. In particular, a TUI should not write directly to Synesis’s database, and a domain package should not modify a case record.

## Contracts between projects

**Domain package → runtime.** Identify the package and version; declare specialist roles, instructions, skills, supported input types, requested capabilities, and validation rules. Synesis can interpret these declarations without learning what a Solana deployment or a firmware revision means. Executable validation uses the same capability boundary as other instruments. A package update creates a new version; existing runs retain their pin.

**Instrument ↔ caller.** Describe accepted inputs and limits, required environment, instrument identity and version, and versioned result semantics. Distinguish an observation, a completed check with no observation, unsupported input, incomplete measurement, and execution failure. An empty list alone cannot encode those differences. A tool has a human-usable entry point as well as a machine-readable interface.

**Research record ↔ workspace.** Link case, assignment, runs, claims, counterevidence, decisions, and submissions by stable identifiers. Artifact references include their schema version, digest, and access scope; the workspace must distinguish an inaccessible artifact from a missing one. Preserve the version of an interpretation as well as the bytes it interprets. Historical decisions remain readable when the current instrument no longer exists.

## Capability infrastructure and environments

Layer 4 is a logical part of the Synesis execution boundary. A registry lists what is available; a grant determines what a particular assignment may use. The tool gateway checks that grant and the requested environment before dispatch. The model gateway applies the same assignment’s data and cost constraints before context leaves the runtime. Neither a domain suggestion nor text returned by a tool grants additional authority.

Layer 6 owns where an invocation can run. A local process for reviewed inputs, a disposable isolated VM, and a separately managed laboratory have different trust and resource boundaries. An instrument declares its requirements; the supervisor selects an eligible environment or rejects the invocation. Laboratory equipment remains under its operator’s control. A model provider or external analysis service is a data recipient, not a local worker.

The gateway records dispatch before handing off work. If the worker disappears after dispatch, record an **unknown outcome** rather than silently repeating the operation. Record actual costs separately from estimates; a missing usage receipt does not mean zero cost. If evidence storage fails, preserve the run status and mark evidence incomplete. A review cannot cite an artifact that has not been committed.

## Evidence, telemetry, and knowledge

Run logs and metrics help operators diagnose the platform. A reviewed claim instead cites preserved artifacts and the conditions under which they were produced. Losing a dashboard must not invalidate those citations. Reviewed lessons may later enter [Mneme](projects/horizon.md), retaining their source references, applicability, and visibility limits. Draft agent notes do not automatically become organizational knowledge.

## C++ and release boundaries

Modern C++ is the preferred first-party implementation language for the target design, including native instruments, the runtime, and Aletheia’s desktop client (Qt is a natural fit). Existing implementations can interoperate through the same contracts; this choice does not assert that they are written in C++ today.

Within one release unit, use ordinary typed C++ APIs. Between independently released projects, prefer supervised processes and versioned messages or artifacts. Avoid making compiler flags, STL layouts, exception handling, or allocator ownership part of the SSF-wide interface. Where same-process performance is necessary, use a small versioned C ABI with explicit buffer ownership. Preserve old format readers or versioned transformations so historical evidence can still be interpreted.
