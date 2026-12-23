# OpenChip · Agent guidelines

[简体中文](AGENTS.md) · **English** · [Project overview](README.en.md)

These guidelines apply to the entire repository. Chinese is the primary version. Keep the English translation in sync.

## Before making changes

1. Read the root README to determine the current phase. Run `git status --short` and preserve unrelated changes.
2. Use the table below to find the relevant directory. Read its README and existing sources. Before editing a shared asset, identify the designs, documents, and flows that reference it.
3. Distinguish proposals, local experiments, and public deliverables. A research request does not approve a project. A directory check does not authorize publishing a demo.

## Planning phase

The repository currently contains only the project overview, directory responsibilities, and collaboration guidelines. A chip, platform, or implementation may enter the project plan only after the maintainer explicitly selects it. Update this section and both project overviews when a design is approved.

- Do not assign project IDs, select the first chip, or add a speculative roadmap.
- Run temporary checks outside the repository or in the ignored `.local/` directory. Keep test fixtures, generated files, logs, and placeholder scripts out of commits.
- Do not assume build commands, tool versions, or test outcomes. A directory alone does not establish an implemented capability.

## File ownership

| Task | Location |
| --- | --- |
| Learning materials and concepts | `paths/` defines reading order. `knowledge/` explains technical concepts. |
| Research and publication | `research/` records sources, assumptions, and comparisons. `studio/` holds material ready for publication. |
| Integration and reuse | `chips/` owns system connections and constraints. `ip/` owns block interfaces, implementations, and unit tests. |
| Platform integration and execution | `platforms/` records dependencies and versions. `flows/` defines EDA procedures. |
| Experiments and results | `experiments/` defines variables and criteria. `evidence/` archives verifiable results. |
| Repository maintenance | `docs/` defines conventions. `tools/` holds shared utilities. |

Maintain one source for each engineering artifact. Reference it through relative links or build dependencies. Both languages share paths, identifiers, and data.

## Before committing

- **Documentation** — Use `name.md` for Chinese and `name.en.md` for English. Check reciprocal language links, navigation within each language, relative paths, and factual consistency. Describe scope, responsibilities, and limits directly. Omit conversation history, personal narratives, and private drafts.
- **Engineering** — Once implementations exist, use each target’s declared entry points. Record actual commands, versions, criteria, and results. Distinguish passed, failed, blocked, and untested work.
- **Publication** — Review `git diff --cached` and run `git diff --cached --check`. Exclude credentials, local paths, restricted process data, and IP without redistribution rights. Publish only material covered by the task.
