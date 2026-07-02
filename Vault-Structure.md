# Vault Structure

Mind++ is an **Obsidian-native** knowledge base: plain markdown files with YAML
frontmatter and `[[wikilinks]]`, organized by context. The [`setup-mind-plus-plus`](Skill-setup-mind-plus-plus)
skill creates this layout; every other skill reads and writes within it.

## Folder layout

```
clients/                 # one directory per client/project
  {client-slug}/
    {Client}.md          # dashboard (contacts, projects, history)
    meetings/            # one note per meeting
    references/          # analyses, deliverables, docs
    decisions/           # ADRs scoped to this client
    Tasks {Client}.md    # open tasks for this context
products/                # own products/services (same subfolder shape)
operational/
  tasks/                 # Open Tasks.md and aggregates
  config/                # domain-mapping.yml, client-aliases.yml
  daily/                 # saved briefs and reviews
  meetings/              # internal meetings
  decisions/             # organization-wide ADRs
  mocs/                  # Maps of Content
personal/                # notes, learning, goals, daily, projects
shared/                  # templates, prompts, attachments
inbox/                   # untriaged captures — sort with process-inbox
archive/                 # closed items — move here, never delete
```

## Conventions

- **Frontmatter** — notes carry `title`, `date`, `tags` (and `participants` for
  meetings, `status` for decisions). The [vault-auditor](vault-auditor) flags files missing it.
- **Wikilinks** — every cross-reference uses `[[filename]]` so the graph stays
  traceable; specialists and researchers cite `[[source]]` for every claim.
- **Dashboards** — each `clients/{slug}/{Client}.md` is the entry point for that
  context, kept in sync by [`new-meeting`](Skill-new-meeting).
- **Tasks** — live in `Tasks {Context}.md` per context, aggregated under
  `operational/tasks/`. Every processed meeting produces at least one task entry.
- **Decisions (ADRs)** — numbered, sequential, with status; created by
  [`new-decision`](Skill-new-decision) and audited for gaps.
- **Archive, never delete** — closed items move to `archive/`.

## Configuration files

- `operational/config/domain-mapping.yml` — maps email domains → client contexts
  (used by [`process-meeting-emails`](Skill-process-meeting-emails)).
- `operational/config/client-aliases.yml` — keywords that identify a context in
  meeting titles/content (used across capture and triage skills).
- `CLAUDE.md` — vault-level guidance: preferred language, principles, skill
  triggers, conventions. Generated/updated by [`setup-mind-plus-plus`](Skill-setup-mind-plus-plus).

---

**See also:** [Skills](Skills) · [Specialists](Specialists) · [Connectors](Connectors) · [Sync Strategies](Sync-Strategies)

_Back to [Wiki Home](Home)._
