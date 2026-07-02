# Specialists & the `specialist` skill

*Added in v1.2.0. Every specialist now has its own page — see the linked roster below.*

Mind++ ships a fleet of **domain specialists** — read-only expert agents that analyze
your vault and propose a deliverable — coordinated by a single orchestrator skill and a
universal judge. This page explains how it works and links **every** specialist.

> **Read-only by design.** Specialists never write to your vault. They analyze what's
> recorded and *propose*; the `specialist` skill writes the final note **only after you
> confirm**. Their value depends on what your vault actually contains — they ground every
> claim in a `[[source]]` and say "not found in the vault" rather than guessing.

---

## How to use it

Invoke by **domain** — the first argument:

```
/specialist marketing por que as conversões do cliente Acme caíram em maio?
/specialist finance qual a margem registrada do produto X?
/specialist legal o que temos registrado sobre a LGPD do cliente Y?
```

Natural-language phrasing also triggers it ("qual o ROAS/ROI de ...", "analisa a
performance da campanha ..."). You don't pick the individual expert — you name the
**domain**, and the [judge](specialist-judge) selects the right specialists inside it.

> Use `/specialist marketing ...` (space, domain as argument). Do **not** use
> `/specialist:marketing` — the colon is reserved for plugin namespaces. Fully-qualified
> form: `/mind-plus-plus:specialist marketing <pedido>`.

---

## How it works

1. **Determine the domain** — from your argument (`marketing`, `finance`, …) or inferred
   from the request.
2. **Load vault history** — the relevant client / product / operational notes.
3. **Judge triage** — the universal [`specialist-judge`](specialist-judge) picks the
   **minimal** set of specialists the request needs (never all of them by default).
4. **Dispatch (parallel, read-only)** — each selected specialist returns a report that
   includes a *"Dúvidas em aberto"* (open doubts) section.
5. **Judge arbitration** — the judge reconciles the reports, **surfaces divergences**
   (e.g. two notes disagreeing on a number) instead of silently merging them, and rules
   on each open doubt:
   - **bounce back** to a specialist for one more pass (capped at **2 rounds**),
   - **escalate to you** (all questions batched into one prompt, each with suggested
     answers), or
   - record it as a **gap**.
6. **Present** — a reconciled answer, a proposed vault-ready deliverable, and the gaps.
7. **Confirm & write** — only after you approve, the skill saves the note. Decline and
   your vault is untouched.

The **judge decides** (routing + arbitration); the **skill dispatches and writes**; the
**specialists analyze**. Only the skill ever writes.

---

## How specialists are organized

Agents are flat files named `agents/{domain}__{discipline}__{role}.md` (double
underscore between hierarchy levels, single underscore within a name — BI/database
style, e.g. `marketing__bi__data_analyst.md`). Claude auto-discovers them and the
`specialist` skill routes by their `domain:` frontmatter field. Each agent's `name:`
is the fully-qualified `{domain}-{discipline}-{role}` (e.g. `marketing-bi-data-analyst`)
— that name, not the file path, is the dispatch key. Adding a new specialist needs no
change to the skill or the judge; see [CONTRIBUTING.md](https://github.com/felipe-venturini/mind-plus-plus/blob/main/CONTRIBUTING.md).

---

## The roster (65 business specialists + 3 core = 68 agents)

Browse a whole domain via its hub, or jump straight to any specialist's page.

| Domain | Count | Hub |
|---|---:|---|
| **Marketing** | 35 | [`/specialist marketing`](Specialists-Marketing) |
| **Tech** | 8 | [`/specialist tech`](Specialists-Tech) |
| **Finance** | 5 | [`/specialist finance`](Specialists-Finance) |
| **HR** | 5 | [`/specialist hr`](Specialists-Hr) |
| **DP (Departamento Pessoal)** | 4 | [`/specialist dp`](Specialists-Dp) |
| **Legal** | 5 | [`/specialist legal`](Specialists-Legal) |
| **Admin** | 3 | [`/specialist admin`](Specialists-Admin) |
| **Core** (cross-cutting) | 3 | [Core agents](Specialists-Core) |

### Every specialist, linked

### [Marketing](Specialists-Marketing) — 35 · `/specialist marketing`

- **`bi`** — [Data Analyst](marketing-bi-data-analyst) · [Data Engineer](marketing-bi-data-engineer) · [Insights](marketing-bi-insights) · [Media Analytics](marketing-bi-media-analytics) · [Web Analytics](marketing-bi-web-analytics)
- **`client-services`** — [Account Manager](marketing-client-services-account-manager) · [Assistant](marketing-client-services-assistant) · [Director](marketing-client-services-director)
- **`creative`** — [Art Director](marketing-creative-art-director) · [Copywriter](marketing-creative-copywriter) · [Creative Director](marketing-creative-creative-director) · [Designer](marketing-creative-designer) · [Proofreader](marketing-creative-proofreader)
- **`media`** — [Buyer](marketing-media-buyer) · [Director](marketing-media-director) · [Paid Traffic Analyst](marketing-media-paid-traffic-analyst) · [Planner](marketing-media-planner)
- **`ops`** — [Project Manager](marketing-ops-project-manager) · [Workflow Coordinator](marketing-ops-workflow-coordinator)
- **`planning`** — [Director](marketing-planning-director) · [Influence Strategist](marketing-planning-influence-strategist) · [Planner](marketing-planning-planner) · [Research Analyst](marketing-planning-research-analyst)
- **`production`** — [AV Producer](marketing-production-av-producer) · [Casting Producer](marketing-production-casting-producer) · [Graphic Producer](marketing-production-graphic-producer) · [Motion Designer](marketing-production-motion-designer)
- **`seo`** — [Content Analyst](marketing-seo-content-analyst) · [Link Building Analyst](marketing-seo-link-building-analyst) · [Strategist](marketing-seo-strategist) · [Technical Analyst](marketing-seo-technical-analyst)
- **`social`** — [Analyst](marketing-social-analyst) · [Community Manager](marketing-social-community-manager) · [Creator](marketing-social-creator) · [SAC Analyst](marketing-social-sac-analyst)

### [Tech](Specialists-Tech) — 8 · `/specialist tech`

- **`engineering`** — [Backend Developer](tech-engineering-backend-developer) · [CRM Automation Specialist](tech-engineering-crm-automation-specialist) · [CTO](tech-engineering-cto) · [Frontend Developer](tech-engineering-frontend-developer) · [QA Engineer](tech-engineering-qa-engineer)
- **`infrastructure`** — [Help Desk Analyst](tech-infrastructure-help-desk-analyst) · [Infosec Analyst](tech-infrastructure-infosec-analyst) · [Infra Manager](tech-infrastructure-infra-manager)

### [Finance](Specialists-Finance) — 5 · `/specialist finance`

- **`controllership`** — [CFO](finance-controllership-cfo) · [Controller](finance-controllership-controller)
- **`operations`** — [Accounts Payable Analyst](finance-operations-accounts-payable-analyst) · [Accounts Receivable Analyst](finance-operations-accounts-receivable-analyst) · [Treasury Analyst](finance-operations-treasury-analyst)

### [HR](Specialists-Hr) — 5 · `/specialist hr`

- **`people`** — [Business Partner](hr-people-business-partner) · [CHRO](hr-people-chro) · [Culture Analyst](hr-people-culture-analyst) · [Recruiter](hr-people-recruiter) · [Training Analyst](hr-people-training-analyst)

### [DP (Departamento Pessoal)](Specialists-Dp) — 4 · `/specialist dp`

- **`personnel`** — [Assistant](dp-personnel-assistant) · [Benefits Analyst](dp-personnel-benefits-analyst) · [Coordinator](dp-personnel-coordinator) · [Payroll Analyst](dp-personnel-payroll-analyst)

### [Legal](Specialists-Legal) — 5 · `/specialist legal`

- **`advisory`** — [Corporate Lawyer](legal-advisory-corporate-lawyer) · [General Counsel](legal-advisory-general-counsel) · [IP Specialist](legal-advisory-ip-specialist) · [Labor Lawyer](legal-advisory-labor-lawyer)
- **`compliance`** — [DPO](legal-compliance-dpo)

### [Admin](Specialists-Admin) — 3 · `/specialist admin`

- **`facilities`** — [Manager](admin-facilities-manager) · [Office Manager](admin-facilities-office-manager) · [Receptionist](admin-facilities-receptionist)

### [Core agents](Specialists-Core) — 3 (invoked by skills, not by domain)

- **[Vault Researcher](vault-researcher)** — deep multi-file research, called by `knowledge-search`
- **[Vault Auditor](vault-auditor)** — on-demand / scheduled vault health check
- **[Specialist Judge](specialist-judge)** — universal triage + arbitration for the `specialist` skill

> Many roles map to jobs that are physical or execution-heavy (a receptionist, a payroll
> analyst, a motion designer). As Mind++ agents they are **read-only analysts** — they
> report what your vault records about that area (decisions, status, history). Their
> usefulness scales with how much relevant material your vault holds.

---

## FAQ pointers

- **Does a specialist ever change my files?** No. Only the `specialist` skill writes, and
  only after you confirm.
- **Why did it only run two experts?** The [judge](specialist-judge) runs the minimal set
  that matches your request. Ask for a broader "análise completa" to widen it.
- **Two experts gave different numbers.** The judge surfaces both with their sources — it
  won't silently pick one.

See also: [Skills](Skills) · [Vault Structure](Vault-Structure) · [FAQ](FAQ) · [Installation Guide](Installation-Guide).
