# Short links and redirects

> Create a redirect that sends visitors from one address of the website to another page, then switch it on.

**Section:** CMS & Website Content · **Where:** Content Management System → Route Redirects · **Length:** 2:11

## Watch

[![Short links and redirects – video thumbnail](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/route-redirects-thumbnail.png)](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/route-redirects.mp4)

▶ **[Watch the video](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/route-redirects.mp4)** (MP4, 3.07 MB, English narration and captions). GitHub cannot play videos inside wiki pages, so the link downloads the MP4 file: open it with any video player.

**In-repo copy (direct download):** [videos/route-redirects.mp4](videos/route-redirects.mp4) – the same MP4 file, stored in this wiki's own repository.

_The videos use a demo copy of the site with made-up people and example.com addresses only. Nothing in them is real data._

## Steps

1. Welcome. In this tutorial you will create a short link: a redirect that sends visitors from one address of the website to another page.
2. Click Route Redirects in the menu. Each row shows where a link starts, where it leads, and whether it is switched on.
3. A green check means the redirect works. A red cross means it is switched off, like this one.
4. To add a redirect, click the blue plus button.
5. In Source path, type the short address people will use. Start with a slash. Type slash join.
6. In Destination path, choose the page visitors should reach. Only published pages and fixed parts of the site are in the list. Choose About the program.
7. Is active is off, and you cannot change it here. A new redirect always starts switched off. Notes are optional, for your colleagues.
8. Click Save. The admin asks you to confirm. Type the word shown, Route Redirect, and click Confirm Adding.
9. The new redirect is in the list, still switched off. Nobody is sent anywhere yet.
10. To switch it on, first tick the box in front of the slash join row.
11. Open the action list at the bottom, choose Enable selected permanent redirects, and click Run.
12. The admin asks once more. Type Route Redirect and click Confirm Action.
13. Now slash join has a green check, and the website sends visitors to About the program. Edge sync shows Pending here, because the hosting service is not connected.
14. Remember: redirects are permanent. You cannot change the Source path or delete a redirect. To stop one, tick it and choose Disable selected redirects.

## Tips

- To keep one short link such as /event always current, keep editing one page at that address. After the event, duplicate it as a dated page.
- The Destination path list shows only published pages and the fixed parts of the site, such as the schedule.
- The Edge sync status column shows whether the hosting service has received the rule: Synced, Pending or Failed. Pending or Failed redirects can be sent again with Retry Amplify edge sync for selected redirects.

## Warnings

- Redirects are permanent. Browsers and search engines remember them for a long time, so check both addresses before you switch one on.
- The Source path cannot be changed after you save, and a redirect cannot be deleted. To stop one, choose Disable selected redirects.
- The Source path cannot be the address of an existing page, even a draft or archived one.
- A page that an active redirect points to cannot be unpublished, archived or deleted until the redirect is switched off or pointed elsewhere.

## What the demo could not show

- The public website is not part of this demo, so the finished redirect cannot be tried in a browser.
- The hosting service is not connected in this demo, so the Edge sync status stays Pending.

---
[← All admin video tutorials](Admin-Video-Tutorials)
