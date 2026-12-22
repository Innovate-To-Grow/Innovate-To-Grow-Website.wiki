# Inbox: read and answer the replies to your campaigns

> Read the replies that arrive in the connected mailbox, open one, answer it from the Inbox page, and find your answer in the Sent folder.

**Section:** Campaigns & Email · **Where:** Broadcast Delivery → Inbox · **Length:** 2:36

## Watch

[![Inbox: read and answer the replies to your campaigns – video thumbnail](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/inbox-thumbnail.png)](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/inbox.mp4)

▶ **[Watch the video](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/inbox.mp4)** (MP4, 4.15 MB, English narration and captions). GitHub cannot play videos inside wiki pages, so the link downloads the MP4 file: open it with any video player.

**In-repo copy (direct download):** [videos/inbox.mp4](videos/inbox.mp4) – the same MP4 file, stored in this wiki's own repository.

_The videos use a demo copy of the site with made-up people and example.com addresses only. Nothing in them is real data._

## Steps

1. In the video, the mailbox is a practice mailbox on the same computer with invented sample messages. With your real mailbox, the Inbox lists your own mail, and a reply goes out through the mailbox's own mail server.
2. Under **Broadcast Delivery**, click **Inbox**. The red number next to it counts the messages that are still unread.
3. Messages are listed newest first. Bold ones are unread; a paperclip means the message has an attachment.
4. Click **Show details** to see the mailbox that is being read and the folder.
5. Click **Unread only** to keep just the unread messages. Click it again to see everything. The filter box next to it narrows the list by words in the sender, the subject or the first lines.
6. Click a message to read it.
7. The message opens on the right, with the sender and the recipient. A chip shows its risk level.
8. Click **Reply**. In the **From** menu, keep the mailbox address that is already chosen.
9. Type your answer in the box.
10. Click **Send Reply**. The reply is sent at once and cannot be taken back.
11. The page confirms **Reply sent to** the address.
12. Click **Sent**. Your reply is the first message in the list.
13. Click your reply to see what was sent: your words, with the original message quoted below. Never forward replies outside the team.
14. **Refresh** reads the mailbox again, and **Show** sets how many messages are listed.

## Tips

- The Inbox item in the sidebar shows how many messages are still unread. The site checks for new mail every few minutes, even when nobody has the page open.
- Unread only and the filter box only hide messages that are already loaded in the list. They do not search the whole mailbox. The filter looks at the sender, the subject and the first lines of each message.
- When several mailboxes are connected, an Account menu appears. All accounts merges the newest messages of every mailbox, or you can pick one.
- Show 100 messages, the Sent folder and Refresh read the mailbox live, so they can take a little longer than the normal list.
- In a reply, the From menu lists every address the site can send as. The address the message was received at is already chosen.

## Warnings

- A reply can quote the original email, including the person's own sign-in link. Do not forward replies outside the I2G team.
- A reply is sent at once, as soon as you click Send Reply. There is no draft and no way to take it back.
- A message that looks uncertain (medium risk) can be sent, shortened, to an AI service for a second opinion when that option is switched on in the scam detector settings. Open only the messages you need to read.

## What the demo could not show

- The mailbox in this video is a practice mailbox, not Gmail: a small mail server written for the demo that runs on the same computer. The Account details show its address, 127.0.0.1, which means this computer. The people and the messages are invented sample data, dated relative to the moment of the recording, and their times are shown in UTC.
- The reply really goes through the site's own reply path: the site logs in to the mailbox's mail server with the saved login over an encrypted connection, and the server accepts the message. That server is the same practice server, so nothing leaves the computer. A real Gmail account files its own copy in the Sent folder; here the practice server files it, because the site does not do that itself.
- Not shown: Microsoft Graph mailboxes, the Account menu with several mailboxes, the second opinion from an AI service (it needs an AWS credential, and none of the sample messages is medium risk), opening an attachment, and the red number changing by itself after a background check.
- No real address, person or credential appears in this video. The demo login is fake.

---
[← All admin video tutorials](Admin-Video-Tutorials)
