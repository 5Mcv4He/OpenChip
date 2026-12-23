# 06 · From chip price to system cost

[简体中文](06-cost-and-pricing.md) · **English** · [MCU series](README.en.md) · [Research](../README.en.md)

**Unit price determines component spending. The change in system cost determines whether a substitution pays.** Align currencies, dates, volume, package, temperature grade, taxes, delivery terms and software rights first.

## What published prices establish

| Source | Basis | Interpretation |
| --- | --- | --- |
| [Cmsemicon's 2022 prospectus, page 180](https://static.cninfo.com.cn/finalpage/2022-08-02/1214190801.PDF#page=180) | Appliance control chips averaged CNY 0.77, 0.68 and 1.30 in 2019, 2020 and 2021 | Sub-yuan category averages exist and vary with year and mix |
| [TI's 2025 MSPM0C1104 release](https://www.ti.com/en-us/about-ti/newsroom/news-releases/2025/2025-03-11-ti-introduces-the-world-s-smallest-mcu-enabling-innovation-in-the-tiniest-of-applications) | USD 0.20 each for the eight-ball WCSP at 1,000 units | The same release gives a different portfolio floor of USD 0.16 |
| [TI's 2015 industrial drive release](https://www.ti.com/en-us/about-ti/newsroom/news-releases/2015/2015-11-19-ti-introduces-industry-s-first-industrial-drive-control-system-on-chip-soc-to-support-digital-and-analog-position-sensors) | F28379D/S introductory pricing from USD 17.20 each at 1,000 units | About CNY 120.4 at an assumed seven yuan per dollar, a historical starting price |
| [GigaDevice's 2025 annual report](https://static.cninfo.com.cn/finalpage/2026-03-31/1225061352.PDF#page=18) | Annual MCU revenue per unit sold, about CNY 3.82 | Portfolio average derived in [Chapter 1](01-industry-position.en.md) |

These category averages and launch quotes span different years. They cannot establish a simultaneous price ratio or a negotiated contract. For sourcing, record the exact order code, sample and thousand-unit prices, annual volume terms and package minimums.

## What additional resources buy

The [MSPM0C1104 WCSP](https://www.ti.com/en-us/about-ti/newsroom/news-releases/2025/2025-03-11-ti-introduces-the-world-s-smallest-mcu-enabling-innovation-in-the-tiniest-of-applications) targets small boards with 16 KB of memory, six GPIOs and a 12-bit ADC. The [TMS320F28379D](https://www.ti.com/product/TMS320F28379D) has two C28x CPUs, two control accelerators, 1,024 KB flash and 24 PWM channels. If a low-cost part on a dual-motor board needs another processor, external sampling or timing logic, include those components and their validation.

For a supplier estimate let `W` cover a wafer and wafer sort, `D` be candidate dies, `Yw` the wafer sort yield, `P` the packaging and final test spend per passing die and `Yf` the final yield. Ignoring rework and salvage gives

`Manufacturing cost per good unit ≈ (W / (D × Yw) + P) / Yf`

More embedded memory may reduce dies per wafer. Additional analog channels may extend test time. Packaging and yield affect how those costs spread over shipped units. Digital synthesis area alone cannot determine selling price.

[GigaDevice's cost analysis, page 19](https://static.cninfo.com.cn/finalpage/2026-03-31/1225061352.PDF#page=19) attributes about CNY 819 million to materials (67%) and CNY 404 million to processing, depreciation and related costs (33%). The subtotal of about CNY 1.223 billion differs by roughly CNY 3.13 million from the product revenue table's CNY 1.226 billion cost of sales. Preserve each denominator. The categories do not isolate per-chip wafer, packaging and test prices.

## How many units recover a substitution?

The following board costs are hypothetical, in CNY. Both designs meet functional and quality requirements. Assume one board per product and equal remaining costs.

| Cost | A · Existing | B · Lower-priced MCU |
| --- | ---: | ---: |
| MCU | 4.20 | 3.10 |
| External parts and assembly | 0.40 | 0.95 |
| Production test per unit | 0.10 | 0.15 |
| **Total per unit** | **4.70** | **4.20** |
| Additional porting, fixtures and verification | 0 | 60,000 |

The chip saves 1.10 but the board saves 0.50. Break-even volume is `60,000 / 0.50 = 120,000` units. At 80,000 units B costs 20,000 more. At 300,000 it saves 90,000. An additional expected service cost of 0.20 per unit raises break-even to 200,000.

**Decision boundary** · With no positive unit savings, volume cannot recover the extra investment. If continuity motivates the change, evaluate shortages, substitution lead time and production losses separately.

---

← [Selection, purchasing and acceptance](05-customer-requirements.en.md) · [From event deadlines to hardware architecture](07-architecture.en.md) →
