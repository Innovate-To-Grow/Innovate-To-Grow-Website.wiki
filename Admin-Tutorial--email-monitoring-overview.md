# Email Monitoring: what happened to our emails

> A tour of the Email Monitoring page: the health cards, the key figures and charts, the campaign table, the tabs, and why API accepted is not delivered.

**Section:** Email Monitoring · **Where:** Broadcast Delivery → Delivery Operations → Email Monitoring · **Length:** 2:33

## Watch

[![Email Monitoring: what happened to our emails – video thumbnail](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/email-monitoring-overview-thumbnail.png)](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/email-monitoring-overview.mp4)

▶ **[Watch the video](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/email-monitoring-overview.mp4)** (MP4, 6.45 MB, English narration and captions). GitHub cannot play videos inside wiki pages, so the link downloads the MP4 file: open it with any video player.

**In-repo copy (direct download):** [videos/email-monitoring-overview.mp4](videos/email-monitoring-overview.mp4) – the same MP4 file, stored in this wiki's own repository.

_The videos use a demo copy of the site with made-up people and example.com addresses only. Nothing in them is real data._

## Steps

1. In the menu, under **Broadcast Delivery**, click **Delivery Operations**. It opens Email Monitoring.
2. Click the small panel icon at the top to hide the menu. Wide tables then fit on the screen.
3. Read the grey note at the top: it says when monitoring began.
4. Check the **Bounce processing** card: **Running** is the healthy state.
5. Read the **Delivery status** card: it explains what the site can and cannot know about delivery.
6. In the key figures, **API accepted** is not proof of delivery; **Confirmed failed emails** are the ones with a bounce report.
7. Look at the **Trends** charts for sudden jumps in failures or bounces.
8. Check **Top failure reasons** and **Top bounce reasons**; if one keeps coming back, tell the web team.
9. The **Broadcast campaigns** table has one row per blast; click a name to see that blast alone.
10. To change the period, choose a **Range** at the top and click **Apply**.
11. Use the tabs **Email log**, **Bounce reports**, **Bounced addresses** and **Amazon SES** to go deeper.

## Tips

- After each blast, wait a day for the bounce reports to arrive, then open this page and look at Confirmed failed emails and the failure reasons.
- Pick a Range (last 24 hours, 7 days, 30 days or a custom range) and click Apply. Emails are kept for 180 days.
- Click a campaign name in the Broadcast campaigns table to see the figures of that one blast.
- Click the small panel icon at the top to hide the menu: wide tables then fit on the screen.

## Warnings

- API accepted is not delivered. It only means Microsoft queued the email. A bounce report arriving later can still turn it into a confirmed failure.
- No bounce received means likely delivered, not proof: some servers drop mail without sending any report.

## What the demo could not show

- The emails, bounce reports and scan times in the video are sample data. No real mailbox is connected in the demo, so scanning the mailbox and the Message Trace sync cannot run here.

---
[← All admin video tutorials](Admin-Video-Tutorials)
