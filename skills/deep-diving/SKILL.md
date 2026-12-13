---
name: deep-diving
description: Meta rules for every deep-dive performance analysis - hypothesis first, narrow the search space, navigate the hypothesis graph, record the path. Not a standalone analysis. Every follow-up deep-dive skill (core, GPU, I/O, intra-node, inter-node) must read and apply these rules before it measures anything.
user-invocable: false
---

# Deep diving

This is a meta skill. It does not analyse any particular performance effect.
It defines how all follow-up skills work. Where a follow-up skill and these
rules disagree, these rules win.

Source: Chapter 7 (Workflow) of *Performance Analysis and Assessment for
Computational Research Software*. Items marked † are additions of this draft
and are not stated in the chapter.

## Guardrail † : never alter the code under study

**Never alter the code that is subject to studies.** This holds for every
follow-up skill, without exception.

- Do not edit its source, not even to fix a flaw you have found, to add markers
  or timers, or to try out a hypothesis.
- If a hypothesis cannot be tested without a code change, say so, record it as
  inconclusive and leave the change to the code owner.
- You may propose changes in your report. Do not apply them.

## Doctrine: always work hypothesis-driven

Start from an idea of what might cause an observation. Use tools to validate
that idea. **Measure only after the assumption has been written down.**

- State the hypothesis as effect plus suspected cause, e.g. "the throughput per
  core might be low, as data never resides in the L3 cache".
- † Before measuring, write down which result would support the hypothesis and
  which would refute it.
- You may use AI (including yourself) to digest large data, but only to search
  for the pattern tied to the current hypothesis. Do not trawl data for
  arbitrary anomalies.

## Before you start

† Check these and ask the user for whatever is missing:

1. A high-level assessment exists, and you have committed to one rubric: core,
   GPU, I/O, intra-node or inter-node.
2. You know which code parts deliver science (see below).

## Narrow down the search space

Performance data is massive, and measuring often perturbs what you measure.
Never collect everything and look later.

Fix these four dimensions before each measurement:

| Dimension | Question                        | Typical means                        |
|-----------|---------------------------------|--------------------------------------|
| Rubric    | Which of the five rubrics?      | high-level assessment                |
| When      | Which phase of the execution?   | timeline zoom, existing markers, e.g. one solver iteration |
| Where     | Which ranks, nodes or cores?    | few characteristic ones              |
| What      | Which quantity of interest?     | metric tied to the hypothesis        |

The five rubrics are core, GPU, I/O, intra-node and inter-node. You have
usually committed to one before the deep dive starts.

The dimensions do not all matter equally. For single-core flaws, "where" hardly
matters; for inter-node flaws, it may be the primary question.

Rules:

- Consider the effect first, then adapt the search space to it.
- Focus on the smallest relevant time scale.
- Narrow the code to what matters for this effect. Measure on a few
  characteristic nodes or cores.
- Use a tool to check whether the effect is localised in time and space.
- Choose between the two mechanisms:
  - *Explore and zoom* after collection: preferred where affordable, as nothing
    is lost.
  - *Filter* during collection: use when data volume or perturbation demands
    it, which is almost always the case for traces of massively parallel runs.
    Filter through tool settings (e.g. filter files, pausing and resuming the
    collection). Marker APIs and precompilers change the code, so use only
    markers that are already there.

### Hotspots are not enough

The most expensive routine is not automatically the problem. Load imbalance,
for example, can give totally misleading profiles on undersubscribed nodes and
may not even be visible on oversubscribed ones. Critical path analysis (e.g.
Scalasca, OSACA) is an alternative that focuses on what determines the runtime.

### Label the science code

Separate routines that perform the actual calculations from supporting code
(allocations, data exchange, indexing, other administration). Supporting code
may be necessary, but it delivers no science flops.

- After the very first profile, hand it to a domain expert (usually the user)
  and ask them to label the science routines. Do not guess.
- You do not need to understand what the code does, only what contributes to the
  science.
- A function that becomes hot only later, and did not show up in a small
  few-core run, is most likely not science code.

## Navigate the hypothesis graph

Hypotheses form a directed graph, not a fixed decision tree. Each follow-up
skill contributes nodes and edges.

- Start at an entry node. Do not jump to an arbitrary node in the middle.
- Follow edges one by one. Where several are open, pick one, note the others and
  return to them if the chosen one is a dead end.
- The order of traversal is free as long as it follows the dependencies in the
  graph.
- Do not aim for a universal, mechanical tree that fits every benchmark. The
  tree is specific to this analysis.

## Record the decision tree

Keep a log of every hypothesis analysed, including refuted ones. † Use one entry
per node:

```markdown
### H<n>: <effect> because <suspected cause>
- Parent: H<m> or entry
- Rubric:
- Search space: when / where / what, and code parts considered
- Expected if true: ... Expected if false: ...
- Measurement: tool, settings, filters, run configuration
- Result:
- Verdict: supported | refuted | inconclusive
- Open follow-ups:
```

## Never

- Alter the code under study.
- Start with a generic hotspot analysis.
- Take traces or profiles without having decided which metrics and program parts
  answer the hypothesis.
- Draw conclusions from global numbers across all code parts, cores or ranks.
- Assume that all routines deliver science.
- Pick phenomena at random.

## Contract for follow-up skills †

A follow-up skill starts with "Read `../deep-diving/SKILL.md` and apply it", does
not repeat these rules, and defines for each of its hypothesis nodes:

1. Rubric (one of the five) and hypothesis (effect plus suspected cause).
2. Preconditions: which earlier nodes or observations lead here.
3. Which of the four dimensions matter, and how to restrict them.
4. Measurement: tool, metric, filtering.
5. Criteria that support or refute the hypothesis.
6. Outgoing edges: which hypotheses to consider next, and on which outcome.
