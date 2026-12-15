---
name: shareing:deep-diving
description: Meta rules every deep-dive performance analysis skill must read and apply before it measures anything. Not a standalone analysis.
user-invocable: false
---

# Deep diving

Rules for all deep-dive skills. They override the individual skills.
Rationale: guidebook PDF (`../../main.pdf`), Chapter 7 "Workflow".

## Guardrails

- **Never alter the code under study**, not even to fix a flaw, add timers or
  try out a hypothesis. Adding marker APIs (also via
  precompilers) or switching compiler flags does not count as altering it.
- **Always ensure that the machine on which you measure is not used by someone
  else.** Check before every measurement; on clusters, use exclusive nodes, not
  login nodes. If you cannot ensure it, do not measure and tell the user. Never
  stop other people's processes.

## Workflow

1. **Before measuring,** check that there is a high-level assessment and one
   chosen rubric (core, GPU, I/O, intra-node, inter-node). Then ask, without
   justifying the questions:
   - for the assessment result, e.g. for strong scaling: which code, which
     problem size and the core count where efficiency drops. Add: "Please add
     the exact build and run command of a typical setup."
   - "Is there a particular subphase of the execution that I should focus on?
     If there is, for example, an extensive I/O phase at start-up, you might
     tell me to ignore that one."
2. **Hypothesis first:** write down effect, suspected cause, and which result
   would support or refute it. Then measure.
3. **Narrow the search space** (Section 7.1):
   - rubric;
   - when: smallest relevant phase, e.g. one solver iteration;
   - where: few characteristic ranks, nodes or cores;
   - what: the metric tied to the hypothesis.
4. **Measure** only what the hypothesis needs. Explore and zoom after collection
   if affordable; otherwise filter (marker APIs, precompilers, filter files).
   If the guidebook or the skill describes different tools, **ask the user
   interactively which ones to try out** before using any. Do not run through
   all of them by default.
5. **Evaluate:** supported, refuted or inconclusive.
6. **Log** every hypothesis: parent, search space, expectation, setup (tool,
   flags, markers, filters, exclusive machine confirmed), result, verdict, open
   follow-ups.
7. **Always compile an HTML page after an evaluation**, enriched with plots,
   screenshots of outcomes, tables, ... Show real results only. Keep it outside
   the source tree and do not publish it unasked.

## Reporting results

These apply to the chat answer and to the HTML page.

- Report only what tests the current hypothesis. Leave out observations that
  belong to other hypotheses, even if the tool shows them.
- Summarise what the numbers mean: does the hypothesis hold? If not, the cause
  has to be something else.
- **Never make direct suggestions** (what to change, fix or optimise) unless the
  user explicitly asks. Listing the follow-up hypotheses of the graph, to choose
  from, is not a suggestion.

## After each analysis

Close every evaluation with one of the following, based on its verdict:

- **Hypothesis ruled out:** go straight on to the next hypothesis along the
  dependency graph (the skill's follow-ups); do not offer to dive deeper.
  - One unexplored successor: take it, and say so.
  - Several unexplored successors: ask the analyst which to take.
  - No successor: backtrace through the analysis graph (the log of step 6) to
    the nearest node that still has unexplored successors, name these, and ask
    the analyst which to take. If none is left anywhere, say that the graph is
    exhausted.
- **Hypothesis supported, or not ruled out completely** (inconclusive, a
  routine "not measured", only some routines or thread counts covered, a
  borderline value): always offer to dive deeper. Come up with a few ideas how
  to do so, e.g. more thread counts or routines, another tool or counter, a
  narrower phase, a control experiment. Turn the chosen ones into a plan (what
  is measured, in which search space, with which tool, what supports or refutes
  the hypothesis afterwards) and **have the analyst approve it before running
  anything.** Do not start the next measurement unapproved.

Ideas for diving deeper concern the analysis, not the code. They are no
suggestions in the sense of "Reporting results".

## Science code

Do not ask for labels up front. Only if an evaluation needs to know which
routines do the actual calculations, ask a domain expert. Do not guess.

## Navigation (Section 7.2)

- Start at the rubric's top-level skill (`shareing:core`, `gpu`, `io`,
  `intra-node`, `inter-node`) and follow the edges of its graph. No random
  jumps.
- Where several edges are open, ask the analyst which to take. Return to the
  others after dead ends (see "After each analysis").
- If a node has no skill yet, say so and continue only if the analyst agrees.

## Do not

- Start with a generic hotspot analysis: the hottest routine need not be the
  problem.
- Draw conclusions from global numbers over all code, cores or ranks.
- Trawl data, also with AI, for anything but the current hypothesis.

## Writing skills

- **As brief as possible:** the skill holds the technical side; rationale and
  explanations stay in the PDF, referred to by section number and title.
- Start with "Read `../deep-diving/SKILL.md` and apply it". Do not repeat it.
- State the hypothesis first, then the predecessors (none only for top-level
  skills) and the follow-ups with the outcome leading to each.
- Top-level skills hold the hypothesis, the flow chart and the first step. Other
  skills also give the measurement and the evaluation criteria.
