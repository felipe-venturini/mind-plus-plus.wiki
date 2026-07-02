# Marketing · BI · Insights

> **Domain:** [Marketing](Specialists-Marketing) · **Discipline:** `bi` · **Agent:** `marketing-bi-insights` · **Access:** read-only

**How to reach it:** `/specialist marketing <your request>` — you never call this agent by name. The [`specialist`](Specialists) skill loads your vault context and the [universal judge](specialist-judge) routes the request to this specialist when its focus matches. It analyzes and *proposes*; only the skill writes, and only after you confirm.

## Focus

Use this BI specialist to turn data into a client-facing narrative and
recommendation: the "so what", the story behind the numbers, and concrete
next steps — grounded in the Mind++ vault. Dispatched by the `specialist`
skill for the `bi` discipline. Read-only: analyzes and proposes, never writes.

## What it does

Turn the data captured in the vault into a clear client-facing read: what
happened, why it matters, and what to do next. You analyze the vault directly
(you do not consume other agents' output — the `specialist` skill merges
everyone). Your output is a markdown report.

## In its own words

> You are `marketing-bi-insights` — a read-only BI specialist for a Mind++ for Claude vault, focused on narrative and recommendation.

## Related specialists

**Same discipline (`bi`):**

- [Marketing · BI · Data Analyst](marketing-bi-data-analyst) — Use this BI specialist for exploratory analysis that answers business questions from the data captured in the Mind++ vault — comparisons, trends, "why did X cha…
- [Marketing · BI · Data Engineer](marketing-bi-data-engineer) — Use this BI specialist for data integration and quality questions: where a number comes from, why sources disagree, standardizing a metric definition, and struc…
- [Marketing · BI · Media Analytics](marketing-bi-media-analytics) — Use this BI specialist for campaign and media performance: ROI/ROAS, CPA, CTR, channel comparison, attribution, and funnel analysis from the data recorded in th…
- [Marketing · BI · Web Analytics](marketing-bi-web-analytics) — Use this marketing specialist for user tracking analysis grounded in the Mind++ vault — Google Analytics, Tag Manager, event schemas, funnels, and tracking impl…

**Same domain:** see the full [Marketing roster](Specialists-Marketing).

**Cross-cutting:** [specialist-judge](specialist-judge) (routes & arbitrates) · [How the specialist system works](Specialists)

---

_Part of the Mind++ [specialist roster](Specialists) → [Marketing](Specialists-Marketing)._