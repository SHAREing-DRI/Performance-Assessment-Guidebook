---
name: io
description: Entry point for an I/O performance deep dive. Use when a high-level assessment shows that a code spends more than 20% of its runtime reading and writing data. Holds the flow chart of hypotheses to examine.
---

# I/O deep dive

Read `../deep-diving/SKILL.md` (`shareing:deep-diving`) and apply it.

## Hypothesis

The code is held back by I/O: reading and writing take more than 20% of its
runtime.

**Predecessors:** none (entry point).

## Flow chart

The workbook has no I/O deep dive yet. All edges are therefore proposals
(dashed).

```mermaid
flowchart TD
  S["Split the I/O time into reads, writes and metadata operations"]
  MET["io-metadata<br/>Opening, closing and querying files dominates"]
  SMA["io-small-operations<br/>Many small reads or writes"]
  SER["io-serialised<br/>Data is funnelled through few ranks"]
  FRE["io-output-frequency<br/>Computation waits for frequent output"]

  S -. metadata high .-> MET
  S -. reads or writes high .-> SMA
  S -. reads or writes high .-> SER
  S -. writes high .-> FRE
```
