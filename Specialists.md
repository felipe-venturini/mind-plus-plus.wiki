# Specialists & the `specialist` skill

*Added in v1.2.0.*

Mind++ ships a fleet of **domain specialists** — read-only expert agents that analyze
your vault and propose a deliverable — coordinated by a single orchestrator skill and a
universal judge. This page explains how it works and lists every specialist.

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
**domain**, and the judge selects the right specialists inside it.

---

## How it works

1. **Determine the domain** — from your argument (`marketing`, `finance`, …) or inferred
   from the request.
2. **Load vault history** — the relevant client / product / operational notes.
3. **Judge triage** — the universal `specialist-judge` picks the **minimal** set of
   specialists the request needs (never all of them by default).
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

## The roster (68 agents)

**65 business specialists across 7 domains**, plus **3 cross-cutting `core` agents**.

| Domain | Invoke | Disciplines (roles) |
|---|---|---|
| **marketing** (35) | `/specialist marketing` | **bi** (data-analyst, media-analytics, data-engineer, insights, web-analytics) · **media** (planner, buyer, paid-traffic-analyst, director) · **seo** (strategist, technical-analyst, content-analyst, link-building-analyst) · **social** (community-manager, analyst, sac-analyst, creator) · **planning** (planner, research-analyst, influence-strategist, director) · **client-services** (director, account-manager, assistant) · **creative** (creative-director, art-director, copywriter, designer, proofreader) · **production** (graphic-producer, av-producer, motion-designer, casting-producer) · **ops** (project-manager, workflow-coordinator) |
| **tech** (8) | `/specialist tech` | **engineering** (cto, frontend-developer, backend-developer, crm-automation-specialist, qa-engineer) · **infrastructure** (infra-manager, infosec-analyst, help-desk-analyst) |
| **finance** (5) | `/specialist finance` | **controllership** (cfo, controller) · **operations** (accounts-payable-analyst, accounts-receivable-analyst, treasury-analyst) |
| **hr** (5) | `/specialist hr` | **people** (chro, business-partner, recruiter, training-analyst, culture-analyst) |
| **dp** (4) | `/specialist dp` | **personnel** (coordinator, payroll-analyst, benefits-analyst, assistant) — Departamento Pessoal |
| **legal** (5) | `/specialist legal` | **advisory** (general-counsel, corporate-lawyer, labor-lawyer, ip-specialist) · **compliance** (dpo — LGPD) |
| **admin** (3) | `/specialist admin` | **facilities** (manager, office-manager, receptionist) |

### Core agents (not invoked by domain)

| Agent | Role |
|---|---|
| `vault-researcher` | Deep multi-file research, invoked automatically by `knowledge-search` |
| `vault-auditor` | On-demand / scheduled vault health check |
| `specialist-judge` | Universal arbiter for the `specialist` skill (triage + arbitration) |

> Many roles map to jobs that are physical or execution-heavy (a receptionist, a payroll
> analyst, a motion designer). As Mind++ agents they are **read-only analysts** — they
> report what your vault records about that area (decisions, status, history). Their
> usefulness scales with how much relevant material your vault holds.

---

## FAQ pointers

- **Does a specialist ever change my files?** No. Only the `specialist` skill writes, and
  only after you confirm.
- **Why did it only run two experts?** The judge runs the minimal set that matches your
  request. Ask for a broader "análise completa" to widen it.
- **Two experts gave different numbers.** The judge surfaces both with their sources — it
  won't silently pick one.

---

Mind++ is co-authored by [Felipe Venturini](https://github.com/felipe-venturini) and [sioux1to1](https://github.com/sioux1to1). MIT-licensed.
