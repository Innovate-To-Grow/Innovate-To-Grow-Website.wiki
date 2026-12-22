# Notification Delivery and Delivery Rates: how email and texts are sent

> See how email and text-message delivery is set up on Notification Delivery, and control how fast the site sends and reads on Delivery Rates.

**Section:** Campaigns & Email · **Where:** Broadcast Delivery → Delivery Operations → Notification Delivery / Delivery Rates · **Length:** 2:18

## Watch

[![Notification Delivery and Delivery Rates: how email and texts are sent – video thumbnail](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/delivery-rates-and-notification-delivery-thumbnail.png)](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/delivery-rates-and-notification-delivery.mp4)

▶ **[Watch the video](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/delivery-rates-and-notification-delivery.mp4)** (MP4, 6.73 MB, English narration and captions). GitHub cannot play videos inside wiki pages, so the link downloads the MP4 file: open it with any video player.

**In-repo copy (direct download):** [videos/delivery-rates-and-notification-delivery.mp4](videos/delivery-rates-and-notification-delivery.mp4) – the same MP4 file, stored in this wiki's own repository.

_The videos use a demo copy of the site with made-up people and example.com addresses only. Nothing in them is real data._

## Steps

1. Under **Delivery Operations**, click the **Notification Delivery** tab.
2. The first card shows how delivery is set up: which method sends email, and the state of the text-message service.
3. **Send Test Email** sends a test message through the method in use. **Send Test SMS** needs the text-message service.
4. The **Email Sender** card shows the name and address people see, and the current send rate.
5. **Edit Notification Delivery** opens the form for the sender and the credentials. Change it only with the web team.
6. Click the **Delivery Rates** tab. It sets how fast the site sends and reads, with one card for each channel.
7. At the top of each card, a live line shows the speed right now, and why.
8. **Smart rate** follows the provider's limits and slows down by itself when the provider pushes back. Normally, leave it on.
9. To set a fixed speed, switch **Smart rate** off, type a **Manual rate**, and click **Save delivery rates**.
10. The line now says **Manual**. Slower sending makes a campaign take longer, so do this only when the web team asks.
11. Switch **Smart rate** on again and click **Save delivery rates** to go back to the automatic speed.
12. **Advanced: provider limits** holds the daily limits and the share kept for sign-in codes. **Not in use** lists the other email methods, which keep their own rates.
13. Text messages and inbox reading have their own cards further down. Check this page when sending seems slow or paused.

## Tips

- The live line on each rate card refreshes by itself every few seconds, so you can watch it change while a campaign is sending. Notification Delivery, the Email Monitoring overview and the send confirmation show the same line.
- Smart rate never goes above the provider's limit, and a manual rate cannot be set above it either. Pauses that the provider asks for, and the daily limits, apply in both modes.
- The Not in use section keeps the rates of email methods that are not selected. They apply as soon as you switch to one of them on Email Sending Method.
- Send Test Email on Notification Delivery sends a test through the method in use. To test another method, use Email Sending Method.
- Every save on these pages is written to the admin history.

## Warnings

- Leave Smart rate on unless the web team asks you to change it. A manual rate that is too fast can make the provider slow or block sending; one that is too slow stretches a campaign over many hours.
- Edit Notification Delivery holds the sender address and the credentials for email and text messages. A wrong value can stop all site email, so change it only with the web team.

## What the demo could not show

- Only SMTP is connected in this demo. The cards for Amazon SES, Microsoft Graph, Gmail, text messages and inbox reading show standard limits, not real traffic, and the daily-usage lines stay at zero.
- Send Test SMS, Re-detect and Check provider limits now contact Amazon, so they are not shown. No credentials were entered.

---
[← All admin video tutorials](Admin-Video-Tutorials)
