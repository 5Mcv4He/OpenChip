# 07 · From event deadlines to hardware architecture

[简体中文](07-architecture.md) · **English** · [MCU series](README.en.md) · [Research](../README.en.md)

**Separate the instant an edge occurs from the instant software consumes its record.** Hardware capture can remove interrupt waiting time from a timestamp. Preventing unread data loss also requires a service and buffer budget.

## Five ways to handle one input

| Arrangement | Timestamp determined by | Cost | Failure condition |
| --- | --- | --- | --- |
| Polling | Next port read | Continuous CPU work | A short pulse falls between reads |
| Interrupt then timer read | Actual ISR read | Service per event | Variable latency or edges merging into one pending bit |
| Single capture register | Hardware edge recognition | Capture logic and status | Another event arrives before the read |
| Capture FIFO | Counter sampled on enqueue | Storage, pointers and overflow policy | Burst backlog exceeds usable depth |
| Capture plus DMA | Peripheral capture, DMA transfer to RAM | Arbitration, descriptors and buffer management | Long bus stalls or a slow consumer |

[ST AN4013 §2.3](https://www.st.com/resource/en/application_note/an4013-stm32-crossseries-timer-overview-stmicroelectronics.pdf#page=16) describes timer capture. [One Microchip CCP implementation](https://onlinedocs.microchip.com/oxy/GUID-E48B4A26-F201-4F0A-BCBA-16461582816A-en-US-4/GUID-10341741-414B-4046-BE2B-0F94DB83079F.html) stores four 16-bit captures or two 32-bit captures. Both modes hold 64 bits of data, but they tolerate different burst lengths.

## Timestamp error

Let event `i` arrive at counter value `t_i`. Software reads after `L_i` ticks. Assuming no wrap or missed events,

`Measured period = (t_i − t_(i−1)) + (L_i − L_(i−1))`

A fixed delay shifts absolute timestamps but cancels in a difference. For a true 5 ms period with read delays of 2 μs and 12 μs, the measured period is 5.010 ms, an error of +0.2%. Two delays of 12 μs give 5 ms.

Hardware timestamps refer to the clock at which an edge is recognized. Synchronization, filtering and quantization still matter. Record the pin, synchronized edge, captured value and completed bus read separately.

## Backlog

The [fan in Chapter 5](05-customer-requirements.en.md) produces edges at least 5 ms apart. A guaranteed read within 60.5 μs leaves room for a single register. The following **separate high-rate stress case** explores the buffer limit.

- Use a 24 MHz clock and one count per cycle. Twenty synchronized events arrive every 240 cycles starting at cycle 0.
- First read at cycle 1,452, then a read opportunity every 96 cycles. Empty reads do nothing. A pop precedes a simultaneous push. Drop the newest arrival if full without a pop.
- Arrivals at 0, 240, 480, 720, 960, 1,200 and 1,440 give **seven pending records** before the first read. Faster service thereafter prevents a higher peak.

For a specified trace, minimum lossless depth is the maximum of cumulative arrivals minus successful reads in an unbounded queue. Here it is seven. Eight simplifies binary pointers, but seven also passes. With sustained arrivals faster than service, depth only delays overflow.

### Reproducible discrete event model

All arguments and timestamps use clock cycles. Each cycle handles a successful read before arrival. Run with Python 3.

```python
def replay(depth, first, step=96, events=20):
    arrivals = set(range(0, 240 * events, 240))
    queue, out, lost = [], [], []
    for t in range(max(arrivals) + first + (events + 1) * step + 1):
        if t >= first and (t - first) % step == 0 and queue:
            out.append(queue.pop(0))
        if t in arrivals:
            if len(queue) < depth:
                queue.append(t)
            else:
                lost.append(t)
    assert not queue and sorted(out + lost) == sorted(arrivals)
    return len(out), lost

assert replay(4, 1452) == (17, [960, 1200, 1440])
assert replay(7, 1452) == (20, [])
assert replay(8, 1452) == (20, [])
assert replay(8, 1920) == (20, [])
assert replay(8, 1921) == (19, [1920])
```

| Depth | First read | Records read | Lost arrival cycles |
| ---: | ---: | ---: | --- |
| 4 | 1,452 | 17 | 960, 1,200, 1,440 |
| 7 or 8 | 1,452 | 20 | None |
| 8 | 1,920 | 20 | None, simultaneous pop and push while full |
| 8 | 1,921 | 19 | 1,920 |

**Counterexample** · One cycle separates the last two cases. RTL that rejects every write based on the previous `full` flag loses the event at 1,920 even when a read completes on that cycle. The trace distinguishes these implementations.

The model covers queue semantics only. Interrupt nesting, bus stalls, asynchronous sampling and firmware runtime remain unmodeled. Measure the longest service gap in system simulation before choosing depth or DMA.

---

← [From chip price to system cost](06-cost-and-pricing.en.md) · [A proposal for the first MCU](08-product-proposal.en.md) →
