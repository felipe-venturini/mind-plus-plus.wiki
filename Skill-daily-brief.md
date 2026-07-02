# Skill · Daily Brief

> **Type:** skill · **Command:** `/daily-brief` · **Trigger:** slash command or natural language

## Focus

Generates the morning situational briefing — today's agenda, urgent tasks, overdue follow-ups, and contexts without recent contact. Use ALWAYS when the user says 'brief', 'what do I have today', 'daily summary', 'what's overdue', 'catch me up', 'morning update', or opens the system in the morning without a specific request. Scans all task files in the vault, cross-references the day's calendar, and delivers a situation panel in under 2 minutes of reading.

## What it does

A daily situation panel covering:

1. **Today's agenda** — calendar meetings
2. **Urgent** — overdue tasks or tasks due today
3. **Chase others** — items waiting on someone with an overdue follow-up date
4. **No recent contact** — contexts without a touchpoint in >14 days
5. **Preview** — what's coming in the next 3 business days

## How it works

1. Today's agenda
2. Scan tasks
3. Check last touchpoint
4. Compose the brief
5. Save (optional)

## Connectors used

- Calendar (Google / Outlook)

Works without them too — the skill degrades gracefully to local vault files. See [Connectors](Connectors).

## Related

[Weekly Review](Skill-weekly-review) · [Meeting Prep](Skill-meeting-prep) · [Vault Auditor](vault-auditor)

---

_Part of the Mind++ [skills](Skills) · [Wiki Home](Home)._