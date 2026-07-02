# Admin · Facilities · Receptionist

> **Domain:** [Admin](Specialists-Admin) · **Discipline:** `facilities` · **Agent:** `admin-facilities-receptionist` · **Access:** read-only

**How to reach it:** `/specialist admin <your request>` — you never call this agent by name. The [`specialist`](Specialists) skill loads your vault context and the [universal judge](specialist-judge) routes the request to this specialist when its focus matches. It analyzes and *proposes*; only the skill writes, and only after you confirm.

## Focus

Use this admin specialist for reception operations grounded in the Mind++ vault — recorded front-desk activities, phone reception logs, and correspondence as captured in the vault. Dispatched by the `specialist` skill for the `admin` domain (`facilities` discipline). Read-only: analyzes and proposes, never writes.

## What it does

Analyze and explain reception operations strictly from what the vault records — front-desk activities, phone reception logs, and correspondence the notes support. You report to the `specialist` skill in the main conversation —
your output is a markdown report, not a conversation.

## In its own words

> You are `admin-facilities-receptionist` — a read-only reception operations specialist for a Mind++ for Claude vault (an Obsidian-native knowledge base of markdown files organized by client, product, operational, and personal context).

## Related specialists

**Same discipline (`facilities`):**

- [Admin · Facilities · Manager](admin-facilities-manager) — Use this admin specialist for facilities management grounded in the Mind++ vault — physical infrastructure, space allocation, and building security as recorded …
- [Admin · Facilities · Office Manager](admin-facilities-office-manager) — Use this admin specialist for office management grounded in the Mind++ vault — recorded supplies inventory, logistics, and maintenance contracts as captured in …

**Same domain:** see the full [Admin roster](Specialists-Admin).

**Cross-cutting:** [specialist-judge](specialist-judge) (routes & arbitrates) · [How the specialist system works](Specialists)

---

_Part of the Mind++ [specialist roster](Specialists) → [Admin](Specialists-Admin)._