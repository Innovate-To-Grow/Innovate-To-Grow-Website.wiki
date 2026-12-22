# Rename, archive or delete a page without breaking links

> Change the address of a live page and keep the old one working, archive a page, and delete one safely.

**Section:** CMS & Website Content · **Where:** Content Management System → Page Content → (a page) and Route Redirects · **Length:** 2:54

## Watch

[![Rename, archive or delete a page without breaking links – video thumbnail](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/rename-archive-or-delete-a-page-thumbnail.png)](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/rename-archive-or-delete-a-page.mp4)

▶ **[Watch the video](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/rename-archive-or-delete-a-page.mp4)** (MP4, 5.43 MB, English narration and captions). GitHub cannot play videos inside wiki pages, so the link downloads the MP4 file: open it with any video player.

**In-repo copy (direct download):** [videos/rename-archive-or-delete-a-page.mp4](videos/rename-archive-or-delete-a-page.mp4) – the same MP4 file, stored in this wiki's own repository.

_The videos use a demo copy of the site with made-up people and example.com addresses only. Nothing in them is real data._

## Steps

1. Open **Page Content**, then the live page you want to rename.
2. The **Slug** of a published page is locked. Only its **Page Path**, the address, can change.
3. In **Page Path**, replace the address with the new one. The form checks that it is free.
4. Leave **Keep previous URL as a permanent redirect** ticked, so the old address keeps working. Then click **Save**.
5. Type the word shown, **CMS Page**, and click **Confirm Changing**.
6. Open **Route Redirects**. A new row sends the old address to the new one, and it is already switched on. A redirect that already pointed to the page, even a switched-off one, now points to the new address too.
7. To retire a page, open it from **Page Content**.
8. Change **Status** to **Archived**, click **Save**, and confirm with **CMS Page**.
9. The page is now **Archived** in the list. It is not deleted: you can publish it again at any time.
10. Open the renamed page again. There is no **Delete** button, because an active redirect points to it, and the same redirect blocks archiving. To free the page, switch that redirect off in **Route Redirects** with **Disable selected redirects**.
11. Open a page that nothing points to, and click the red **Delete CMS Page** button at the bottom.
12. Read what will be deleted, then click **Yes, I'm sure**.
13. Type **CMS Page** and click **Confirm Deleting**.

## Tips

- Renaming a page also moves the redirects that already pointed to it, even switched-off ones. Open Route Redirects afterwards and check them.
- If you untick Keep previous URL as a permanent redirect, no redirect is made for the old address, and links to it stop working.
- The Slug of a published page is locked. Renaming changes the page's address (Page Path), not its slug. A Draft page still lets you edit its slug.
- Draft and Archived pages stay in the Pages list. The Status filter finds them, and you can publish them again later.
- To free a page that an active redirect points to, open Route Redirects, tick the redirect and choose Disable selected redirects. The Delete button then comes back.

## Warnings

- Redirects are permanent. Browsers and search engines remember them for a long time, so check the new address before you save.
- A page that an active redirect points to cannot be deleted, unpublished or archived until the redirect is switched off or pointed elsewhere.
- Deleting a page also deletes all its blocks, and there is no undo. Archive a page if you might need it again.

## What the demo could not show

- The public website is not part of this demo, so the redirect cannot be tried in a browser, and an archived page is not shown as a visitor would see it.
- The hosting service is not connected in this demo, so the Edge sync status of the new redirect stays Pending.
- Archiving or unpublishing a live page that an active redirect points to is refused by the admin. That refusal is not shown in the video: at the time of recording it appears as a server error page instead of a clear message, and nothing is saved.
- Delete selected CMS Pages on such a page also refuses, with a message that wrongly says your account has no permission; it does not name the redirect. Not shown either.

---
[← All admin video tutorials](Admin-Video-Tutorials)
