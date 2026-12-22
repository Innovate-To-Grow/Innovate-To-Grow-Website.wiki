# Registration sheet sync

> Tour the page that copies an event's registrations into a Google Sheet: connection, timing, columns and history.

**Section:** Events & Schedule · **Where:** Events → Events & Registrations → Manage sync · **Length:** 2:08

## Watch

[![Registration sheet sync – video thumbnail](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/registration-sheet-sync-thumbnail.png)](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/registration-sheet-sync.mp4)

▶ **[Watch the video](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/registration-sheet-sync.mp4)** (MP4, 5.01 MB, English narration and captions). GitHub cannot play videos inside wiki pages, so the link downloads the MP4 file: open it with any video player.

**In-repo copy (direct download):** [videos/registration-sheet-sync.mp4](videos/registration-sheet-sync.mp4) – the same MP4 file, stored in this wiki's own repository.

_The videos use a demo copy of the site with made-up people and example.com addresses only. Nothing in them is real data._

## Steps

1. In the left menu, under **Events**, click **Events & Registrations**.
2. In the **Sheet sync** column, click **Manage sync** next to the event.
3. **Sync status** shows what the last run did and when the next one is planned. **Sync now** stays grey until a spreadsheet is connected.
4. **Table placement** draws the connected sheet as a grid, so you can drag the table to the cell where it should start.
5. In **Connection**, enter the **Spreadsheet URL or ID** and, if you need a particular tab, its **Worksheet ID (gid)**.
6. Share the spreadsheet with the Google service account as an editor. **Check connection** only reads the sheet.
7. Under **Sync timing**, choose **Automatic after changes**, **Batch changes at an interval** or **Manual only**.
8. Under **Headers and columns**, choose the **Header row**. Open **Fields as a list** and untick **Include** to leave a field out. Registration ID and Status always stay.
9. **Preview changes** shows where new registrations would go. Nothing is saved until you click **Save settings**.
10. **New managed worksheet** and **Advanced: rebuild managed worksheet** each make a backup and a fresh worksheet. The old worksheet is kept.
11. At the top of the page, click **Sync history**.
12. Each line shows the type, status, rows written, a short summary of the changes and, for a failed run, its error.

## Tips

- Paste the whole address of the sheet, or only its ID, into Spreadsheet URL or ID.
- The worksheet number is the number after gid= in the sheet's address. Leave it empty to use the first worksheet.
- Share the spreadsheet with the Google service account as an editor. The Google service account link in the Connection card shows where that account is set up.
- Sync now queues an update, and the background worker must be running to finish it. Pending changes count edits, not attendees.
- Moving the table, reordering columns, creating a new worksheet and rebuilding all ask you to review a preview, and they make a backup first.

## Warnings

- Nothing on this page is saved until you click Save settings. Check connection and Preview changes only read the sheet and change nothing.
- Changing the connection, the header row or the columns can change where registrations are written. Look at the preview first.

## What the demo could not show

- This practice site has no Google connection, so a spreadsheet cannot be connected, checked, previewed or synced here. The Table placement grid and the preview stay empty, and Sync now stays grey.
- The three lines in Sync history are sample entries made for this tutorial. No Google Sheet was contacted.

---
[← All admin video tutorials](Admin-Video-Tutorials)
