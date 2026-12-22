# Find, duplicate and export pages

> Search and filter the Pages list, copy a page as a draft, and save chosen pages to a JSON file.

**Section:** CMS & Website Content · **Where:** Content Management System → Page Content → Pages tab · **Length:** 2:47

## Watch

[![Find, duplicate and export pages – video thumbnail](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/find-duplicate-and-export-pages-thumbnail.png)](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/find-duplicate-and-export-pages.mp4)

▶ **[Watch the video](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/find-duplicate-and-export-pages.mp4)** (MP4, 5.55 MB, English narration and captions). GitHub cannot play videos inside wiki pages, so the link downloads the MP4 file: open it with any video player.

**In-repo copy (direct download):** [videos/find-duplicate-and-export-pages.mp4](videos/find-duplicate-and-export-pages.mp4) – the same MP4 file, stored in this wiki's own repository.

_The videos use a demo copy of the site with made-up people and example.com addresses only. Nothing in them is real data._

## Steps

1. Open **Page Content**. The Pages tab lists every page of the website.
2. Type part of a title, slug or address in the search box and press Enter.
3. The search also finds a page by its address.
4. Click **Filters** and choose **Draft**, **Published** or **Archived** to list the pages in one state.
5. Tick the page, choose **Duplicate selected pages as drafts** in the action list, and click **Run**.
6. The copy opens straight away. Its title ends with **(Copy)** and its address ends with **-copy**.
7. The copy is a **Draft**, and all the blocks were copied. Change its title, address and text before you publish it.
8. In the list, the copy sits next to the original. The original is still Published.
9. Tick the pages you want, and choose **Export selected pages as JSON** in the action list.
10. Click **Run**. Your browser saves a file named **cms_export**, followed by the date and time.
11. The file holds exactly the pages you ticked: for each one its slug, address, title and status, then its blocks.
12. To save every page of one status, add **?status=draft**, **?status=published** or **?status=archived** to the end of the **Export JSON** address.
13. **Import JSON** loads a file like this back, and shows a preview before it changes anything. The **Export JSON** button next to it saves every page.

## Tips

- The search box looks in each page's title, slug and address. Type part of any of them and press Enter.
- Tick several pages and choose Duplicate selected pages as drafts to copy them in one go. The message then lists a link to each copy.
- Copy the same page again and the new copy is numbered: its title ends with Copy 2 and its address with copy-2.
- While a copy is still a Draft you can change its slug as well as its title and address.
- The Export JSON button at the top of the Pages list saves every page. The action in the list saves only the pages you ticked.
- To save all the pages of one status, add ?status=draft, ?status=published or ?status=archived to the end of the Export JSON address.

## Warnings

- A copy is always a Draft, whatever the original is. Change its title, address and text before you publish it, or two pages will say the same thing.
- An export file holds the full text of every page you ticked, drafts included. Keep it private, like any backup.
- If the word after status= is not draft, published or archived, the admin does not say so: it saves every page.

## What the demo could not show

- The browser's file download is not visible in the recording. The video shows the file that was really downloaded, as plain text.
- The recording shows only the page, not the browser's address bar, so the address with ?status=draft is shown on the file view instead of being typed.
- The public website is not part of this demo, so no page is shown the way a visitor sees it.

---
[← All admin video tutorials](Admin-Video-Tutorials)
