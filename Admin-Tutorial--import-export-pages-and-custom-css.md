# Import and export pages, and edit custom CSS

> Save pages to a JSON file and load them back with a preview, then edit the site's custom CSS and restore an earlier version.

**Section:** CMS & Website Content · **Where:** Content Management System → Page Content → Pages (Export JSON, Import JSON) and Home Page → Site Settings (Custom CSS) · **Length:** 3:07

## Watch

[![Import and export pages, and edit custom CSS – video thumbnail](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/import-export-pages-and-custom-css-thumbnail.png)](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/import-export-pages-and-custom-css.mp4)

▶ **[Watch the video](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/import-export-pages-and-custom-css.mp4)** (MP4, 5.22 MB, English narration and captions). GitHub cannot play videos inside wiki pages, so the link downloads the MP4 file: open it with any video player.

_The videos use a demo copy of the site with made-up people and example.com addresses only. Nothing in them is real data._

## Steps

1. Welcome. In this tutorial you will save pages to a file and load them back with Export JSON and Import JSON. Then you will edit the site's custom C S S, and restore an older version.
2. Open Page Content. At the top right of the Pages list, beside the blue plus, are two buttons: Export JSON and Import JSON.
3. Click Export JSON. Your browser saves every page, with all its blocks, in one file named C M S export, followed by the date and time. Keep it as a backup before big changes, or to copy pages to another copy of the site.
4. Click Import JSON. Then click Choose File and pick the export file. Here it is a file saved earlier from another copy of the site.
5. Click Preview Import. The table lists each page in the file. Visit guide says CREATE, so it is new. Frequently asked questions says UPDATE, so that page exists, and the file would replace its title, path, status and blocks. The page says it is only a preview.
6. The preview clears the file box, so choose the same file again. Then click Execute Import, and confirm when your browser asks.
7. The page says Successfully imported 2 page(s), and both rows say OK. In the Pages list, Visit guide is new, and it is a Draft, because the file says so.
8. Now the custom C S S. Open the Home Page tab, then Site Settings, and scroll down to Custom C S S. This editor has line numbers, and it already holds one rule.
9. Use it for small fixes to the site's look that cannot wait for a developer. Click in the editor, select all, and type a new rule that makes the sample note orange.
10. Click Save, and confirm with the word shown, Site Settings. The confirmation page lists what changes: Custom css.
11. Every save that changes the custom C S S keeps a revision. Open Site Settings again, and click see or restore earlier versions. The list shows when each version was saved, who saved it, and its size.
12. To go back, tick the earlier version, choose Restore the selected revision as the live custom C S S, and click Run.
13. A message confirms the restore, and the restore is kept as a new revision at the top of the list. Changes reach the public site within about five minutes.
14. That is all. Always read the Action column in the preview before you execute an import. For lasting style changes, ask the developers to change the site itself.

## Tips

- To export only some pages, tick them in the Pages list and choose Export selected pages as JSON in the actions menu.
- A file exported from this site keeps each block's identity, so embed widgets that show those blocks keep working after you import the file back.
- Every save that changes the custom CSS keeps a revision, up to the last 20, under Custom CSS revisions.

## Warnings

- An UPDATE row replaces the title, path, status and all blocks of the page with the same Slug. Always run Preview Import first and read the Action column.
- After the preview the file box is empty again, so choose the file again before you click Execute Import.
- If an imported page no longer contains a block that an embed widget shows, the page reports it and the widget shows nothing until you choose its blocks again.
- Custom CSS is checked for broken braces and forbidden items, not for misspelled properties. Use it for small fixes; ask for lasting changes in the site's code.

## What the demo could not show

- The browser's file download after Export JSON, and its confirmation question for Execute Import, are not visible in the recording.
- The public website is not part of this demo, so the effect of the custom CSS is not shown. The sample rule styles a class no page uses.
- The import file is a made-up sample, not a real export from another site.

---
[← All admin video tutorials](Admin-Video-Tutorials)
