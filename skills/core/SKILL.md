---
name: core
description: Entry point for a single-core performance deep dive. Use when a high-level assessment shows that a code achieves only a small fraction of a core's compute capability. Holds the flow chart of hypotheses to examine.
---

# Core deep dive

Read `../deep-diving/SKILL.md` (`shareing:deep-diving`) and apply it.

## Hypothesis

The code does not make good use of a core: it delivers well below what a
benchmark can get out of the same core.

**Predecessors:** none (entry point).

## Flow chart

Solid edges follow the draft material of Chapter 8 of the workbook. Dashed edges
are proposals. Low and high refer to measured MFlop/s and memory bandwidth used.

```mermaid
flowchart TD
  S["Check compiler optimisations, then measure MFlop/s and bandwidth"]
  VEC["core-vectorisation<br/>Vector instructions are not used"]
  MEM["core-memory-use<br/>Data use drives the memory traffic"]
  ACC["core-memory-access<br/>Scattered accesses, latency-bound"]
  OVH["core-non-compute-overhead<br/>Too much time in code without science"]
  RED["core-redundant-calculations<br/>Values are recomputed"]
  EXP["core-expensive-operations<br/>Costly operations such as divisions"]
  PRE["core-precision<br/>Precision is higher than needed"]

  S -- MFlops high, bandwidth low --> VEC
  S -- MFlops low, bandwidth high --> MEM
  S -- both low --> ACC
  S -- both low --> OVH
  ACC -.-> RED
  OVH -.-> RED
  RED -- no --> EXP
  EXP -- no --> PRE
```
