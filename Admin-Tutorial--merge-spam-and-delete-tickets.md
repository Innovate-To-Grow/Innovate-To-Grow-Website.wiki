# Helpdesk: merge duplicates, mark spam and delete tickets

> Clean up the Helpdesk queue: merge duplicate tickets into the oldest, mark an advertising message as spam, and delete a test ticket, each behind a typed confirmation word.

**Section:** Helpdesk · **Where:** Helpdesk → Queue · **Length:** 2:35

## Watch

[![Helpdesk: merge duplicates, mark spam and delete tickets – video thumbnail](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/merge-spam-and-delete-tickets-thumbnail.png)](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/merge-spam-and-delete-tickets.mp4)

▶ **[Watch the video](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/merge-spam-and-delete-tickets.mp4)** (MP4, 6.25 MB, English narration and captions). GitHub cannot play videos inside wiki pages, so the link downloads the MP4 file: open it with any video player.

**In-repo copy (direct download):** [videos/merge-spam-and-delete-tickets.mp4](videos/merge-spam-and-delete-tickets.mp4) – the same MP4 file, stored in this wiki's own repository.

_The videos use a demo copy of the site with made-up people and example.com addresses only. Nothing in them is real data._

## Steps

1. In the menu, under **Helpdesk**, click **Queue**. The panel icon at the top hides the menu to make room.
2. Search for a word the duplicate tickets share, for example **error**, and press **Enter**.
3. Tick the box in the table header to select every ticket found. Choose **Merge into the oldest selected ticket** and click **Run**.
4. The confirmation page names the tickets and the one they go into (the oldest).
5. Type **MERGE** and click **Confirm Action**.
6. Only the oldest ticket stays in the queue, now with all the messages. Open it: **Linked tickets** names the merged ones, and the timeline holds their messages.
7. A merged ticket opens read-only, and its **Linked tickets** line points back to the oldest ticket.
8. Back in the **Queue** tab, tick the advertising ticket, choose **Mark as spam** and click **Run**.
9. Type **SPAM** and click **Confirm Action**. The ticket leaves the queue.
10. Marked spam is kept: open the **Automated & Spam** tab to find it again with the status **Spam**.
11. For a ticket that should not exist, such as a test message, tick it in the **Queue**, choose **Delete selected Tickets** and click **Run**.
12. Deleting removes the ticket, its messages and its history for good. There is no undo.
13. Type **Ticket** and click **Confirm Action**.

## Tips

- Search for a word the duplicates share, such as error, then tick the box in the table header to select every ticket found.
- A merge goes into the oldest selected ticket, the one with the lowest number. The newer tickets become Merged: their messages move to the oldest, and their own pages are read-only.
- A merge cannot be undone from the ticket page, so check the numbers on the confirmation page before you type MERGE.
- Marked spam is kept, not erased: the ticket moves to the Automated & Spam tab. If you marked it by mistake, tick it there and choose Not automated: move to the queue.
- Spam and automated mail cannot be merged into a person's ticket. The page refuses before it asks for the word and says what to do instead.
- Delete is for tickets that should never have existed, such as a test message. To close a real ticket, resolve it instead.

## Warnings

- Deleting a ticket removes it with its messages and its history, for good. There is no undo.
- Merging, marking spam and deleting change only the helpdesk record. While shadow mode is on, nothing is sent to anyone.

## What the demo could not show

- The tickets are sample data. No mailbox is read and nothing is sent.
- Tickets are also removed automatically when they reach the retention age set in Helpdesk Settings; that runs in the background worker, which does not run in the demo, so it is not shown.

---
[← All admin video tutorials](Admin-Video-Tutorials)
