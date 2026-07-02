# Connectors

Mind++ is **tool-agnostic**. Plugin files reference a connector by *category*
(a `~~category` placeholder), not a specific product. When you connect a service
in Claude Cowork, Claude maps the placeholder to it automatically — so the same
skill works whether you use Gmail or Outlook, Google Calendar or Outlook Calendar.

## Categories

| Category | Placeholder | Used by | Options |
|---|---|---|---|
| Email | `~~email` | [process-meeting-emails](Skill-process-meeting-emails) | Gmail, Outlook |
| Calendar | `~~calendar` | [daily-brief](Skill-daily-brief), [weekly-review](Skill-weekly-review), [new-meeting](Skill-new-meeting), [process-meeting-emails](Skill-process-meeting-emails) | Google Calendar, Outlook Calendar |
| Cloud Storage | `~~cloud-storage` | [process-meeting-emails](Skill-process-meeting-emails) (full transcripts) | Google Drive, OneDrive, Dropbox |
| Analytics *(planned)* | `~~analytics` | [BI specialist agents](Specialists-Marketing) (future live data) | BigQuery, GA4, … — not yet wired |

## Are connectors required?

| Connector | Required? | Without it… |
|---|---|---|
| `~~email` | Optional | The automatic meeting-email pipeline doesn't run |
| `~~calendar` | Recommended | Daily brief and weekly review have no agenda context |
| `~~cloud-storage` | Optional | Full transcripts aren't fetched automatically |

The plugin works with **no connectors** — skills degrade gracefully, reading local
vault files only. Connectors unlock the full pipeline experience.

## Setup

1. In Cowork, open **Settings → Connectors**.
2. Connect the services you use (Google Calendar, Gmail, …).
3. Run [`setup-mind-plus-plus`](Skill-setup-mind-plus-plus) to configure your vault.
4. Done — Claude routes each `~~category` call to your connected service.

---

**See also:** [Skills](Skills) · [Vault Structure](Vault-Structure) · [Installation Guide](Installation-Guide) · [Sync Strategies](Sync-Strategies)

_Back to [Wiki Home](Home)._
