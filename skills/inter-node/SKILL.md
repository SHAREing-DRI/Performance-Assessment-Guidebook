---
name: inter-node
description: Entry point for an inter-node (distributed-memory, MPI) performance deep dive. Use when a high-level assessment shows that a code does not scale well over several nodes. Holds the flow chart of hypotheses to examine.
---

# Inter-node deep dive

Read `../deep-diving/SKILL.md` (`shareing:deep-diving`) and apply it.

## Hypothesis

The code does not make good use of several nodes: its efficiency does not
recover when the problem size grows with the node count.

**Predecessors:** none (entry point).

## Flow chart

Chapter 10 of the workbook lists phenomena but no order yet. All edges are
therefore proposals (dashed).

```mermaid
flowchart TD
  S["Scaling test: find the node count where efficiency drops"]
  WIM["inter-node-workload-imbalance<br/>Ranks get different amounts of work"]
  CIM["inter-node-communication-imbalance<br/>Ranks differ in number or size of messages"]
  P2P["inter-node-point-to-point<br/>Late senders, late receivers, wrong order"]
  COL["inter-node-collectives<br/>Ranks wait in collective operations"]
  SMA["inter-node-small-messages<br/>Latency of many small messages dominates"]

  S -.-> WIM
  WIM -. work balanced .-> CIM
  WIM -. work balanced .-> P2P
  WIM -. work balanced .-> COL
  CIM -.-> P2P
  P2P -.-> SMA
  CIM -.-> SMA
```
