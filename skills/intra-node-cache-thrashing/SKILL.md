---
name: intra-node-cache-thrashing
description: Intra-node hypothesis "cache thrashing". Follows redundant work in shareing:intra-node; checks per routine whether the total number of cache misses grows with the thread count for a fixed problem size.
---

# Cache thrashing

Read `../deep-diving/SKILL.md` (`shareing:deep-diving`) and apply it.

Rationale and examples: guidebook PDF (`../../main.pdf`), Section 9.6 "Cache
thrashing".

## Hypothesis

As many cores access memory, cache lines which are still in use are evicted all
the time: the code suffers from conflict and capacity misses in caches that
threads share. For a fixed problem size, the total number of misses of a routine
then grows with the thread count.

**Predecessors:** `shareing:intra-node-redundant-work` (invocation counts do not
depend on the thread count, but each invocation gets costlier).
`shareing:intra-node-memory-bandwidth` is a sibling worth examining too.

Not covered: data that is touched once (cold or streaming; its misses do not
depend on `p`), and lines bouncing between cores through true or false sharing.

## Measure

### Counter access

Check as in `shareing:intra-node-memory-bandwidth` (groups `vtune`,
`perf_event_paranoid`). Do not change these settings yourself: they need root.
Show the user the commands and wait. Virtual machines often provide no counters.

### Setup

- Take the top routines of a serial run: the top 10 or all above 1% of the
  runtime, whichever is fewer. Keep only those which spend a relevant share of
  their time waiting for data from caches or memory.
- Fixed problem size, same pinning for all runs, several thread counts including
  the critical core count.
- Sum the counts over all threads.
- Check the cache topology (`likwid-topology`, `lstopo`): which levels are
  shared by how many cores.

Ask the user which tool to use (likwid or VTune).

### Process placement

Independent indicator: compare the scaling with and without
`OMP_PROC_BIND=close OMP_PLACES=cores`. A qualitatively different scaling
suggests that caches play an important role. It does not replace the miss
counts. Apart from this comparison, use the same pinning for all runs.

### Likwid

Markers give per-routine counts. `MEM` is what misses the last-level cache, `L3`
what misses L2:

```bash
for p in 1 2 4 8; do   # adapt to the machine
  export OMP_NUM_THREADS=$p
  likwid-perfctr -C 0-$((p-1)) -g MEM -m -o mem_p$p.csv ./app
  likwid-perfctr -C 0-$((p-1)) -g L3  -m -o l3_p$p.csv ./app
done
```

### VTune

```bash
for p in 1 2 4 8; do
  OMP_NUM_THREADS=$p vtune -collect memory-access -r ct_p$p ./app
  vtune -report hotspots -r ct_p$p -group-by function -format csv -csv-delimiter comma > ct_p$p.csv
done
```

Use "LLC Miss Count" per function; "L2 Bound", "L3 Bound" and "DRAM Bound" show
where the stalls go. LLC Miss Count only counts loads that miss; prefetched data
is invisible, so cross-check with a data volume in doubt.

## Evaluate and follow up

`M(p)`: total misses (or data volume) of a routine on `p` threads, summed over
threads, for one cache level. Compare the serial run with the critical thread
count; the worst routine decides.

| `M(1) / M(p)`  | Hypothesis                       | Next |
|----------------|----------------------------------|------|
| `>= 0.8`       | refuted for the routine          | † `shareing:intra-node-numa` |
| `0.6` to `0.8` | supported                        | `shareing:intra-node-memory-allocations` if the routines allocate (see there for its predecessors); † `shareing:core` for these routines |
| `< 0.6`        | strongly supported (severe)      | as above |

A high miss rate alone proves nothing; only the growth with `p` counts. Do not
use cachegrind: it runs threads one at a time and does not reproduce competition
for shared caches.

Double-check a positive result if several caches of the same level exist (two
sockets, efficiency core clusters): rerun with the same `p` and
`OMP_PROC_BIND=spread`. If the misses drop, the threads competed for capacity.

**Always create a comparison table** per examined routine (and cache level),
also if the hypothesis is refuted. One row per variant: every thread count, and
every pinning variant such as `close` vs `spread` if you ran it. Columns:

| Variant | Threads `p` | Pinning | Loads | Cache misses `M(p)` | Miss rate | `M(1)/M(p)` | Bound (%) | Time |
|---------|-------------|---------|-------|---------------------|-----------|-------------|-----------|------|

- Miss rate = misses / loads, from the same run and level. Likwid: the
  `L2CACHE` and `L3CACHE` groups report miss ratios; VTune: LLC Miss Count
  divided by the load count. If the load count is unavailable, write "not
  measured"; do not estimate it.
- Bound: VTune's L2/L3/DRAM Bound; with Likwid, "not measured" or the data
  volume instead.
- Add further columns if they help (data volume in GB, misses per
  instruction), but never drop the above. Take every value from one tool; do
  not mix tools in a table. Note that the miss rate alone is no verdict; the
  `M(1)/M(p)` column is.
- Include this table in the chat answer and in the HTML page.

Then state the conclusion. Mention the cache level, tool and thread counts used. If refuted: "As the
number of cache misses of the expensive routines does not grow with the thread
count, the hypothesis that cache thrashing explains poor scaling does not hold.
The reason for poor scaling has to be something else." If supported, name the
routines that thrash, and suggest tiling to the per-thread cache share, padding
against set conflicts, or mixing cache-hungry tasks with others.
