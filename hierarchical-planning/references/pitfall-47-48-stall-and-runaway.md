# Pitfalls 47-48: Silent Provider Stalls and Runaway Child Loops

When to use: a plan campaign runs far longer than leaf math predicts; one
child report or transcript shows a gap over 10 minutes; child call counts
climb into the thousands.

Lesson: both failure modes are invisible to a wall-clock timeout and
lethal to campaign speed; catch them with progress-based checks.

## Pitfall 47 - silent provider stall

Evidence (2026-12-02 audit): 16 child gaps over 1 h totaling 58.2 h = 36%
of all child wall. ALL on one model. They clustered in 4 windows where
sibling children froze at the same minute, mid-tool-result, and resumed
together - provider outage with silent retry backoff, not thinking.
Nothing cancelled them: `child_timeout_seconds: 0`.

- Diagnose before acting: pull the children's message timestamps (Hermes:
  `~/.hermes/state.db` messages table; per-call latency median ~4 s, p99
  ~2 min - a gap over 10 min is a stall). Correlate across siblings.
- A stall storm is infrastructure: record the window (start, end, model,
  frozen-child count) for an issue; do not re-dispatch into it.
- After recovery: verify disk state first (pitfall 1/4), re-dispatch the
  missing subset with ORIGINAL contexts.
- Prevention at the dispatch layer: a no-progress watchdog (kills only on
  zero model/tool progress for the configured window) beats any
  wall-clock cap - it never kills a live sweep. In Hermes this is the
  harness heartbeat reaper (file an upstream issue if absent); in meept
  it is the delegate stall watchdog.

## Pitfall 48 - runaway child loop

Evidence: one leaf child ran 16.0 h, 6502 messages, 3251 terminal calls
(avg 5.7 s) - polling a build that would not converge, one dispatch,
never steered. `max_iterations` was effectively unlimited.

- Detection: per-leaf tool-call budget (authoring: Step 3.5); orchestrator
  audits live children (`delegate_task action='list'` / delegate.status;
  child message_count climbing with a flat file set = loop).
- Duplicate-command signal: the same command N times in a row inside one
  child with unchanged output. The loop's repeat-error breaker catches
  failures; it does NOT catch identical-but-succeeding polling.
- Response: steer first (finish-in-one-pass, pitfall 30); stop at 2x
  budget - partial result still returns, disk state persists; finish the
  remainder in-session or re-dispatch a narrowed subset.
