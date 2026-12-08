# Ataxia — native testing and measurement instrument

**Layer 5 · [Repository](https://github.com/St-Simon-s-Fury/Ataxia) · [System map](../../README.md)**

Ataxia is an independent native research instrument for controlled tests, instrumentation, and measurements. A researcher should be able to use it without Aletheia; [Synesis](synesis.md) can invoke it through the same documented input and result formats.

An experiment identifies the reviewed test material, input set, instrumentation settings, and required execution environment. Its result identifies the instrument build, actual environment, measurements, and completeness. A run interrupted halfway through an input set must say how much completed. A repeat creates a new result with a link to the original experiment.

Ataxia can implement an execution backend inside its own experiment. SSF’s supervisor still decides where that process may run and what resources it may access. Ataxia owns the meaning of its measurements; a domain owns the interpretation of those measurements for a case. Other instruments do not have to run inside Ataxia.

**Repository context:** the linked design specifies a C++ core with a C ABI and describes its research backends. Its earlier topology names Aletheia as the direct caller. In the target design, agent invocations go through Synesis’s capability boundary.
