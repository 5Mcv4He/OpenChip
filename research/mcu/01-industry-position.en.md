# 01 · Where MCUs fit in the semiconductor industry

[简体中文](01-industry-position.md) · **English** · [MCU series](README.en.md) · [Research](../README.en.md)

Can one 100 MHz microcontroller run an air conditioner's compressor, fan and power converter? In one design published by Texas Instruments, the three control tasks consume **44.33% of CPU time** and use **14 PWM outputs**. A processor with similar throughput and only eight PWM outputs would require changes to the wiring and control software.

Those figures describe computation and peripherals. Two more questions place the MCU in its industry context. What product do market analysts count? Which design decisions does the equipment maker delegate to suppliers?

> **Scope** · Sources reviewed on 2026-12-23. Market and financial data primarily cover calendar 2025. The air conditioner and electronic trip unit are vendor reference designs. The calculations below use published tables. OpenChip has yet to reproduce the designs in hardware or simulation.

## 1. Locating MCUs in market data

[WSTS's 2025 annual results, page 2](https://www.wsts.org/esraCMS/extension/media/f/WST/7495/WSTS-Q4-Release-2025_-_06-Mar-2026.pdf#page=2) put worldwide semiconductor sales at USD 795.6 billion, up 26.2% year over year. The table ranks the categories by sales. Shares are rounded to one decimal place.

| Category | Sales (USD billion) | Share | Examples |
| --- | ---: | ---: | --- |
| Logic | 299.5 | 37.6% | Complex SoCs, application-specific compute chips |
| Memory | 230.0 | 28.9% | DRAM, NAND flash |
| Analog | 86.5 | 10.9% | Operational amplifiers, power management ICs |
| **Micro** | **84.9** | **10.7%** | **MPUs, MCUs, DSPs** |
| Optoelectronics | 44.9 | 5.6% | LEDs, optoelectronic components |
| Discretes | 30.7 | 3.9% | MOSFETs, IGBTs |
| Sensors and actuators | 19.1 | 2.4% | Pressure sensors |
| **Total** | **795.6** | **100%** | |

A hardware engineer describes the decoders, registers and buses inside an MCU as digital logic. Market analysts classify the complete part sold to a customer. The [public 2021 WSTS classification, §3.4.2](https://www.semiconductors.org/wp-content/uploads/2021/02/Product_Classification_2021.pdf#page=14) distinguishes three product groups under Micro.

| Product | Typical work | Design question |
| --- | --- | --- |
| Microprocessor (MPU) | General-purpose programs | How efficiently can programs execute and access memory? |
| Microcontroller (MCU) | Read device state, run control code and drive peripherals | Which action must follow an event, and by when? |
| Digital signal processor (DSP) | Continuous audio, communications or other signals | How many samples per second fit within the power budget? |

That edition divides MCUs into general-purpose, automotive and smart-card products. Its general-purpose category includes some application-specific devices. Check the applications covered before comparing claims about general-purpose MCU market share.

[Infineon's November 2026 presentation, slide 9](https://www.infineon.com/assets/row/public/documents/corporate/fy2026-q4-web-en.pdf#page=9) cites Omdia's 2025 figure of **USD 22.2 billion** in worldwide MCU sales, with Infineon accounting for 23.1%. Dividing 22.2 by 795.6 and by 84.9 gives roughly 2.8% and 26%, respectively. These ratios convey scale. Differences in classification prevent precise estimates of the other subcategories by subtraction.

## 2. How can a ubiquitous part account for a modest share of revenue?

[GigaDevice's 2025 annual report](https://static.cninfo.com.cn/finalpage/2026-03-31/1225061352.PDF#page=17) gives two views of its MCU business in the tables on revenue by product and production and sales volumes.

| MCU business | 2025 | Year-over-year change |
| --- | ---: | ---: |
| Production | 557.74 million units | +32.20% |
| Sales volume | 500.34 million units | +22.26% |
| Revenue | About CNY 1.910 billion | +12.98% |
| Cost of sales | About CNY 1.226 billion | +14.62% |
| Gross margin | 35.82% | Down 0.92 percentage points |

Dividing the reported amounts by units sold gives approximately **CNY 3.82** in revenue and **CNY 2.45** in cost per unit. The **CNY 1.37** difference is gross profit before expenses such as R&D, sales and administration.

Average revenue per unit changed by about `1.1298 / 1.2226 − 1 ≈ −7.6%`. A shift toward lower-priced parts could produce the same result. Establishing a price cut would require transaction records for the same part number, sales channel and order volume.

## 3. Finding the MCU on a control board

In a motor drive, a sensing circuit conditions the current signal for conversion into digital data. The MCU adjusts its output based on the target and feedback. Power devices modulate energy delivered to the motor. Each new sample reflects the resulting change in motor state.

```mermaid
flowchart TD
    A[Target speed and operating mode] --> B[MCU control software]
    B --> C[PWM peripheral]
    C --> D[Drivers and power switches]
    D --> E[Motor]
    E --> F[Current sensing and conditioning]
    F --> G[ADC conversion]
    G --> B
    F --> H[Hardware comparator]
    H -->|Fault event| C
```

Two paths lead back to the PWM peripheral. One passes through conversion, software computation and a register write. A comparator can trigger a hardware PWM trip on the other path. Tracing both paths on a block diagram reveals which responses depend on interrupt latency.

### Case A · Two motors and a power converter on one MCU

TI's [TIDM-02010 reference design](https://www.ti.com/tool/TIDM-02010) uses one C2000 MCU to control the compressor, outdoor fan and power factor correction (PFC) stage of an inverter air conditioner. PFC shapes input current while the motor controllers regulate the compressor and fan separately.

The block diagram on the first page of [design guide TIDUBE5A](https://www.ti.com/lit/ug/tidube5a/tidube5a.pdf) shows how work is distributed across the board. The TLV9062 conditions analog signals, the UCC27517 drives gates and the UCC28740 controls the auxiliary supply. The MCU also handles communication with the indoor unit, configuration storage and valve control. Identifying parts in a commercial model requires a bill of materials or teardown of that model.

#### Deriving CPU demand from software tasks

Table 3-7 in §3.4.4.1 uses an F280025C at 100 MHz with the FAST algorithm. User code resides in flash, with interrupt service routines (ISRs) copied to RAM for execution. The table below uses the reported maximum cycle counts.

| Task | PWM frequency | ISR frequency | Maximum cycles per ISR | CPU load |
| --- | ---: | ---: | ---: | ---: |
| PFC | 72 kHz | 36 kHz | 465 | 16.74% |
| Compressor | 6 kHz | 6 kHz | 2,372 | 14.23% |
| Fan | 18 kHz | 6 kHz | 2,226 | 13.36% |
| **Total** | | | | **44.33%** |

The fan PWM repeats 18,000 times per second. The corresponding ISR runs 6,000 times per second. Using the switching frequency to budget software execution would triple the estimate.

PFC interrupts arrive about every `1 / 36 kHz = 27.78 μs`. One ISR takes up to `465 / 100 MHz = 4.65 μs`. Dividing cycles consumed per second by cycles available gives `36,000 × 465 / 100,000,000 = 16.74%`.

**Could the CPU run at a lower frequency?** At 80 MHz and unchanged cycle counts, the three tasks would consume about 55.4% of the CPU. If both motor interrupts arrive together, the PFC routine might have to wait for a critical section to end. Check the longest delay from event to output update against the next PWM load point. Utilization alone cannot establish schedulability.

Table 3-8 switches to eSMO, bringing combined utilization to 36.62% at 100 MHz. Evaluating control quality requires a separate comparison. The processor budget already changes with the firmware choice.

#### Deriving peripheral requirements from pins and events

Table 3-13 lists peripheral assignments. One ePWM module can drive several outputs, so count modules and pins separately.

| Resource | Function | Selection question |
| --- | --- | --- |
| ePWM1, 3, 5 | Three-phase compressor drive, six outputs | Can the pins expose all complementary waveforms simultaneously? |
| ePWM2, 4, 6 | Three-phase fan drive, six outputs | Can the second group run at a separate frequency? |
| ePWM7 | Two PFC outputs | Can it generate the required phase and sampling triggers? |
| ADC | Motor and supply current and voltage | Does conversion finish before software reads the result? |
| CMPSS, XBAR | Route comparator events to PWM trips | Can the target outputs receive hardware fault events directly? |

Section 3.5.1 shows the mapping in `hal.h`. For example, `MTR1_PWM_U_BASE` points to `EPWM3_BASE`. Follow motor phase U through the board pin, peripheral instance and firmware macro to identify the impact of a package or part change.

### Case B · Why startup time matters in an electronic trip unit

[TI's electronic trip unit design TIDUA09, §3.1](https://www.ti.com/lit/ug/tidua09/tidua09.pdf#page=7) uses an MSP430FR5969. A current transformer supplies a measurement signal, the analog front end conditions it, and the MCU samples the result, evaluates faults and issues a trip command. Some self-powered designs also draw operating energy from the current transformer.

The design calls for **MCU startup in under 3 ms**, low power consumption and a wide current measurement range. The 3 ms requirement applies to MCU startup. Supply ramp, acquisition, fault evaluation and mechanical actuation take time of their own. End-to-end trip time requires a separate measurement.

| Question | Outdoor air conditioner controller | Electronic trip unit |
| --- | --- | --- |
| What matters first? | Can concurrent periodic tasks all meet their deadlines? | How soon after power-up is the first valid decision possible? |
| What should be checked? | ISR cycles, triggers and resource conflicts | Power conditions, reset release, clock and ADC readiness |
| What should be observed? | Sampling triggers, ISR entry and PWM updates | Power valid, reset, first valid sample and output command |

One application emphasizes scheduling in continuous operation. The other also depends on behavior as power becomes available. A general-purpose MCU specification requires evidence from more applications.

## 4. Who selects the MCU?

The arrows show one possible flow of designs, parts and systems. Integrated device manufacturers may handle design, fabrication, packaging and test. Equipment makers sometimes develop their own boards.

```mermaid
flowchart TD
    A[Processor IP and EDA tools] --> B[MCU designer]
    B --> C[Fabrication, packaging and test]
    C --> D[Finished MCU]
    D --> E[Distributor]
    E --> F[Controller and solution supplier]
    D --> F
    D --> G[Equipment maker]
    F --> G
    G --> H[Equipment user]
```

**From components to appliances.** [Shenzhen CHK's 2025 interim report, page 10](https://static.cninfo.com.cn/finalpage/2025-08-21/1224535358.PDF#page=10) describes chip solutions, controllers, modules and finished appliances, including joint design work with some customers. The company lists Supor, Midea, Philips, Robam and Panasonic among its customers. A customer list alone cannot identify the MCU inside a particular model.

**From appliances to components.** [Midea Industrial Technology](https://www.midea.com.cn/zh/our-businesses/Electromechanical-Business-Unit?wcmmode=disabled) lists main-control, touch and inverter MCUs alongside intelligent power modules (IPMs) from its semiconductor business. [Midea's 2026 interim report](https://disc.static.szse.cn/disc/disk03/finalpage/2026-08-29/df25443f-d67a-4cc5-8bd6-6c3e681a9575.PDF#page=36) reports cumulative shipments above 100 million units for one part and above 10 million each for four others. The disclosure covers chip products generally and does not identify all of those units as MCUs.

When buying chips, the board team may compare pins and drivers directly. When sourcing a complete board, a supplier may select parts while the brand retains qualification or approval rights. To identify the decision maker, trace who sets performance requirements, maintains firmware, approves substitutes and places orders.

## 5. Finding control processors inside other chips

[NXP's i.MX 8M Plus](https://www.nxp.com/products/i.MX8MPLUS) integrates Cortex-A53 cores, a Cortex-M7 for real-time control, an NPU and dual ISPs in one applications processor. Market analysis counts the product sold. Architecture research can isolate the control core and trace its boot sequence, access to shared resources and event delivery.

MCU revenue therefore captures only part of the use of control technology. A standalone MCU faces constraints on package pins, board connections and sourcing. An embedded control subsystem must also coordinate communication, shared resources and reset sequencing with other processors. Some firmware and verification methods transfer between them. Integration assumptions need to be checked again.

## 6. Turning industry research into a testable question

The cases suggest five questions. What is the current **state**? Which **event** changes it? How much **time** is available? Who makes the **decision**? Which hardware **acts** on it?

Consider a digital pulse input. Reading a timer in an ISR includes interrupt waiting time in the timestamp. Capturing the count in hardware on the edge and reading it later could reduce that error. A second event might then overwrite unread data.

| Alternatives | Hold fixed | Compare |
| --- | --- | --- |
| Software timer read versus hardware capture | Clock, synchronized input sequence and background load | Timestamp error relative to the edge, ISR latency |
| Single capture register versus FIFO | Burst sequence and software service schedule | Counts in, read and lost, overflow flags and synthesized area |

If timestamp errors persist, check the time base, sampling point and capture instant. If an added FIFO still loses events, distinguish short bursts from a sustained input rate above the service rate. These are proposed experiments, with no measurements yet.

## Next · Why develop MCUs when CPUs already existed?

When a control rule changes, must engineers rewire the device, modify logic, replace program memory or update firmware? Chapter 2 will compare the cost of that change across generations of control systems.

[Back to the eight questions](README.en.md) · [Research](../README.en.md)
