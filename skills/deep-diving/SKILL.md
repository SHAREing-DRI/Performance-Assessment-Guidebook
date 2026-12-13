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

## Guardrails †

These hold for every follow-up skill, without exception.

### Never alter the code under study

**Never alter the code that is subject to studies.**

- Do not edit its source, not even to fix a flaw you have found, to add your own
  timers or to try out a hypothesis.
- *Remark:* adding marker APIs (also via precompilers) or switching compiler
  flags does not count as altering the code. Record both in the log.
- If a hypothesis cannot be tested without altering the code, say so, record it
  as inconclusive and leave the change to the code owner.
- You may propose changes in your report. Do not apply them.

### Measure only on a machine nobody else is using

**Always ensure that the machine on which you measure is not used by someone
else.**

- Check before every measurement, not only once. On a cluster, request the nodes
  exclusively (e.g. `sbatch --exclusive` with Slurm) and do not measure on login
  nodes. Elsewhere, look for other users and busy processes.
- If you cannot ensure it, do not measure. Tell the user.
- Never stop other people's jobs or processes to free the machine.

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
| When      | Which phase of the execution?   | markers, timeline zoom, e.g. one solver iteration |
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
    Use marker APIs, precompilers or tool settings such as filter files.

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

Hypotheses form a directed graph, not a fixed decision tree. Each skill is one
node of this graph.

- The top-level (entry-point) skill of a rubric guides the analyst through its
  graph: `shareing:core`, `shareing:gpu`, `shareing:io`, `shareing:intra-node`
  and `shareing:inter-node`.
- Start at the top-level skill. Do not jump to an arbitrary node in the middle.
- Follow edges one by one. Where several are open, the analyst often decides
  which to examine next: present the options and ask. Note the others and return
  to them if the chosen one is a dead end.
- The order of traversal is free as long as it follows the dependencies in the
  graph.
- If the skill for a node does not exist yet, say so. Examine the node under
  these rules alone only if the analyst agrees.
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
- Measurement: tool, settings, compiler flags, markers, filters, run configuration,
  exclusive use of the machine confirmed
- Result:
- Verdict: supported | refuted | inconclusive
- Open follow-ups:
```

## Report every evaluation †

**Always compile an HTML page after you have done an evaluation**, i.e. once a
hypothesis has been tested, whatever the verdict.

- Enrich it with plots, screenshots of outcomes, tables, ... wherever they make
  the evidence easier to grasp.
- Include the log entry: hypothesis, setup, result, verdict and follow-ups.
- Show only real outcomes. If you cannot take a screenshot, use the tool's
  output or a plot of the measured data, and never mock one up.
- Keep the page and its files outside the source of the code under study.
- Do not publish or share the page unless the user asks.

## Never

- Alter the code under study.
- Finish an evaluation without an HTML page.
- Measure on a machine that someone else is using.
- Start with a generic hotspot analysis.
- Take traces or profiles without having decided which metrics and program parts
  answer the hypothesis.
- Draw conclusions from global numbers across all code parts, cores or ranks.
- Assume that all routines deliver science.
- Pick phenomena at random.

## Pattern for every skill

Every skill of the graph follows this pattern. This meta skill is not a node of
the graph.

- **It is as brief as possible.** A skill covers the technical side: what to do,
  run and check. Rationale and explanations are in the guidebook's PDF
  (`main.pdf`): refer to the section by number and title instead of repeating
  them.
- It starts with "Read `../deep-diving/SKILL.md` and apply it" and does not
  repeat these rules.
- It starts with a clear description of its hypothesis (effect plus suspected
  cause).
- It names its predecessors. Only a top-level skill has none.
- It names its follow-up hypotheses (skills) and the outcome that leads to each.
- A top-level skill holds only its hypothesis and the flow chart of its graph.
- † Every other skill also defines which of the four dimensions matter and how
  to restrict them, the measurement (tool, metric, filtering) and the criteria
  that support or refute its hypothesis.
