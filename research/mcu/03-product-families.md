# 03 · 如何读懂 MCU 产品谱系

**简体中文** · [English](03-product-families.en.md) · [MCU 研究目录](README.md) · [前期研究](../README.md)

**给一颗 MCU 分类，至少要说明它运行什么程序、连接什么设备、在什么条件下交付。** “32 位”“低功耗”“车用”“无线”分别描述不同属性，同一产品可以同时满足多项。

## 先按约束分类

| 首要约束 | 产品方向 | 第一份要读的材料 | 常见误判 |
| --- | --- | --- | --- |
| 板面积与成本 | 小封装控制 | 封装图、供电范围、引脚复用表 | 把封装脚数当可用 GPIO 数 |
| 待机时间与数据保持 | 低功耗、仪表 | 各模式保留资源、唤醒时间和测试条件 | 用最低睡眠电流代表整机能耗 |
| 采样与动作时限 | 电机、数字电源 | 定时器触发矩阵、ADC 时序、故障路由 | 用主频替代最坏响应时间 |
| 联网与升级 | 无线 MCU、无线 SoC | 射频共存说明、协议栈内存、分区图 | 把总 RAM 当作应用可用 RAM |
| 大工作集与显示 | 高性能或跨界 MCU | 存储拓扑、缓存、外存接口、总线仲裁 | 用内核峰值衡量帧缓冲吞吐 |
| 长期供货与可靠性 | 汽车、工业产品 | 具体订货号、温度等级、资格与安全手册 | 从系列宣传语推断系统已合规 |

## 九个样本的横向比较

表中既有单个型号，也有系列。频率表示资料列示的上限，系列功能需回到订货号和封装核对。容量沿用厂商单位。

| 器件或系列 | 可核实的资源 | 选型含义 |
| --- | --- | --- |
| [Microchip ATtiny402](https://www.microchip.com/en-us/product/ATTINY402) | 8 位 AVR，8 引脚，4 KB Flash、256 B RAM | 按最深调用链核对栈空间 |
| [TI MSP430FR5969](https://www.ti.com/product/MSP430FR5969) | 16 MHz，64 KB FRAM、2 KB SRAM，12 位 ADC | 持久记录与临时工作区分别预算 |
| [WCH CH32V003](https://www.wch.cn/products/CH32V003.html) | RISC-V，48 MHz，10 位 ADC、DMA、两类 16 位定时器 | 小型 32 位器件也能承担采集与搬运 |
| [ST STM32F103C8](https://www.st.com/en/microcontrollers-microprocessors/stm32f103c8.html) | Cortex-M3，72 MHz，64 KB Flash，USB、CAN | 检查接口能否同时启用 |
| [ST STM32G431CB](https://www.st.com/resource/en/datasheet/stm32g431cb.pdf) | Cortex-M4F，170 MHz，32 KB SRAM 中有 10 KB CCM | 不同主机访问各段内存的能力需分别确认 |
| [TI TMS320F28379D](https://www.ti.com/product/TMS320F28379D) | 两个 C28x CPU、两个 CLA 控制加速器、24 路 PWM | 需分配控制任务、外设归属与共享数据 |
| [Espressif ESP32-C6](https://documentation.espressif.com/esp32-c6_datasheet_en.pdf?q=datasheet) | 512 KB 高性能 SRAM、16 KB 低功耗 SRAM，Wi-Fi 6、蓝牙 LE、802.15.4 | 多种无线功能共用天线，需核对并发条件 |
| [NXP i.MX RT1060](https://www.nxp.com/products/i.MX-RT1060?linkline=Data+Sheet) | Cortex-M7，600 MHz，1 MB 片上 RAM，最多 512 KB 可配为紧耦合存储 | 分开安排实时程序和大块缓冲 |
| [Infineon SAL-TC397XP-256F300S BD](https://www.infineon.com/part/SAL-TC397XP-256F300S-BD) | AURIX TC3x，16 MB 程序 Flash，厂商列示 6 核、4 核支持锁步 | 锁步冗余不能当作额外的独立计算任务容量 |

### 如何从系列名追到一根引脚

以 [STM32F103x8/xB 数据手册，第 29 页](https://www.st.com/resource/en/datasheet/stm32f103c8.pdf#page=29) 为例。查 PA0-WKUP 所在行，先选实际封装列，定位管脚，再看复用功能。LQFP48 的第 10 脚对应 PA0，可用于 TIM2_CH1_ETR、ADC12_IN0 等。若板上已经把 PA0 接成别的信号，规格表里“有 TIM2”无法保证这条输入路径可用。

同样的核查还要沿片内路径做一次。对于“每个边沿记录一个时间戳”，至少要确认输入选择、滤波、计数器时钟、捕获寄存器、溢出指示，以及 DMA 或中断请求。任一环节缺失都可能迫使软件改用另一种实现。

## 一次容量筛选

假设应用要在 RAM 中保留 1,024 条记录，每条含一个 32 位时间戳和一个 32 位状态字。仅数据就需要 **8 KiB**，还没计入栈、驱动和对齐开销。

- 若要求全部驻留片上 RAM，前两款样本首先受容量约束。
- 若允许边采边传，决定容量的变量变为最长阻塞时间内积压的记录数。小 RAM 器件可以重新参选。
- 若还要断电保存，需增加写入带宽与持久化检查。更大的易失 RAM 无法单独满足要求。

筛选输出应记录**具体料号、被哪项约束排除、放宽什么条件后可以重选**。下一章讨论厂商如何通过产品族和开发工具降低重选代价。

---

← [从接线控制到单片机](02-origins.md) · [厂商如何建立竞争优势](04-vendors.md) →
