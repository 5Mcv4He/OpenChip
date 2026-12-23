# 08 · 首款 MCU 的立项建议

**简体中文** · [English](08-product-proposal.en.md) · [MCU 研究目录](README.md) · [前期研究](../README.md)

**建议先验证一颗面向数字事件采集的单核 RISC-V MCU。** 复用处理器与最小运行环境，自行定义采集外设、固件接口和系统验收。核心问题是，面对明确的突发输入与 CPU 服务延迟，多少硬件能保证时间戳有效、数据完整或丢失可见？

> **评审状态**　研究建议，尚未立项。下列数值是候选约束。已复核上游源文件和第七章排队算例，尚未构建 RTL、运行固件、完成物理实现或验证商业需求。

## 1. 选谁的需求？

假设使用者是开发转速监测或脉冲采集板的嵌入式团队。其交付物是一串有顺序、时间基准和溢出状态的记录。验收方可以从独立输入直接推导期望输出。

| 方案 | 能学到什么 | 最小检查 | 取舍 |
| --- | --- | --- | --- |
| 直接做 GPIO、UART、Timer 通用板 | 启动、寻址和寄存器访问 | 固件写寄存器，观察输出 | 适合验证基线，缺少决定外设深度的负载 |
| **数字事件采集** | 时间戳、抢占、缓冲和软硬件分工 | 重放同一输入并改变 CPU 服务间隔 | 先做，功能结果可独立判定 |
| 双电机实时控制 | 闭环算法、采样与功率控制协同 | 验证电机模型和传感器误差 | 需要额外的物理模型与校准证据，留待后续 |

[第五章](05-customer-requirements.md)的低速风机用于验证跨回绕与首次有效读数。[第七章](07-architecture.md)的高速突发用于暴露缓冲边界。后者是人工压力测试。若产品只需低速测量，深 FIFO 的存在需要额外理由。

## 2. 从上游工程恢复基线

