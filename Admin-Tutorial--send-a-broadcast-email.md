# Send a broadcast email

> Write an email campaign, check who will receive it, preview it, send it and follow the progress.

**Section:** Campaigns & Email · **Where:** Broadcast Delivery → Broadcast Campaigns → + (Add) · **Length:** 3:31

## Watch

[![Send a broadcast email – video thumbnail](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/send-a-broadcast-email-thumbnail.png)](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/send-a-broadcast-email.mp4)

▶ **[Watch the video](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/send-a-broadcast-email.mp4)** (MP4, 6.77 MB, English narration and captions). GitHub cannot play videos inside wiki pages, so the link downloads the MP4 file: open it with any video player.

**In-repo copy (direct download):** [videos/send-a-broadcast-email.mp4](videos/send-a-broadcast-email.mp4) – the same MP4 file, stored in this wiki's own repository.

_The videos use a demo copy of the site with made-up people and example.com addresses only. Nothing in them is real data._

## Steps

1. In the left menu, under Broadcast Delivery, click Broadcast Campaigns.
2. Click the blue plus button in the top right corner.
3. Check the Audience type. Keep All subscribers for a newsletter.
4. Type the Subject.
5. Keep the Email format on Plain Text and write the message in Email Content.
6. Click Save and continue editing.
7. Type the confirmation word shown on the page, and click Confirm Adding.
8. The campaign is saved as a draft. New buttons have appeared at the top: Preview Email, Preview Recipients, and Send Campaign.
9. Click Preview Recipients and check the list of people who will receive the email.
10. Go back to the campaign and click Preview Email.
11. This is how your readers will see the message, with an example name. Check the text carefully. The unsubscribe line at the bottom is added for you.
12. When you are happy, click Proceed to Send.
13. This is the last check. It shows how many people will receive the email, and it warns you: this action cannot be undone. A sent email cannot be unsent.
14. Type the campaign name exactly as shown. It is the subject.
15. Click Confirm & Send.
16. The progress page opens. The status goes from Queued, to Sending, to Campaign Sent. The counters show how many emails went out, how many failed, and how many are still waiting.
17. Emails go out at a steady pace, so a long list takes a while. You can safely leave this page. Sending carries on in the background.
18. The activity list shows each person as their email goes out. If an email fails, it is listed below with the reason.
19. When the status says Campaign Sent, the Sent counter matches the number of recipients, and Failed shows 0.
20. To check the result later, open Delivery Operations, then the Email log tab.
21. Every email has its own line. API accepted means the sending service took the email. It does not prove that it reached the inbox; bounce reports show up here over the next days.

## Tips

- Send yourself a test first. The tutorial "Send a test email" shows how.
- Use the audience All subscribers for newsletters. It is the only audience that leaves out people who unsubscribed.
- Always open Preview Recipients before you send: it shows exactly who will receive the email, and how many people that is.
- The campaign's name is its subject. You type it to confirm the send.
- A long list takes time: emails are sent at a controlled pace, and the confirmation page tells you how long to expect.

## Warnings

- A sent email cannot be unsent, recalled or edited. A sent campaign is locked; to send a corrected version, duplicate it into a new draft.
- Only the audience All subscribers leaves out people who unsubscribed. Every other audience also reaches them.
- In the Email log, API accepted means the sending service took the email. It is not proof that the email reached the inbox.

## What the demo could not show

- In this demo the emails go to a local test mailbox, never to real inboxes, so later delivery results (bounce reports, No bounce received) cannot be shown.
- The demo sends through a plain mail server. On the live site the sending method chosen under Email Sending Method is used, so the speed and the wording on the progress page can differ. The red note about Microsoft Graph on the Email Monitoring overview comes from this: the demo has no Graph connection.
- The demo sends in the background. If background jobs are switched off on the live site, the confirmation page says that the web server sends the campaign itself, and you should then stay on the progress page.
- The preview always uses one example name. The demo replaces the example name the product ships with by a neutral one.

---
[← All admin video tutorials](Admin-Video-Tutorials)
