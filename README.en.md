# OpenChip

[简体中文](README.md) · **English** · [Agent guidelines](AGENTS.en.md)

OpenChip is a project for studying chip architectures and pre-silicon engineering through prototype designs. Its planned scope spans requirements, architecture, hardware and firmware development, verification, synthesis, physical design, and sign-off.

**Status · Planning.** The repository currently defines its scope, directory structure, and collaboration guidelines. No chip design has been selected.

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
| [`docs/`](docs/README.en.md) | Project conventions | Define directory boundaries, documentation conventions, and shared practices. |
| [`tools/`](tools/README.en.md) | Shared tooling | Maintain repository checks, indexing utilities, and shared scripts. |

## Organization

Each design, document, or dataset has one primary location. Learning paths and publications link to that source. Multiple chip designs can share IP, platforms, and tool flows. Each chip owns its integration choices and system constraints.
