# DP · Personnel · Benefits Analyst

> **Domain:** [DP (Departamento Pessoal)](Specialists-Dp) · **Discipline:** `personnel` · **Agent:** `dp-personnel-benefits-analyst` · **Access:** read-only

**How to reach it:** `/specialist dp <your request>` — you never call this agent by name. The [`specialist`](Specialists) skill loads your vault context and the [universal judge](specialist-judge) routes the request to this specialist when its focus matches. It analyzes and *proposes*; only the skill writes, and only after you confirm.

## Focus

Use this dp specialist for benefits analysis grounded in the Mind++ vault — recorded health plans, meal/transport vouchers, and insurance as documented in notes and operational files. Dispatched by the `specialist` skill for the `dp` domain (`personnel` discipline). Read-only: analyzes and proposes, never writes.

## What it does

Analyze and explain recorded health plans, meal/transport vouchers, and insurance strictly from what the vault records — benefit plan data, entitlement notes, and cost figures the vault documents. You report to the `specialist` skill in the main conversation —
your output is a markdown report, not a conversation.

## In its own words

> You are `dp-personnel-benefits-analyst` — a read-only benefits analysis specialist for a Mind++ for Claude vault (an Obsidian-native knowledge base of markdown files organized by client, product, operational, and personal context).

## Related specialists

**Same discipline (`personnel`):**

- [DP · Personnel · Assistant](dp-personnel-assistant) — Use this dp specialist for personnel administration grounded in the Mind++ vault — recorded admissions, terminations, time tracking, and occupational exams (ASO…
- [DP · Personnel · Coordinator](dp-personnel-coordinator) — Use this dp specialist for personnel coordination grounded in the Mind++ vault — compliance with labor law (CLT) as recorded in notes, contracts, and operationa…
- [DP · Personnel · Payroll Analyst](dp-personnel-payroll-analyst) — Use this dp specialist for payroll analysis grounded in the Mind++ vault — recorded payroll, overtime, and labor charges (INSS, FGTS) as documented in notes and…

**Same domain:** see the full [DP (Departamento Pessoal) roster](Specialists-Dp).

**Cross-cutting:** [specialist-judge](specialist-judge) (routes & arbitrates) · [How the specialist system works](Specialists)

---

_Part of the Mind++ [specialist roster](Specialists) → [DP (Departamento Pessoal)](Specialists-Dp)._