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
  try out a hypothesis. Only propose changes. Adding marker APIs (also via
  precompilers) or switching compiler flags does not count as altering it.
- **Always ensure that the machine on which you measure is not used by someone
  else.** Check before every measurement; on clusters, use exclusive nodes, not
  login nodes. If you cannot ensure it, do not measure and tell the user. Never
  stop other people's processes.

## Workflow

1. **Prerequisites:** a high-level assessment, one chosen rubric (core, GPU,
   I/O, intra-node, inter-node) and labelled science code. Ask for what is
   missing.
2. **Hypothesis first:** write down effect, suspected cause, and which result
   would support or refute it. Then measure.
3. **Narrow the search space** (Section 7.1):
   - rubric;
   - when: smallest relevant phase, e.g. one solver iteration;
   - where: few characteristic ranks, nodes or cores;
   - what: the metric tied to the hypothesis.
4. **Measure** only what the hypothesis needs. Explore and zoom after collection
   if affordable; otherwise filter (marker APIs, precompilers, filter files).
5. **Evaluate:** supported, refuted or inconclusive.
6. **Log** every hypothesis: parent, search space, expectation, setup (tool,
   flags, markers, filters, exclusive machine confirmed), result, verdict, open
   follow-ups.
7. **Always compile an HTML page after an evaluation**, enriched with plots,
   screenshots of outcomes, tables, ... Show real results only. Keep it outside
   the source tree and do not publish it unasked.

## Science code

After the first profile, ask a domain expert to label the routines that do the
actual calculations. Do not guess.

## Navigation (Section 7.2)

- Start at the rubric's top-level skill (`shareing:core`, `gpu`, `io`,
  `intra-node`, `inter-node`) and follow the edges of its graph. No random
  jumps.
- Where several edges are open, ask the analyst which to take. Return to the
  others after dead ends.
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
