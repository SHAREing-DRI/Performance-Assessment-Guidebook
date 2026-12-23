---
name: gpu
description: Entry point for a GPU performance deep dive. Use when a high-level assessment shows that a code achieves only a small fraction of a GPU's peak performance. Holds the flow chart of hypotheses to examine.
---

# GPU deep dive

Read `../deep-diving/SKILL.md` (`shareing:deep-diving`) and apply it.

## Hypothesis

The code does not make good use of the GPU: its compute kernels achieve well
below the peak performance of the device.

**Predecessors:** none (entry point).

## Flow chart

The workbook has no GPU deep dive yet. All edges are therefore proposals
(dashed).

```mermaid
flowchart TD
  S["Measure kernel time, transfer time and occupancy"]
  TRA["gpu-data-transfers<br/>Host-device transfers dominate"]
  OCC["gpu-occupancy<br/>Kernels do not fill the device"]
  LAU["gpu-launch-overhead<br/>Kernels are too small"]
  SPI["gpu-register-spilling<br/>Too many local variables"]
  STA["gpu-dependency-stalls<br/>Instructions wait for earlier results"]
  RED["gpu-redundant-computation<br/>Threads compute results that are not needed"]

  S -.-> TRA
  S -. transfers small .-> OCC
  OCC -. low .-> LAU
  OCC -. low .-> SPI
  OCC -. high .-> STA
  OCC -. high .-> RED
```
