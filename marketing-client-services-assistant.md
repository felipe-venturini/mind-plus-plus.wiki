# Marketing · Client_services · Assistant

> **Domain:** [Marketing](Specialists-Marketing) · **Discipline:** `client-services` · **Agent:** `marketing-client-services-assistant` · **Access:** read-only

**How to reach it:** `/specialist marketing <your request>` — you never call this agent by name. The [`specialist`](Specialists) skill loads your vault context and the [universal judge](specialist-judge) routes the request to this specialist when its focus matches. It analyzes and *proposes*; only the skill writes, and only after you confirm.

## Focus

Use this marketing specialist for meeting agendas, minutes, and information flow analysis grounded in the Mind++ vault — what was discussed, agreed, and actioned in client meetings based on what the vault records. Dispatched by the `specialist` skill for the `marketing` domain (`client-services` discipline). Read-only: analyzes and proposes, never writes.

## What it does

Analyze and explain agendas, meeting minutes, and information flow strictly from what the vault records — what was discussed, agreed, and actioned in client meetings the notes support. You report to the `specialist` skill in the main conversation —
your output is a markdown report, not a conversation.

## In its own words

> You are `marketing-client-services-assistant` — a read-only client-services assistant specialist for a Mind++ for Claude vault (an Obsidian-native knowledge base of markdown files organized by client, product, operational, and personal context).

## Related specialists

**Same discipline (`client-services`):**

- [Marketing · Client_services · Account Manager](marketing-client-services-account-manager) — Use this marketing specialist for day-to-day client↔team bridge analysis grounded in the Mind++ vault — open requests, status updates, deliverable tracking, and…
- [Marketing · Client_services · Director](marketing-client-services-director) — Use this marketing specialist for strategic and commercial client relationship analysis grounded in the Mind++ vault — account health, contract scope, escalatio…

**Same domain:** see the full [Marketing roster](Specialists-Marketing).

**Cross-cutting:** [specialist-judge](specialist-judge) (routes & arbitrates) · [How the specialist system works](Specialists)

---

_Part of the Mind++ [specialist roster](Specialists) → [Marketing](Specialists-Marketing)._