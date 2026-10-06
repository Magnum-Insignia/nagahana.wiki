# Welcome to the NagaHana Wiki

**NagaHana — Adversary Foundation Model for Long-Horizon Threat Forecasting**

> **SIH Team ID: 155021**

NagaHana is an AI world model that learns the evolving state of a computer network from passive telemetry. It models conflict, coordination, cooperation, adversarial strategies, patterns, intentions, and the semantics of malignity and benignity. It imagines where an intrusion is heading before the kill chain completes, providing defenders with interpretable, calibrated forecasts and advisory counter-measures.

---

## Architecture & Specifications

- **[[Architecture]]**: The canonical system design, processing story, memory layout, training pipeline, and evaluation framework.
- **[[Build-Specification]]**: Engineering specification: mathematics per component, contracts, loop mechanisms, and L preset shapes.
- **[[Sizing-and-Compute]]**: Exact parameter counts (1.13 B parameters), compute profiles (GFLOPs / TFLOPs), memory footprints, and server hardware requirements.
- **[[Glossary]]**: Canonical terminology and definitions (states, updates, transitions, multiplex hypergraph, lenses).

## Core Foundations & Systems

- **[[Statistical-Physics]]**: Thermodynamic state trajectories, Gibbs ensembles, Shannon and spectral graph entropies, and critical slowing down early-warning signals.
- **[[World-Simulator]]**: Ground-truth IT/OT network simulation using Ogata thinning marked point processes, hidden dynamics, and scenario libraries.
- **[[Baselines-and-Logistic-Regression]]**: Benchmark evaluation against feature-aligned logistic regression models across detection, hazard, stage, and state forecasting.
- **[[Known-Limitations]]**: Operational limitations, ongoing work, and mitigations across observation, deployment, and explanation.

## Governance, ADRs & Assumptions

- **[[Decisions]]**: Machine-readable governance log of decided (D-xx), held, and proposed (P-xx) architectural decisions.
- **[[Assumptions]]**: Comprehensive master list of engineering assumptions (AS-xx) adopted across all system components.
- **[[Build-Agents]]**: Specification of agent roles and responsibilities in system development.
- **[[Literature-Sources]]**: Academic references and foundation papers.

### Architecture Decision Records (ADRs)
- [[ADR-0001-Codebase-Conventions]]: Code conventions and project hygiene
- [[ADR-0002-Names]]: Component and role naming conventions
- [[ADR-0003-Physics-as-Boundary]]: Physical boundaries as hallucination prevention
- [[ADR-0004-Human-Gated-Verifier]]: Human-in-the-loop verification and calibration
- [[ADR-0005-Threat-Model-Scope]]: Boundaries of the operational threat model
- [[ADR-0006-Training-Pipeline]]: Six-stage self-supervised and supervised curriculum
- [[ADR-0007-TAAFT-Energy-from-Lens-Terms]]: TAAFT energy decomposition across lenses
- [[ADR-0008-Weight-Tied-Looping]]: Weight-tied looping across transformer blocks
- [[ADR-0009-Group-Addresses-and-Entity-Identity]]: Entity identity and group address semantics

### Detailed Engineering Assumptions
- [[Assumption-Perception]] · [[Assumption-TAAFT]] · [[Assumption-TSTCT-Memory]]
- [[Assumption-Precision]] · [[Assumption-Data-Pipeline]] · [[Assumption-World-Simulator]]
- [[Assumption-Statistical-Physics]] · [[Assumption-Generator]] · [[Assumption-LR-Baseline]]
- [[Assumption-Agents]] · [[Assumption-Integration]]
