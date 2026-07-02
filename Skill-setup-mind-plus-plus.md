# Skill · Setup Mind++

> **Type:** skill · **Command:** `/setup-mind-plus-plus` · **Trigger:** slash command or natural language

## Focus

Sets up the Mind++ second brain from scratch — creates vault folder structure, captures the user profile, and generates configuration files. Use this skill when the user installs the plugin for the first time, says 'set up my second brain', 'set up mind plus plus', 'setup-mind-plus-plus', 'start from scratch', 'configure vault', or when no vault structure is found. Also trigger when the user wants to reset or update the base configuration of the system.

## What it does

Bootstraps the second brain from zero: creates the Obsidian vault folder structure, captures who the user is and their context, and generates the configuration files that all other skills will use.

Can be run in two modes:
- **First time:** empty vault — create everything
- **Reconfiguration:** existing vault — update context and config without deleting data

## How it works

1. Detect current state
2. Capture user profile
3. Create folder structure
4. Generate configuration files
5. Create or update CLAUDE.md
6. Offer scheduled tasks
7. Confirm and guide next steps

## Related

[User Profile](Skill-user-profile) · [Vault Structure](Vault-Structure) · [Connectors](Connectors) · [Installation Guide](Installation-Guide)

---

_Part of the Mind++ [skills](Skills) · [Wiki Home](Home)._