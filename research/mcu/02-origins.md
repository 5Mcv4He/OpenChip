# 02 · 从接线控制到单片机

**简体中文** · [English](02-origins.en.md) · [MCU 研究目录](README.md) · [前期研究](../README.md)

**CPU 解决了控制规则如何执行的问题。MCU 把执行规则所需的存储、计时和输入输出集成到一颗器件中。** 对设备厂商而言，关键变化是修改产品行为时，哪些东西必须重做。

## 改一次规则，要改动什么？

以风机监测为例。原要求是收到启动命令后点亮指示灯。新要求是启动后等待两秒，若仍未收到转速脉冲，则显示异常并记录次数。以下是同一需求的实现对照，属于工程推演。

| 实现 | 状态和规则存在哪里 | 新增超时与计数需要什么 |
| --- | --- | --- |
| 继电器控制 | 接点组合、自保持回路 | 增加时间继电器、计数器和接线，重新检查复位 |
| 固定数字逻辑 | 触发器、计数器、组合逻辑 | 加入分频、计数与状态转移条件，修改电路或逻辑设计 |
| 多芯片微处理器系统 | 外部程序存储器、RAM 和接口电路 | 有可用时基和输入口时可以只改程序，否则要加外围器件 |
| 带定时器的 MCU | 片上程序存储、RAM、定时器与端口 | 配置输入捕获和超时，编写状态处理，并检查引脚与存储余量 |

若异常次数必须跨断电保存，RAM 便不够用。此时要比较非易失存储的写入时间、寿命和掉电行为。即使算法只增加一行计数代码，也可能改变器件选型。

## 三次影响产品成本的变化

### 1971—1974 · 从板上组合到单片集成

[Intel 1971 年报，第 4 页](https://www.intel.com/content/dam/www/central-libraries/us/en/documents/2025-05/history-1971-annual-report.pdf#page=4) 记载，MCS-4 最小系统可由两个封装组成，许多应用仍需多颗 RAM、ROM 和移位寄存器。每增加一颗器件，设计团队都要处理供电、信号连接、采购与装配。

据[计算机历史博物馆](https://www.computerhistory.org/siliconengine/general-purpose-microcontroller-family-is-announced/)，TI 在单片计算器设计的基础上，于 1974 年推出通用 4 位 TMS1000 系列，批量价约 2 美元。把常用资源放进同一封装，减少了外部连接。代价是片上存储与端口容量需要预先决定。

### 1976—1980 · 从固定程序到可重复开发

[Intel 的 MCS-48 回顾](https://timeline.intel.com/1976/mcs-48)和[博物馆记录](https://www.computerhistory.org/siliconengine/general-purpose-microcontroller-family-is-announced/)展示了同一系列的两种交付方式。8048 使用掩膜 ROM，程序内容随制造确定。8748 使用 EPROM，适合反复更改的原型和小批量产品。1980 年的 8051 又衍生出大量兼容实现。

两种存储方式改变了修错的时间和成本。若在试产时修改两秒超时参数，EPROM 版本可以擦写，掩膜版需要重新安排程序固化和生产。量产前验证版本、量产版本和现场更新能力由此成为三个独立问题。

### 1980 年代至今 · 从单个型号到产品族

[象印产品史](https://store.zojirushi.com/blogs/rice-cookers/then-there-was-zojirushi)把 1983 年引入微电脑控制列为电饭煲的一个节点。加热过程可以按阶段控制，后续产品又将微电脑与感应加热结合。这里记录的是一家厂商的产品演变，不能据此推断全球首发时间。

[ST 的产品时间表，第 4 页](https://www.st.com/content/dam/AME/2019/technology-tour-2019/minneapolis/presentations/T1S1_Minneapolis_STM32MP1_M.Hartmann.pdf#page=4)将 STM32F1 的发布列在 2007 年。[兆易创新 2019 年发布资料](https://www.gd32mcu.com/en/detail/195)则列出首批 GD32VF103 的 14 个型号。选择 Arm 或 RISC-V 解决了部分指令和工具问题，定时器、引脚、启动方式和驱动仍由具体芯片定义。

## 为什么 8 位产品仍有位置？

[ATtiny402](https://www.microchip.com/en-us/product/ATTINY402) 在 8 个引脚内提供 4 KB Flash、256 B RAM 和 128 B EEPROM。若程序、栈、时限和引脚均有余量，升级到更宽的处理器需要证明能减少板级成本、开发工时或后续缺货风险。反过来，若增加通信协议后栈空间不足，原产品的低采购价可能保不住。

**选型顺序**　先列出规则变化会触及的资源，再决定哪些功能值得集成。对于要求固定、响应极快的局部动作，专用逻辑仍有优势。现代 MCU 正是把这些局部动作与可修改的控制程序放在一起。

---

← [MCU 在半导体产业中的位置](01-industry-position.md) · [如何读懂 MCU 产品谱系](03-product-families.md) →
