# Prototype selection and development

[简体中文](README.md) · **English** · [Project overview](../README.en.md) · [Agent guidelines](../AGENTS.en.md)

This guide describes how to choose a prototype, investigate a design, and document findings. See the [overview](../README.en.md) and linked design records for approved work and current progress.

## Long-term plan

1. **Follow one design through the pre-silicon flow.** Choose a manageable prototype. Trace one function from its requirements through implementation, verification, and physical constraints. At each handoff, identify who supplies the file, which tool consumes it, and how to check the output.
2. **Compare architectures.** Favor subsequent prototypes that introduce a new engineering question. Identify which blocks, tools, and decisions transfer, and which assumptions break under a different workload, interface, or process.
3. **Build a research and learning record.** Research can precede a design or stand on its own. Keep the evidence and limits of conclusions that apply across projects. Organize articles for their readers and link to the original material.

These activities can overlap. Each prototype defines its own scope and acceptance criteria. Tools and applicable stages may differ across designs.

## Selecting the first prototype

Define the engineering question to investigate firsthand before comparing designs. Address the following for each candidate.

| Dimension | Questions |
| --- | --- |
| Learning value | Which design decision will the maintainer make? What observation would contradict the prediction? |
| Upstream reuse | Which designs, tests, and scripts can be reused? Can the sources, revisions, licensing terms, and restrictions be verified? |
| Execution | Which tools, process views, compute resources, and time are available? Which dependencies remain uncertain? |
| Observability | What is the smallest useful change? Which waveform, netlist, or report would expose its effect? |
| Coverage | Which stages can run? Which require a model, a document review, or deferral? |

Compare what the available evidence supports. Identify unresolved assumptions that could change the decision and propose the least expensive check for each. Create a design directory once the maintainer has selected its scope.

## Working through a prototype

| Activity | Completion criteria |
| --- | --- |
| Define the problem | State the use case, inputs, outputs, budgets, acceptance criteria, and exclusions. Record alternatives and the rationale for the choice. |
| Reproduce a baseline | Pin dependencies and upstream revisions, use the native entry point, and record commands, expectations, and observations. For an original design, first define minimal reference behavior and a check. |
| Trace implementation | Connect a requirement to implementation objects, tool inputs, and downstream artifacts. Explain each handoff. |
| Change and verify | Record a prediction and criteria before a controlled change. Compare against the baseline, explain differences, and retain a counterexample that exposes an error. |
| Review and reuse | Check acceptance criteria, list gaps and reusable components, and separate results, transferable knowledge, and reader-facing material. |

A successful operation establishes only what its check covers. Distinguish actual execution, a simplified implementation, a behavioral model, and document review. Mark a check as passed only when its stated criteria are met.

## Records and handoff

- **Source of truth.** [Research](../research/README.en.md) records alternatives and sources. Accepted specifications and decisions stay with the design. [Experiments](../experiments/README.en.md) define methods. [Evidence](../evidence/README.en.md) records observations for a particular revision. Preserve the original conditions when revising a conclusion.
- **Learning records.** Keep the prediction, observation point, discrepancy, and revised explanation. Put transferable findings in [knowledge](../knowledge/README.en.md) and reading sequences in [paths](../paths/README.en.md). Keep personal notes and unpublished drafts outside the repository.
- **Resuming work.** Once a design is approved, its README records the current objective, a link to the latest reproducible result, open questions, and the next check. Update it when design status changes. The repository overview summarizes public status.
- **Languages.** Chinese is primary. Use the matching `.en.md` suffix for English, link paired pages, and share engineering paths, identifiers, and data across languages.
