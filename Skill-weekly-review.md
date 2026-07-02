# Skill · Weekly Review

> **Type:** skill · **Command:** `/weekly-review` · **Trigger:** slash command or natural language

## Focus

Weekly review that consolidates tasks, unlogged meetings, at-risk contexts, and a preview of next week. Use ALWAYS when the user says 'weekly review', 'friday review', 'how was the week', 'close the week', 'week summary', or similar. Scans all task files in the vault, identifies what was completed, what is at risk, contexts without recent contact, and meetings without a logged note, then generates and saves the review.

## What it does

A consolidated weekly review with:
- What was completed this week
- What is overdue or at risk
- Contexts without recent contact
- Meetings without a logged note
- Preview of next week
- Automatic task housekeeping

## How it works

1. Define the period
2. Scan all tasks
3. Housekeeping
4. Check meetings from the week
5. Check touchpoints
6. Preview next week
7. Generate and save the review

## Connectors used

- Calendar (Google / Outlook)

Works without them too — the skill degrades gracefully to local vault files. See [Connectors](Connectors).

## Related

[Daily Brief](Skill-daily-brief) · [Stakeholder Update](Skill-stakeholder-update) · [Vault Auditor](vault-auditor)

---

_Part of the Mind++ [skills](Skills) · [Wiki Home](Home)._