# Skill · Process Meeting Emails

> **Type:** skill · **Command:** `/process-meeting-emails` · **Trigger:** slash command or natural language

## Focus

Automatic pipeline that ingests meeting transcription emails and creates structured notes in the vault. Use this skill when the user says 'process meeting emails', 'new meeting in email', 'run meeting pipeline', 'process transcripts', or when triggered by an automatic scheduled task. Searches for transcription emails (Gemini Meeting Notes, Fireflies, Otter, or similar), extracts meeting content, classifies contexts with ≥80% confidence, and generates formatted notes in the vault — no action is lost.

## What it does

Automatic pipeline that transforms meeting transcription emails (Gemini Meeting Notes, Fireflies, Otter, Read.ai, or similar) into structured notes in the vault, with tasks and dashboards updated.

**Phase 1 (default):** reads and processes, **does not archive** emails — the user validates manually.
**Phase 2 (after authorization):** applies labels and archives emails automatically.

## How it works

1. Configuration check
2. Fetch emails
3. For each email found
4. Log the run
5. Phase 2 (only if authorized)

## Connectors used

- Email (Gmail / Outlook)
- Calendar (Google / Outlook)
- Cloud Storage (Drive / OneDrive / Dropbox)

Works without them too — the skill degrades gracefully to local vault files. See [Connectors](Connectors).

## Related

[New Meeting](Skill-new-meeting) · [Process Inbox](Skill-process-inbox) · [Connectors](Connectors)

---

_Part of the Mind++ [skills](Skills) · [Wiki Home](Home)._