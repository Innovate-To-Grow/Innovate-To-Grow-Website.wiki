# Amazon SES: Amazon's own delivery figures

> Switch on the Amazon connection, then read the Amazon SES tab of Email Monitoring: key figures, the daily chart, the error types and the suppression list, shown here with sample data from a local stand-in for Amazon.

**Section:** Email Monitoring · **Where:** Site Settings → Service Credentials → AWS Credentials, then Broadcast Delivery → Delivery Operations → Amazon SES · **Length:** 3:14

## Watch

[![Amazon SES: Amazon's own delivery figures – video thumbnail](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/amazon-ses-dashboard-thumbnail.png)](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/amazon-ses-dashboard.mp4)

▶ **[Watch the video](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/amazon-ses-dashboard.mp4)** (MP4, 7.08 MB, English narration and captions). GitHub cannot play videos inside wiki pages, so the link downloads the MP4 file: open it with any video player.

**In-repo copy (direct download):** [videos/amazon-ses-dashboard.mp4](videos/amazon-ses-dashboard.mp4) – the same MP4 file, stored in this wiki's own repository.

_The videos use a demo copy of the site with made-up people and example.com addresses only. Nothing in them is real data._

## Steps

1. In this practice site Amazon is a local stand-in, so every figure below is sample data. On your real site the same page shows your real Amazon account's counts.
2. In the menu, under **Broadcast Delivery**, click **Delivery Operations**.
3. Click the **Amazon SES** tab.
4. With no Amazon connection switched on, every figure is zero and the suppression list says it cannot be read because Amazon is not configured.
5. In the menu, under **Site Settings**, click **Service Credentials**. The first tab, **AWS Credentials**, lists the Amazon connections.
6. Click the connection's name to open it. Here it is configured but **Inactive**.
7. On a real site, **Credentials secret ARN** points to the keys kept in Amazon's secret store. The demo keeps made-up sample keys behind it instead.
8. Click **Activate this config** in the top bar, then click **Activate** to confirm. Only one connection can be active at a time.
9. Go back to **Delivery Operations** and click the **Amazon SES** tab again. The page now reads Amazon when it loads.
10. The first note says the figures are Amazon's own counts for every message sent through Amazon from the account. A second note says which email provider the site uses; that provider's own emails are on the **Overview** and in the **Email log**.
11. **Key figures** shows **SES attempts**, **Delivered by SES** (the receiving server accepted the message) and **SES errors** (bounces, complaints, rejects and rendering failures), with a failure rate.
12. **Range** sets how far back to look, from 7 days to 12 months. Choose **Last 7 days** and click **Apply**: Apply reads Amazon again.
13. Below are a daily chart of attempts and errors, and **SES errors by type**. A delivery delay is not counted as an error: Amazon is still retrying.
14. **Suppressed recipients** is Amazon's own list of addresses it refuses to send to, with a summary of the total, the bounced and the complained, and one row per address.
15. Type part of an address in **Search** and choose **Bounced** or **Complained** under **Status** to narrow the list. Then click **Export the rows shown**: your browser saves a file (CSV, TSV, JSON or Excel) with only those rows.

## Tips

- The Amazon SES tab used to be the Delivery Dashboard page. The old address still opens this tab.
- Range goes from 7 days to 12 months (the default is 6 months). Apply reads Amazon again, so the page can take a moment to load.
- The suppression list is the addresses Amazon itself refuses to send to. Search it, filter by Bounced or Complained, then click Export the rows shown (CSV, TSV, JSON or Excel).
- The addresses the site itself stops sending to are on the Bounced addresses tab, not here.
- These numbers come from Amazon, not from the site's own record, so they do not match the Overview. For the site's own record of emails sent through Amazon, open the Overview and set the provider to Amazon SES.
- If the suppression list says it is blocked, the message names the permission to grant (for example ses:ListSuppressedDestinations). Pass it to your technical contact.

## Warnings

- This tab only reads from Amazon. Nothing on it changes Amazon's suppression list or the site's own lists.
- Delivered here is Amazon's own delivery event: the receiving server accepted the message. It does not prove that the person read it.
- Only one Amazon connection can be active, and the site shares it: the active one is also used for text messages and for the AI assistant. Do not switch connections unless your technical contact asks you to.

## What the demo could not show

- In this practice site Amazon is a local stand-in. The connection holds made-up sample keys, and the key figures, the daily chart and the suppression list are sample data that a small server on this machine answers. Nothing was sent to or read from Amazon. With your real connection the same page shows your real Amazon account's counts.
- The practice site sends its own email through its own mail server, not through Amazon, so the sample Amazon figures are not this site's mail. On a site that sends through Amazon, the Overview (provider Amazon SES) holds the site's own record.
- On a real site the connection's Credentials secret ARN points to the keys in Amazon's secret store; the practice connection keeps sample keys instead, so that field is empty here.
- The file that Export the rows shown saves is a browser download, so it does not appear in the video.
- What the tab says when Amazon refuses a permission is not shown. While the site's email provider is not Amazon, the grey provider note replaces the red warnings, and a refused suppression list is explained inside its own card instead.

---
[← All admin video tutorials](Admin-Video-Tutorials)
