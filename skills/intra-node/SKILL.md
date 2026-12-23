---
name: intra-node
description: Entry point for an intra-node (node-level, shared-memory) performance deep dive. Use when a high-level assessment shows that a code does not scale well over the cores of one node. Holds the flow chart of hypotheses to examine.
---

# Intra-node deep dive

Read `../deep-diving/SKILL.md` (`shareing:deep-diving`) and apply it.

## Hypothesis

The code does not make good use of the cores of a node: its strong scaling
efficiency deteriorates as the core count increases.

**Predecessors:** none (entry point).

## First step

Ask the analyst to run `shareing:intra-node-code-coverage` first. They may pick
another node instead: then say which predecessors remain unexamined, and go
with their choice.

## Flow chart

Solid edges are the dependencies of Figure 9.1 (Chapter 9), plus start and stop.
Dashed edges are proposals. A node with several solid incoming edges needs all
of these predecessors.

```mermaid
flowchart TD
  S["Strong scaling test: find the critical core count"]
  COV["intra-node-code-coverage<br/>Too little of the code is parallelised"]
  CON["intra-node-concurrency<br/>Not enough concurrent work"]
  BAL["intra-node-balancing<br/>Work chunks differ massively in size"]
  BIG["intra-node-tasks-too-big<br/>Tasks or chunks are too big"]
  HIE["intra-node-hierarchical-decomposition<br/>Nested parallelism does not unfold"]
  DEP["intra-node-data-dependencies<br/>Dependencies leave too few ready tasks"]
  SMT["intra-node-tasks-too-small<br/>Tasking overhead dominates"]
  SML["intra-node-loops-too-small<br/>Loop segments are too small"]
  SER["intra-node-task-serialisation<br/>Tasks lock each other out"]
  RED["intra-node-redundant-work<br/>Administrative work grows with core count"]
  SYN["intra-node-synchronisation<br/>Too much synchronisation and lock contention"]
  MBW["intra-node-memory-bandwidth<br/>Cores exhaust the memory bandwidth"]
  CTH["intra-node-cache-thrashing<br/>Threads evict each other's data from shared caches"]
  ALL["intra-node-memory-allocations<br/>Threads allocate and free memory concurrently"]
  NUM["intra-node-numa<br/>Memory accesses cross NUMA domains"]
  COR["core<br/>Core and memory access deep dive on the affected routines"]
  STOP["Stop: poor coverage explains the poor scaling"]

  S --> COV
  COV -- coverage below 0.6 --> STOP
  COV -- coverage at least 0.6 --> BAL
  BAL -- examined --> RED
  RED --> SYN
  RED --> MBW
  RED --> CTH
  SYN --> ALL
  CTH --> ALL

  COV -. coverage at least 0.6 .-> CON
  CON -. idle cores, parallel loops .-> BAL
  CON -. idle cores, tasks .-> BIG
  CON -. nested, parallelism does not increase .-> HIE
  CON -. many tasks, low CPU usage .-> DEP
  CON -. concurrency high .-> SML
  CON -. concurrency high .-> SMT
  CON -. concurrency high .-> SER
  BAL -. imbalanced .-> BIG
  BAL -. balanced but still slow .-> NUM
  SER -.-> SYN
  SYN -.-> NUM
  MBW -.-> NUM
  MBW -.-> CTH
  MBW -. bandwidth exhausted .-> COR
  RED -. invocations independent of thread count .-> COR
  CTH -. thrashing .-> COR
  CTH -.-> NUM
```
