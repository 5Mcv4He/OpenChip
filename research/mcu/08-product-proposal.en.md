# 08 · A proposal for the first MCU

[简体中文](08-product-proposal.md) · **English** · [MCU series](README.en.md) · [Research](../README.en.md)

**Evaluate a single-core RISC-V MCU for digital event capture.** Reuse the processor and bring-up environment. Define the capture peripheral, firmware interface and system tests. How little hardware can maintain accurate timestamps and expose any loss under a specified burst and service delay?

> **Review status** · A proposal pending project approval. Values below are candidates. Upstream files and the Chapter 7 queue example were checked. RTL builds, firmware runs, physical implementation and customer validation remain open.

## 1. Choose a workload

Assume an embedded team building speed monitors or pulse acquisition boards. It delivers ordered records with a time reference and overflow status. An independent observer can derive expected records from the input.

| Candidate | Learning value | First check | Decision |
| --- | --- | --- | --- |
| GPIO, UART and timer board | Boot, addressing and register access | Write a register and observe the output | Useful baseline with little guidance on buffer capacity |
| **Digital event capture** | Timing, preemption, buffering and partitioning | Replay one input at different service intervals | Start here for independently checkable results |
| Dual-motor controller | Closed-loop control, sensing and power stages | Validate motor model and sensing errors | Defer until models and calibration evidence exist |

The [Chapter 5 fan](05-customer-requirements.en.md) exercises wrap and the first valid reading. The [Chapter 7 burst](07-architecture.en.md) is a synthetic stress test. A low-rate product needs separate justification for a deep FIFO.

## 2. Recover the upstream baseline

[Ibex Simple System at 222e3759](https://github.com/lowRISC/ibex/blob/222e3759f545a109ba1eb72b6e2b38591fa26606/examples/simple_system/README.md) supplies a single core, shared instruction and data simulation RAM, a timer and simulation control. Inspect [ibex_simple_system.sv](https://github.com/lowRISC/ibex/blob/222e3759f545a109ba1eb72b6e2b38591fa26606/examples/simple_system/rtl/ibex_simple_system.sv), [hello_test.c](https://github.com/lowRISC/ibex/blob/222e3759f545a109ba1eb72b6e2b38591fa26606/examples/sw/simple_system/hello_test/hello_test.c), the [Ibex license](https://github.com/lowRISC/ibex/blob/222e3759f545a109ba1eb72b6e2b38591fa26606/LICENSE) and distribution conditions for dependencies.

| Object | Baseline | Integration implication |
| --- | --- | --- |
| Memory and boot | RAM base `0x100000`, first instruction `0x100080` | ELF preload leaves autonomous nonvolatile boot unverified |
| Timer | Starts at `0x30000`, `timer_irq` drives `irq_timer_i` | Keep timer interrupts and separately route and enable events |
| Simulation output | `0x20000` prints a character, `0x20008` stops simulation | Both ports serve the testbench and provide no UART |
| External interrupts | `irq_external_i` and `irq_fast_i` tied low | Connect a real path and add a handler to test CPU response |

Prepare FuseSoC, Verilator, a RISC-V toolchain, libelf and Python dependencies following the upstream instructions. The candidate commands below run from the pinned Ibex root.

```sh
fusesoc --cores-root=. run --target=sim --setup --build \
        lowrisc:ibex:ibex_simple_system $(util/ibex_config.py small fusesoc_opts)
make -C examples/sw/simple_system/hello_test
./build/lowrisc_ibex_ibex_simple_system_0/sim-verilator/Vibex_simple_system -t \
  --meminit=ram,./examples/sw/simple_system/hello_test/hello_test.elf
```

Keep tool versions, ELF, `ibex_simple_system.log`, instruction trace and waveforms. Check boot and output, then trace `timer_enable(2000)`, compare-register writes, interrupt delivery, return from `wfi` and Tick/Tock output. Resolve dependency, build or runtime discrepancies before extending an unstable baseline.

## 3. Interface proposal

Use one clock, bare metal and one input. Start with synchronized events. Verify the asynchronous pin, synchronizer and minimum pulse width separately. Capture a free-running 32-bit count on each edge and read records over memory-mapped I/O. At a tentative 24 MHz the counter wraps after about 179 seconds. Use unsigned modular differences only for adjacent samples less than one wrap apart.

| Offset | Register | Proposed behavior |
| --- | --- | --- |
| `0x00` | `CTRL` | Separate capture and interrupt enables, both off after reset |
| `0x04` | `STATUS` | Read-only occupancy and sticky overflow, distinguishing empty from a valid zero timestamp |
| `0x08` | `DATA` | One accepted aligned word read pops once. An empty read returns zero and leaves a simultaneous arrival queued. |
| `0x0C` | `CLEAR` | Write one to clear overflow. A new overflow in the same cycle wins. |

Generate a level interrupt with `irq_en && (count != 0 || overflow)`. A simultaneous read and arrival while full returns the old head and retains the new record. Otherwise drop the newest record on overflow and set the flag. The flag indicates loss. An independent monitor counts exact losses. Base address, illegal accesses and interrupt number await integration review.

## 4. Acceptance and rejection

| Check | Method | Pass condition |
| --- | --- | --- |
| Function | Independently record synchronized edge cycles and reconstruct successful reads | Matching timestamps, order and counts, no silent loss |
| Boundaries | Schedule Chapter 7 reads at peripheral level. Test empty reads, wrap, reset and concurrent clear. | Match each record. At depth 8, a first read at 1,920 loses nothing and at 1,921 reports loss. |
| System | Run real firmware servicing both interrupts under different background loads | Replay actual read cycles in the model and report worst latency. Scripted reads cannot establish firmware performance. |
| Negative controls | Inject erroneous rejection while full with a pop, duplicate pop and missing overflow separately | Detect each defect. Suspend a check that misses its control. |
| Implementation | Compare register and depth-4 and depth-8 blocks with identical sources and constraints | After functional checks report area, critical path, slack, top, library, corner and unconstrained paths |

**Physical scope needs a separate review.** The [OpenROAD Flow Scripts SKY130HD configuration](https://github.com/The-OpenROAD-Project/OpenROAD-flow-scripts/blob/df44b09f7fa26c05714b9670d860253315c9145d/flow/designs/sky130hd/ibex/config.mk) targets `ibex_core`. Its [source notes](https://github.com/The-OpenROAD-Project/OpenROAD-flow-scripts/blob/df44b09f7fa26c05714b9670d860253315c9145d/flow/designs/src/ibex_sv/README.md) identify a pruned Ibex `77d80100` snapshot, different from the simulation revision. Reproduce the example separately before aligning sources, parameters and constraints. Full MCU implementation still requires SRAM views, boot, clock, reset and I/O. Limit claims to the block or core actually implemented.

## 5. When to narrow or stop

Keep a single register if measured demand shows no FIFO benefit. If sustained arrivals exceed service capacity, examine the service path or DMA. Establish an independent input reference before scoring a result. Commercial work also requires customer traces, a cost ceiling and evidence of willingness to switch.

For engineering education and agent evaluation, retain the starting revision, trigger trace, visible feedback, fix and independent regression. Label natural failures separately from injected defects. Extract a task only after the verifier can distinguish passing and failing implementations.

---

← [From event deadlines to hardware architecture](07-architecture.en.md) · [MCU markets and products](README.en.md) →
