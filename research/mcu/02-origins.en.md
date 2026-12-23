# 02 · From wired control to a single chip

[简体中文](02-origins.md) · **English** · [MCU series](README.en.md) · [Research](../README.en.md)

**The CPU executes control rules. An MCU integrates the storage, timing and I/O needed to apply them.** For an equipment maker, the practical question is what must change when the rules change.

## The cost of one change

Consider a fan monitor that lights an indicator on a start command. A new requirement adds a two-second timeout. If no tachometer pulse arrives, display a fault and count it. The comparison below is an engineering example.

| Implementation | State and rules | Adding timeout and counting |
| --- | --- | --- |
| Relay control | Contacts and holding circuits | Add a time relay, counter and wiring. Check reset behavior again. |
| Fixed digital logic | Flip-flops, counters and combinational logic | Add division, counting and transitions. Revise the circuit or logic design. |
| Multi-chip microprocessor | External program memory, RAM and interface devices | Change firmware if timing and input resources exist. Otherwise add hardware. |
| MCU with timers | On-chip program storage, RAM, timers and ports | Configure capture and timeout, add state handling and check pin and memory budgets. |

If the count must survive power loss, evaluate nonvolatile storage latency, endurance and behavior on power failure. One increment in the code can change the component choice.

## Three shifts in product economics

### 1971–1974 · Integration

[Intel's 1971 report, page 4](https://www.intel.com/content/dam/www/central-libraries/us/en/documents/2025-05/history-1971-annual-report.pdf#page=4) describes an MCS-4 system in as few as two packages. Many applications still needed multiple RAM, ROM and shift-register devices. Each part added power, wiring, purchasing and assembly work.

The [Computer History Museum](https://www.computerhistory.org/siliconengine/general-purpose-microcontroller-family-is-announced/) traces TI's 1974 general-purpose 4-bit TMS1000 family to a single-chip calculator design. Volume pricing was about USD 2. Integration reduced external connections while committing the designer to on-chip memory and port capacities.

### 1976–1980 · Programming and production

[Intel's MCS-48 retrospective](https://timeline.intel.com/1976/mcs-48) and the [museum account](https://www.computerhistory.org/siliconengine/general-purpose-microcontroller-family-is-announced/) illustrate two ways to deliver a program. The 8048 used mask ROM fixed during manufacturing. The 8748 used EPROM for prototypes and small runs. The 8051 followed in 1980 and inspired many compatible implementations.

Changing a two-second timeout in a pilot build could mean erasing and programming an EPROM or scheduling revised mask ROM production. Teams had to distinguish prototype programmability, volume production and field updates.

### From the 1980s · Product families

[Zojirushi's history](https://store.zojirushi.com/blogs/rice-cookers/then-there-was-zojirushi) places microcomputer control in its rice cookers in 1983. Staged heating later extended to induction systems. This dates one company's products, without establishing global priority.

[ST's timeline, slide 4](https://www.st.com/content/dam/AME/2019/technology-tour-2019/minneapolis/presentations/T1S1_Minneapolis_STM32MP1_M.Hartmann.pdf#page=4) dates STM32F1 to 2007. [GigaDevice's 2019 announcement](https://www.gd32mcu.com/en/detail/195) lists 14 initial GD32VF103 variants. Arm or RISC-V determines part of the instruction and tooling environment. Timers, pin functions, boot and drivers remain device-specific.

## Why 8-bit devices persist

The eight-pin [ATtiny402](https://www.microchip.com/en-us/product/ATTINY402) offers 4 KB flash, 256 B RAM and 128 B EEPROM. If code, stack, deadlines and pins all fit, moving to a wider processor needs a benefit in board cost, engineering time or supply risk. A new communication stack can reverse that calculation if RAM runs out.

**Selection rule** · Identify which resources will change with product behavior before choosing what to integrate. Dedicated logic still handles fast, predictable local actions. An MCU combines it with control software that can evolve.

---

← [Where MCUs fit in the semiconductor industry](01-industry-position.en.md) · [Reading an MCU portfolio](03-product-families.en.md) →
