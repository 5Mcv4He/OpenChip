# 05 · Selection, purchasing and acceptance

[简体中文](05-customer-requirements.md) · **English** · [MCU series](README.en.md) · [Research](../README.en.md)

**Component selection, ordering and equipment acceptance can belong to three different parties.** Establish what the supplier delivers before identifying the customer. A brand using a board may buy no chips directly.

## Start with the purchase order

[Shenzhen CHK's interim report](https://static.cninfo.com.cn/finalpage/2025-08-21/1224535358.PDF#page=10) covers chip solutions through finished appliances. The table sketches common responsibilities. Contracts, drawings and change records determine the actual split.

| Purchase | Likely selector | Delivery | Qualification after substitution |
| --- | --- | --- | --- |
| Blank MCU | In-house board and firmware teams | Parts, documentation, tools and support | Board team tests, quality releases |
| Programmed chip or solution | Supplier or joint team | Firmware version, parameters, circuit and programming requirements | Supplier tests functions, customer checks board integration |
| Controller board | Board supplier, possibly with mandated parts | Assembled board, protocol and production test records | Supplier repeats regression, brand validates the equipment |
| Module or appliance | Module maker or design contractor | Product meeting interface, performance and reliability requirements | Supplier provides evidence, customer applies contract criteria |

A distributor may receive the order, a solution provider hold the code, and the equipment maker retain veto rights. Find who enters a part on the bill of materials and who approves substitutes.

## Turning “accurate fan speed” into a requirement

Assume two evenly spaced pulses per revolution and 300–6,000 RPM. The board measures consecutive rising edges. Let `n` denote RPM and `p` pulses per revolution.

- Edge frequency `f = n × p / 60` spans 10–200 Hz.
- Edge interval `T = 1 / f` spans 5–100 ms.
- At 1 MHz an interval spans 5,000–100,000 counts. A 16-bit counter wraps every 65.536 ms. Slow operation requires an extension or a different prescaler.

At 500 kHz the wrap period becomes 131.072 ms. A single modular subtraction now covers the full range. Even the shortest interval spans 2,500 counts, so one count corresponds to about **0.04%** of that period. Clock error, jitter and sensor tolerances remain separate.

**Latency can invalidate the method.** Suppose a customer requires a new, complete period within 20 ms of startup. At the slow end the next edge alone can take 100 ms. Negotiate a pending state, increase pulses per revolution or use another estimator. A faster CPU cannot create missing input data.

## Trace requirements into acceptance tests

| Requirement | Design objects | Acceptance test |
| --- | --- | --- |
| Cover both limits | Clock tree, prescaler, counter and capture input | Inject 5 ms, 100 ms and wrap-crossing intervals. Check differences. |
| Avoid false startup readings | Firmware state and valid bit | Send one edge. Expect the pending state. |
| Expire stale readings | Timeout and validity rules | Stop at different phases. Check state transitions against an agreed timeout. |
| Expose loss while the CPU is busy | Buffer, overflow flag and driver | Block reads, resume and compare each record with the input trace. Check loss reporting. |
| Allow substitution | Board interface, driver API and fixture | Replay identical traces against both designs with one time reference. |

[ST AN4013 §2.3](https://www.st.com/resource/en/application_note/an4013-stm32-crossseries-timer-overview-stmicroelectronics.pdf#page=16) covers input capture. [AN4088](https://www.st.com/resource/en/application_note/an4088-migrating-between-stm32f1-and-stm32f0-series-microcontrollers-stmicroelectronics.pdf#page=48) shows GPIO and interrupt changes during migration. Speeds and deadlines here are illustrative assumptions.

## Records for a design review

- **Product** confirms pulses per revolution, minimum speed, response deadline and valid failure indications. Record undefined behavior.
- **Hardware and firmware** provide the order code, pin allocation, clock error budget, startup sequence and exception handling.
- **Verification and quality** retain independent stimuli, expected outputs, tolerances, versions and failures.
- **Procurement** records price breaks, lead time, change notices and substitute approval.

Clarifying what a valid response means at 20 ms can eliminate a flawed design before the team compares processors.

---

← [How suppliers compete](04-vendors.en.md) · [From chip price to system cost](06-cost-and-pricing.en.md) →
