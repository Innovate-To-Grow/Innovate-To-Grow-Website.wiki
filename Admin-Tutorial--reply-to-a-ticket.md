# Helpdesk: reply to a requester from the ticket page

> Answer a requester from their ticket: insert a response template, send the reply, watch the background worker deliver it, and read the message that arrives, all against a local stand-in for Microsoft Graph.

**Section:** Helpdesk · **Where:** Helpdesk → Queue → (open a ticket) → Reply to the requester · **Length:** 2:19

## Watch

[![Helpdesk: reply to a requester from the ticket page – video thumbnail](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/reply-to-a-ticket-thumbnail.png)](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/reply-to-a-ticket.mp4)

▶ **[Watch the video](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/reply-to-a-ticket.mp4)** (MP4, 4.8 MB, English narration and captions). GitHub cannot play videos inside wiki pages, so the link downloads the MP4 file: open it with any video player.

**In-repo copy (direct download):** [videos/reply-to-a-ticket.mp4](videos/reply-to-a-ticket.mp4) – the same MP4 file, stored in this wiki's own repository.

_The videos use a demo copy of the site with made-up people and example.com addresses only. Nothing in them is real data._

## Steps

1. Under **Helpdesk**, click **Queue**, then open the ticket you want to answer.
2. Below the timeline is the **Reply to the requester** box. It appears only when shadow mode is off, so the helpdesk may send email.
3. The reply goes to the requester's address. Its subject carries the ticket number, so the requester's answer returns to this ticket.
4. Choose a response template, and click **Insert**. The requester's name, the ticket number and your name are filled in for you.
5. Read the text, and change anything you like: it is sent exactly as you write it.
6. Check the status in **Then set the status to**, and click **Send reply**.
7. The page says the reply is queued, and a card on the timeline shows **Queued**. A background worker sends it.
8. Reload the page after a few seconds. When the worker has sent the reply, its card says **Sent**, and the timeline notes the new status and the first response.
9. On your real site the requester's inbox receives the reply. In this demo, Microsoft Graph is a local stand-in with an invented tenant and mailbox, so the reply lands in a local mail catcher instead.
10. Open the message. The subject has the ticket number, and the requester's own words are quoted below your text.

## Tips

- The Reply to the requester box appears only when shadow mode is off and the requester's address can be mailed. A reply never goes to one of the helpdesk's own addresses or to a mailing list.
- The ticket number is in the subject of the reply, so the requester's answer returns to the same ticket.
- A response template fills in the requester's name, the ticket number and your name. Read the text and edit it before you send: it goes out exactly as you write it.
- Choose the status in the same step. On hold, awaiting requester is the usual one after you ask a question.
- A reply is sent by a background worker, so the card on the timeline first says Queued. Reload the page after a few seconds. If it still says Queued after a minute, tell the web team.
- If a reply cannot be delivered, its card says Failed or Not confirmed and the ticket comes back to the queue, so you can try again.

## Warnings

- A sent reply cannot be taken back. Read the text, and the To address, before you click Send reply.
- A reply travels by ordinary email. Do not put passwords or private data in it.

## What the demo could not show

- In this demo Microsoft Graph is a local stand-in: a small server on the same computer, with an invented tenant and mailbox. The reply goes to a local mail catcher page, not to the requester's inbox, and nothing was sent to Microsoft. With your real Microsoft 365 mailbox the requester receives the reply and can answer it.
- Shadow mode is already switched off in this demo. On a real site an Admin switches it off in Helpdesk Settings; that step is not shown here.
- Reading the shared mailbox is switched off in the demo, so no new ticket arrives while you work and the requester's answer is not shown coming back.
- A Cc address, the other response templates and a failed delivery are not shown.

---
[← All admin video tutorials](Admin-Video-Tutorials)
