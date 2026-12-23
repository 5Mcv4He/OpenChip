# MCU markets and products

[简体中文](README.md) · **English** · [Research](../README.en.md) · [OpenChip](../../README.en.md)

Why does one outdoor air conditioner controller use 14 PWM outputs? Why does an electronic trip unit require its microcontroller (MCU) to start in under 3 ms? This series traces chip requirements back to how equipment operates.

[Read Chapter 1](01-industry-position.en.md). The remaining entries are research questions. Component selection and a decision to build a prototype require a separate review.

## Eight questions

| Chapter | Research question | Evidence to examine |
| --- | --- | --- |
| [01 Industry position](01-industry-position.en.md) | Where do MCUs fit in the semiconductor industry? | Market data, company reports, controller schematics, CPU and peripheral usage |
| 02 Origins | Why did MCUs emerge when CPUs already existed? | Circuits and bills of materials for relay controls, fixed logic, multi-chip microprocessor systems and early single-chip computers |
| 03 Product families | What kinds of MCUs exist, and why do the categories overlap? | Compare the same part numbers by word size, memory, peripherals, power and application |
| 04 Vendors and competition | How did suppliers enter the market and build an advantage? | Company histories, product generations, processes, development tools, distribution and customer cases |
| 05 Customers and requirements | Who selects the MCU, and what does the customer buy? | Trace equipment requirements through board design, firmware, sourcing and replacement qualification |
| 06 Cost and pricing | What separates MCUs priced below one yuan from those above a hundred? | Compare die, memory, packaging, test, qualification and support costs at matched volumes and quotation dates |
| 07 Architecture | How do application requirements lead to different designs? | Map control periods, data rates and fault response to hardware and software, then compare actual parts |
| 08 Product proposal | Who would a first MCU serve, and what problem would it solve? | Compare applications, reusable IP, implementation constraints and acceptance tests, including reasons to reject a proposal |

## From sources to design decisions

1. **Identify the constraint.** Record who needs a behavior and under which conditions. A reference design demonstrates a possible solution. A claim about a shipping product requires separate evidence.
2. **Trace the implementation.** Use schematics, data sheets, code and test results to identify the source and consumer of each signal and the time available. Separate reported figures, calculations and assumptions.
3. **Propose a test.** Name the variable, the waveform or report to inspect and the observation that would overturn the prediction. Follow the [engineering approach](../../docs/README.en.md) for experiments.

Chapter 2 will follow one control task as its rules move from wiring to logic, external program memory and on-chip memory. What would it take to change the product's behavior in each case?
