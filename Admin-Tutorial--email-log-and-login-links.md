# Email Log and Login Links

> Find out what happened to the email of one person, and cancel the personal sign-in links that campaign emails carry.

**Section:** Campaigns & Email · **Where:** Broadcast Delivery → Broadcast Campaigns → Email Log / Login Links tabs · **Length:** 2:35

## Watch

[![Email Log and Login Links – video thumbnail](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/email-log-and-login-links-thumbnail.png)](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/email-log-and-login-links.mp4)

▶ **[Watch the video](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/email-log-and-login-links.mp4)** (MP4, 5.04 MB, English narration and captions). GitHub cannot play videos inside wiki pages, so the link downloads the MP4 file: open it with any video player.

_The videos use a demo copy of the site with made-up people and example.com addresses only. Nothing in them is real data._

## Steps

1. Welcome. In this tutorial you will learn how to find out what happened to an email, and how to manage the sign-in links that campaigns carry.
2. Open Broadcast Campaigns. The tabs along the top cover everything about campaigns. Click Email Log.
3. The Email Log has one row for every email sent to one person. To make room for all the columns, click the small panel icon to hide the menu.
4. Say Ibrahim tells you he never received the December newsletter. Type his name in the search box, and press Enter.
5. There it is. For the December newsletter the status is Failed, and the Error column says why: the receiving mail server was too busy. So he really did not get it.
6. Now Noah says he did not get it either. Search for Noah.
7. Noah only has a row for the November newsletter. There is no row for December at all, which means he was not in its audience, for example because he unsubscribed.
8. To see problems for everyone, clear the search, open Filters, and choose a status. Paused by delivery limits shows the emails that have not gone out yet.
9. These two emails are held back, not lost. They can be sent later from the campaign list, as another tutorial shows.
10. Click Login Links. Campaign emails can carry a personal link that signs the person in with one click. Each row is one link.
11. The Status column shows whether a link is Active, Used or Expired. Active means it still works.
12. Used means the person already clicked it. Expired means its date has passed. A link works like a password, so by default it can be used only once.
13. If a campaign went to the wrong people, you can cancel its links. Tick the rows, choose Revoke selected login links, and click Run.
14. The links expire at once, and their status changes to Expired.
15. To cancel every link of a campaign at once, use the action Revoke login links in the campaign list. That is all.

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
