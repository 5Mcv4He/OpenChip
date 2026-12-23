# 04 · How suppliers compete

[简体中文](04-vendors.md) · **English** · [MCU series](README.en.md) · [Research](../README.en.md)

**Repeat business depends in part on how much validated work survives the next part change.** The actions below are documented. Their value to a customer remains a testable hypothesis.

## Four routes to a design win

| Route | Evidence | Possible customer benefit | Cost to check |
| --- | --- | --- | --- |
| Expand a general-purpose family | [ST expanded from F1 in 2007](https://www.st.com/content/dam/AME/2019/technology-tour-2019/minneapolis/presentations/T1S1_Minneapolis_STM32MP1_M.Hartmann.pdf#page=4). [CubeMX](https://www.st.com/en/development-tools/stm32cubemx) configures pins, clocks and startup code. | Reuse the workflow and detect conflicts early | Driver differences and changes in generated code |
| Develop memory technology for an application | [Renesas introduced RH850 in 2012](https://www.renesas.com/en/about/newsroom/renesas-electronics-unveils-new-generation-rh850-microcontroller-automotive-applications) with 40 nm MONOS embedded flash for automotive use | Plan code storage, retention and process together | Retention conditions, software compatibility and qualification |
| Deliver control algorithms and hardware together | [TI's C2000 guide](https://www.ti.com/lit/ug/tidube5a/tidube5a.pdf) covers sampling, protection, algorithms and cycle counts | Start with measured processor and peripheral budgets | Revalidate motors, power boards and sensing networks |
| Integrate connectivity | [ESP32-C6](https://documentation.espressif.com/esp32-c6_datasheet_en.pdf?q=datasheet) combines radios with [ESP-IDF](https://docs.espressif.com/projects/esp-idf/en/stable/esp32c6/get-started/index.html) configuration, build and flashing workflows | Reduce integration work on the first connected prototype | Coexistence, maintenance, certification and working memory |

### Acquisitions

[Microchip acquired Atmel in 2016](https://www.microchip.com/en-us/about/corporate-overview/acquisitions/atmel), adding products such as AVR and their existing developer communities. [Infineon closed its Cypress acquisition in 2020](https://www.infineon.com/assets/row/public/documents/corporate/investors/infineon-cypress-acquisition-complete-news-v01-00-en.pdf), broadening its MCU and connectivity portfolio. A wider catalog still leaves customers to check toolchains, pins and drivers before migrating.

### Two approaches in China

[GigaDevice's GD32VF103](https://www.gd32mcu.com/en/detail/195) introduced the Bumblebee core developed with Nuclei across 14 initial variants and four packages. Developers can check whether peripherals, packages and development practices carry over. Object files for another instruction set require rebuilding or replacement.

[Midea's semiconductor business](https://www.midea.com.cn/zh/our-businesses/Electromechanical-Business-Unit?wcmmode=disabled) defines parts around appliance supervision, touch and inverter control. Earlier access to equipment requirements could help. To measure reuse, count the adaptations needed across customers' sensors, motors and boards, alongside internal shipment volumes.

## A migration with the same input pin

[ST AN4088, §4.5, page 48](https://www.st.com/resource/en/application_note/an4088-migrating-between-stm32f1-and-stm32f0-series-microcontrollers-stmicroelectronics.pdf#page=48) shows external interrupt setup on STM32F1 and F0. Both boards can route the signal to PA0 while initialization differs.

| Task | STM32F1 example | STM32F0 example |
| --- | --- | --- |
| Enable the GPIOA clock | APB2 | AHB |
| Select the interrupt source | AFIO | SYSCFG |
| Acceptance | Inject an edge and inspect the interrupt and pending flag | Repeat and verify wake and clear behavior |

The first two rows come from the guide. The last is a proposed regression test. A driver that isolates these differences allows application code to carry over.

## Measure supplier value

Port one board design, input trace and acceptance suite to two candidate platforms. Record four outcomes.

1. **Time to a valid sample.** Start with a clean setup and stop when a host receives a verifiable record.
2. **Migration scope.** Separate PCB, startup, driver and application changes. Count tests to repeat.
3. **Supply horizon.** Check the part's start date, term and change policy. [NXP's longevity program](https://www.nxp.com/products/nxp-product-information/nxp-product-programs/product-longevity%3APRDCT_LONGEVITY_HM?tid=vanproductlongevity) lists minimum periods of 10 or 15 years for participating products. Purchase does not restart the clock.
4. **Debug effort.** Reproduce a missed edge and test whether errata, examples and support lead to a diagnosis.

These measures help explain an individual design win. Market share records the aggregate outcome.

---

← [Reading an MCU portfolio](03-product-families.en.md) · [Selection, purchasing and acceptance](05-customer-requirements.en.md) →
