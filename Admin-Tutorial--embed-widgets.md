# Embed widgets and allowed hosts

> Create an embed widget that another website can show, then allow a new host for embedded content.

**Section:** CMS & Website Content · **Where:** Content Management System → Page Content → Embed Widgets / Embed Allowed Hosts · **Length:** 2:25

## Watch

[![Embed widgets and allowed hosts – video thumbnail](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/embed-widgets-thumbnail.png)](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/embed-widgets.mp4)

▶ **[Watch the video](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/embed-widgets.mp4)** (MP4, 4.49 MB, English narration and captions). GitHub cannot play videos inside wiki pages, so the link downloads the MP4 file: open it with any video player.

**In-repo copy (direct download):** [videos/embed-widgets.mp4](videos/embed-widgets.mp4) – the same MP4 file, stored in this wiki's own repository.

_The videos use a demo copy of the site with made-up people and example.com addresses only. Nothing in them is real data._

## Steps

1. Welcome. In this tutorial you will create an embed widget, which lets another website show part of this site, and allow a new host for embedded content.
2. Open Page Content, then the Embed Widgets tab. Each widget has a slug, a type, a target, and a number of blocks.
3. The first widget shows blocks of the FAQ page. The second shows the interactive schedule page. To add a widget, click the blue plus button.
4. Widget type has two choices: CMS Page Blocks, which shows blocks of one page, and App Route, which shows an interactive page. Keep CMS Page Blocks.
5. In Page, click the box, type a few letters, and choose Fall 2026 showcase.
6. The Slug and Admin label are filled in for you. Replace the Slug with your own, in lowercase with hyphens. It is the name in the embed address, and it must be unique. Then write an Admin label you will recognise.
7. Under Blocks to include, tick the blocks the other site should show. Tick Event details.
8. The Embed URL and snippet box now holds the code to paste into the other website. Its address here is only a placeholder.
9. Click Save, and confirm with the word shown, C M S Embed Widget.
10. The widget is in the list, with its one block. Now open the Embed Allowed Hosts tab. Embed blocks can only show content from hosts on this list.
11. A name that starts with a star, like star dot youtube dot com, allows every subdomain. To allow another host, click the plus button.
12. Type the Hostname, here videos dot example dot org, and a Description. Leave Is active on, then click Save.
13. Confirm with the word shown, C M S Embed Allowed Host.
14. The new host is on the list. Embed blocks in your pages can now show content from it.

## Tips

- A widget can also be shown inside one of your own pages: add an Embed CMS Widget block in the page editor and choose the widget by its slug.
- An App Route widget shows a whole interactive page of the site, such as the event schedule, instead of blocks of a CMS page.
- A host can be exact, such as docs.google.com, or a wildcard such as *.youtube.com, which allows every subdomain.

## Warnings

- A CMS Page Blocks widget shows only the blocks you tick. If you remove a block from the page, edit the widget to choose its blocks again.
- Only add hosts you trust. A host on the allowed list can show its content inside your pages.
- A page block or widget that points to a host you later remove from the list stops saving until you fix or remove it.

## What the demo could not show

- The public website is not part of this demo, so the widget preview stays empty and the embedded page cannot be shown. The address in the snippet is a placeholder.

---
[← All admin video tutorials](Admin-Video-Tutorials)
