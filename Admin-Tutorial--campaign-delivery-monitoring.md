# Follow one campaign's delivery: the Delivery monitoring page

> Open a sent campaign's Delivery monitoring page to see how many emails were accepted, which ones bounced or have an unknown result, and why, and find the same page from the Overview.

**Section:** Email Monitoring · **Where:** Broadcast Delivery → Broadcast Campaigns → a sent campaign → Delivery monitoring · **Length:** 3:03

## Watch

[![Follow one campaign's delivery: the Delivery monitoring page – video thumbnail](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/campaign-delivery-monitoring-thumbnail.png)](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/campaign-delivery-monitoring.mp4)

▶ **[Watch the video](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/campaign-delivery-monitoring.mp4)** (MP4, 7.37 MB, English narration and captions). GitHub cannot play videos inside wiki pages, so the link downloads the MP4 file: open it with any video player.

**In-repo copy (direct download):** [videos/campaign-delivery-monitoring.mp4](videos/campaign-delivery-monitoring.mp4) – the same MP4 file, stored in this wiki's own repository.

_The videos use a demo copy of the site with made-up people and example.com addresses only. Nothing in them is real data._

## Steps

1. In the left menu, click **Broadcast Campaigns**, then open a campaign that has already been sent, for example the one with the subject **You're invited: the Winter Showcase**.
2. Click **Delivery monitoring** in the button bar at the top of the sent campaign.
3. The top of the page names the campaign, its status, its send date and its subject. There is no date range: the page always covers the whole campaign.
4. The first tiles count emails. **Intended recipients** is the size of the audience. **API accepted** shows how many the mail service took, and **API failed or not sent** counts the emails that never left. Accepted only means queued, not delivered.
5. **Confirmed failures** counts the emails whose bounce report came back. **Delivery evidence** shows how many have **no bounce received**, which means likely delivered, not proof.
6. Below, **Error categories** lists failed attempts, **Bounce reports** sorts the bounces by type (hard points at a bad address, soft at a temporary problem), and **Recipient log** is the campaign's own record.
7. The **Sending timeline** shows when the emails were sent and when bounce reports came back. Reports can arrive hours or days later.
8. **Recipients without a clean result** lists the problem emails with their API status and bounce type. Each address opens that email's own page.
9. To see every email of the campaign, click **All of this campaign's emails in the email log**. The Email log opens already filtered on the campaign.
10. The **Overview** tab adds up every email of a period. In its **Broadcast campaigns** table, click a campaign name, for example **Volunteer sign-up reminder**, to open its page.
11. A campaign with trouble shows it: **Retries** counts the emails sent again after a problem, and **API failed or not sent** notes how many have an unknown outcome.
12. A campaign sent before monitoring began has no delivery figures. Open one, for example **November newsletter**, and click **Delivery monitoring**.
13. The page explains that nothing was recorded for this campaign and shows only the campaign's own recipient log.

## Tips

- Open Delivery monitoring about a day after a send. Bounce reports arrive over the next minutes to days, and the figures keep changing until then.
- Confirmed failures counts the emails whose bounce report came back. No bounce received means likely delivered, not proof.
- Each address in the table opens that one email's page, with every attempt and the matching bounce report. The link under the table lists all of the campaign's emails in the Email log.
- The same page also opens from the Email log, from an email's own page, and from the Campaigns table of a bounced address.

## Warnings

- API accepted is not delivered. It only means the mail service queued the email. A bounce report arriving later can still turn it into a confirmed failure.
- A campaign sent before email monitoring began has no delivery figures. The page does not reconstruct them: it shows only what the campaign itself recorded at the time.
- The page only reads. It changes nothing and sends nothing.

## What the demo could not show

- The campaigns, their delivery results and their bounce reports in the video are sample data written for the demo. No email was really sent, and no real mailbox is read.

---
[← All admin video tutorials](Admin-Video-Tutorials)
