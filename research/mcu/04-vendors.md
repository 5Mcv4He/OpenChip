# 04 · 厂商如何建立竞争优势

**简体中文** · [English](04-vendors.en.md) · [MCU 研究目录](README.md) · [前期研究](../README.md)

**一家厂商能否保住下一代订单，取决于客户换芯片时可以保留多少已经验证过的工作。** 下面按企业公开的产品与工程动作分析竞争方式。判断其效果还需要项目数据。

## 四种进入和扩大市场的路径

| 路径 | 有记录的动作 | 对客户可能有价值的部分 | 需要验证的代价 |
| --- | --- | --- | --- |
| 从通用系列扩展 | [ST 从 2007 年的 F1 拓展多个系列](https://www.st.com/content/dam/AME/2019/technology-tour-2019/minneapolis/presentations/T1S1_Minneapolis_STM32MP1_M.Hartmann.pdf#page=4)，[CubeMX](https://www.st.com/en/development-tools/stm32cubemx)配置引脚、时钟与初始化代码 | 新项目可沿用配置流程，提前发现引脚冲突 | 不同系列驱动差异，工具升级造成的代码变化 |
| 从应用和工艺切入 | [瑞萨 2012 年发布 RH850](https://www.renesas.com/en/about/newsroom/renesas-electronics-unveils-new-generation-rh850-microcontroller-automotive-applications)，面向汽车应用引入 40 nm MONOS 嵌入式 Flash | 程序容量、数据保持与工艺可以一起规划 | 具体型号的保留条件、软件兼容性和验证工作量 |
| 围绕控制算法交付 | [TI C2000 参考设计](https://www.ti.com/lit/ug/tidube5a/tidube5a.pdf)把采样、保护、算法和实测周期放进同一份指南 | 团队可以从已有控制系统估算 CPU 和外设需求 | 电机参数、功率板与采样网络变化后必须重新验证 |
| 从连接能力切入 | [ESP32-C6](https://documentation.espressif.com/esp32-c6_datasheet_en.pdf?q=datasheet)集成多种无线功能，[ESP-IDF](https://docs.espressif.com/projects/esp-idf/en/stable/esp32c6/get-started/index.html)配套配置、构建和烧录流程 | 减少从裸芯片到联网样机的集成工作 | 协议并发、版本维护、认证与实际内存占用 |

### 并购能一次买到什么？

[Microchip 在 2016 年收购 Atmel](https://www.microchip.com/en-us/about/corporate-overview/acquisitions/atmel)，将 AVR 等既有产品和开发者带入原有业务。[英飞凌在 2020 年完成对 Cypress 的收购](https://www.infineon.com/assets/row/public/documents/corporate/investors/infineon-cypress-acquisition-complete-news-v01-00-en.pdf)，扩大了微控制器与连接产品组合。并购能改变供应商覆盖的产品范围。客户若从其中一个产品族迁向另一个，仍需核查工具链、引脚和驱动的兼容性。

### 中国厂商的两个切入点

[兆易创新的 GD32VF103](https://www.gd32mcu.com/en/detail/195)采用与芯来合作的 Bumblebee 内核，首批 14 个型号覆盖四种封装。它把新指令集引入已有的 MCU 产品线。客户可以核对外围资源、封装与开发流程能否延续，原有其他指令集的目标文件仍要替换或重新编译。

[美仁半导体](https://www.midea.com.cn/zh/our-businesses/Electromechanical-Business-Unit?wcmmode=disabled)则从家电中的主控、触控和变频任务定义产品。这里的优势假设是接触终端需求更早。要验证其通用性，应考察同一型号在不同客户的传感器、电机和控制板上需要多少定制，而非只看内部出货。

## 一个迁移案例能说明什么？

[ST AN4088，§4.5，第 48 页](https://www.st.com/resource/en/application_note/an4088-migrating-between-stm32f1-and-stm32f0-series-microcontrollers-stmicroelectronics.pdf#page=48) 给出了 STM32F1 与 F0 配置外部中断的代码。即使电路板都把信号接到 PA0，操作也有差异。

| 要做的事 | STM32F1 示例 | STM32F0 示例 |
| --- | --- | --- |
| 开 GPIOA 时钟 | APB2 | AHB |
| 设置外部中断来源 | AFIO | SYSCFG |
| 验收 | 模拟边沿，查目标中断与待处理标志 | 重做相同检查，核对唤醒与清除条件 |

前两行来自迁移指南，最后一行是建议的回归检查。即使厂商和板级网络都没变，也需要维护两条初始化路径。若底层驱动把这些差异封装好，应用层就能复用。

## 怎样衡量厂商优势？

选取同一块控制板、同一套输入轨迹和验收程序，分别移植到两个候选平台。记录四项结果。

1. **首个有效样本所需工时**，从干净环境开始，直到上位机收到可校验的记录。
2. **移植范围**，按 PCB、启动、驱动和应用分列修改项，同时记录必须重跑的测试。
3. **可持续供应**，查具体料号的支持起点、期限与变更通知。例如 [NXP 长期供货计划](https://www.nxp.com/products/nxp-product-information/nxp-product-programs/product-longevity%3APRDCT_LONGEVITY_HM?tid=vanproductlongevity)按参与产品列出至少 10 年或 15 年的期限。采购日不自动重启计时。
4. **问题解决成本**，复现一次边沿丢失，检查勘误表、示例和技术支持能否定位根因。

这些数据能解释一家公司为何赢得某个项目。市场份额只能描述已经发生的销售结果。

---

← [如何读懂 MCU 产品谱系](03-product-families.md) · [谁选型，谁采购，谁验收](05-customer-requirements.md) →
