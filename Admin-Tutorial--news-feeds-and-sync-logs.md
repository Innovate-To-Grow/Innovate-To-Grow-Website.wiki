# Sync news feeds and read the sync logs

> Collect the latest stories from your feed sources, fix a source that fails, and read, open and delete the sync logs.

**Section:** CMS & Website Content · **Where:** Content Management System → News Management → Feed Sources / Sync Logs · **Length:** 2:23

## Watch

[![Sync news feeds and read the sync logs – video thumbnail](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/news-feeds-and-sync-logs-thumbnail.png)](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/news-feeds-and-sync-logs.mp4)

▶ **[Watch the video](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/news-feeds-and-sync-logs.mp4)** (MP4, 4.43 MB, English narration and captions). GitHub cannot play videos inside wiki pages, so the link downloads the MP4 file: open it with any video player.

**In-repo copy (direct download):** [videos/news-feeds-and-sync-logs.mp4](videos/news-feeds-and-sync-logs.mp4) – the same MP4 file, stored in this wiki's own repository.

_The videos use a demo copy of the site with made-up people and example.com addresses only. Nothing in them is real data._

## Steps

1. Open **News Management**, then the **Feed Sources** tab.
2. Click **Sync all active feeds** at the top. The admin visits every active source while the page loads.
3. The banner reports the run. In the list, a good source says **Success** and has more articles. A source that failed says **Error**, and **Sync details** tells you why.
4. Open a source. **Last Sync Status** shows its last run, and **News sync logs** at the bottom lists every run, newest first.
5. To fix a failing source, open it and replace its **Feed url** with the right address.
6. Click **Save**, type the word shown, **news feed source**, and click **Confirm Changing**.
7. Open the source and click **Sync this feed** to run just that source. The new run is added to its **News sync logs**.
8. To stop collecting from a source, untick **Is active** and save. **Sync all active feeds** skips it, and **Sync this feed** only says that it is not active.
9. Open the **Sync Logs** tab. Every run is one row. In the **Errors?** column a green check means the run had errors, and a red cross means it had none.
10. Click a run to read it. **Errors text** gives the full message.
11. To remove a log, open it, click **Delete news sync log**, then **Yes, I'm sure**. A log asks for no typed word.

## Tips

- Sync all active feeds is the button at the top of the Feed Sources tab. It visits every active source one after the other and skips the inactive ones.
- Sync this feed is on the source's own page. Use it to test one source, for example right after you change its Feed url.
- A source's page shows its last run under Last Sync Status, and every run it ever made in the News sync logs table at the bottom.
- To stop collecting from a source without losing its settings, untick Is active. Sync this feed then only says that the feed is not active.
- Deleting a sync log only removes that line of history. The articles and the source stay. Unlike saving a source, deleting a log asks no typed word.

## Warnings

- In the Sync Logs list, the Errors? column is easy to misread: a green check means that run had errors, and a red cross means it had none.
- In the Feed Sources list, each badge shows twice: first the word (Active, Success, Error), then its colour name (Success, Danger). Read the first word.
- A sync runs while the page loads. A slow or stuck feed can keep the page loading for more than a minute.
- A change you make to an article that came from a feed can be replaced the next time that feed syncs.

## What the demo could not show

- The news site in this video is a stand-in that runs on this computer, with made-up stories. No real news site was contacted. On your live site each source points to a real news site, so the stories, the counts and the times will be that site's own.
- The Alumni stories address was made wrong on purpose, and the corrected address is another made-up address on the stand-in.
- Only one kind of failure is shown, an address that cannot be found. Other failures, such as a feed that answers too slowly or sends something that is not a feed, are reported in the same places with a different message.

---
[← All admin video tutorials](Admin-Video-Tutorials)
