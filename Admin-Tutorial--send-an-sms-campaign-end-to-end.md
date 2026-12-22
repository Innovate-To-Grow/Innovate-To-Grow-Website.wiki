# Send an SMS campaign end to end: preview, confirm, watch and read the results

> Preview a text-message campaign, confirm it by name, watch the progress page, and read the results on the campaign and in the SMS Log.

**Section:** Campaigns & Email · **Where:** Broadcast Delivery → Broadcast Campaigns → Broadcast SMS tab · **Length:** 3:07

## Watch

[![Send an SMS campaign end to end: preview, confirm, watch and read the results – video thumbnail](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/send-an-sms-campaign-end-to-end-thumbnail.png)](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/send-an-sms-campaign-end-to-end.mp4)

▶ **[Watch the video](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/send-an-sms-campaign-end-to-end.mp4)** (MP4, 5.81 MB, English narration and captions). GitHub cannot play videos inside wiki pages, so the link downloads the MP4 file: open it with any video player.

**In-repo copy (direct download):** [videos/send-an-sms-campaign-end-to-end.mp4](videos/send-an-sms-campaign-end-to-end.mp4) – the same MP4 file, stored in this wiki's own repository.

_The videos use a demo copy of the site with made-up people and example.com addresses only. Nothing in them is real data._

## Steps

1. In this demo the text-message service is a local stand-in: no real text message is sent, and the results are sample outcomes. With the real service, the same screens show real results.
2. Open **Broadcast Campaigns**, then click the **Broadcast SMS** tab.
3. The **SMS Delivery Configuration** box shows the configuration name, region, sending number and the end of the key. If it says SMS is not configured, a send still starts and every text fails, so check it first.
4. Open the draft campaign **Spring Showcase: doors open**, then click **Preview SMS**.
5. The preview lists the recipients and says how many numbers are skipped because they opted out. **Send SMS Campaign** opens this same page.
6. The estimate shows the segments and the cost. Below it is the text as one person gets it, with the opt-out line added.
7. Click **Proceed to Send**.
8. Type the campaign name exactly as shown, then click **Confirm & Send**. A sent text cannot be taken back.
9. The progress page counts the texts as they go: Sent, Failed and Pending. Wait for it to finish.
10. Read the result: **Live Activity** lists each text as it goes, and **Failed Recipients** gives the number and the reason for each failed text.
11. Click **Back to Campaign**. A sent campaign is read-only.
12. **Error Details** repeats the headline when a text failed. Under **SMS Recipient Logs** you see one row per person, with the status and any error.
13. Open the **SMS Log** tab and hide the menu with the panel icon to make room.
14. Each row is one person and one text: **Failed** shows the error, **Sent** shows the time.
15. The stand-in keeps every text it was handed, so the demo can show them: five accepted, one refused. A real phone would receive them instead.

## Tips

- Click Preview SMS before every send. It shows who gets the text, how many numbers are skipped because they opted out, the text with the opt-out line added, and the estimated cost.
- Preview SMS and Send SMS Campaign open the same preview page. Nothing is sent until you click Proceed to Send and type the campaign name on the next page.
- Numbers on the SMS Opt-outs list are skipped before sending: the preview counts them and they get no row in the SMS Log.
- Read the results in three places: the progress page right after you confirm, the SMS Recipient Logs table on the sent campaign, and the SMS Log tab, which lists every text of every campaign.
- Quiet hours are set on SMS Settings. By default a campaign started between 8 pm and 9 am Pacific time waits until the window ends.

## Warnings

- A text message cannot be taken back, and the confirmation page says so. Check the audience, the message and the estimate before you type the campaign name.
- The box SMS Delivery Configuration only advises. If it says SMS is not configured, you can still confirm a send: it starts, and every text fails. Fix the configuration first.
- A failed text shows the same short reason whatever went wrong, so a failure tells you which number was affected, not why.

## What the demo could not show

- The text-message service in this demo is a local stand-in on this computer: no real text message was sent, the phone numbers are made up, and the one failure is a sample outcome, because the stand-in is set to refuse one chosen number. With the real service the same screens show the real results.
- The stand-in only accepts or refuses a text at the hand-off. It does not simulate carriers, delivery reports, or replies such as STOP.
- Quiet hours are switched off for this demo. With them on, a campaign started inside the quiet window waits, and that waiting is not shown.
- The preview always uses one example name. The demo replaces the example name the product ships with by a neutral one.
- Links inside texts (login, ticket and event links) are not used in this campaign.

---
[← All admin video tutorials](Admin-Video-Tutorials)