[Ibex Simple System 版本 222e3759](https://github.com/lowRISC/ibex/blob/222e3759f545a109ba1eb72b6e2b38591fa26606/examples/simple_system/README.md) 提供单核、共享指令和数据的仿真 RAM、Timer 与仿真控制端口。顶层和程序分别见 [ibex_simple_system.sv](https://github.com/lowRISC/ibex/blob/222e3759f545a109ba1eb72b6e2b38591fa26606/examples/simple_system/rtl/ibex_simple_system.sv) 与 [hello_test.c](https://github.com/lowRISC/ibex/blob/222e3759f545a109ba1eb72b6e2b38591fa26606/examples/sw/simple_system/hello_test/hello_test.c)。复用前检查 [Ibex 许可证](https://github.com/lowRISC/ibex/blob/222e3759f545a109ba1eb72b6e2b38591fa26606/LICENSE)及各依赖的分发条件。

| 现有对象 | 可检查事实 | 原型需要处理的差异 |
| --- | --- | --- |
| 存储与启动 | RAM 基址 `0x100000`，首条指令 `0x100080` | ELF 预装不能证明芯片可从非易失存储独立启动 |
| Timer | `0x30000` 起，`timer_irq` 接到 `irq_timer_i` | 保留原定时中断，新事件需独立路由并配置使能 |
| 仿真输出 | `0x20000` 输出字符，`0x20008` 停止仿真 | 两个地址仅服务测试，不能算作 UART |
| 外部中断 | `irq_external_i` 与 `irq_fast_i` 在基线绑零 | 要验证 CPU 实际响应，必须改接路径并补处理程序 |

按上游说明准备 FuseSoC、Verilator、RISC-V 工具链、libelf 和 Python 依赖后，在对应版本的 Ibex 根目录执行以下候选命令。

```sh
fusesoc --cores-root=. run --target=sim --setup --build \
        lowrisc:ibex:ibex_simple_system $(util/ibex_config.py small fusesoc_opts)
make -C examples/sw/simple_system/hello_test
./build/lowrisc_ibex_ibex_simple_system_0/sim-verilator/Vibex_simple_system -t \
  --meminit=ram,./examples/sw/simple_system/hello_test/hello_test.elf
```

保留工具版本、ELF、`ibex_simple_system.log`、指令轨迹和波形。先检查启动与输出，再追踪 `timer_enable(2000)`、比较寄存器写入、中断、`wfi` 返回和 Tick/Tock 输出。若基线不能稳定复现，先定位依赖、构建或运行差异，暂缓新增外设。

## 3. 最小改动与接口草案

单时钟、裸机、单输入。先从同步后事件开始，后续单独验证异步引脚、同步级和最小脉宽。硬件用自由运行的 32 位计数器记录边沿，固件通过内存映射读出。以 24 MHz 为逻辑预算，约 179 秒回绕一次。只对间隔小于一次回绕的相邻样本使用无符号模减。

| 相对偏移 | 寄存器 | 候选语义 |
| --- | --- | --- |
| `0x00` | `CTRL` | 采集使能和中断使能分离，复位均关闭 |
| `0x04` | `STATUS` | 只读有效记录数和粘滞溢出位，空队列也能区分合法时间戳零 |
| `0x08` | `DATA` | 一笔获准的对齐整字读只弹出一次。空读返回零，不消费同拍到达的新记录 |
| `0x0C` | `CLEAR` | 写 1 清溢出，若同拍再次溢出则置位优先 |

建议用 `irq_en && (count != 0 || overflow)` 产生电平中断。队满同拍读写返回旧队首并保留新值。无可用空间时丢新值并置位。溢出位只能说明发生过丢失，精确丢失数由独立监视器统计。总线地址、非法访问响应与中断编号待集成评审。

## 4. 验收与否决条件

| 检查 | 输入与方法 | 通过条件 |
| --- | --- | --- |
| 功能 | 独立监视器按同步后边沿记录周期，按成功总线读重建序列 | 时间戳、顺序和数量一致，无静默丢失 |
| 边界 | 在外设级精确安排第七章的读取拍，并测试空读、回绕、复位和清除竞争 | 逐条匹配模型，深度 8 在 1,920 拍无损、1,921 拍报告丢失 |
| 系统 | 真实固件并发处理 Timer 与采集，改变背景负载 | 用实测读出时刻重放模型，记录最坏延迟。人工安排的总线读不能代替固件结果 |
| 负例 | 临时构造队满同拍拒写、重复弹出和漏报溢出三个缺陷 | 检查器能分别识别。漏检时暂停使用该判据 |
| 实现 | 同版本、同约束对比单寄存器与深度 4、8 的采集模块 | 功能通过后比较面积、关键路径和时序裕量，标明顶层、库、工艺角和未约束路径 |

**后端范围必须单独确认。** [OpenROAD Flow Scripts 的 SKY130HD 配置](https://github.com/The-OpenROAD-Project/OpenROAD-flow-scripts/blob/df44b09f7fa26c05714b9670d860253315c9145d/flow/designs/sky130hd/ibex/config.mk) 使用 `ibex_core` 顶层。[其源码说明](https://github.com/The-OpenROAD-Project/OpenROAD-flow-scripts/blob/df44b09f7fa26c05714b9670d860253315c9145d/flow/designs/src/ibex_sv/README.md)注明从 Ibex `77d80100` 裁剪，与上面的仿真版本不同。先独立复现工具示例，再统一 RTL 清单、参数和约束。完整 MCU 还需解决 SRAM 宏视图、启动、时钟复位与 I/O。条件不足时只报告采集模块或核心的结果。

## 5. 何时收缩或停止？

若单寄存器满足真实负载且 FIFO 没有可测收益，保留简单设计。若长期输入速率超过可持续读出速率，改查服务路径或 DMA。若没有可靠输入基准，先补验收手段。若目标是商业化，须取得目标客户的实测轨迹、成本上限和替换意愿，再讨论产品投入。

对工程学习和 Agent 评测，可保存初始版本、触发序列、可见反馈、修复差异与独立回归。自然故障与人工负例分开标注。只有独立验证能区分正确和错误实现后，才适合提取评测任务。

---

← [从事件时限推导硬件架构](07-architecture.md) · [MCU 产业与产品体系](README.md) →
