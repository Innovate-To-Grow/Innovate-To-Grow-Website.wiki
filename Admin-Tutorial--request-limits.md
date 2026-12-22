# Change a request limit

> Read the Request Limits page and raise one limit safely when visitors are being refused.

**Section:** Site Settings & System Intelligence · **Where:** Site Settings → Request Limits · **Length:** 2:20

## Watch

[![Change a request limit – video thumbnail](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/request-limits-thumbnail.png)](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/request-limits.mp4)

▶ **[Watch the video](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/request-limits.mp4)** (MP4, 6.98 MB, English narration and captions). GitHub cannot play videos inside wiki pages, so the link downloads the MP4 file: open it with any video player.

**In-repo copy (direct download):** [videos/request-limits.mp4](videos/request-limits.mp4) – the same MP4 file, stored in this wiki's own repository.

_The videos use a demo copy of the site with made-up people and example.com addresses only. Nothing in them is real data._

## Steps

1. In the left menu, under Site Settings, click Request Limits.
2. This page limits how many requests the website answers each minute, for each group of pages. It protects the site when it is busy or abused.
3. The Now card shows the state right now. Here every group runs at its full baseline, so nothing is being slowed down.
4. The groups are sorted by priority. P0 critical comes first: sign-in and verification codes, which the site never slows down for load. Then come P1 interactive, P2 background and P3 heavy.
5. Each group has its own card. This one is Member actions that send email. It shows the current limit: ten requests a minute for each person.
6. The next line counts requests that were refused in the last 15 minutes. Zero is what you want to see.
7. Smart limit is on. The site adjusts the limit by itself, using its load and signs of abuse. While it is on, the Manual limit is not used.
8. Advanced holds the time period, the lowest Smart limit and the ceilings. Most people never need to open it.
9. Suppose members report being refused. On this card, turn Smart limit off, and type a higher Manual limit, such as 20.
10. Click Save request limits, at the bottom of the page.
11. The green message confirms it. Every web process applies the new limit within seconds.
12. Every change is recorded in the Admin Log, with the new line at the top.
13. Leave Smart limit on, unless visitors are being refused. When the pressure has passed, switch it back on.

## Tips

- Each card is one group of pages or actions. Its Now line shows the limit in force, and the 429 line counts requests refused in the last 15 minutes.
- Leave Smart limit on. It adjusts the limit by itself to the site's load.
- If people are refused too often, turn Smart limit off on that one card and raise its Manual limit. The change applies within seconds.
- Turn Smart limit back on when the pressure has passed. The Manual limit is kept for next time.
- Every change is written to the Admin Log.

## Warnings

- Change one card at a time, and only when real visitors are being refused.
- Do not switch Enabled off under Advanced: with Enabled off, requests on that card are not limited at all.
- P0 critical cards protect sign-in and verification codes. Be extra careful there.

## What the demo could not show

- The practice site has no real visitors, so the counters of refused requests stay at zero.

---
[← All admin video tutorials](Admin-Video-Tutorials)
