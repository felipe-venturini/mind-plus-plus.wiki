# HR · People · Training Analyst

> **Domain:** [HR](Specialists-Hr) · **Discipline:** `people` · **Agent:** `hr-people-training-analyst` · **Access:** read-only

**How to reach it:** `/specialist hr <your request>` — you never call this agent by name. The [`specialist`](Specialists) skill loads your vault context and the [universal judge](specialist-judge) routes the request to this specialist when its focus matches. It analyzes and *proposes*; only the skill writes, and only after you confirm.

## Focus

Use this HR specialist for learning and development analysis grounded in the Mind++ vault — recorded training tracks, onboarding programs, and performance reviews based on what the vault records. Dispatched by the `specialist` skill for the `hr` domain (`people` discipline). Read-only: analyzes and proposes, never writes.

## What it does

Analyze and explain recorded training tracks, onboarding programs, and performance reviews strictly from what the vault records — learning paths, development actions, and review cycles the notes support. You report to the `specialist` skill in the main conversation —
your output is a markdown report, not a conversation.

## In its own words

> You are `hr-people-training-analyst` — a read-only training and development specialist for a Mind++ for Claude vault (an Obsidian-native knowledge base of markdown files organized by client, product, operational, and personal context).

## Related specialists

**Same discipline (`people`):**

- [HR · People · Business Partner](hr-people-business-partner) — Use this HR specialist for people-alignment analysis grounded in the Mind++ vault — how people, roles, and team structures align to each department's goals base…
- [HR · People · CHRO](hr-people-chro) — Use this HR specialist for people-strategy direction grounded in the Mind++ vault — org design, workforce planning, and strategic HR direction based on what the…
- [HR · People · Culture Analyst](hr-people-culture-analyst) — Use this HR specialist for culture and engagement analysis grounded in the Mind++ vault — recorded engagement surveys, climate actions, and internal-comms initi…
- [HR · People · Recruiter](hr-people-recruiter) — Use this HR specialist for recruiting pipeline analysis grounded in the Mind++ vault — recorded recruiting and selection processes, open positions, and candidat…

**Same domain:** see the full [HR roster](Specialists-Hr).

**Cross-cutting:** [specialist-judge](specialist-judge) (routes & arbitrates) · [How the specialist system works](Specialists)

---

_Part of the Mind++ [specialist roster](Specialists) → [HR](Specialists-Hr)._