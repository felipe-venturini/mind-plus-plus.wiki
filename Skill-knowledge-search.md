# Skill · Knowledge Search

> **Type:** skill · **Command:** `/knowledge-search` · **Trigger:** slash command or natural language

## Focus

Searches the vault by topic or question and returns a synthesized answer with wikilinks to the source notes. Use when the user says 'what do I know about X', 'everything we discussed about Y', 'find notes on Z', 'what did we decide about...', 'search the vault for...', or asks any question that should be answered from the user's own accumulated knowledge rather than general reasoning.

## What it does

Answers questions from the vault — treating the user's own notes, meetings, and decisions as the authoritative knowledge base. The output is a synthesis, not a raw file dump. Every claim in the answer must be backed by a wikilink to the source.

This skill is the opposite of hallucination: it prefers to say "nothing found in the vault" over inventing context.

## How it works

1. Parse the query
2. Scope the search
3. Execute the search
4. Synthesize
5. Be honest about gaps

## Related

[Specialist](Specialists) · [Vault Researcher](vault-researcher) · [Meeting Prep](Skill-meeting-prep)

---

_Part of the Mind++ [skills](Skills) · [Wiki Home](Home)._