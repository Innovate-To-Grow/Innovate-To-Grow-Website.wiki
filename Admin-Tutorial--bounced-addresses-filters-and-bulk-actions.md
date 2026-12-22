# Bounced addresses: filter the list and act on many addresses at once

> Find the addresses that need a decision with the tabs, search and filters, then dismiss, reopen, suppress and clear suppression, several addresses at a time with the Review page.

**Section:** Email Monitoring · **Where:** Broadcast Delivery → Delivery Operations → Bounced addresses · **Length:** 3:04

## Watch

[![Bounced addresses: filter the list and act on many addresses at once – video thumbnail](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/bounced-addresses-filters-and-bulk-actions-thumbnail.png)](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/bounced-addresses-filters-and-bulk-actions.mp4)

▶ **[Watch the video](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/bounced-addresses-filters-and-bulk-actions.mp4)** (MP4, 11.54 MB, English narration and captions). GitHub cannot play videos inside wiki pages, so the link downloads the MP4 file: open it with any video player.

**In-repo copy (direct download):** [videos/bounced-addresses-filters-and-bulk-actions.mp4](videos/bounced-addresses-filters-and-bulk-actions.mp4) – the same MP4 file, stored in this wiki's own repository.

_The videos use a demo copy of the site with made-up people and example.com addresses only. Nothing in them is real data._

## Steps

1. Under **Broadcast Delivery**, click **Delivery Operations**, then the **Bounced addresses** tab. The small panel icon at the top hides the menu and gives the table more room.
2. The tabs **Open**, **Dismissed**, **Resolved** and **All** show how many addresses each holds. Work through **Open**.
3. Type a name or part of an address in **Search** and press Enter. A member's name finds the member's addresses too.
4. Use the filters to narrow the list. **Suggestion** is the site's own advice. Choose **No suggestion**, empty the **Search** box, and click **Apply**.
5. Click a column heading to sort the list, and click it again to reverse it. **Per page** sets how many rows show at once.
6. Tick the addresses. Under **With the selected addresses**, choose **Dismiss**, and click **Review…**.
7. The review page lists each address as **Will change** or **Skipped**, with the reason. Type a reason, and click **Dismiss: 3 addresses**.
8. Click **Back to the list**. The three addresses moved from **Open** to **Dismissed**.
9. Open the **Dismissed** tab and the **Actions** menu of a row. It lists what fits that address, and a link to its page. Click **Reopen…**, then **Reopen** on the confirmation page.
10. Go back to the list, and tick an address with no member and two addresses with members. Choose **Suppress address**, and click **Review…**.
11. The page skips the two member addresses (**Skipped**), and tells you to use **Mark undeliverable** for them. Type a note, and click **Suppress address: 1 address**.
12. Only the address that fits is updated. The skipped ones stay as they were.
13. To undo a suppression, open the **Resolved** tab, click the address, then click **Clear suppression…** and confirm.

## Tips

- After each blast, work through the Open tab and filter by Suggestion first: it is the site's advice for each address.
- The numbers on the Open, Dismissed, Resolved and All tabs follow your other filters, so you can see how many addresses of one kind are waiting.
- Export these rows (.xlsx), at the top of the page, downloads the rows you filtered.
- On the Review page, every address the action does not fit is skipped, with the reason. Nothing is forced. Contact and account changes are never made in bulk: you make them one address at a time from the address page.
- Every action is written to the history of each address it changes. Dismiss needs a reason; the other actions take an optional note.

## Warnings

- Suppress address and Mark undeliverable make every campaign skip the address, including queued sends that have not gone out yet. Sign-in codes, tickets and notifications still reach it.
- An address that has only unmatched reports is not proven to be one the site wrote to, and anyone can send a message that looks like a bounce report. Check its reports before you suppress it.
- Dismiss only moves an address out of the Open tab. It changes nothing else, so a dismissed address keeps receiving campaigns.

## What the demo could not show

- The addresses and bounce reports in the video are sample data. No real mailbox is read and no email is sent.
- Mark undeliverable and Unsubscribe this address, which appear in the Actions menu of member addresses, are named but not applied here. Mark undeliverable is shown in the Bounced addresses tutorial. Unsubscribe this address is for spam complaints, which reach the site through Amazon SES, and Amazon is not connected in the demo.

---
[← All admin video tutorials](Admin-Video-Tutorials)
