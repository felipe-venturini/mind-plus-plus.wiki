# Skill · Process Inbox

> **Type:** skill · **Command:** `/process-inbox` · **Trigger:** slash command or natural language

## Focus

Triages the inbox/ folder — sorts files with no defined destination. Use this skill when the user says 'process inbox', 'what's in the inbox', 'organize inbox', 'triage files', 'clean inbox', or similar. Lists all files, identifies context via aliases and domain mapping, proposes a destination following vault conventions, and waits for confirmation before moving anything. Never moves files automatically.

## What it does

Triage of the `inbox/` folder — processes each file without a defined destination, proposes where it should go in the vault, and waits for confirmation before moving anything.

**Inviolable rule:** never move files automatically. Always present the proposal first.

## How it works

1. List files in inbox
2. Identify each file
3. Present the proposal
4. Execute after confirmation
5. Confirm result

## Related

[Capture Idea](Skill-capture-idea) · [Process Meeting Emails](Skill-process-meeting-emails) · [Vault Structure](Vault-Structure)

---

_Part of the Mind++ [skills](Skills) · [Wiki Home](Home)._