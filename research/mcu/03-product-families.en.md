# 03 · Reading an MCU portfolio

[简体中文](03-product-families.md) · **English** · [MCU series](README.en.md) · [Research](../README.en.md)

**Classify a device by the work it runs, the equipment it connects and the conditions under which it ships.** Word size, power, automotive use and wireless connectivity are independent attributes.

## Start with the tightest constraint

| Constraint | Product direction | First document to inspect | Common mistake |
| --- | --- | --- | --- |
| Board area and cost | Small-package controllers | Package, supply and pin multiplexing | Counting every pin as a GPIO |
| Standby and retention | Low-power instruments | Retained resources, wake times and test conditions | Equating sleep current with system energy |
| Sampling and actuation | Motors and digital power | Timer triggers, ADC timing and fault routing | Using clock speed for worst-case response |
| Connectivity and updates | Wireless MCUs and SoCs | Radio coexistence, stack memory and partitions | Treating all RAM as application space |
| Large working sets | High-performance and crossover MCUs | Cache, external memory and arbitration | Inferring frame-buffer bandwidth from CPU peaks |
| Supply life and reliability | Automotive and industrial devices | Ordering code, temperature, qualification and safety manual | Inferring system compliance from a family description |

## Nine examples

The list includes parts and families. Frequencies are published maxima. Check family features against the exact order code and package. Memory units follow the vendors.

| Device or family | Documented resources | Selection implication |
| --- | --- | --- |
| [Microchip ATtiny402](https://www.microchip.com/en-us/product/ATTINY402) | 8-bit AVR, 8 pins, 4 KB flash, 256 B RAM | Budget the deepest stack path |
| [TI MSP430FR5969](https://www.ti.com/product/MSP430FR5969) | 16 MHz, 64 KB FRAM, 2 KB SRAM, 12-bit ADC | Separate persistent data from working space |
| [WCH CH32V003](https://www.wch.cn/products/CH32V003.html) | RISC-V, 48 MHz, 10-bit ADC, DMA and two types of 16-bit timers | A small 32-bit device can acquire and move data |
| [ST STM32F103C8](https://www.st.com/en/microcontrollers-microprocessors/stm32f103c8.html) | Cortex-M3, 72 MHz, 64 KB flash, USB and CAN | Check simultaneous use |
| [ST STM32G431CB](https://www.st.com/resource/en/datasheet/stm32g431cb.pdf) | Cortex-M4F, 170 MHz, 32 KB SRAM including 10 KB CCM | Check each bus master's access to each region |
| [TI TMS320F28379D](https://www.ti.com/product/TMS320F28379D) | Two C28x CPUs, two CLA accelerators and 24 PWM outputs | Allocate loops, peripheral ownership and shared data |
| [Espressif ESP32-C6](https://documentation.espressif.com/esp32-c6_datasheet_en.pdf?q=datasheet) | 512 KB HP SRAM, 16 KB LP SRAM, Wi-Fi 6, Bluetooth LE and 802.15.4 | Check coexistence on the shared antenna |
| [NXP i.MX RT1060](https://www.nxp.com/products/i.MX-RT1060?linkline=Data+Sheet) | Cortex-M7, 600 MHz, 1 MB on-chip RAM, up to 512 KB configurable as tightly coupled memory | Place critical routines separately from bulk buffers |
| [Infineon SAL-TC397XP-256F300S BD](https://www.infineon.com/part/SAL-TC397XP-256F300S-BD) | AURIX TC3x, 16 MB program flash, six cores with four supporting lockstep | Reserve lockstep redundancy when budgeting independent work |

### From a family name to a pin

Find PA0-WKUP in the [STM32F103x8/xB data sheet, page 29](https://www.st.com/resource/en/datasheet/stm32f103c8.pdf#page=29). Read the package column first, then the alternate functions. On LQFP48, pin 10 is PA0. Its options include TIM2_CH1_ETR and ADC12_IN0. If the board already routes another signal there, the presence of TIM2 alone cannot guarantee a usable capture path.

Trace the internal path as well. One timestamp per edge requires input selection, filtering, a counter clock, capture storage, overflow reporting and a DMA or interrupt request. A missing link can force a different implementation.

## One capacity test

Storing 1,024 records, each with a 32-bit timestamp and a 32-bit status word, takes **8 KiB** before stack, driver and alignment costs.

- Keeping all records in on-chip RAM eliminates the first two examples on capacity.
- Streaming changes the requirement to the maximum backlog during a service interruption. Smaller devices can re-enter the comparison.
- Persistence across power loss adds write bandwidth and retention requirements. More volatile RAM alone cannot satisfy them.

Record the **order code, the constraint that excluded it and what would bring it back**. The next chapter looks at how vendors reduce the cost of changing parts.

---

← [From wired control to a single chip](02-origins.en.md) · [How suppliers compete](04-vendors.en.md) →
