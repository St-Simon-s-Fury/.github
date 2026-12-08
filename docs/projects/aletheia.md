# Aletheia — the research workspace

**Layer 1 · [Repository](https://github.com/St-Simon-s-Fury/Aletheia) · [System map](../../README.md)**

Aletheia is the Desktop and TUI researchers use to manage cases and review evidence. Both clients use the same workspace API and identity model. Closing a client ends a view, not a case. The workspace remains useful when the agent runtime is offline: a researcher can still inspect a completed case, review its evidence, or record a program response.

| Input | Workspace action | Durable result |
|---|---|---|
| Program rules, question, supplied material | Open a case with its owner and scope snapshot | Case ID and attributed inputs |
| Researcher-approved work and limits | Issue an assignment to [Synesis](synesis.md) | Assignment ID, budget, and linked run IDs |
| Claim, limitations, and artifact references | Present evidence and counterevidence side by side | Reviewer, decision, and the exact claim version reviewed |
| Disclosure and program correspondence | Record submission, disposition, award, and payment separately | Outcome and financial history |

The desktop can show source, evidence, and review history together; the TUI can list pending decisions and open the same case by ID. Neither client owns a second copy of the workflow. The team can compare actual receipts, model/compute costs, and researcher time, including cases with no submission.

**Repository context:** the linked design documents also assign orchestration and agent execution to Aletheia. In this target design those belong to Synesis. Keep UI state, workspace records, and execution state distinct when reading the older documents.
