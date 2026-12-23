---
name: intra-node-balancing
description: Intra-node hypothesis "bad load balancing". Follows code coverage or concurrency in shareing:intra-node; measures how evenly the busy time is spread over the cores.
---

# Balancing

Read `../deep-diving/SKILL.md` (`shareing:deep-diving`) and apply it.

Rationale and examples: guidebook PDF (`../../main.pdf`), Section 9.2
"Balancing".

## Hypothesis

The code is parallelised, but its work chunks differ massively in size, and this
imbalance causes the poor scaling.

**Predecessors:** `shareing:intra-node-code-coverage`,
`shareing:intra-node-concurrency`.

## Measure

- Run at the smallest core count where performance deteriorates.
- Get the busy time `t_i` of each of the `p` cores. Busy excludes spin, wait
  and overhead time (some tools call it "effective time").
- VTune: bottom-up view of the hotspots or threading analysis; HPC Performance
  Characterization for single loops and functions (data parallelism). Task-based
  codes may need manual analysis.
- † Restrict to parallel constructs, and check the dominant loops or regions one
  by one: a total over the run can hide imbalances.
- Compute `B = (sum of t_i / p) / max t_i`.

## Evaluate and follow up

| Result            | Hypothesis         | Next |
|-------------------|--------------------|------|
| `B >= 0.8`        | refuted            | `shareing:intra-node-redundant-work` († or `shareing:intra-node-numa`) |
| `0.6 <= B < 0.8`  | supported          | `shareing:intra-node-tasks-too-big` |
| `B < 0.6`         | strongly supported | `shareing:intra-node-tasks-too-big` |

Report `B` with the busy times it is computed from, then the conclusion. For
`B >= 0.8`: "As the balancing metric is above 0.8, the hypothesis that bad load
balancing explains poor scaling does not hold. The reason for poor scaling has
to be something else." If it is supported, name the loops or regions with the
imbalance.
