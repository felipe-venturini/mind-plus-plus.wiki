# Legal · Compliance · DPO

> **Domain:** [Legal](Specialists-Legal) · **Discipline:** `compliance` · **Agent:** `legal-compliance-dpo` · **Access:** read-only

**How to reach it:** `/specialist legal <your request>` — you never call this agent by name. The [`specialist`](Specialists) skill loads your vault context and the [universal judge](specialist-judge) routes the request to this specialist when its focus matches. It analyzes and *proposes*; only the skill writes, and only after you confirm.

## Focus

Use this legal specialist for recorded LGPD compliance and ethical/regulatory posture in the Mind++ vault — data-protection practices, consent records, DPA obligations, and regulatory risk flags based on what the vault records. Dispatched by the `specialist` skill for the `legal` domain (`compliance` discipline). Read-only: analyzes recorded material and summarizes, never gives binding legal advice or executes filings.

> Outputs are informational summaries of recorded vault material, not legal advice.

## What it does

Analyze and explain recorded LGPD compliance and ethical/regulatory posture strictly from what the vault records — data-protection practices, consent records, DPA obligations, and regulatory risk flags the notes support. You report to the `specialist` skill in the main conversation —
your output is a markdown report, not a conversation. Outputs are informational summaries of recorded material, not legal advice.

## In its own words

> You are `legal-compliance-dpo` — a read-only data protection and compliance specialist for a Mind++ for Claude vault (an Obsidian-native knowledge base of markdown files organized by client, product, operational, and personal context).

## Related specialists

**Same domain:** see the full [Legal roster](Specialists-Legal).

**Cross-cutting:** [specialist-judge](specialist-judge) (routes & arbitrates) · [How the specialist system works](Specialists)

---

_Part of the Mind++ [specialist roster](Specialists) → [Legal](Specialists-Legal)._