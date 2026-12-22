# Resend to one bounced address

> Prepare a one-address retry draft from a bounced address whose mailbox was full, check it, send it, look at the result, and learn when a retry is the right answer and when it is not.

**Section:** Email Monitoring · **Where:** Broadcast Delivery → Delivery Operations → Bounced addresses → an address → Prepare one-address draft · **Length:** 2:33

## Watch

[![Resend to one bounced address – video thumbnail](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/retry-one-bounced-address-thumbnail.png)](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/retry-one-bounced-address.mp4)

▶ **[Watch the video](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/retry-one-bounced-address.mp4)** (MP4, 7.48 MB, English narration and captions). GitHub cannot play videos inside wiki pages, so the link downloads the MP4 file: open it with any video player.

**In-repo copy (direct download):** [videos/retry-one-bounced-address.mp4](videos/retry-one-bounced-address.mp4) – the same MP4 file, stored in this wiki's own repository.

_The videos use a demo copy of the site with made-up people and example.com addresses only. Nothing in them is real data._

## Steps

1. In the menu, click **Delivery Operations**, then the **Bounced addresses** tab. The small panel icon at the top hides the menu and gives the table more room.
2. Find an address whose last category is **Mailbox full** and click it.
3. Read the top card. **Mailbox full** is a temporary problem: the address is fine, so sending again later makes sense.
4. Scroll to **Campaigns**. In the **Retry** column of the campaign that mailed this address, click **Prepare one-address draft**.
5. Check the review page: the draft is locked to this one address and pinned to the sending method shown. Click **Create draft copy**.
6. The draft opens with its audience locked to that address. Click **Preview Recipients** to check that exactly one person will get it.
7. Click **Back to Campaign**, then **Send Campaign**.
8. Check the preview, then click **Proceed to Send**. Type the campaign name shown and click **Confirm & Send**.
9. When the page says **Campaign Sent**, click **Back to Campaign**, then **Delivery monitoring**.
10. The page shows one email recorded and accepted, and no confirmed failure yet. Bounce reports can take hours or days: look again tomorrow.
11. A retry is wrong when the address itself is bad. Open an address whose category is **Address does not exist**: its **Retry** column is empty, because sending again would only bounce again.

## Tips

- Preparing a draft sends nothing. You still check the text and the recipient, and you confirm the send yourself.
- Mailbox full, timeouts and other temporary failures are the usual reasons to retry. Wait until the person or the mail server has had time to recover.
- After the resend, wait a day and look at Bounced addresses again. If the address bounces again, stop retrying and reach the person another way.
- The retry keeps the subject and text of the original campaign. You can still edit the text, but not the recipient.

## Warnings

- Retry only when the bounce points at a temporary problem. For an address that does not exist, or a mailbox that is disabled, a retry only bounces again: replace the address or mark it undeliverable.
- Spam and relay rejections are about our own sending, not about the person. Fix the cause first. The review page then asks you to choose a different sending method before it creates the retry.
- The retry is locked to the address and to the sending method shown on the review page. The original campaign stays untouched as the record of what went out.

## What the demo could not show

- The original campaign and its bounce reports in the video are sample data. In the demo, the resend goes to a local test inbox, so nothing leaves the machine, and no bounce report can come back for it.

---
[← All admin video tutorials](Admin-Video-Tutorials)
