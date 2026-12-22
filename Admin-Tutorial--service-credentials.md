# Tour of Service Credentials

> See where the admin keeps the logins for outside services, tab by tab, without entering any secret.

**Section:** Site Settings & System Intelligence · **Where:** Site Settings → Service Credentials · **Length:** 2:18

## Watch

[![Tour of Service Credentials – video thumbnail](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/service-credentials-thumbnail.png)](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/service-credentials.mp4)

▶ **[Watch the video](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/service-credentials.mp4)** (MP4, 3.25 MB, English narration and captions). GitHub cannot play videos inside wiki pages, so the link downloads the MP4 file: open it with any video player.

**In-repo copy (direct download):** [videos/service-credentials.mp4](videos/service-credentials.mp4) – the same MP4 file, stored in this wiki's own repository.

_The videos use a demo copy of the site with made-up people and example.com addresses only. Nothing in them is real data._

## Steps

1. In the left menu, under Site Settings, click Service Credentials.
2. The tabs at the top list each service. The first is AWS Credentials, for Amazon's email, text message and AI services.
3. The admin never stores the secret itself, only a pointer to a secret held in Amazon's secret store. Test Email and Test SMS send a test message.
4. Click the plus button, to see what the form asks for.
5. The form asks for a name, whether it is active, the credentials secret ARN, and the region. Only one entry can be active at a time.
6. Go back without saving, and click the SMTP tab.
7. SMTP sends email through an ordinary mail server. The Active badge shows which entry the site uses.
8. Microsoft Graph sends email through a Microsoft 365 mailbox. It signs in with a certificate, not a password.
9. Graph Access Checks is a read-only history. Each line records what Microsoft allowed the connection to do in one test.
10. Gmail API sends email as a Google Workspace user, through a Google service account.
11. Gmail IMAP, for Template Import, reads one Gmail mailbox. It imports email templates and feeds the Inbox.
12. Two more tabs hide behind the three dots. Google Credentials holds the key for Google Sheets. Send Verification protects verification codes from abuse.

## Tips

- Each tab is one outside service. Most tabs allow only one active entry at a time: activating one switches the others off.
- The admin keeps secrets out of its own pages: it stores a pointer to a secret in Amazon's secret store, or hides the value after it is saved.
- Test Email and Test SMS on the AWS Credentials tab send a test message through the active credentials.
- Graph Access Checks is read-only. It is the evidence of what Microsoft allowed in each test.

## Warnings

- Only change these tabs with the details your technical contact gives you. A wrong entry can stop email or text messages from going out.
- Never share these values in chat or email, and never type them into a tutorial or ticket.

## What the demo could not show

- The practice site cannot connect to Amazon, Microsoft or Google, so most lists are empty and no test message can be sent. The tutorial shows the screens only; no secret is entered.

---
[← All admin video tutorials](Admin-Video-Tutorials)
