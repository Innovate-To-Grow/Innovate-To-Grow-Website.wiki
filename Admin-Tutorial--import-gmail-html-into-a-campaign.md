# Import an email designed in Gmail into a campaign

> Pull the HTML of a message from the Gmail Sent folder into a draft campaign, and check the result with Preview Email before you send anything.

**Section:** Campaigns & Email · **Where:** Broadcast Delivery → Broadcast Campaigns → a draft → Import Gmail HTML · **Length:** 2:56

## Watch

[![Import an email designed in Gmail into a campaign – video thumbnail](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/import-gmail-html-into-a-campaign-thumbnail.png)](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/import-gmail-html-into-a-campaign.mp4)

▶ **[Watch the video](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/import-gmail-html-into-a-campaign.mp4)** (MP4, 7.26 MB, English narration and captions). GitHub cannot play videos inside wiki pages, so the link downloads the MP4 file: open it with any video player.

**In-repo copy (direct download):** [videos/import-gmail-html-into-a-campaign.mp4](videos/import-gmail-html-into-a-campaign.mp4) – the same MP4 file, stored in this wiki's own repository.

_The videos use a demo copy of the site with made-up people and example.com addresses only. Nothing in them is real data._

## Steps

1. Open **Broadcast Campaigns** and click the draft you want to fill. (In the video, the Gmail account is a practice mailbox on the same computer with invented messages; with your real account you see the latest five messages of your own Sent folder.)
2. The draft's current text is replaced by the import.
3. Scroll to the top and click **Import Gmail HTML**.
4. The page lists the latest five messages in the Sent mail folder of the connected Gmail account, newest first.
5. Import replaces the current text of the campaign and saves it at once. There is no confirmation and no undo.
6. **HTML available** means a message can be imported. A message with no HTML body shows **Cannot Import**.
7. If a message you just sent is missing, click **Refresh Gmail messages**.
8. Click **Import HTML** next to the message you want. The text is replaced at once.
9. The campaign page shows a green message. **Email format** is now HTML, and **Email Content** holds the design from Gmail.
10. The import replaces the personal links of the Gmail copy: the sign-in link becomes the login link placeholder, and the Unsubscribe link becomes a plain #.
11. Click **Preview Email** to see how readers will see the message.
12. Check the details in the preview. The greeting uses a sample first name. The Unsubscribe link in the design goes nowhere now; the site adds its own at the bottom.
13. Click **Back to Campaign**. The campaign is still a draft and nothing has been sent.

## Tips

- The page lists the latest five messages in the Sent folder of the connected Gmail account, newest first. Automatic emails with a sign-in code or link that the site itself sent through that account are left out.
- Only a message with an HTML body can be imported. A plain text message shows Cannot Import.
- Only a draft can import. Once a campaign has been sent or is locked, the Import Gmail HTML button is gone.
- The site keeps the list for five minutes. If a message you just sent from Gmail is missing, click Refresh Gmail messages.
- While importing, the site replaces a personal sign-in link with the login link placeholder, and a personal unsubscribe link with a plain #. The sign-in link is created for each reader when the email is sent. The frame the site puts around the design has its own Unsubscribe link at the bottom: check it in the preview.
- To keep the draft's old text, click Duplicate campaign before you import. It makes a new editable draft.

## Warnings

- Import HTML replaces the whole text of the draft and saves it at once. You are not asked to confirm, there is no typed word, and there is no undo.
- Always open Preview Email after an import, and send yourself a test email before you send to everyone.

## What the demo could not show

- The Gmail account in this video is a practice mailbox, not Gmail: a small mail server written for the demo that runs on the same computer. Its address, 127.0.0.1, shows on the import page and means this computer. The messages are invented sample data.
- The page needs a connected Gmail access account, set up by the web team. If there is none, or it cannot connect, the site shows an error message instead of the list. That case is not shown.
- The preview shows the sign-in link as a placeholder. The real, personal links are created only when the email is sent. The preview always uses one example name; the demo replaces the example name the product ships with by a neutral one.
- Sending the campaign is not shown, and nothing is sent in this video.

---
[← All admin video tutorials](Admin-Video-Tutorials)
