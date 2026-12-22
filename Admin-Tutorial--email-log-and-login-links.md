# Email Log and Login Links

> Find out what happened to the email of one person, and cancel the personal sign-in links that campaign emails carry.

**Section:** Campaigns & Email · **Where:** Broadcast Delivery → Broadcast Campaigns → Email Log / Login Links tabs · **Length:** 2:36

## Watch

[![Email Log and Login Links – video thumbnail](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/email-log-and-login-links-thumbnail.png)](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/email-log-and-login-links.mp4)

▶ **[Watch the video](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/email-log-and-login-links.mp4)** (MP4, 5.32 MB, English narration and captions). GitHub cannot play videos inside wiki pages, so the link downloads the MP4 file: open it with any video player.

**In-repo copy (direct download):** [videos/email-log-and-login-links.mp4](videos/email-log-and-login-links.mp4) – the same MP4 file, stored in this wiki's own repository.

_The videos use a demo copy of the site with made-up people and example.com addresses only. Nothing in them is real data._

## Steps

1. Open **Broadcast Campaigns** and click the **Email Log** tab.
2. The Email Log has one row for every email sent to one person. Click the small panel icon next to the page title to hide the menu and make room for the columns.
3. To find what happened to one person's email, type their name in the search box and press Enter.
4. Read the **Status** and **Error** columns. **Failed** with an error means the receiving mail server did not accept the email.
5. Search for another person.
6. A person with no row for a campaign was not in its audience, for example because they unsubscribed.
7. To see problems for everyone, clear the search, open **Filters**, and choose a status such as **Paused by delivery limits**.
8. Paused emails are held back, not lost. They can be sent later from the campaign list.
9. Click the **Login Links** tab. Campaign emails can carry a personal link that signs the person in with one click. Each row is one link.
10. The **Status** column shows whether a link is **Active**, **Used** or **Expired**. **Active** means it still works.
11. **Used** means the person already clicked the link. **Expired** means its date has passed.
12. To cancel links, tick the rows, choose **Revoke selected login links**, and click **Run**.
13. The links expire at once, and their status changes to **Expired**.

## Tips

- Search the Email Log by name or email address. Use Filters to narrow it by status, provider or campaign.
- A person with no row for a campaign was not in its audience: for example they had unsubscribed, their account is deactivated, or you used a different address.
- Click the small panel icon next to the page title to hide the menu and make room for wide tables.
- To cancel every sign-in link of a campaign at once, tick the campaign in Broadcast Campaigns and run the action Revoke login links (invalidate emailed sign-in links).

## Warnings

- A sign-in link works like a password: anyone who has the link can sign in as that person. By default a link works once and expires after the days set on the campaign.
- Revoking a link cannot be undone. The person simply gets no more access through that email.
- Sent in the Email Log means the mail server accepted the email. With a real provider the later result (delivered, bounced) is shown in Email Monitoring.

## What the demo could not show

- The demo sends through a local test server, so the Bounce and delivery-event columns stay empty. With Amazon SES they show bounces and complaints as they arrive.

---
[← All admin video tutorials](Admin-Video-Tutorials)
