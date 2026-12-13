---
name: intra-node-memory-bandwidth
description: Intra-node hypothesis "the cores exhaust the memory bandwidth". Follows redundant work in shareing:intra-node; compares the bandwidth of the relevant routines with what the machine can deliver.
---

# Memory bandwidth

Read `../deep-diving/SKILL.md` (`shareing:deep-diving`) and apply it.

Rationale: guidebook PDF (`../../main.pdf`), Section 9.4 "Memory bandwidth".

## Hypothesis

As many cores access the main memory at the same time, the memory bandwidth is
exhausted, and this causes the poor scaling.

**Predecessors:** `shareing:intra-node-redundant-work`.

## Measure

### Counter access

Check before measuring:

```bash
id -nG                                     # member of vtune?
cat /proc/sys/kernel/perf_event_paranoid   # 0 or lower without the driver
cat /proc/sys/kernel/kptr_restrict         # 0 for kernel symbols
```

With neither the `vtune` group (sampling driver) nor `perf_event_paranoid` 0, the
analyses fail. Do not change these settings yourself: they need root and weaken
the machine's security. Show the user the commands from the footnote in Section
9.4 and wait. Virtual machines often provide no counters at all.

### VTune

Take the top routines of a serial run: the top 10 or all above 1% of the
runtime, whichever is fewer. Run both analyses for several thread counts with
pinned threads, including the critical core count:

```bash
export OMP_PROC_BIND=close OMP_PLACES=cores
g=bandwidth-domain,bandwidth-utilization-type,function
for p in 1 2 4 8; do   # adapt to the machine
  OMP_NUM_THREADS=$p vtune -collect memory-access -r ma_p$p ./app
  vtune -report summary -r ma_p$p > ma_p$p.txt
  vtune -report hotspots -r ma_p$p -group-by $g -format csv -csv-delimiter comma > ma_p$p.csv

  OMP_NUM_THREADS=$p vtune -collect uarch-exploration \
    -knob collect-memory-bandwidth=true -r ue_p$p ./app
  vtune -report hotspots -r ue_p$p -group-by function -format csv -csv-delimiter comma > ue_p$p.csv
done
```

- `ma_p$p.txt`, table "Bandwidth Utilization": platform maximum, observed
  maximum and average GB/s of the **whole run**.
- `ma_p$p.csv`: per routine, the time spent at high, medium and low bandwidth.
- `ue_p$p.csv`: per routine, "DRAM Bound" and its split into "Memory Bandwidth"
  and "Memory Latency".
- GUI: both analyses are under "Micro Architecture"; for Microarchitecture
  Exploration tick "Analyze memory bandwidth".

### Likwid

`likwid-perfctr -g MEM` gives GB/s per region with the marker API (adding
markers does not alter the code). Trust it only if one routine dominates the
profile.

## Evaluate and follow up

- `B_opt`: the bandwidth a realistic code can reach on this machine. With VTune,
  take one "Platform Maximum" and use it for all runs (it varies between runs).
  With Likwid, measure `likwid-bench -t load_avx -W N:1GB:<threads>`. Never
  relate values from different tools.
- `B_i`: the bandwidth while routine `i` runs. VTune has no per-routine GB/s and
  `-time-filter` does not narrow its bandwidth table. Use, in this order: Likwid
  markers; the analyst's selection of the routine's time span in the VTune
  Bottom-up timeline; the whole-run average, only if the routine is essentially
  the whole run. Otherwise report `B_i` as not measured and the verdict as
  inconclusive; do not turn percentages into GB/s.

Judge each routine by `B_i / B_opt`; the worst one decides.

| Result                      | Hypothesis         | Next |
|-----------------------------|--------------------|------|
| `B_i >= 0.8 B_opt`          | strongly supported | † `shareing:core` for these routines (memory access), `shareing:intra-node-numa` |
| `0.6 B_opt <= B_i < 0.8 B_opt` | supported, but likely not the only cause | † as above |
| `B_i < 0.6 B_opt`           | refuted for routine `i` | † `shareing:intra-node-numa` |

A statement about the whole run ("not memory bound") says nothing about the
individual routines.

List every examined routine with `B_i / B_opt` (or "not measured"), its DRAM
Bound split and `B_opt` with its source. Then state the conclusion. If refuted:
"As the routines stay below 60% of the achievable bandwidth, the hypothesis that
exhausted memory bandwidth explains poor scaling does not hold. The reason for
poor scaling has to be something else." If supported, name the routines that
saturate the memory.
