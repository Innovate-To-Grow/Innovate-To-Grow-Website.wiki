# News articles, feeds and sync logs

> See where the website's news comes from: the articles, the feed sources that supply them, and the sync logs. Add a feed source and learn to read a log.

**Section:** CMS & Website Content · **Where:** Content Management System → News Management → Articles / Feed Sources / Sync Logs · **Length:** 2:27

## Watch

[![News articles, feeds and sync logs – video thumbnail](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/news-articles-and-feeds-thumbnail.png)](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/news-articles-and-feeds.mp4)

▶ **[Watch the video](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/news-articles-and-feeds.mp4)** (MP4, 3.55 MB, English narration and captions). GitHub cannot play videos inside wiki pages, so the link downloads the MP4 file: open it with any video player.

**In-repo copy (direct download):** [videos/news-articles-and-feeds.mp4](videos/news-articles-and-feeds.mp4) – the same MP4 file, stored in this wiki's own repository.

_The videos use a demo copy of the site with made-up people and example.com addresses only. Nothing in them is real data._

## Steps

1. Welcome. In this tutorial you will see where the website's news comes from: articles, feed sources and sync logs.
2. Click News Management in the menu. The Articles tab lists the stories shown on the News page, with their date and their source.
3. Most articles arrive by themselves from a news feed. Click an article to open it.
4. Source G U I D is the feed's own identifier for the story, and you cannot change it. If you edit an imported article, the next sync can replace your changes.
5. Click News Management again, then the Feed Sources tab. A feed source is a web address where a news site publishes its stories.
6. The list shows each source's status, its number of articles, and how its last sync went.
7. Partner news is Inactive, so it is skipped when feeds are synced. Its last sync ended with an error message.
8. To add a source, click the blue plus button.
9. Type a name, a source key and the Feed url. The source key is the short label written on its articles. You cannot change it later.
10. Leave Is active on. Click Save, then type the word shown, news feed source, and click Confirm Adding.
11. The new source is in the list. Its Last Sync says Never synced, because no sync has run yet.
12. At the top, Sync all active feeds collects new articles from every active source at once. This demo has no real news feed to read, so it is not clicked.
13. Now click the Sync Logs tab. It lists every run: when it started, how long it took, and how many articles it created and updated.
14. Be careful with the Errors column. A green check means that run had errors. A red cross means it had none.
15. When a source keeps failing, open it and check its Feed url, or untick Is active to stop collecting from it.

## Tips

- To collect new articles right away, open a source and click Sync this feed, or click Sync all active feeds on the Feed Sources tab.
- The Source key of a feed source is also written on each of its articles, in the Source column. It cannot be changed after the source is saved.
- To stop collecting from a source without losing its settings, untick Is active instead of deleting it.

## Warnings

- A change you make to an article that came from a feed can be replaced the next time that feed syncs.
- In the Sync Logs list, the Errors column is easy to misread: a green check means that run had errors, and a red cross means it had none.
- The blue plus button on the Articles tab adds an article by hand, but it works only once. The admin leaves Source guid empty, it must be unique, and a second hand-added article fails with a server error. Ask the web developer before using it.

## What the demo could not show

- The demo cannot reach a live news feed, so Sync all active feeds and Sync this feed were not run and no new articles were collected.
- The public News page is not part of this demo, so the articles are not shown as visitors see them.

---
[← All admin video tutorials](Admin-Video-Tutorials)
