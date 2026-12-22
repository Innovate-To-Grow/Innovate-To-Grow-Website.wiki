# Find one email in the Email log

> Use the Email log tab to find a single email by its recipient, read its API status and delivery status, open its page, and filter the log by delivery result.

**Section:** Email Monitoring · **Where:** Broadcast Delivery → Delivery Operations → Email log · **Length:** 2:25

## Watch

[![Find one email in the Email log – video thumbnail](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/email-log-thumbnail.png)](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/email-log.mp4)

▶ **[Watch the video](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/email-log.mp4)** (MP4, 5.45 MB, English narration and captions). GitHub cannot play videos inside wiki pages, so the link downloads the MP4 file: open it with any video player.

**In-repo copy (direct download):** [videos/email-log.mp4](videos/email-log.mp4) – the same MP4 file, stored in this wiki's own repository.

_The videos use a demo copy of the site with made-up people and example.com addresses only. Nothing in them is real data._

## Steps

1. In the menu, under **Broadcast Delivery**, click **Delivery Operations**.
2. Click the **Email log** tab.
3. Click the small panel icon at the top to hide the menu and make room.
4. Read the **API status** and **Delivery / bounce** columns: the first says whether Microsoft accepted the email, the second what is known since.
5. Type the recipient's email address in **Search** and click **Apply**.
6. Find the email you are looking for in the results.
7. Click the time of the row to open the email's page.
8. Check **Attempts**: it lists each call to Microsoft and the answer.
9. Check **Bounce reports**: it shows the report that matched this email.
10. To review many emails, choose a **Delivery** filter such as **Delivery failure confirmed** and click **Apply**.

## Tips

- Search finds a recipient's address, a subject, a Message-ID, an error text or an id. Type part of it and click Apply.
- Click the time of a row to open that email's page: it shows every attempt to send it and every bounce report that matched it.
- Use Retried only, Last error and Delivery to review many emails at once. Emails are kept for 180 days.

## Warnings

- API accepted only means Microsoft queued the email. Check the Delivery column too: Delivery failure confirmed means a bounce report came back.
- Delivery status unknown is not a failure. It means the site has no bounce report yet and has not waited long enough to call the email likely delivered.

## What the demo could not show

- The emails, attempts and bounce reports in the video are sample data. No mail was really sent to these addresses.

---
[← All admin video tutorials](Admin-Video-Tutorials)
