# Resume sending after a pause

> When the mail server asks the site to slow down, sending is paused. See the pause on Delivery Operations and Delivery Rates, then use Reset Smart rate and Resume sending.

**Section:** Email Monitoring · **Where:** Broadcast Delivery → Delivery Operations → Delivery Rates → Email · SMTP → Advanced: provider limits · **Length:** 1:51

## Watch

[![Resume sending after a pause – video thumbnail](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/resume-sending-after-a-pause-thumbnail.png)](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/resume-sending-after-a-pause.mp4)

▶ **[Watch the video](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/resume-sending-after-a-pause.mp4)** (MP4, 4.81 MB, English narration and captions). GitHub cannot play videos inside wiki pages, so the link downloads the MP4 file: open it with any video player.

**In-repo copy (direct download):** [videos/resume-sending-after-a-pause.mp4](videos/resume-sending-after-a-pause.mp4) – the same MP4 file, stored in this wiki's own repository.

_The videos use a demo copy of the site with made-up people and example.com addresses only. Nothing in them is real data._

## Steps

1. Open **Delivery Operations**. The **Send rate** line says **Paused** when the mail server asked the site to slow down. Click **Delivery Rates**.
2. Each way of sending has a card. The status line says **Paused until** a time, in UTC. Until then the site holds email back, and the pause ends by itself.
3. Two buttons can change that. Open **Advanced: provider limits**. **Reset Smart rate** restarts the speed. **Resume sending** ends the pause.
4. Click **Reset Smart rate**. The speed starts afresh, but the card still says **Paused**: a pause the provider asked for stays.
5. To end the pause, open **Advanced: provider limits** again and click **Resume sending**. Use it once the problem is fixed. It does not lift a daily limit.
6. The pause is gone, and the card shows the speed in use. Smart rate speeds up again step by step.
7. Both clicks are recorded in the **Admin Log**, as two **Change** lines. Open the newest line: the change message names the channel, and the button you clicked.

## Tips

- A pause that comes from the mail server asking the site to slow down ends by itself at the time shown on the card. The time is in UTC.
- Use Resume sending only after the cause is fixed at the provider. It does not lift a daily limit.
- Reset Smart rate makes Smart rate start its speed afresh with the next message. A pause the provider asked for stays.
- Both buttons are inside Advanced: provider limits, on the card of each way of sending. Resume sending only appears while a pause or stop holds that channel.
- The Send rate line on Delivery Operations and the Email Sender card on Notification Delivery show the same status line as the card.
- Each click is written to the admin history, with the channel name.

## Warnings

- Resume sending clears every pause and stop of that channel at once, including the ones the provider asked for. If the cause is not fixed, the provider can refuse again.
- While sending is paused, the site holds back the email it sends this way, so check a pause that does not end soon.

## What the demo could not show

- The pause in the video is sample data prepared for the demo: the demo has no real mail server that could ask the site to slow down.
- No mail server is connected, so the video does not show waiting email leaving after Resume sending. It shows the card change.
- Check provider limits now, which exists only on the Amazon SES and SMS cards, is not shown.

---
[← All admin video tutorials](Admin-Video-Tutorials)
