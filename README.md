# St. Simon’s Fury — architecture

St. Simon’s Fury (SSF) is an internal security research organization. The team reviews software, evaluates evidence, reports vulnerabilities through the appropriate disclosure programs, and tracks bounty income against the cost of the research. Its users are its own researchers.

**Aletheia owns the case. Synesis owns the run. A domain supplies expertise. An instrument performs a measurement. A researcher decides what SSF can claim.** These are the boundaries the projects should be able to keep even as tools, models, languages, and interfaces change.

## System at a glance

This is the **target architecture**. Numbers identify responsibilities, not stages that must execute in order. Follow the arrows for the handoffs: the intelligence layer supplies the runtime with expertise; instruments are separately usable programs. The archive is shared storage, whereas Tekmerion is the instrument that captures and verifies evidence.

```mermaid
flowchart TB
    UX["1 · Aletheia workspace<br/>Desktop and TUI · case record · human review"]
    RUN["2 · Synesis runtime<br/>sessions · scheduling · recovery"]
    DOM["3 · Research intelligence<br/>Diakrisis · Rhegma · Nous"]
    GW["4 · Capability infrastructure<br/>registry · policy · gateways · supervision"]
    INS["5 · Independent instruments<br/>Ataxia · SAT · Tekmerion"]
    ENV["6 · Execution environments<br/>local workers · isolated VMs · managed labs"]
    ARCH[("Evidence archive<br/>artifacts and provenance")]
    MODEL["Approved model providers<br/>local or hosted"]

    UX -->|approved assignment| RUN
    DOM -->|versioned expertise package| RUN
    RUN -->|result references and run status| UX
    RUN -->|bounded request| GW
    GW -->|authorized invocation| INS
    GW -->|approved context| MODEL
    INS -->|execute within assigned environment| ENV
    GW -->|automatic invocation receipt| ARCH
    INS -->|evidence via Tekmerion| ARCH
    UX -->|retrieve by reference| ARCH

    classDef workspace fill:#4b3483,color:#fff,stroke:#ac9cce
    classDef runtime fill:#244979,color:#fff,stroke:#85a4cc
    classDef domain fill:#704922,color:#fff,stroke:#c49b71
    classDef instrument fill:#215c51,color:#fff,stroke:#79b2a7
    class UX workspace
    class RUN,GW runtime
    class DOM domain
    class INS instrument
```

GitHub renders this diagram inline. The same [Mermaid source](architecture.mmd) can be opened in an offline Mermaid viewer. For the time dimension, see the [sequence diagram of a case review](docs/case-review.md).

## Layer guide

| Layer | Responsibility | Read next |
|---|---|---|
| 1 · Workspace | Team members share program scope, cases, assignments, review decisions, disclosures, and awards through either interface. | [Aletheia](docs/projects/aletheia.md) |
| 2 · Agent runtime | Execute a bounded assignment; preserve run state across cancellation, failure, and restart. | [Synesis](docs/projects/synesis.md) |
| 3 · Research intelligence | Package domain knowledge, research strategies, specialist roles, instructions, skills, algorithms, and evidence criteria. | [Diakrisis — blockchain](docs/projects/diakrisis.md) · [Rhegma — OT/ICS](docs/projects/rhegma.md) · [Nous — AI systems](docs/projects/nous.md) |
| 4 · Capability infrastructure | Resolve approved tool and model versions, enforce permissions and budgets, supervise invocations, and record their outcomes. | [Gateway and execution boundaries](docs/boundaries.md#capability-infrastructure-and-environments) |
| 5 · Instruments | Produce observations, measurements, or verified artifact references. Usable by researchers independently of agents. | [Ataxia](docs/projects/ataxia.md) · [SAT](docs/projects/sat.md) · [Tekmerion](docs/projects/tekmerion.md) |
| 6 · Execution environments | Supply the isolation, resources, and connectivity a particular invocation requires. | [Environment selection](docs/boundaries.md#capability-infrastructure-and-environments) |

Across layers, distinguish operational telemetry, preserved evidence, and reusable knowledge. See [ownership, contracts, and the C++ boundary](docs/boundaries.md) and [other proposed projects](docs/projects/horizon.md).

## Reading this alongside the project repositories

Start here for **intended ownership**, then open the project page above for its inputs, outputs, and repository link. Use that repository’s versioned source and acceptance evidence for **what works today**. The project pages distinguish checked-in implementations, design documents, and proposals without a confirmed repository. In particular, older project READMEs allocate orchestration to Aletheia, and SAT currently lives inside Diakrisis. Neither is a constraint on this design.

For a cross-project change, follow one [case through review](docs/case-review.md), identify the owner of the record being changed, and check its [contract](docs/boundaries.md#contracts-between-projects). This repository contains architecture documentation only. Case material, private evidence, and disclosure correspondence belong in the research workspace.
