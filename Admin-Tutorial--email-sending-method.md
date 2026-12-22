# Email Sending Method: choose and test the service that sends email

> See which service sends all site email, send a test through AWS SES, Microsoft Graph and the Gmail API, check that each message arrives, and switch the site to another method, all against a local stand-in for those three services.

**Section:** Campaigns & Email · **Where:** Broadcast Delivery → Email Sending Method · **Length:** 2:43

## Watch

[![Email Sending Method: choose and test the service that sends email – video thumbnail](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/email-sending-method-thumbnail.png)](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/email-sending-method.mp4)

▶ **[Watch the video](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/email-sending-method.mp4)** (MP4, 4.25 MB, English narration and captions). GitHub cannot play videos inside wiki pages, so the link downloads the MP4 file: open it with any video player.

**In-repo copy (direct download):** [videos/email-sending-method.mp4](videos/email-sending-method.mp4) – the same MP4 file, stored in this wiki's own repository.

_The videos use a demo copy of the site with made-up people and example.com addresses only. Nothing in them is real data._

## Steps

1. Under **Broadcast Delivery**, click **Email Sending Method**.
2. The top card names the service that sends all site email: sign-in codes, notifications and campaigns.
3. Below it is one card for each method: **AWS SES**, **SMTP**, **Microsoft Graph** and **Gmail API**. The badge **In use** marks the method sending now, and **Ready** means a method can send.
4. In this demo, AWS SES, Microsoft Graph and the Gmail API are a local stand-in with invented accounts and keys, so the test messages stay on this computer. With your real accounts the same buttons send real mail through the real services.
5. To check a method, click **Send test** on its card.
6. Type the address that should receive the test, and click **Send Test Email via AWS SES**.
7. A green message confirms that the service accepted the test message.
8. Do the same for **Microsoft Graph**: click **Send test** on its card, type the address, and click **Send Test Email via Microsoft Graph**.
9. Do the same for the **Gmail API**: click **Send test** on its card, type the address, and click **Send Test Email via Gmail API (Google Workspace)**.
10. Then check the inbox of that address. In this demo, a local mail catcher on the same computer plays that inbox.
11. Each message shows which service carried it.
12. To switch, click **Use for email** on the method you want, and click **OK** when the browser asks you to confirm.
13. The top card and the **In use** badge now name the new method. Every sign-in code, notification and campaign leaves through it, so send a test first and ask the web team.
14. **Configure** opens the page where a method is set up. For **Microsoft Graph** it lists the connection.

## Tips

- Send test goes to the address you type and uses the sender name and From address shown at the top of the page. Use your own address so you can check that it arrives.
- A card that is Not ready says what is missing, for example no keys or no certificate. The same check runs when you try to switch, so you cannot switch to a method that cannot send.
- Use for email asks you to confirm in a small box: Send all site email through that method from now on? Click OK only when you mean it. To go back, click Use for email on the other card in the same way.
- On the test page, the Send through row at the top jumps to the test form of another method.
- Microsoft Graph and the Gmail API can send only from a mailbox they are allowed to use, and they need their go-live access check first. If switching also changes the From address, the card tells you before you click.
- The sender name, the From address and the AWS settings are on Notification Delivery. Configure on the AWS SES card opens that page.

## Warnings

- Use for email changes how every email leaves the site: sign-in codes, notifications and campaigns. If the new method does not work, people stop receiving email. Send a test first, and ask the web team before you switch.
- Type mail passwords, keys and certificates only on the Configure page of that method, and never share them in chat or email.

## What the demo could not show

- In this demo AWS SES, Microsoft Graph and the Gmail API are a local stand-in: a small server on the same computer, with an invented AWS account, an invented Microsoft tenant and an invented Google service account. The three test messages stay on this computer and are caught by a local mail catcher page. Nothing was sent to Amazon, Microsoft or Google. With your real accounts the same buttons send real mail through the real services, and you check the real inbox.
- All three stand-in accounts are set up, so every card shows Ready and the demo does not show a card that is Not ready. On a real site a card that is not set up says what is missing instead of Ready.
- The question that Use for email asks (Send all site email through Microsoft Graph from now on?) is drawn by the browser itself, so it does not appear in the video; the label next to the button repeats it.
- No real keys, certificates or passwords were typed or used. The Microsoft tenant, the app, the AWS keys and the Google key in this demo are invented.

---
[← All admin video tutorials](Admin-Video-Tutorials)
