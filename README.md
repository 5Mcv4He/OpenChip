# OpenChip

**简体中文** · [English](README.en.md) · [Agent 协作规范](AGENTS.md)

OpenChip 计划通过构建不同类型的芯片原型，研究芯片架构与硅前工程流程。范围涵盖需求分析、架构设计、硬件与固件开发、验证、综合、物理设计和签核。

**当前阶段 · 规划中**　仓库仅包含项目介绍、目录说明和协作规范，尚未确定具体芯片项目。

## 目录结构

| 目录 | 用途 | 职责 |
| --- | --- | --- |
| [`paths/`](paths/README.md) | 学习路径 | 按芯片类型、硅前阶段或工程对象组织阅读顺序。 |
| [`research/`](research/README.md) | 前期研究 | 保存问题定义、资料来源、方案比较与可行性分析。 |
| [`chips/`](chips/README.md) | 芯片原型 | 维护芯片级需求、系统架构、集成、固件和系统验证。 |
| [`ip/`](ip/README.md) | 可复用 IP | 维护模块接口、实现、参考模型、驱动和单元验证。 |
| [`platforms/`](platforms/README.md) | 平台与依赖 | 记录上游工程、工艺库、外部依赖的版本与接入条件。 |
| [`flows/`](flows/README.md) | EDA 流程 | 定义各工程阶段的工具调用、输入输出和检查条件。 |
| [`experiments/`](experiments/README.md) | 实验设计 | 定义实验问题、基线、变量、复现步骤与判据。 |
| [`evidence/`](evidence/README.md) | 结果归档 | 保留可核查的运行条件、结果摘要和原始记录。 |
| [`knowledge/`](knowledge/README.md) | 工程知识 | 整理跨项目通用的原理、文件格式和调试方法。 |
| [`studio/`](studio/README.md) | 技术内容 | 组织基于研究与工程记录的文章、图解和演示材料。 |
| [`docs/`](docs/README.md) | 项目规范 | 说明目录边界、文档约定和跨项目协作规则。 |
| [`tools/`](tools/README.md) | 公共工具 | 维护跨项目使用的检查、索引和辅助脚本。 |

## 组织方式

每份设计、文档和数据只在所属目录维护，学习路径与技术文章通过链接引用。不同芯片可以共用 IP、平台与工具流程，各自维护系统集成方案和芯片级约束。
