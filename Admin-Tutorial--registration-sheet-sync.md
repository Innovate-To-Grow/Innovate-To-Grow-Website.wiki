# Registration sheet sync

> Connect an event's registrations to a Google Sheet, run the first sync and read its result: the status, the history and the rows in the sheet. The sheet is a local stand-in in this demo.

**Section:** Events & Schedule · **Where:** Events → Events & Registrations → Manage sync · **Length:** 3:03

## Watch

[![Registration sheet sync – video thumbnail](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/registration-sheet-sync-thumbnail.png)](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/registration-sheet-sync.mp4)

▶ **[Watch the video](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/registration-sheet-sync.mp4)** (MP4, 6.86 MB, English narration and captions). GitHub cannot play videos inside wiki pages, so the link downloads the MP4 file: open it with any video player.

**In-repo copy (direct download):** [videos/registration-sheet-sync.mp4](videos/registration-sheet-sync.mp4) – the same MP4 file, stored in this wiki's own repository.

_The videos use a demo copy of the site with made-up people and example.com addresses only. Nothing in them is real data._

## Steps

1. In the left menu, under **Events**, click **Events & Registrations**.
2. In the **Sheet sync** column, click **Manage sync** next to the event.
3. **Sync status** shows what the last run did and when the next one is planned. **Sync now** stays grey until a spreadsheet is saved.
4. In **Connection**, type the **Spreadsheet URL or ID**. Leave **Worksheet ID (gid)** empty to use the first worksheet. As you type, the site reads the sheet and draws it under **Table placement**.
5. **Table placement** says where the site would write: the header row, and the registrations that are not in the sheet yet. Nothing is written until a sync runs.
6. Click **Check connection**. It only reads the sheet, and it says that nothing was changed.
7. Under **Sync timing**, choose **Automatic after changes**, **Batch changes at an interval** or **Manual only**. For a first run, **Manual only** keeps everything waiting for **Sync now**.
8. Under **Headers and columns**, choose the **Header row**. Open **Fields as a list** and untick **Include** to leave a field out. Registration ID and Status always stay.
9. **New managed worksheet** and **Advanced: rebuild managed worksheet** each make a backup and a fresh worksheet. The old worksheet is kept.
10. Click **Save settings**. Nothing on this page is saved until you do. **Sync status** now counts the change as pending.
11. Click **Sync now**. The site queues the update, and the background worker writes the rows into the sheet. Wait a few seconds.
12. Reload the page. **Sync status** now shows the result of the run: the state, the time of the last successful sync and how many rows were added, updated or left unchanged.
13. At the top of the page, click **Sync history**. Each line is one run, with its type, status, rows written and a short summary of the changes. A failed run shows its error.
14. Open the spreadsheet. The site wrote the headings in the header row and the registrations below it. With your real Google account, the same rows appear in your own spreadsheet.

## Tips

- Paste the whole address of the sheet, or only its ID, into Spreadsheet URL or ID.
- The worksheet number is the number after gid= in the sheet's address. Leave it empty to use the first worksheet.
- Share the spreadsheet with the Google service account as an editor. The Google service account link in the Connection card shows where that account is set up.
- Automatic waits 15 seconds after a change, Batch changes collects changes for the minutes you set, and Manual only waits for Sync now.
- Sync now queues an update, and the background worker must be running to finish it. Reload the page after a few seconds to read the result. Pending changes count edits, not attendees.
- Moving the table, reordering columns, creating a new worksheet and rebuilding all ask you to review a preview, and they make a backup first.

## Warnings

- Nothing on this page is saved until you click Save settings. Check connection and Preview changes only read the sheet and change nothing.
- Changing the connection, the header row or the columns can change where registrations are written. Look at the preview first.

## What the demo could not show

- The Google Sheet in this video is a local stand-in on the demo computer, and the ten registrations are made-up samples. No Google service was contacted. With your real Google account, the same steps read and write your own spreadsheet, and the rows are your real registrations.
- The Google service account is made up for the demo. On a live site an Admin sets it up under Service Credentials, and you share your sheet with its email address as an editor.
- Manual only was chosen so that the first run waits for Sync now. Moving the table, reordering columns, creating a new worksheet and the advanced rebuild were not run here. A failed run was not shown either; on a live site its line in Sync history shows the error.

---
[← All admin video tutorials](Admin-Video-Tutorials)
