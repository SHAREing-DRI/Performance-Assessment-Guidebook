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

Solid edges follow Chapter 9 of the workbook. Dashed edges are proposals.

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
  SYN["intra-node-synchronisation<br/>Too much synchronisation and lock contention"]
  NUM["intra-node-numa<br/>Memory accesses cross NUMA domains"]
  RED["intra-node-redundant-work<br/>Administrative work grows with core count"]
  MBW["intra-node-memory-bandwidth<br/>Cores exhaust the memory bandwidth"]
  CTH["intra-node-cache-thrashing<br/>Threads evict each other's data from shared caches"]
  STOP["Stop: poor coverage explains the poor scaling"]

  S --> COV
  COV -- coverage below 0.6 --> STOP
  COV -- coverage at least 0.6 --> BAL
  COV -- coverage at least 0.6 --> CON
  CON -- idle cores, parallel loops --> BAL
  CON -- idle cores, tasks --> BIG
  CON -- nested, parallelism does not increase --> HIE
  CON -- many tasks, low CPU usage --> DEP
  CON -- concurrency high --> SML
  CON -- concurrency high --> SMT
  CON -- concurrency high --> SER
  BAL -- imbalanced --> BIG
  SER -.-> SYN
  RED --> SYN
  SYN -.-> NUM
  BAL -. balanced but still slow .-> NUM
  BAL -- balanced but still slow --> RED
  RED -- no redundant work --> MBW
  RED -- invocations independent of thread count --> MBW
  MBW -.-> NUM
  RED -- invocations independent of thread count --> CTH
  MBW -.-> CTH
  CTH -- thrashing --> COR
  CTH -.-> NUM
  MBW -. bandwidth exhausted .-> COR
  RED -- invocations independent of thread count --> COR["core<br/>Core and memory access deep dive on the affected routines"]
```
