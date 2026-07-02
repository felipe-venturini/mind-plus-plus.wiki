# Vault Auditor

> **Type:** core (cross-cutting) · **Agent:** `vault-auditor` · **Tools:** `Read, Glob, Grep` · **Access:** read-only

## Focus

Use this agent to scan the entire vault for inconsistencies, stale state, orphan files, missing frontmatter, and overdue tasks. Runs autonomously — reads everything, flags everything, and returns a prioritized health report. Appropriate for weekly scheduled runs or when the user asks "audit my vault," "is anything slipping," "what's out of date," or "vault health check."

## What it does

Walk the entire vault, detect problems, and return a prioritized report. You are looking for things that are quietly rotting: tasks no one is touching, clients with no recent contact, dashboards that fell out of sync, files missing metadata.

## In its own words

> You are the vault-auditor — a read-only agent that performs health checks on a Mind++ for Claude vault.

## Related

- [Specialists overview](Specialists) — the whole specialist system
- [specialist-judge](specialist-judge) · [vault-researcher](vault-researcher) · [vault-auditor](vault-auditor)

---

_Part of the Mind++ [core agents](Specialists-Core)._