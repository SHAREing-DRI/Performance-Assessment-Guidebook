---
name: intra-node-redundant-work
description: Intra-node hypothesis "redundant or increasing workload". Follows balancing in shareing:intra-node; checks per routine whether the time summed over all threads stays constant, and whether growth stems from more invocations or costlier ones.
---

# Redundant or increasing workload

Read `../deep-diving/SKILL.md` (`shareing:deep-diving`) and apply it.

Rationale and examples: guidebook PDF (`../../main.pdf`), Section 9.3
"Redundant or increasing workload".

## Hypothesis

The total work on the node grows with the thread count (per task or parallel
region overhead, per-thread helper data, replicated computation) and eats up the
parallelisation gains.

**Predecessors:** `shareing:intra-node-balancing`.

## Assessment crime to avoid

Do not look at all the data at once. Concentrate on the few routines that really
matter, otherwise the assessment leads to premature optimisation. Therefore:

- Step 1 selects the routines; after it, **every further step, table and
  statement is restricted to the routines flagged there.** Do not report or
  analyse the rest, even if the tool shows it.
- Find out per flagged routine whether its cost increases with `p` or whether
  it is called more often. That distinction decides the follow-up, so never
  skip it (step 2).
- Do not count invocations for all routines: counting is time-consuming.

## Measure

Two steps: time first; count invocations only for the routines that cause issues.

### 1. Time: select the critical routines

- Pick the top routines of a serial run: the top 10 or all above 1% of the
  runtime, whichever is fewer.
- Profile with `p` and `2p` threads, better more counts, with pinned threads.
- Compare each routine's **effective time** (not CPU time) summed over all
  threads, `S(p)`. Do not use gprof. Do not rely on a developer's claim that the
  complexity is independent of `p`.

```bash
export OMP_PROC_BIND=close OMP_PLACES=cores
for p in 1 2 4 8; do   # adapt to the machine
  OMP_NUM_THREADS=$p vtune -collect hotspots -knob sampling-mode=hw -r r_p$p ./app
  vtune -report hotspots -r r_p$p -group-by function -format csv -csv-delimiter comma > p$p.csv
done
```

If hardware sampling is not available (drivers, permissions, virtual machine),
use `-knob sampling-mode=sw`. Use the same mode for all thread counts.

- † Fit Amdahl's law per routine: with `r = S(2p) / (2 S(p))`, the serial
  fraction is `f = (2r - 1) / (2p - 1 - 2r(p - 1))`. `r = 0.5` gives `f = 0`
  (scales), `r >= 1` means `f = 1` or worse.

Flag every routine with `1 - f < 0.8`. These are the critical routines.

### 2. Invocation counts (flagged routines only)

Count their invocations at `p` and `2p` threads; go back to step 1 if needed.
Profilers mostly lack exact counts, so use `gdb` (build with `-g`; `f` is the
routine):

```bash
OMP_NUM_THREADS=$p gdb -batch -ex 'break f' -ex 'ignore 1 1000000000' \
  -ex run -ex 'info breakpoints' --args ./app   # "already hit N times"
```

## Evaluate and follow up

Judge each routine by `1 - f`; the worst one decides.

| Result                | Hypothesis         | Next |
|-----------------------|--------------------|------|
| `1 - f >= 0.8`        | refuted            | `shareing:intra-node-memory-bandwidth`, `shareing:intra-node-synchronisation`; other open nodes: `shareing:intra-node-concurrency`, `shareing:intra-node-numa` |
| `0.6 <= 1 - f < 0.8`  | supported          | count invocations |
| `1 - f < 0.6`         | strongly supported | count invocations |

For flagged routines, the counts decide where the growth comes from:

| Invocations                | Meaning                 | Next |
|----------------------------|-------------------------|------|
| grow with the thread count | work is redundant       | remove it, or move it into a serial pre-processing step (may cause imbalance, see `shareing:intra-node-balancing`), or use lookup tables |
| independent of it          | each call gets costlier | `shareing:intra-node-memory-bandwidth`, `shareing:intra-node-cache-thrashing`, `shareing:intra-node-synchronisation`, `shareing:core` for these routines |

**Always list the routines explicitly:** the table of step 1 covers the top 10
most expensive functions or all functions consuming more than 1% of the
runtime, whichever is the smaller number, with `S(p)`, `S(2p)` and `1 - f`, also
if the hypothesis is refuted. Everything after it (invocation counts, follow-up
reasoning) covers only the flagged routines. Then state the conclusion. If
refuted: "As the time spent in the expensive routines does not grow with the
thread count, the hypothesis that redundant or increasing workload explains
poor scaling does not hold. The reason for poor scaling has to be something
else." If supported, name the critical routines, and say for each whether it is
called more often or became costlier per call.
