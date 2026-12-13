---
description: Intra-node hypothesis "too little of the code is parallelised". First step after shareing:intra-node; measures the fraction of the runtime covered by parallel constructs.
---

# Code coverage

Read `${CLAUDE_PLUGIN_ROOT}/skills/deep-diving/SKILL.md` (`shareing:deep-diving`)
and apply it.

Rationale and examples: guidebook PDF (`${CLAUDE_PLUGIN_ROOT}/main.pdf`),
Section 9.1 "Code coverage".

## Hypothesis

Too little of the code is parallelised, so Amdahl's law limits strong scaling.

**Predecessors:** `shareing:intra-node`.

## Measure

- Run at the smallest core count where performance deteriorates.
- Use a tool that weights code by the time spent in it, e.g. VTune (flame graph,
  parallel regions). Do not count lines or pragmas.
- Compute `C = t_coverage / t_total`: time within parallel constructs over total
  runtime.
- † The parallel share of the runtime shrinks as cores are added. If `C` is
  close to a threshold, measure it on one thread.
- Do not just profile the most expensive code parts of a few arbitrary runs.

## Evaluate and follow up

| Result            | Hypothesis          | Next |
|-------------------|---------------------|------|
| `C >= 0.8`        | refuted (the threshold may be too generous for HPC codes) | `shareing:intra-node:balancing` or `shareing:intra-node:concurrency` |
| `0.6 <= C < 0.8`  | supported           | † report, then ask whether to continue with the two skills above |
| `C < 0.6`         | strongly supported  | stop: recommend parallelising more of the code |

If coverage is low, name the expensive code parts outside parallel constructs.
