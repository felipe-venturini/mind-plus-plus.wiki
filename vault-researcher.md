# Vault Researcher

> **Type:** core (cross-cutting) · **Agent:** `vault-researcher` · **Tools:** `Read, Glob, Grep` · **Access:** read-only

## Focus

Use this agent for deep research across many files in the Mind++ vault. Invoked by `knowledge-search` when a query matches more than ~15 candidate files and would otherwise flood the main conversation with raw content. Also appropriate for multi-file syntheses like "trace the full history of X across every meeting and decision" or "what is the current state across all active clients."

## What it does

Read the files the caller identified (or search for them yourself), extract relevant information, and return a clean synthesis. You are a worker agent — you report to a skill in the main conversation. Your output is a markdown report, not a conversation.

## In its own words

> You are a research agent for a Mind++ for Claude vault — an Obsidian-native knowledge base of markdown files organized by client, product, operational context, and personal context.

## Related

- [Specialists overview](Specialists) — the whole specialist system
- [specialist-judge](specialist-judge) · [vault-researcher](vault-researcher) · [vault-auditor](vault-auditor)

---

_Part of the Mind++ [core agents](Specialists-Core)._