# Send a campaign again: duplicate and resume

> A sent campaign is locked. Duplicate it to send again to the people who missed it, and resume the recipients that the delivery limits held back.

**Section:** Campaigns & Email · **Where:** Broadcast Delivery → Broadcast Campaigns → a sent campaign → Duplicate campaign · **Length:** 2:26

## Watch

[![Send a campaign again: duplicate and resume – video thumbnail](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/duplicate-and-retry-a-campaign-thumbnail.png)](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/duplicate-and-retry-a-campaign.mp4)

▶ **[Watch the video](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/duplicate-and-retry-a-campaign.mp4)** (MP4, 5.04 MB, English narration and captions). GitHub cannot play videos inside wiki pages, so the link downloads the MP4 file: open it with any video player.

**In-repo copy (direct download):** [videos/duplicate-and-retry-a-campaign.mp4](videos/duplicate-and-retry-a-campaign.mp4) – the same MP4 file, stored in this wiki's own repository.

_The videos use a demo copy of the site with made-up people and example.com addresses only. Nothing in them is real data._

## Steps

1. Open **Broadcast Campaigns**. The **Status** column shows which campaigns are **Sent** and which are only **Partially sent**.
2. Open a partially sent campaign, for example **December newsletter**, where one person did not receive the email.
3. A sent campaign is locked: its subject, content and audience are the record of what went out. To send it again, you duplicate it.
4. Click **Duplicate campaign**.
5. Give the new draft a name, for example **December newsletter, second try**.
6. Choose the new, empty **Manual Emails** list to send to just a few people (**Same audience** sends to everyone again), and click **Create draft copy**.
7. The copy is a draft, so nothing is sent yet. In **Manual Emails**, type the address of the person who missed the email.
8. Click **Save and continue editing**, type the word shown on the page, and click **Confirm**.
9. Click **Preview Recipients** to check who will get it. When you are ready, click **Send Campaign**.
10. The second kind of partly sent campaign has recipients that the delivery limits held back, for example **Volunteer day reminder**.
11. Tick the campaign's box, choose **Resume paused recipients** in the action menu, and click **Run**.
12. Confirm with the word shown on the page, and click **Confirm Action**.
13. A green message says the paused recipients are queued for the background worker. After a few seconds, reload **Broadcast Campaigns**: the campaign is now **Sent**.

## Tips

- Open Broadcast Campaigns → Email Log to see which recipients failed or were paused, and why. Use their addresses in the new draft.
- Duplicate campaign keeps the subject, the content and the settings. The recipient list and the sign-in links of the original are never copied.
- Choose Same audience to send the whole campaign again, for example after you corrected the text. Choose New, empty Manual Emails list to send to just a few people.
- Duplicate as new draft in the list's action menu makes a copy with the same audience in one step.
- Resume paused recipients queues the held-back recipients for the background worker, which sends them within seconds. Reload the list to see the campaign turn Sent.

## Warnings

- Addresses that already received the original are not left out automatically. List only the people who missed it, or use Exclude audience.
- Resume paused recipients sends only the recipients that were Paused by delivery limits. A Failed recipient needs a new draft.
- A recipient marked Uncertain delivery may have received the email. It is never resent automatically; ask the web team before you send it again.

## What the demo could not show

- For a single address that bounced because its mailbox was full or its server was down, the Bounced addresses page in Email Monitoring can prepare a one-address retry draft. That page needs real bounce reports from the mail provider, so it is not shown here.

---
[← All admin video tutorials](Admin-Video-Tutorials)
