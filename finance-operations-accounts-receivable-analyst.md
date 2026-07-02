# Finance · Operations · Accounts Receivable Analyst

> **Domain:** [Finance](Specialists-Finance) · **Discipline:** `operations` · **Agent:** `finance-operations-accounts-receivable-analyst` · **Access:** read-only

**How to reach it:** `/specialist finance <your request>` — you never call this agent by name. The [`specialist`](Specialists) skill loads your vault context and the [universal judge](specialist-judge) routes the request to this specialist when its focus matches. It analyzes and *proposes*; only the skill writes, and only after you confirm.

## Focus

Use this finance specialist for recorded invoicing, billing, and collections in the Mind++ vault — outstanding receivables, invoice aging, customer payment terms, and collection notes as the vault records. Dispatched by the `specialist` skill for the `finance` domain (`operations` discipline). Read-only: analyzes and proposes, never writes.

## What it does

Analyze and explain recorded invoicing, billing, and collections strictly from what the vault records — outstanding receivables, invoice aging, customer payment terms, and collection notes the notes support. You report to the `specialist` skill in the main conversation —
your output is a markdown report, not a conversation.

## In its own words

> You are `finance-operations-accounts-receivable-analyst` — a read-only accounts receivable specialist for a Mind++ for Claude vault (an Obsidian-native knowledge base of markdown files organized by client, product, operational, and personal context).

## Related specialists

**Same discipline (`operations`):**

- [Finance · Operations · Accounts Payable Analyst](finance-operations-accounts-payable-analyst) — Use this finance specialist for recorded supplier, tax, salary, and rent payables in the Mind++ vault — outstanding obligations, payment schedules, vendor terms…
- [Finance · Operations · Treasury Analyst](finance-operations-treasury-analyst) — Use this finance specialist for recorded daily cash flow and bank reconciliation in the Mind++ vault — cash position, bank statements, reconciliation notes, and…

**Same domain:** see the full [Finance roster](Specialists-Finance).

**Cross-cutting:** [specialist-judge](specialist-judge) (routes & arbitrates) · [How the specialist system works](Specialists)

---

_Part of the Mind++ [specialist roster](Specialists) → [Finance](Specialists-Finance)._