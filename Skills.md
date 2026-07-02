# Skills

Mind++ ships **13 skills** — the verbs of your second brain. Each is a slash command that also fires on natural language. They read and write your vault; the read-only [specialist agents](Specialists) are dispatched *by* skills.

> **Where skills fit:** you talk to a **skill** (capture a meeting, get a brief, run an analysis). Skills orchestrate **agents** and write to the **[vault](Vault-Structure)**. Only skills write — and destructive/outbound steps ask first.

## Setup & profile

- **[Setup Mind++](Skill-setup-mind-plus-plus)** — `/setup-mind-plus-plus` — Sets up the Mind++ second brain from scratch — creates vault folder structure, captures the user profile, and generates configuration files.
- **[User Profile](Skill-user-profile)** — `/user-profile` — Captures, updates, and consults the user profile — who they are, their professional context, projects, personal goals, and work preferences.

## Meetings

- **[New Meeting](Skill-new-meeting)** — `/new-meeting` — Processes a meeting and updates the vault.
- **[Process Meeting Emails](Skill-process-meeting-emails)** — `/process-meeting-emails` — Automatic pipeline that ingests meeting transcription emails and creates structured notes in the vault.
- **[Meeting Prep](Skill-meeting-prep)** — `/meeting-prep` — Prepares a briefing for an upcoming meeting by pulling recent meetings, open tasks, pending decisions, and unresolved follow-ups for the relevant client, produc…

## Capture & triage

- **[Capture Idea](Skill-capture-idea)** — `/capture-idea` — Captures a quick idea, note, or thought with minimum friction — auto-classifies the context (client, product, personal, operational) and saves it to the right p…
- **[Process Inbox](Skill-process-inbox)** — `/process-inbox` — Triages the inbox/ folder — sorts files with no defined destination.
- **[New Decision](Skill-new-decision)** — `/new-decision` — Records an architecture or business decision as a structured ADR (Architecture Decision Record) with context, decision, consequences, and rejected alternatives.

## Knowledge & analysis

- **[Knowledge Search](Skill-knowledge-search)** — `/knowledge-search` — Searches the vault by topic or question and returns a synthesized answer with wikilinks to the source notes.
- **[Specialist](Specialists)** — `/specialist <domain> <request>` — Routes a request to the right domain specialists and produces a vault-grounded deliverable.

## Briefings & reporting

- **[Daily Brief](Skill-daily-brief)** — `/daily-brief` — Generates the morning situational briefing — today's agenda, urgent tasks, overdue follow-ups, and contexts without recent contact.
- **[Weekly Review](Skill-weekly-review)** — `/weekly-review` — Weekly review that consolidates tasks, unlogged meetings, at-risk contexts, and a preview of next week.
- **[Stakeholder Update](Skill-stakeholder-update)** — `/stakeholder-update` — Generates a status update for a client, product, or project from vault content — recent meetings, decisions, open tasks, risks, and next steps.

---

**See also:** [Specialists](Specialists) · [Vault Structure](Vault-Structure) · [Connectors](Connectors) · [Installation Guide](Installation-Guide)

_Back to [Wiki Home](Home)._