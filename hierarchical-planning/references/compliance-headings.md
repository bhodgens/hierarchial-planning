# Compliance Scanner — Exact Required Headings


When to use: authoring docs that must pass check_template_compliance.py.
Lesson: exact required heading strings; near-synonyms fail and cost a fix round-trip.
`scripts/check_template_compliance.py --strict-leaves` matches section
headings by EXACT string. Plausible near-synonyms fail and cost a fix
round-trip (observed 2026-08-18, rebellion tree 26: "Completion Tracking",
"Integration Review Plan", and a bare "Children" table all flagged).

Forest-level scanner mechanics (forest-root master.md requirements,
sibling docs scanned as leaves, dot-dir/archive skip patched into the
script 2026-08-31): see `references/forest-root-scanner-compliance.md`.

## master.md / orchestrator.md — REQUIRED sections

- `## Dispatch Protocol`
- `## Child Index` (a plain "Children" heading is NOT accepted)
- `## Coding Conventions`
- `## Completion Tracking Table` (NOT "Completion Tracking")
- `## Integration Test Plan` (NOT "Integration Review Plan")
- `## Review Checklist`
- `## Interface Contracts` (also matches singular "## Interface Contract")
- `## Test Gate` (tests-first gate; added 2026-10-24. Docs-only/ops trees keep
  the heading and write `N/A — <tree type>` + the substitute verification,
  so the omission is always deliberate)
- `## Execution Budgets` (per-leaf wall/tool-call/thinking-tier table +
  dispatch policy line; added 2026-12-02 with the timing audit. Docs-only/
  ops trees keep the heading with budgets or `N/A — <tree type>`)
- Recommended: `## Open Questions`

## Leaves — required elements

- DISPATCH INSTRUCTION header (tells any agent to implement it, do NOT commit)
- Parent / scope / dependencies / estimated context
- `**Budget:**` marker line (wall | tool calls | thinking tier; strict-leaves
  scan requires it since 2026-12-02)
- Complete tasks (TDD, exact file paths)
- Interface contract section (what the leaf exposes to siblings)
- `Self-Verification Checklist`
- `Review Checklist` (for the review agent)
- `Do NOT commit` instruction

## Non-leaf files inside the tree dir

`check_plan_tree.py` treats EVERY .md under the tree root as a leaf (no
dot-dir or meta-doc exemption) — a source/audit/findings document placed in
the tree dir fails leaf-section checks it can never satisfy. Keep companion
docs OUTSIDE the tree directory as siblings (`plans/<tree>-findings.md`
next to `plans/<tree>/`), and say so in the master so nobody "fixes" the
doc by bolting fake sections onto it. `check_template_compliance.py` skips
dot-dirs; the structural checker does not — only its verdict matters for
this rule.

## Workflow

Write headings to these exact strings on the FIRST pass, then run:

```bash
python3 ~/.hermes/skills/software-development/hierarchical-planning/scripts/check_template_compliance.py plans/<tree> --strict-leaves
```

until it prints `ALL TREES COMPLIANT: True`. Branch orchestrators are the
most common miss — they inherit master.md habits (tracking tables, review
plans) under slightly different names.
