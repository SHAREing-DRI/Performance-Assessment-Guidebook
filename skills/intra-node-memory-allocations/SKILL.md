---
name: intra-node-memory-allocations
description: Intra-node hypothesis "concurrent memory allocations and frees". Follows synchronisation and cache thrashing in shareing:intra-node; counts memory-related system calls with strace and checks whether they grow with the thread count for a fixed problem size.
---

# Concurrent memory allocations and frees

Read `../deep-diving/SKILL.md` (`shareing:deep-diving`) and apply it.

Rationale: guidebook PDF (`../../main.pdf`), Section 9.7 "Concurrent memory
allocations and frees".

## Hypothesis

Many threads allocate and free memory at the same time. This synchronises them
(system calls, locks in the memory library), and memory handed from one thread to
another causes page faults and cache misses. For a fixed problem size, the number
of memory-related system calls then grows with the thread count.

**Predecessors:** `shareing:intra-node-synchronisation` and
`shareing:intra-node-cache-thrashing`, both. If one is still unexamined, examine
it first. If one is refuted, say so and let the analyst decide whether to go on.

Not covered: allocations which the memory library serves from its own pools
without any system call.

## Measure

Fixed problem size, same pinning and `OMP_WAIT_POLICY` for all runs. Count at
two threads (baseline, as a serial run hardly calls `futex`) and at the critical
thread count; more counts if affordable. Collect all five calls in every run.

Besides the full run, measure a very short one (e.g. a single time step) per
thread count: it captures the calls for starting the threads. Ask the user how to
shorten the run.

```bash
for p in 2 $P; do   # $P: critical core count
  for run in full short; do
    if [ $run = full ]; then args="$FULL_ARGS"; else args="$SHORT_ARGS"; fi
    OMP_NUM_THREADS=$p strace -f --seccomp-bpf -c \
      -e trace=mmap,munmap,brk,mprotect,futex \
      -o sys_${run}_p$p.txt ./app $args
  done
done
```

- Read the column `calls` (summed over all threads).
- Never take runtimes from traced runs: `strace` slows down the traced calls.
- A phase of interest cannot be selected with `strace -c`; subtracting the short
  run removes the start-up only if both runs share it.

## Control experiment (glibc only)

Once the hypothesis hardens, offer to rerun with a changed glibc behaviour (the
code stays as it is). Note the trailing underscores:

```bash
export MALLOC_TRIM_THRESHOLD_=4294967296   # 4 GiB: hardly give memory back
export MALLOC_TOP_PAD_=268435456           # 256 MiB: grow the heap in big steps
```

- Always set both. Setting either switches off glibc's dynamic `mmap` threshold;
  the trim threshold alone can then multiply `mmap` and `munmap` calls.
- Check first that the application uses the glibc allocator.
- Compare runtime (untraced) and counts with and without. The memory footprint
  grows: make sure the node has enough.
- A clear improvement is a further indicator for the hypothesis, not a fix. No
  improvement does not refute it, as contention between requests remains.

## Evaluate and follow up

Subtract the short run from the full one, per call and thread count. Then

- `N_mem(p)`: `mmap` + `munmap` + `brk` + `mprotect`,
- `N_futex(p)`: `futex`,

```
E_alloc = max( N_mem(2) / N_mem(p),  N_futex(2) / N_futex(p) )
```

The maximum raises the alarm only if both types of calls grow.

| Result                  | Traffic light | Hypothesis         | Next |
|-------------------------|---------------|--------------------|------|
| `E_alloc >= 0.8`        | green         | refuted            | † `shareing:intra-node-numa`; other open nodes of the graph |
| `0.6 <= E_alloc < 0.8`  | yellow        | supported, likely a contributor | † `shareing:core` for the allocating routines |
| `E_alloc < 0.6`         | red           | strongly supported | † as above |

If only a handful of calls remain after the subtraction, their ratio means
nothing. † A type with a handful of calls at both thread counts has not grown,
so `E_alloc` cannot indicate a problem. The verdict is inconclusive if `p = 2`
is the critical thread count (no baseline to compare with).

**Always create a comparison table** with one row per thread count, also if
refuted: `p`, the five calls (full run minus short run), `N_mem`, `N_futex`, both
ratios, `E_alloc`, traffic light. State below it which short run you subtracted.

Then state the conclusion. If refuted: "As the number of memory-related system
calls does not grow with the thread count, the hypothesis that concurrent memory
allocations and frees explain poor scaling does not hold. The reason for poor
scaling has to be something else." Add that allocations served from the memory
library's pools are invisible to this test. If supported, say which calls grow.
`strace -c` does not name the calling routines: offer to find them as a deeper
dive.

Only if the user asks what to do: eliminate the allocations (e.g. data on the
call stack), or try another allocator by preloading it (`jemalloc`, `tcmalloc`),
if the system provides one.
