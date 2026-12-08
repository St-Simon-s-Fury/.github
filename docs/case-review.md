# One case, from assignment to decision

[System map](../README.md) · [Record ownership](boundaries.md)

A researcher asks whether a **previously disclosed** rounding issue is described accurately in an archived smart-contract report. The inputs are a pinned source snapshot, specification, existing observations, and report. This example separates a useful agent task (organizing and checking the evidence) from a domain judgment and from a disclosure decision.

```mermaid
sequenceDiagram
    actor R as Researcher
    participant A as Aletheia workspace
    participant D as Diakrisis package
    participant S as Synesis
    participant G as Capability gateway
    participant T as Tekmerion and archive
    R->>A: Open case with question, input versions and scope
    A->>S: Issue bounded assignment with package reference
    S->>D: Load pinned instructions and criteria
    D-->>S: Specialist role and evidence requirements
    S->>G: Request verification of supplied artifacts
    G->>T: Record invocation and verify approved inputs
    T-->>G: Artifact references and verification result
    G-->>S: Return receipt or explicit failure
    S-->>A: Return claim draft, limitations and run reference
    A->>T: Retrieve cited artifacts for inspection
    R->>A: Accept, narrow, dispute or close the claim
```

Suppose the source revision is known but its correspondence to a particular deployment is undocumented. Diakrisis’s criteria distinguish these two facts. Tekmerion can verify the source bytes without establishing deployment identity. The reviewer can accept the narrower source-level claim and record the deployment question as unresolved. A future case can cite that decision without inheriting a stronger claim than the evidence supports.

**On interruption:** the desktop may disconnect without ending the run. On return, either Aletheia client retrieves status by run ID. If an instrument’s outcome is uncertain, that status and any missing evidence remain visible to the reviewer. A new attempt gets its own invocation record.

**On disclosure:** for a new finding, the researcher records the report version actually submitted and the program’s later disposition. Closing as a duplicate does not erase the technical finding. Approval does not imply submission; an award does not imply payment. For this historical example, record the known prior outcome without initiating a new submission.
