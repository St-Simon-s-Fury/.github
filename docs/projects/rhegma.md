# Rhegma — industrial software research intelligence

**Layer 3 · [Repository](https://github.com/St-Simon-s-Fury/Rhegma) · [System map](../../README.md)**

Rhegma supplies OT/ICS terminology, component and firmware identity models, specialist roles, project instructions, review methodologies, and evidence criteria. This expertise matters because a hardware revision, firmware build, operating mode, or simulation assumption can change what an observation supports.

**Inputs:** authorized case material such as a vendor advisory, versioned configuration, firmware manifest, or operator-supplied laboratory observation. **Outputs:** interpreted evidence with the applicable component versions, measurement conditions, uncertainty, and reviewer questions.

For example, an advisory may identify a product family while a lab record identifies a specific board revision. A Rhegma reviewer should be able to document which identities match and which require confirmation. A simulator observation stays labeled as such. A claim about physical behavior requires appropriate evidence and operator review.

Rhegma can describe what a measurement means and what evidence would be sufficient. Laboratory access and equipment operation remain under the responsible operator; the package itself cannot grant connectivity or reserve hardware. [Synesis](synesis.md) handles the run, and [Tekmerion](tekmerion.md) preserves cited artifacts.

**Repository context:** the linked repository contains design documents describing a domain harness and an earlier four-repository topology. This target places industrial expertise in Rhegma and generic execution in Synesis.
