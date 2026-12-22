# Amazon SES: Amazon's own delivery figures

> Open the Amazon SES tab of Email Monitoring and learn what its key figures, daily chart and suppression list show, why they differ from the Overview, and why they are empty without an Amazon connection.

**Section:** Email Monitoring · **Where:** Broadcast Delivery → Delivery Operations → Amazon SES · **Length:** 2:24

## Watch

[![Amazon SES: Amazon's own delivery figures – video thumbnail](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/amazon-ses-dashboard-thumbnail.png)](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/amazon-ses-dashboard.mp4)

▶ **[Watch the video](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/amazon-ses-dashboard.mp4)** (MP4, 4.52 MB, English narration and captions). GitHub cannot play videos inside wiki pages, so the link downloads the MP4 file: open it with any video player.

**In-repo copy (direct download):** [videos/amazon-ses-dashboard.mp4](videos/amazon-ses-dashboard.mp4) – the same MP4 file, stored in this wiki's own repository.

_The videos use a demo copy of the site with made-up people and example.com addresses only. Nothing in them is real data._

## Steps

1. In the menu, under **Broadcast Delivery**, click **Delivery Operations**.
2. Click the **Amazon SES** tab.
3. The first note says where the figures come from: Amazon's own counts for every message sent through Amazon from that account, read when the page loads.
4. A second note appears when Amazon is not the active email provider: that provider's emails are on the **Overview** and in the **Email log**.
5. **Range** sets how far back to look, from 7 days up to 12 months. Choose one and click **Apply**: Apply reads Amazon again.
6. **Key figures** shows **SES attempts**, **Delivered by SES** (the receiving server accepted the message) and **SES errors** (bounces, complaints, rejects and rendering failures), with a failure rate.
7. Below are a daily chart of attempts and errors, and **SES errors by type**. A delivery delay is not counted as an error: Amazon is still retrying.
8. **Suppressed recipients** is Amazon's own list of addresses it refuses to send to, with a summary of the total, the bounced and the complained.
9. When Amazon returns rows you can search them, filter by **Bounced** or **Complained**, and click **Export the rows shown**.

## Tips

- The Amazon SES tab used to be the Delivery Dashboard page. The old address still opens this tab.
- Range goes from 7 days to 12 months. Apply reads Amazon again, so the page can take a moment to load.
- The suppression list is the addresses Amazon itself refuses to send to. Search it, filter by Bounced or Complained, then click Export the rows shown (CSV, TSV, JSON or Excel).
- The addresses the site itself stops sending to are on the Bounced addresses tab, not here.
- These numbers come from Amazon, not from the site's own record, so they do not match the Overview. For the site's own record of emails sent through Amazon, open the Overview and set the provider to Amazon SES.

## Warnings

- This tab only reads from Amazon. Nothing on it changes Amazon's suppression list or the site's own lists.
- Delivered here is Amazon's own delivery event: the receiving server accepted the message. It does not prove that the person read it.

## What the demo could not show

- The practice site is not connected to Amazon, so the key figures, the chart and the suppression list are empty and the notes explain why. With an Amazon connection they show real counts.
- The search box, the Status filter and Export the rows shown only appear when Amazon returns rows, so they are described but not shown.

---
[← All admin video tutorials](Admin-Video-Tutorials)
