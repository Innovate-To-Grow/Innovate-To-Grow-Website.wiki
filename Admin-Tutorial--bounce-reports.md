# Bounce reports: how the site collects and shows them

> Read the Bounce processing card, pause and resume scanning, read older mail again with Rescan since, and understand the Bounce reports tab: categories and how each report was matched.

**Section:** Email Monitoring · **Where:** Broadcast Delivery → Delivery Operations → Bounce processing card / Bounce reports tab · **Length:** 2:25

## Watch

[![Bounce reports: how the site collects and shows them – video thumbnail](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/bounce-reports-thumbnail.png)](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/bounce-reports.mp4)

▶ **[Watch the video](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/bounce-reports.mp4)** (MP4, 8.48 MB, English narration and captions). GitHub cannot play videos inside wiki pages, so the link downloads the MP4 file: open it with any video player.

**In-repo copy (direct download):** [videos/bounce-reports.mp4](videos/bounce-reports.mp4) – the same MP4 file, stored in this wiki's own repository.

_The videos use a demo copy of the site with made-up people and example.com addresses only. Nothing in them is real data._

## Steps

1. In the menu, under **Broadcast Delivery**, click **Delivery Operations**.
2. Read the **Bounce processing** card: **Running** means the scans are working; **Checkpoint** shows how far the reading has got.
3. **Scan now** asks for a scan within a minute, instead of waiting for the next one.
4. **Pause** stops the scans (sending is not affected). **Resume** starts them again from the checkpoint.
5. To read older reports, open **Read older mail again**, pick a date and time, and click **Rescan since**.
6. Click the **Bounce reports** tab. The small panel icon at the top hides the menu and gives the table more room.
7. Read the **Category** column: it says what went wrong, with the broad class and its meaning in grey.
8. Read the **Match** column: **Exact**, **Inferred** or **Not matched**.
9. To narrow the list, choose a filter such as **Match → Not matched** and click **Apply**.
10. Open **What the categories mean** for the usual cause of each category.

## Tips

- In Outlook, leave Undeliverable messages in the Inbox until the site has read them. The scans read only the Inbox, every 10 minutes. Do not create Outlook rules that move them.
- Scan now asks the background worker to scan within a minute. It is greyed out while processing is paused or not active.
- Rescan since reads the Inbox again from a moment you choose, up to 90 days back. Reports already recorded are skipped, so nothing is counted twice. Mail that was deleted or moved out of the Inbox cannot be read again.
- Read the grey text under a category: it says whether the report is evidence against the address, or about our own sending.

## Warnings

- Anyone can send a fake bounce report, so treat a report that is Not matched with care.
- Spam or reputation rejection and Relay denied are about our sending, not about the contact. Do not change the member: tell the web team the code and the reason.

## What the demo could not show

- No real mailbox is connected in the demo, so scanning cannot run: Scan now, and the Check permissions and Sync delivery status buttons, are not used. The Pause, Resume and Rescan since buttons change only the settings. The reports you see are sample data.

---
[← All admin video tutorials](Admin-Video-Tutorials)
