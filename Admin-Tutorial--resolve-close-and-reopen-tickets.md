# Helpdesk: resolve, close and reopen tickets

> Find a ticket by its number, set its priority, resolve it with a resolution code on its page or in bulk, then close tickets, reopen one, and mark tickets read or unread.

**Section:** Helpdesk · **Where:** Helpdesk → Queue · **Length:** 3:03

## Watch

[![Helpdesk: resolve, close and reopen tickets – video thumbnail](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/resolve-close-and-reopen-tickets-thumbnail.png)](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/resolve-close-and-reopen-tickets.mp4)

▶ **[Watch the video](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/resolve-close-and-reopen-tickets.mp4)** (MP4, 7.76 MB, English narration and captions). GitHub cannot play videos inside wiki pages, so the link downloads the MP4 file: open it with any video player.

**In-repo copy (direct download):** [videos/resolve-close-and-reopen-tickets.mp4](videos/resolve-close-and-reopen-tickets.mp4) – the same MP4 file, stored in this wiki's own repository.

_The videos use a demo copy of the site with made-up people and example.com addresses only. Nothing in them is real data._

## Steps

1. In the menu, under **Helpdesk**, click **Queue**. The panel icon at the top hides the menu to make room.
2. To find one ticket, type its number (for example **1007**) in the search box and press **Enter**.
3. Click the ticket to open it. Impact and urgency decide the priority. Set **Urgency** to **1 – High** and click **Save and continue editing**.
4. **Priority** now reads **1 – Critical**. The **SLA** box shows the first-response and resolution clocks with their due times; a higher priority means sooner targets.
5. Set **Status** to **Resolved**, choose a **Resolution code** such as **Solved**, add a short note and click **Save and continue editing**. Without a code the page refuses to save.
6. The **Resolution** box shows when it was resolved. Click **History** at the top to see who changed what, and when.
7. Go back to the **Queue** tab and tick the tickets to resolve.
8. Choose **Resolve… (with a resolution code)** in the action menu and click **Run**. Pick a code, add notes and click **Resolve 2 tickets**.
9. Open **Filters** and choose **Resolved & closed** under **By status**. The panel also filters by reply, SLA, unread, priority and category.
10. Tick the resolved tickets, choose **Close (resolved tickets)** and click **Run**. Only resolved tickets can be closed.
11. To bring a ticket back, tick it, choose **Reopen (resolved or closed tickets)** and click **Run**.
12. The reopened ticket is back in the **Queue** as **In progress**, with its resolution cleared.
13. A dot before the subject marks a ticket nobody has read. Tick it, choose **Mark as read** and click **Run**.
14. To come back to a ticket later, tick it, choose **Mark as unread** and click **Run**. The dot returns.

## Tips

- Type just the number, such as 1007, into the search box. A ticket is found by its number even when it is closed.
- Impact and urgency set the priority, and the priority sets the SLA targets. Raising it makes the due times come sooner.
- Resolving or closing needs a resolution code. If you forget it, the ticket page says: Choose a resolution code to resolve or close the ticket.
- Only resolved tickets can be closed. In the queue, Close leaves other tickets as they were and says why.
- Reopening puts the ticket back In progress, clears its resolution and starts its resolution clock again.
- Opening a ticket marks it read. Mark as unread is a reminder to come back to it.

## Warnings

- Resolving, closing and reopening change only the helpdesk record. While shadow mode is on, nothing is sent to the requester: write to them from Outlook.
- Automated mail and spam cannot be resolved, closed or reopened. Use Not automated: move to the queue for a message a person wrote.

## What the demo could not show

- The tickets are sample data. No mailbox is read and nothing is sent to anyone.
- Automatic closing of resolved tickets after seven days is done by the background worker, which does not run in the demo, so it is described and not shown.

---
[← All admin video tutorials](Admin-Video-Tutorials)
