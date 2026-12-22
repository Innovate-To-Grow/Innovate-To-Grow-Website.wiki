# Helpdesk settings: categories, response times, templates and switches

> Tour the four Helpdesk Settings tabs: Categories, SLA Targets, Response Templates and Settings, including the intake card (Pause and Resume) and the switches such as shadow mode.

**Section:** Helpdesk · **Where:** Helpdesk → Settings · **Length:** 2:12

## Watch

[![Helpdesk settings: categories, response times, templates and switches – video thumbnail](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/helpdesk-settings-thumbnail.png)](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/helpdesk-settings.mp4)

▶ **[Watch the video](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/helpdesk-settings.mp4)** (MP4, 4.38 MB, English narration and captions). GitHub cannot play videos inside wiki pages, so the link downloads the MP4 file: open it with any video player.

**In-repo copy (direct download):** [videos/helpdesk-settings.mp4](videos/helpdesk-settings.mp4) – the same MP4 file, stored in this wiki's own repository.

_The videos use a demo copy of the site with made-up people and example.com addresses only. Nothing in them is real data._

## Steps

1. In the menu, under **Helpdesk**, click **Settings**. It opens on the **Settings** tab; the other tabs are **Categories**, **SLA Targets** and **Response Templates**.
2. **Categories** sort the tickets. Each has an **Is active** switch and an **Order**. A category that tickets still use is switched off, not deleted.
3. **SLA Targets** give each priority a **First response within** and a **Resolution within** time.
4. **Response Templates** are canned replies. Each can name a category, so it is listed first on tickets of that category. Click one to open it.
5. Words in curly braces, such as `{ticket}` and `{requester_name}`, are replaced when the template is inserted.
6. Back on the list, click the **Settings** tab. The card on top, **Intake: reading the Inbox**, shows its status, the last and next scan, and the messages waiting to be imported.
7. **Pause intake** stops reading the Inbox and keeps its place; **Resume intake** carries on. **Read older mail again** looks further back. **Scan now** asks for a scan at once.
8. **Enabled** turns reading on or off. **Shadow mode (nothing is sent)** means no reply or acknowledgement leaves the helpdesk.
9. The other groups hold the SLA warning level, auto-close for resolved tickets, and the limits for importing and keeping mail.

## Tips

- A category that tickets still use is switched off, not deleted. The delete page lists what uses it.
- SLA Targets give a first-response time and a resolution time for each priority, in calendar time. A target that is switched off means no due times for new tickets of that priority.
- A response template can hold the words {ticket}, {requester_name}, {subject} and {agent_name} in curly braces. They are replaced when the template is inserted. A misspelt one is refused when you save.
- Pause intake keeps the checkpoint, so Resume intake carries on from the same place and nothing is missed.
- Rescan since, in Read older mail again, moves the checkpoint back so the next scan lists the Inbox again from that time. Messages already recorded are not imported twice.

## Warnings

- Turning Shadow mode off makes the helpdesk send real email: replies from the ticket page, and the acknowledgement when its switch is on. Do it only when you mean to.
- Nothing on the Settings page changes until you click Save. The Pause, Resume and Rescan buttons on the intake card act at once.
- Enabled off means the helpdesk neither reads nor imports mail. Use Pause intake for a short stop.

## What the demo could not show

- The categories, targets and templates in the video are sample data. No mailbox is connected, so Scan now is described and not used, and the card cannot show a real scan.
- Editing, adding and deleting categories, targets and templates, and changing the settings, are described and not shown.

---
[← All admin video tutorials](Admin-Video-Tutorials)
