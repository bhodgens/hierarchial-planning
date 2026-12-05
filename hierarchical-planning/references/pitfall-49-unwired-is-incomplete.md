# Pitfall 49: Unwired work is not complete

When to use: closing any plan branch whose feature needs production wiring (daemon wiring, publisher wiring, CLI registration, config surface).

Lesson: a branch whose feature requires production wiring is not COMPLETE until the wiring lands and a live-system test exercises it. In-process tests prove machinery; they do not prove the feature works.

- Wiring known-open at close = BLOCKED or COMPLETE-PENDING-WIRING, never COMPLETE. Failure to wire is a hard failure, not a follow-up footnote.
- Closing checklist addition: grep for the wiring seam (daemon wiring sites, publisher/registration callers, config->struct propagation). Zero production callers = OPEN, regardless of test status.
- When the wiring gap is discovered at close: file the follow-up issue, reopen/amend the tree with an explicit wiring branch (05-daemon-wiring shape), downgrade every affected COMPLETE row, and state the feature is production-inert in any completion report.
- Test-suite blind spot: in-process rigs + injectable seams make unwired features fully "green." An e2e suite that never boots the live system cannot catch this. Require at least one flag-on live-system scenario before any COMPLETE claim on a config-gated feature.
- Real case (2026-12-03, meept refusal-supervisor tree): 14 leaves green, merged, "campaign complete" - while the daemon never wired the config onto agent loops. Owner ruling: failure to wire is a hard failure.
