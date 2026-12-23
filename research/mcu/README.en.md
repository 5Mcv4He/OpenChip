# MCU markets and products

[简体中文](README.md) · **English** · [Research](../README.en.md)

One air conditioner controller uses 14 PWM outputs while three control tasks occupy only 44.33% of its CPU. A fan monitor can finish its arithmetic instantly and still miss the promised reporting deadline. **Identify what limits the equipment before choosing chip resources.**

This series traces public market data, products and controller boards down to one testable digital input path. Sources reviewed on 2026-12-23.

| Chapter | Question | Evidence and method |
| --- | --- | --- |
| [01 Industry position](01-industry-position.en.md) | Where do MCUs fit in markets and equipment? | Market boundaries, revenue per unit, air conditioners and electronic trip units |
| [02 Origins](02-origins.en.md) | Why integrate a microcontroller when CPUs existed? | Cost of changing one rule in wiring, logic, memory and production |
| [03 Products](03-product-families.en.md) | How can a team narrow thousands of parts? | Nine examples, six constraints, pin and capacity checks |
| [04 Suppliers](04-vendors.en.md) | Why stay with a supplier? | Processes, product families, tools, supply life and migration effort |
| [05 Customers](05-customer-requirements.en.md) | Who selects, orders and accepts the part? | Derive timing from fan speed and identify incompatible requirements |
| [06 Pricing](06-cost-and-pricing.en.md) | When does a cheaper MCU cost more? | Historical quotes, accounting boundaries and break-even volume |
| [07 Architecture](07-architecture.en.md) | When are capture, FIFO or DMA needed? | Timestamp error, backlog and an executable Python example |
| [08 Proposal](08-product-proposal.en.md) | What should a first MCU test? | Alternatives, pinned upstream sources, a draft interface and rejection criteria |

## Reading paths

- **Product research** · Chapters 1–4 separate market categories, order codes and control subsystems.
- **Requirements review** · Chapters 5–6 check measurement feasibility and substitution economics.
- **Experiment preparation** · Reproduce the queue boundaries in Chapter 7 before reviewing Chapter 8. Establish an independent input reference before comparing implementations.

Tables identify their sources. Worked examples use stated assumptions and distinguish vendor measurements from the local model. Chapter 8 is a proposal pending approval. The [engineering approach](../../docs/README.en.md) covers version and evidence management for approved designs.
