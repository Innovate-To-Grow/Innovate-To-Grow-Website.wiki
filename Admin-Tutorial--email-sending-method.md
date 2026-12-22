# Email Sending Method: choose and test the service that sends email

> See which service sends all site email, read why a method is not ready, send a test through it, and learn what Use for email and Configure do.

**Section:** Campaigns & Email · **Where:** Broadcast Delivery → Email Sending Method · **Length:** 2:04

## Watch

[![Email Sending Method: choose and test the service that sends email – video thumbnail](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/email-sending-method-thumbnail.png)](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/email-sending-method.mp4)

▶ **[Watch the video](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/email-sending-method.mp4)** (MP4, 3.31 MB, English narration and captions). GitHub cannot play videos inside wiki pages, so the link downloads the MP4 file: open it with any video player.

**In-repo copy (direct download):** [videos/email-sending-method.mp4](videos/email-sending-method.mp4) – the same MP4 file, stored in this wiki's own repository.

_The videos use a demo copy of the site with made-up people and example.com addresses only. Nothing in them is real data._

## Steps

1. Under **Broadcast Delivery**, click **Email Sending Method**.
2. The top card names the service that sends all site email: sign-in codes, notifications and campaigns.
3. Below it is one card for each method: **AWS SES**, **SMTP**, **Microsoft Graph** and **Gmail API**.
4. A badge shows the state. **In use** is the method that is sending right now.
5. A **Not ready** card tells you what is missing.
6. To check a method, click **Send test** on its card.
7. The **Send through** row moves between methods. A method that is not ready cannot send.
8. Type the address that should receive the test, and click **Send Test Email via SMTP**.
9. A green message confirms the test. Then check the inbox of that address.
10. **Use for email** switches all site email to that method. It works only on a card that is **Ready**.
11. Think before you switch: every sign-in code and campaign will leave through the new method. Send a test first, and ask the web team.
12. **Configure** opens the page where a method is set up.

## Tips

- Send test goes to the address you type and uses the sender name and From address shown at the top of the page. Use your own address so you can check that it arrives.
- A card that is Not ready says what is missing. The same check runs when you try to switch, so you cannot switch to a method that cannot send.
- Use for email asks you to confirm in a small box: Send all site email through that method from now on? Click OK only when you mean it.
- Microsoft Graph and the Gmail API can send only from a mailbox they are allowed to use, and they need their go-live access check first. If switching also changes the From address, the card tells you before you click.
- The sender name, the From address and the AWS settings are on Notification Delivery. Configure on the AWS SES card opens that page.

## Warnings

- Use for email changes how every email leaves the site: sign-in codes, notifications and campaigns. If the new method does not work, people stop receiving email. Send a test first, and ask the web team before you switch.
- Type mail passwords, keys and certificates only on the Configure page of that method, and never share them in chat or email.

## What the demo could not show

- Only SMTP can be demonstrated. In this demo it points to a mail catcher on the same computer, so the test email never reaches a real inbox.
- AWS SES, Microsoft Graph and the Gmail API need real accounts and credentials. Their cards show Not ready here, so Send test, Use for email and their set-up cannot be shown working. No real credentials were typed.

---
[← All admin video tutorials](Admin-Video-Tutorials)
