# Skill · New Meeting

> **Type:** skill · **Command:** `/new-meeting` · **Trigger:** slash command or natural language

## Focus

Processes a meeting and updates the vault. Use this skill whenever the user mentions a meeting, transcript, meeting notes, or automatic transcription email (Gemini, Fireflies, Otter). Trigger when the user says 'I had a meeting with X', 'process this transcript', 'save this meeting', 'log this call', or pastes raw notes. Every processed meeting results in a saved note + updated tasks + updated dashboard.

## What it does

Transforms any meeting — raw transcript, automatic email, handwritten notes, or verbal summary — into three coordinated vault updates:

1. **Structured meeting note** → `clients/{context}/meetings/YYYY-MM-DD Title.md`
2. **Updated tasks** → `clients/{context}/Tasks {Context}.md`
3. **Updated dashboard** → `clients/{context}/{Context}.md`

**Invariant:** every processed meeting MUST generate at least one entry in the tasks file. If no actions came out of it, record explicitly: "no tasks generated in this meeting."

## How it works

1. Identify the context
2. Read existing context
3. Create the meeting note
4. Update tasks
5. Update the dashboard
6. Confirm to the user

## Connectors used

- Calendar (Google / Outlook)

Works without them too — the skill degrades gracefully to local vault files. See [Connectors](Connectors).

## Related

[Process Meeting Emails](Skill-process-meeting-emails) · [Meeting Prep](Skill-meeting-prep) · [New Decision](Skill-new-decision) · [Capture Idea](Skill-capture-idea)

---

_Part of the Mind++ [skills](Skills) · [Wiki Home](Home)._