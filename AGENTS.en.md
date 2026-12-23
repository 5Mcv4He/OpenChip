# OpenChip · Agent guidelines

[简体中文](AGENTS.md) · **English** · [Project overview](README.en.md) · [Engineering approach](docs/README.en.md)

These guidelines apply across the repository. OpenChip helps the maintainer develop engineering judgment throughout the pre-silicon flow by building, modifying, and verifying chip prototypes firsthand. Prefer established open-source designs and tools. Preserve material that explains trade-offs, supports verification, and enables further study.

## Starting without conversation history

1. Read the [overview](README.en.md) for public scope and current status. Read the [engineering approach](docs/README.en.md) for the long-term plan, selection criteria, and acceptance criteria. Directory names indicate responsibilities only.
2. Read the relevant directory READMEs. For an existing design, inspect its README, accepted specifications and decisions, actual build entry points, and latest verification records. Match records to revisions and configurations before relying on them.
3. Run `git status --short`, review relevant differences, and preserve unrelated changes. Identify dependent designs, flows, and documents before changing a shared artifact.
4. Use the available evidence to identify the objective, completed work, remaining uncertainties, and smallest useful next check. Report any discrepancy between the specification and implementation, its impact, and how to reproduce it.

## Choosing the next action

| Request | Proceed with | Boundaries |
| --- | --- | --- |
| “Continue” during planning | Compare a few engineering questions using the selection criteria. Explain learning value, reuse opportunities, a minimal check, and key risks. Recommend one. | Present options in the reply. Wait for the maintainer’s selection before assigning IDs, creating a prototype, or publishing a candidate as a plan. |
| Continue an approved design | Resume from the open question in the design README. Check the baseline and execute the smallest authorized step with an observable result. | If a decision would change scope or acceptance criteria, complete independent work first and identify the outstanding decision. |
| Research or explanation | Consult primary sources and actual files. Separate sourced facts, inference, predictions, and measurements. | Research may stand alone. A proposal does not automatically become a specification. |
| Implementation or debugging | Use the declared entry point. Reproduce the baseline, change it, compare results, and check affected consumers. | Do not invent commands, tool availability, or results. Temporary tests do not automatically become published examples. |
| Public documentation | Draw conclusions from shareable sources, specifications, and evidence. State revisions, conditions, and limits. | Omit conversation history, personal details, private drafts, and material outside the authorized scope. |

## Preserving hands-on learning

- Anchor learning tasks in a concrete artifact. Identify the file or signal, its producer and consumer, and the acceptance check. Show how to trace inputs to outputs.
- For a key decision, explain alternatives, a prediction, what would disprove it, and how to reproduce the observation. When the maintainer wants hands-on work, prepare the environment, observation points, and checks, leaving the requested action to them.
- When asked to deliver a working result, complete and verify it. Explain the key choices and where to inspect them. Do not interrupt implementation solely to introduce a lesson.
- Distinguish work performed by the agent from checks the maintainer performed firsthand. Automated results do not establish the maintainer’s understanding.

## Repository and delivery

- Follow the [directory table](README.en.md#repository-layout). Maintain each engineering fact in one place and link to it. Actual build configuration declares dependencies. Documentation links serve navigation.
- During planning, maintain only the overview, directory structure, and collaboration guidelines. Run temporary checks outside the repository or in the ignored `.local/` directory. Do not commit or push local experiments, proposals, or drafts to the public repository without authorization.
- Chinese is primary. Use the matching `.en.md` suffix for English. Check reciprocal links, same-language navigation, relative paths, status, and measurement definitions. State purpose, current capabilities, and limits directly.
- Before committing, review `git diff` and `git diff --cached` and run `git diff --cached --check`. Exclude credentials, local paths, restricted process data, and IP without redistribution rights. Prefer existing project checks. If none apply, explain the verification method used.
- Summarize changes, evidence, gaps, and the next step at handoff. For engineering work, report actual commands and artifact locations. Distinguish passed, failed, blocked, and untested work. Update progress in the overview only when public status changes.
