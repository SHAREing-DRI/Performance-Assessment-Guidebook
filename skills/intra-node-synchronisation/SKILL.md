---
name: intra-node-synchronisation
description: Intra-node hypothesis "synchronisation and lock contention". Follows redundant or increasing workload in shareing:intra-node; checks how much of the aggregated thread time is lost on spinning and waiting for locks, and on which objects.
---

# Synchronisation and lock contention

Read `../deep-diving/SKILL.md` (`shareing:deep-diving`) and apply it.

Rationale: guidebook PDF (`../../main.pdf`), Section 9.4 "Synchronisation and
lock contention".

## Hypothesis

Too many critical sections, locks or other synchronisation points which only
one thread can pass at a time. Threads wait for each other, and the code does not
scale although enough concurrent work exists. The loss grows with the thread
count.

**Predecessors:** `shareing:intra-node-redundant-work`. Also reachable from the
proposed task serialisation node.

Not covered: waiting at barriers because of imbalance
(`shareing:intra-node-balancing`), and cache lines bouncing between cores through
false sharing (`shareing:intra-node-cache-thrashing`).

## Measure

Restrict the measurement to the phase of interest and the critical core count.
Take a serial run (`p = 1`) as baseline: nobody competes for a lock there. Use
the same thread pinning for all runs.

```bash
# keep OMP_WAIT_POLICY identical for all runs
for p in 1 $P; do   # $P: critical core count; add more counts if affordable
  OMP_NUM_THREADS=$p vtune -collect threading -r th_p$p ./app
  vtune -report summary -r th_p$p > th_p$p.txt
  vtune -report hotspots -r th_p$p -group-by function -format csv -csv-delimiter comma > th_p$p.csv
done
```

GUI: Threading analysis under "Parallelism". Column names vary between VTune
versions. Read from the summary: wall time, Effective Time, Spin Time, Overhead
Time and the Top Waiting Objects. Threads that sleep appear as wait time, not
spin time: add both and never change `OMP_WAIT_POLICY` between runs.

### Voluntary context switches

A cheap indicator that threads block each other (sysstat):

```bash
OMP_NUM_THREADS=$p pidstat -w -t 1 -e ./app   # or attach: -p <PID> 1
```

`cswch/s` is the voluntary rate per thread; compare thread counts. It does not
say what a thread waits for, spinning does not show up, and runs below one second
yield no sample. It does not replace `E_sync`.

### Evidence in the profile

OpenMP locks live in the runtime (`libiomp5`/`libomp`), not in the user code.
Search the function-grouped hotspots (and Bottom-up) for:

- `__kmpc_set_lock`, `__kmpc_set_nest_lock` (explicit locks) and
  `__kmpc_critical` (critical sections), plus `__kmp_*` wait and yield routines
  below them; names vary with the runtime version;
- for pthread or C++ mutexes: `pthread_mutex_lock`, `__lll_lock_wait`, `futex`.

Their time should be Spin or Wait Time, not Effective Time. Use Caller/Callee or
Function / Call Stack to name the user function that takes the lock, and the
Sync Object grouping to tell mutexes and critical sections from barriers.

Presence alone is no evidence, as every lock call costs a little. Only the share
of the aggregated thread time, and its growth with `p`, counts. A barrier looks
like a lock in a profile: check the object before blaming a lock.

## Evaluate and follow up

```
W_sync = (t_spin + t_overhead + t_lock) / (p * t_wall)      E_sync = 1 - W_sync
```

All times summed over threads, for the phase of interest.

| Result                    | Traffic light | Hypothesis         | Next |
|---------------------------|---------------|--------------------|------|
| `E_sync >= 0.8`           | green         | refuted            | † `shareing:intra-node-numa`; other open nodes of the graph |
| `0.6 <= E_sync < 0.8`     | yellow        | supported, likely not the only cause | name the objects and routines; `shareing:intra-node-memory-allocations` (see there for its predecessors); other open nodes |
| `E_sync < 0.6`            | red           | strongly supported | as above |

A high `W_sync` already at few threads hints at long critical sections; one that
only explodes at many threads hints at a lock entered very often. A single
dominating object is a good target; waiting spread over many objects points at
the synchronisation scheme.

**Always create a comparison table** with one row per run (thread count), also
if refuted: `p`, `t_wall`, effective, spin, overhead and lock wait time,
`W_sync`, `E_sync`, traffic light. Below it, list the top waiting objects with
their share of the wait time and their calling routine for the critical thread
count. Take all values from one tool and one wait policy.

Then state the conclusion. If refuted: "As the threads lose less than 20% of
their time to spinning and waiting for locks, the hypothesis that
synchronisation and lock contention explains poor scaling does not hold. The
reason for poor scaling has to be something else." If supported, name the
objects and routines that cause the waiting, and say how `W_sync` evolves with
the thread count. Give no suggestions how to change the code unless asked.
