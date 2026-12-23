# OpenChip

[简体中文](README.md) · **English** · [Engineering approach](docs/README.en.md) · [Agent guidelines](AGENTS.en.md)

OpenChip is a hands-on chip engineering project. It aims to build different types of chip prototypes using open-source designs and tools, and to study how architectural choices affect functionality, performance, and physical implementation.

**Status · Planning.** The repository defines the scope, directory structure, and collaboration guidelines. The first prototype and platform are undecided. No build targets are available yet.

## Scope

- **Pre-silicon flow.** Follow a single design through requirements, architecture, hardware and firmware development, verification, synthesis, physical implementation, and sign-off. Identify the inputs, tools, outputs, and acceptance criteria at each stage.
- **Chip architectures.** Compare workloads, data paths, and resource constraints across chip types. Reuse existing IP and flows to isolate new design questions.
- **Engineering practice.** Change one condition behind a design decision, inspect waveforms, netlists, or reports, and explain any difference between prediction and observation. Use verifiable findings to develop learning materials and technical articles.

## Near-term objective

Select the first engineering question. Assess what it teaches, whether an upstream baseline can be reproduced, which tools and resources it needs, and whether the effects of a design change can be observed. See [Prototype selection and development](docs/README.en.md).

## Repository layout

| Directory | Area | Responsibility |
| --- | --- | --- |
| [`paths/`](paths/README.en.md) | Learning paths | Organize reading by chip family, pre-silicon stage, or engineering artifact. |
| [`research/`](research/README.en.md) | Research | Document research questions, sources, alternatives, and feasibility. |
| [`chips/`](chips/README.en.md) | Chip prototypes | Own chip requirements, architecture, integration, firmware, and system verification. |
| [`ip/`](ip/README.en.md) | Reusable IP | Own block interfaces, implementations, reference models, drivers, and unit tests. |
| [`platforms/`](platforms/README.en.md) | Platforms | Record upstream designs, technology libraries, dependency versions, and integration requirements. |
| [`flows/`](flows/README.en.md) | EDA flows | Define tool invocations, inputs, outputs, and checks for each engineering stage. |
| [`experiments/`](experiments/README.en.md) | Experiments | Specify the question, baseline, variables, reproduction steps, and evaluation criteria. |
| [`evidence/`](evidence/README.en.md) | Evidence | Preserve run conditions, measured results, and supporting records. |
| [`knowledge/`](knowledge/README.en.md) | Engineering knowledge | Explain concepts, file formats, and debugging methods that apply across designs. |
| [`studio/`](studio/README.en.md) | Technical publications | Organize articles, illustrations, and presentations based on research and engineering records. |
| [`docs/`](docs/README.en.md) | Project conventions | Define prototype selection, acceptance criteria, handoffs, and documentation conventions. |
| [`tools/`](tools/README.en.md) | Shared tooling | Maintain repository checks, indexing utilities, and shared scripts. |

## Organization

Each design, document, or dataset has one primary location. Learning paths and publications link to that source. Multiple chip designs can share IP, platforms, and tool flows. Each chip owns its integration choices and system constraints.
