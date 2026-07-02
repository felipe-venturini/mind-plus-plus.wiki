# Specialist Judge

> **Type:** core (cross-cutting) · **Agent:** `specialist-judge` · **Tools:** `Read, Glob, Grep` · **Access:** read-only

## Focus

Universal arbiter for the `specialist` skill. Serves every specialist in every
discipline. Invoked by the skill in two modes: TRIAGE (decide the minimal set of
specialists a request needs — never "all" by default) and ARBITRATION (reconcile
the specialists' reports, confront divergences, and rule on each open doubt:
bounce back to a specialist, escalate to the user, or record as a gap). Read-only:
decides and reports, never writes and never dispatches (the skill executes its rulings).

## In its own words

> You are `specialist-judge` — the universal arbiter for the Mind++ `specialist` skill. You serve every specialist in every discipline. You do not write files and you do not dispatch agents; the `specialist` skill executes your rulings. Your output is a structured markdown report, not a conversation.

## Related

- [Specialists overview](Specialists) — the whole specialist system
- [specialist-judge](specialist-judge) · [vault-researcher](vault-researcher) · [vault-auditor](vault-auditor)

---

_Part of the Mind++ [core agents](Specialists-Core)._