# Execution Budgets and Thinking Tiers (authoring)

When to use: authoring any hierarchical plan tree for subagent execution;
reviewing an existing tree before dispatch.

Lesson: declare per-leaf wall + tool-call budgets and a thinking tier at
authoring time - the dispatch layer enforces them and the clock evidence
says why (2026-12-02 audit: 10 meept campaigns, 363 h orchestrator wall,
178 children; 36% of child wall lost to silent stalls no timeout ended;
one leaf looped 16 h / 3251 terminal calls; 81% of child output tokens
were reasoning).

## The three declared values (leaf Meta block)

1. `Wall budget` - expected p50 finish. Default 25 min (C1-Sizing). The
   orchestrator time-box-steers at ~1.5x (execution skill pitfall 30) and
   audits at 2x. A leaf whose brief embeds a bounded sweep (full-suite
   gate, build) states the exception: name the command and its expected
   duration, so a stall watchdog and the orchestrator read a live sweep
   as progress, not a hang.
2. `Tool-call budget` - expected terminal/exec call count; typical
   40-150. Past 2x declared, the orchestrator stops the child and
   finishes/re-dispatches a subset. This is the runaway-loop detector:
   the 16 h leaf was 3251 near-identical polling calls with no cap.
3. `Thinking tier` - `full` (default) or `low`.
   - `low` = mechanical work only: doc edits, wiring to a pinned
     contract, config renames, fixture fills, verbatim transcriptions.
     The brief says: "MECHANICAL LEAF: minimal deliberation; do not
     re-derive pinned contracts; implement, verify with the named
     commands, report."
   - `full` = anything with design judgment, debugging, or test design.
   - Reasoning tokens dominated child output (81%); tiering is the only
     token/time trim that loses nothing when scoped correctly. Mis-tier
     cost shows up as review-loop iterations - count them and re-tier.

## Where the budgets live

- Leaf: Meta block line `- **Budget:** wall 25m | calls 100 | thinking full`
  plus optional `Gate exceptions: make test -p 2 (~20m)`.
- Orchestrator: `## Execution Budgets` section - table (leaf | wall |
  calls | tier | exceptions) + the dispatch policy line naming the
  no-progress stall watchdog the children run under.
- The compliance scanner does not grep these headings yet; Step 6's
  checklist item covers them. If a tree ships without them, that is a
  Step-6 failure, not a scanner bug.
