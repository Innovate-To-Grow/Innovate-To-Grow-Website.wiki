# Broadcast SMS: write a text-message campaign and check who gets it

> Write a text-message campaign, see the length and cost estimate, preview the recipients, find the confirmation page, and read the SMS Log.

**Section:** Campaigns & Email · **Where:** Broadcast Delivery → Broadcast Campaigns → Broadcast SMS tab · **Length:** 2:25

## Watch

[![Broadcast SMS: write a text-message campaign and check who gets it – video thumbnail](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/broadcast-sms-thumbnail.png)](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/broadcast-sms.mp4)

▶ **[Watch the video](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/broadcast-sms.mp4)** (MP4, 4.7 MB, English narration and captions). GitHub cannot play videos inside wiki pages, so the link downloads the MP4 file: open it with any video player.

**In-repo copy (direct download):** [videos/broadcast-sms.mp4](videos/broadcast-sms.mp4) – the same MP4 file, stored in this wiki's own repository.

_The videos use a demo copy of the site with made-up people and example.com addresses only. Nothing in them is real data._

## Steps

1. Open **Broadcast Campaigns**, then click the **Broadcast SMS** tab.
2. Each row is one text-message campaign.
3. A box at the top tells you whether the text-message service is configured.
4. Click the **plus** button to write a new campaign.
5. **Phone eligibility** decides whose numbers count. **Verified opt-ins** are confirmed numbers of people who agreed to texts. **Any verified phone** also allows numbers that never subscribed.
6. **Audience type** works as in Broadcast Email. **Exclude audience** removes people from the list.
7. Give the campaign a name, then type the message.
8. Under the message, the counter shows the length, the segments and the estimated cost. The opt-out footer is added for you.
9. Click **Save and continue editing**, type the word shown on the page, and click **Confirm Adding**.
10. Click **Preview Recipients** to see exactly who would get the text, with their numbers.
11. **Send SMS Campaign** leads, through a preview, to a confirmation page that shows the cost and asks for the campaign name. Check it carefully before you confirm.
12. Open the **SMS Log** tab. Use the panel icon to hide the menu and make room.
13. Each row is one person and one text. **Failed** shows the reason. **Opted out** means the person replied STOP, so nothing was sent.

## Tips

- Write the message in plain characters. One emoji or curly quote makes every text cost more than double; the counter under the message turns red when that happens.
- The footer Reply STOP to opt out. is added to every text that does not already say how to opt out. Its wording and the quiet hours are on SMS Settings.
- Preview Recipients lists the numbers before anything is sent. Numbers on the SMS Opt-outs list are skipped and counted there.
- The SMS Log has one row per person and text: Sent, Failed (with the reason), Paused by delivery limits, or Opted out. Paused texts can be sent later with the list action Resume paused recipients.
- Quiet hours: a campaign started between 8 pm and 9 am Pacific time waits until the window ends.

## Warnings

- A text message cannot be taken back, and carriers block numbers that send unwanted texts. Check the audience, the message and the estimate before you confirm.
- Links in texts (login, ticket and event links) are turned off until the sending number's registration allows them. A message that contains one cannot be saved.

## What the demo could not show

- This demo is not connected to Amazon's text-message service, so no text can be sent: the campaign list itself says SMS is not configured. The tutorial prepares a draft, previews its recipients and opens the confirmation page, but never confirms.
- The SMS Log shows made-up history. Real sending, delivery results and the hourly opt-out sync need the live service.

---
[← All admin video tutorials](Admin-Video-Tutorials)
